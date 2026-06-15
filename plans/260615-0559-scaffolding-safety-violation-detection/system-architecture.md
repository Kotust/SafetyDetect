# System Architecture — Scaffolding Safety-Violation Detection

Companion to [plan.md](./plan.md). Reflects locked stack + validated decisions.
Scope: per-clip server processing · CV PROPOSER (fine-tuned YOLO) → VLM VERIFIER (final say) · 5–20 cams · 1 local GPU · VLM via API.
Fusion: CV proposes the violation class (high-recall, over-propose); VLM verdict always wins/overrides → `events.violation_type`. Sequence: train CV first, then VLM verifier goes live (accept ~1–2 wk delay-to-first-alert).

---

## 1. Component / Service Architecture

```mermaid
flowchart TB
    Cam["Body-worn cam(s)<br/>Dahua MPT230<br/>upload .dav"]

    subgraph SERVER
        direction TB
        S1["(1) Ingest API<br/>FastAPI"]
        S2["(2) Job Queue<br/>Arq / Redis"]

        subgraph CVQ["CV-GPU queue"]
            direction TB
            S3["(3) Preprocessing<br/>decode/sample/blur/dedup/OCR"]
            S4["(4) CV detector + pose<br/>fine-tuned YOLO<br/>person/helmet/harness/pipe + kpts"]
            S5["(5) Geometry + CV PROPOSER<br/>at-height gate + feet-on-pipe /<br/>torso-horiz / deck-edge + pipe-density<br/>HIGH-RECALL → proposed class"]
        end

        subgraph VLMQ["VLM-API queue"]
            S6["(6) VLM VERIFIER<br/>Gemini / Claude<br/>FINAL SAY: confirm/override"]
        end

        S7["(7) Fusion + Aggregator<br/>VLM-final-say + K-of-N voting + clustering"]
        S8["(8) Alerts<br/>Telegram"]
        S9["(9) Review-Queue UI<br/>web · confirm/dismiss"]
        S10["(10) Eval harness<br/>detector mAP · proposer P/R/F1 · end-to-end"]

        DB[("Postgres<br/>metadata")]
        OBJ[("MinIO<br/>media")]
    end

    Cam -->|upload .dav| S1
    S1 -->|blob + clips row| S2
    S2 --> S3 --> S4 --> S5
    S5 -->|"CV proposals (high-recall)"| S6
    S5 -->|cv_proposer judgments| S7
    S6 -->|"vlm_verifier verdict (overrides)"| S7
    S7 --> S8
    S7 --> S9
    S9 -.->|labels flywheel| DB
    S1 -.-> OBJ
    S3 -.-> DB
    S4 -.-> DB
    S5 -.-> DB
    S6 -.-> DB
    S7 -.-> DB
    S10 -.-> DB
```

| # | Service | Responsibility | Tech | Runs on |
|---|---------|----------------|------|---------|
| 1 | **Ingest API** | Accept/register `.dav` upload, write blob to MinIO, create `clips` row, enqueue job | FastAPI | CPU |
| 2 | **Job Queue** | Orchestrate async chain; 2 separate queues so VLM rate-limits don't block GPU | Arq + Redis | CPU |
| 3 | **Preprocessing** | Decode → sample → blur-filter → dedup → timestamp OCR (Phase 0 core) | PyAV, OpenCV, Tesseract | CPU |
| 4 | **CV detector + pose** | Fine-tuned YOLO, 4 classes (person/helmet/harness-worn/scaffold-pipe) + pose keypoints (feet/torso/hip) | Ultralytics YOLO11 (fine-tuned) | **GPU** |
| 5 | **Geometry + CV PROPOSER** | At-height gate + relational geometry (feet-on-round-pipe #2, torso-horizontal/deck-edge #3, harness-worn presence #1) + pipe-density; per-violation classifier emits **proposed** class. **HIGH-RECALL, low threshold, over-propose** | Python over YOLO/pose outputs | GPU/CPU |
| 6 | **VLM VERIFIER** | Verify each CV proposal via multi-frame burst + clause-filtered rubric → structured JSON. **FINAL SAY** — confirm/override/reject | Gemini 2.5 Flash (Claude escalation) | API |
| 7 | **Fusion + Aggregator** | VLM-final-say fusion (VLM verdict wins) + K-of-N temporal voting + interval clustering → `events`; keeps both CV-proposal + VLM-verdict provenance | Pure Python (re-tunable) | CPU |
| 8 | **Alerts** | Push confirmed events (annotated frame + caption) | python-telegram-bot | CPU |
| 9 | **Review-Queue UI** | List pending events, show evidence, Confirm/Dismiss → label flywheel | FastAPI + minimal web | CPU |
| 10 | **Eval harness** | Detector per-class mAP + proposer per-violation P/R/F1 + end-to-end (VLM-final-say) | Python | CPU |

**Design principles:** CV proposes / VLM disposes — proposer tuned **high-recall** so VLM-final-say doesn't cap recall; VLM is the **precision gate**. DRY single VLM provider-adapter; fusion + aggregation are *pure functions* over stored judgments (re-tune without re-calling VLM); review UI *is* the labeler. KISS: **fine-tune pretrained, never train from scratch**; no plank/platform trained class (geometry layer instead); Arq not Celery; skip fisheye dewarp/SAHI/SAM2 until proven needed.

---

## 2. Models

**Training constraint:** labeling capacity = only HUNDREDS of frames. From-scratch detector needs THOUSANDS of instances → out of scope. We **fine-tune a pretrained construction-PPE YOLO** (base LOCKED — not COCO). Anti-overfit on small data: **freeze backbone**, heavy augmentation, ~30% clean held-out val split.

### CV models (PROPOSER — local GPU, fine-tuned)
| Model | Purpose | Notes |
|-------|---------|-------|
| Fine-tuned YOLO11 (detect) | 4 classes: **person, helmet, harness-worn, scaffold-pipe** | start from **construction-PPE weights (LOCKED)**; freeze backbone + augment; `imgsz≥1280`; SAHI only if small-worker recall weak. **NO plank/platform class** — too weak with few labels |
| YOLO11-pose | feet/torso/hip keypoints | drives geometry layer (#2 feet-on-pipe, #3 torso-horizontal) |
| Geometry layer (NOT a model) | relational cues | feet-on-round-pipe vs flat-deck (#2); torso-horizontal + deck-edge (#3); pipe-density via OpenCV LSD/HoughLinesP. Heuristics over detector+pose (UNVALIDATED — spike on real frames) |
| Per-violation CV classifier (**PROPOSER**) | propose violation class | combines detector + pose + geometry → **high-recall** proposal; **LOW threshold, over-propose** so VLM-final-say doesn't cap recall |

### VLM models (VERIFIER — API, FINAL SAY)
| Model | Role | Trigger |
|-------|------|---------|
| Gemini 2.5 Flash | Default verifier of CV proposals; **FINAL SAY** | every CV proposal (~$0.004/burst) |
| Claude Sonnet/Opus | Escalation verifier | hard/occluded #1 harness clips, low-confidence Gemini |

**Where classification happens:** CV **PROPOSES** class (high-recall) → VLM **VERIFIES** and may **OVERRIDE** (final say) → `events.violation_type` = VLM verdict (`events.cv_proposed_type` keeps the CV provenance). **#1 harness:** CV detects `harness-worn` only; neither CV nor VLM reliably confirms hook-anchored-to-structure on shaky body-cam → **ALWAYS mandatory human review, never auto-alert**.

**Burst input:** 3–6 labeled frames spanning the proposed window + zoomed worker crop (behavior-magnifier). **Output:** forced JSON via Gemini `responseSchema` / Claude `tool_use`. `raw_response` stored for flywheel.

---

## 3. Database Schema (Postgres)

```mermaid
erDiagram
    clips ||--o{ frames : has
    clips ||--o{ judgments : has
    clips ||--o{ events : has
    events ||--o{ reviews : has

    clips {
        uuid id PK
        text camera_id
        text minio_key
        text filename
        enum status "received|processing|done|failed"
        jsonb device_meta "OCR: device_id,user,datetime,tag"
        float duration_s
        timestamptz created_at
        timestamptz processed_at
    }
    frames {
        uuid id PK
        uuid clip_id FK
        int frame_idx
        float ts_offset_s
        text minio_key
        bool is_candidate "passed at-height gate"
        jsonb cv_meta "bboxes,keypoints,gate score,pipe-density"
        float blur_score
        text phash
    }
    judgments {
        uuid id PK
        uuid clip_id FK
        enum source "cv_proposer|vlm_verifier"
        enum violation_type "no_platform|improper_platform|no_harness"
        bool present
        float confidence
        text evidence_text
        jsonb bbox_hint
        uuid_arr frames_supporting
        text provider "gemini|claude|null(cv)"
        text model_version "yolo ckpt / vlm model id"
        jsonb raw_response "flywheel"
        timestamptz created_at
    }
    events {
        uuid id PK
        uuid clip_id FK
        enum violation_type "VLM FINAL verdict"
        enum cv_proposed_type "CV provenance (pre-override)"
        float start_s
        float end_s
        float peak_confidence
        uuid_arr supporting_judgment_ids "cv_proposer + vlm_verifier"
        text thumbnail_key
        enum status "pending|confirmed|dismissed|alerted"
        bool requires_human "always true for no_harness"
        timestamptz created_at
    }
    reviews {
        uuid id PK
        uuid event_id FK
        text reviewer
        enum decision "confirm|dismiss"
        jsonb corrected_label "optional -> training label"
        text note
        timestamptz created_at
    }
```

> Relationship summary: `clips ─1:N─ frames`, `clips ─1:N─ judgments`, `clips ─1:N─ events`, `events ─1:N─ reviews`. `judgments` link to `events` logically via `events.supporting_judgment_ids` (array, set by aggregator) rather than a hard FK, so aggregation stays a re-tunable pure function.

### `clips`
| col | type | notes |
|-----|------|-------|
| id | uuid PK | |
| camera_id | text | which body-cam (5–20 cams) |
| minio_key | text | blob location |
| filename | text | original `.dav` |
| status | enum | `received\|processing\|done\|failed` |
| device_meta | jsonb | OCR: device_id, user, datetime, tag |
| duration_s | float | |
| created_at / processed_at | timestamptz | |

### `frames` (only sampled/kept frames)
| col | type | notes |
|-----|------|-------|
| id | uuid PK | |
| clip_id | uuid FK→clips | |
| frame_idx | int | original index |
| ts_offset_s | float | offset within clip |
| minio_key | text | kept frame image |
| is_candidate | bool | passed at-height gate |
| cv_meta | jsonb | bboxes, keypoints, gate score, pipe-density |
| blur_score / phash | float / text | QA + dedup audit |

### `judgments` (raw verdicts — **CV proposals AND VLM verdicts**, append-only, never overwrite)
| col | type | notes |
|-----|------|-------|
| id | uuid PK | |
| clip_id | uuid FK | index for aggregation |
| source | enum | `cv_proposer\|vlm_verifier` — distinguishes the two stages |
| violation_type | enum | `no_platform(#2)\|improper_platform(#3)\|no_harness(#1)` |
| present | bool | CV: proposed; VLM: final verdict |
| confidence | float | |
| evidence_text | text | CV: geometry rationale; VLM: rationale |
| bbox_hint | jsonb | worker location |
| frames_supporting | uuid[] | frame ids in the burst |
| provider | text | gemini / claude (NULL for cv_proposer) |
| model_version | text | YOLO ckpt/training-run id (cv) or VLM model id (vlm) — model provenance |
| raw_response | jsonb | **flywheel** — full model output |
| created_at | timestamptz | |

> **CV model provenance:** store the training-run/version string in `judgments.model_version` (KISS — no separate `cv_models` table in v1). One CV proposal + ≥1 VLM verdict per candidate window; VLM `present`+`violation_type` win at fusion.

### `events` (aggregated — output of VLM-final-say fusion + voting+clustering)
| col | type | notes |
|-----|------|-------|
| id | uuid PK | |
| clip_id | uuid FK | |
| violation_type | enum | **VLM final verdict** (VLM overrides CV) |
| cv_proposed_type | enum | what CV proposed (provenance; may differ from final) |
| start_s / end_s | float | merged interval |
| peak_confidence | float | |
| supporting_judgment_ids | uuid[] | provenance — **both** cv_proposer + vlm_verifier rows |
| thumbnail_key | text | annotated frame in MinIO |
| status | enum | `pending\|confirmed\|dismissed\|alerted` |
| requires_human | bool | **always true for #1 harness** |
| created_at | timestamptz | |
| **idx** | | (status, violation_type) |

### `reviews` (label flywheel + audit)
| col | type | notes |
|-----|------|-------|
| id | uuid PK | |
| event_id | uuid FK→events | |
| reviewer | text | who (own team) |
| decision | enum | `confirm\|dismiss` |
| corrected_label | jsonb | optional fix → training label |
| note | text | |
| created_at | timestamptz | audit log |

**Media split:** Postgres = metadata only; MinIO = all blobs (`.dav`, kept frames, crops, annotated thumbnails). Private bucket + signed URLs for review UI.

---

## 4. API Endpoints (FastAPI)

| Method | Path | Purpose | Auth |
|--------|------|---------|------|
| POST | `/clips` | Register/upload `.dav` → MinIO + enqueue chain | service token |
| GET | `/clips/{id}` | Clip status + metadata | auth |
| GET | `/events` | List events (filter: status, violation_type, camera, date) | auth |
| GET | `/events/{id}` | Event detail: burst frames, crop, evidence_text, bbox overlay | auth |
| POST | `/events/{id}/review` | Confirm/Dismiss (+ optional corrected_label) → `reviews` | reviewer auth |
| GET | `/events/{id}/media` | Signed MinIO URL for frame/crop/thumbnail | auth |
| GET | `/healthz` | Liveness (API, Redis, DB, MinIO) | none |

Internal (not HTTP — Arq tasks): `extract_frames → cv_detect_propose → vlm_verify → fuse_aggregate → alert`.

---

## 5. Request Flow (clip → alert)

```mermaid
sequenceDiagram
    participant Cam as Body-cam
    participant API as Ingest API
    participant Q as Arq/Redis
    participant PRE as Preprocess (CPU)
    participant CV as CV detect+pose+geometry (GPU)
    participant PROP as CV Proposer (high-recall)
    participant VLM as VLM Verifier (API, FINAL SAY)
    participant AGG as Fusion+Aggregator
    participant DB as Postgres/MinIO
    participant TG as Telegram
    participant UI as Review UI

    Cam->>API: POST /clips (.dav)
    API->>DB: clips row (status=received) + blob→MinIO
    API->>Q: enqueue chain
    Q->>PRE: extract_frames
    PRE->>PRE: decode→sample→blur→dedup→OCR
    PRE->>DB: frames rows + device_meta
    Q->>CV: cv_detect (GPU queue)
    CV->>CV: fine-tuned YOLO (4 classes) + pose + geometry
    CV->>PROP: detector+pose+geometry features
    PROP->>PROP: at-height gate + propose class (LOW threshold, over-propose)
    PROP->>DB: judgments (source=cv_proposer, proposed type+conf)
    Q->>VLM: vlm_verify (VLM queue, CV proposals only)
    VLM->>VLM: build burst → verify → confirm/OVERRIDE (final say)
    VLM->>DB: judgments (source=vlm_verifier, +raw_response)
    Q->>AGG: fuse_aggregate
    AGG->>AGG: VLM-final-say fusion + K-of-N vote + interval cluster
    AGG->>DB: events (violation_type=VLM verdict, cv_proposed_type=provenance)
    alt confirmed & not requires_human
        AGG->>TG: alert (thumbnail + type + site/time)
        TG-->>DB: status=alerted
    else requires_human (#1 harness — MANDATORY)
        AGG->>UI: queue as pending
    end
    UI->>DB: reviewer Confirm/Dismiss → reviews (label flywheel)
```

**Latency budget (minutes OK):** decode+preprocess (CPU) → CV detect+pose+geometry+propose (GPU) → VLM verify bursts (API, CV proposals only; biggest cost lever) → fuse+aggregate (ms) → alert. Two queues decouple GPU throughput from API rate limits.

**Cost lever:** total cost ∝ CV-proposal count, NOT clip-hours. Proposer is high-recall (over-proposes) so VLM verify volume is higher than a precision-tuned gate — **proposer threshold + dedup are the knobs**; VLM-final-say is the precision gate. 5–20 cams ≈ ~$3–6/day ballpark (revise vs real proposal volume).

---

## 6. Evaluation Flow

Three loops: **CV training/val** (fine-tune), **offline accuracy** (end-to-end, VLM-final-say), and **online tuning** (review labels).

### 6.1 CV model training + validation (Phase 1 — fine-tune)
```
hundreds of hand-labeled frames (4 object classes + per-violation labels)
        │  TRAIN / VAL split (~70/30, CLEAN held-out val)
        ▼
fine-tune pretrained YOLO (freeze backbone + augmentation) → detector ckpt
        ▼
eval: per-class mAP (detector) · per-violation P/R/F1 (proposer)
        ▼
tune proposer threshold LOW (maximize recall; VLM is precision gate)
```
**Constraint:** from-scratch needs thousands of labels → out of scope; fine-tune only. Watch train-vs-val gap for overfit on the small set.

### 6.2 Offline accuracy loop (end-to-end, VLM-final-say)
```
validation set (hand-labeled frames; CV val split reused for end-to-end MEASURE)
        │
        ▼
run pipeline (CV proposer → VLM verifier FINAL SAY) on frames → predictions.json
        │
        ▼
eval/metrics.py: per-violation Precision / Recall / F1  (recall-weighted, safety)
        │
        ▼
tune proposer threshold + K-of-N voting + conf thresholds
        │
        └──► re-run aggregation/fusion (pure fn — re-tune WITHOUT re-calling VLM)
```
Targets (Phase 2, #2): end-to-end recall ≥0.80, precision ≥0.70 · proposer recall ≥0.90 (over-propose) · detector per-class mAP reported.

### 6.3 Online tuning loop (label flywheel — Phases 2→5)
```
production events → review UI (own team) → Confirm/Dismiss (+corrected_label)
        │                                         │
        ▼                                         ▼
alert dismiss-rate (target <30%)          reviews table accumulates labels
        │                                         │
        ▼                                         ▼
adjust thresholds per violation           Phase 5: export JSONL → retrain CV /
(start permissive, tighten w/ data)       distill cheaper VLM (gated trigger)
```

### 6.4 Metrics tracked
| Metric | Source | Target |
|--------|--------|--------|
| Detector per-class mAP | CV val split | reported per class (person/helmet/harness/pipe) |
| Proposer per-violation recall | CV val split | ≥0.90 (over-propose; recall-first) |
| End-to-end per-violation P/R/F1 (VLM-final-say) | offline harness vs val set | #2: R≥0.80, P≥0.70 |
| Alert dismiss-rate (1−precision) | reviews | <30% (trust) |
| VLM cost/day | provider usage | within budget (~$3–6/day @ 5–20 cams) |
| Per-clip latency | job timestamps | minutes |
| Decode success rate | clips status | ≥90% on real `.dav` |

---

## 7. Cross-Cutting

- **Security:** API keys/creds in env/secret store; private MinIO bucket + signed URLs; auth on API + review UI; audit log on reviews; retention policy on frames/crops. (Footage→API approved, but controls still apply.)
- **Idempotency/retry:** Arq jobs idempotent; backoff on transient VLM/API errors; forced JSON schema + parse-validate + retry.
- **Scaling (5–20 cams):** verify 1 GPU sustains throughput at per-clip latency; queue backpressure if not; cost scales with CV-proposal volume (Phase 5 retrain/distill = cost relief).
- **Greenfield layout:** mirrors `src/` modules in phase files — `api/ workers/ cv/ vlm/ aggregate/ alerts/ db/ storage/ web/ eval/ preprocessing/`.
