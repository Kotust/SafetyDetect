# System Architecture — Scaffolding Safety-Violation Detection

Companion to [plan.md](./plan.md). Reflects locked stack + validated decisions.
Scope: per-clip server processing · hybrid CV-gate → VLM-judge · 5–20 cams · 1 local GPU · VLM via API.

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
            S4["(4) Stage-A CV gate<br/>YOLO11 detect+pose + at-height"]
        end

        subgraph VLMQ["VLM-API queue"]
            S5["(5) VLM Judge<br/>Gemini / Claude"]
        end

        S6["(6) Aggregator<br/>K-of-N voting + clustering"]
        S7["(7) Alerts<br/>Telegram"]
        S8["(8) Review-Queue UI<br/>web · confirm/dismiss"]
        S9["(9) Eval harness<br/>offline · validation set"]

        DB[("Postgres<br/>metadata")]
        OBJ[("MinIO<br/>media")]
    end

    Cam -->|upload .dav| S1
    S1 -->|blob + clips row| S2
    S2 --> S3 --> S4
    S4 -->|candidate bursts| S5
    S4 --> S6
    S5 --> S6
    S6 --> S7
    S6 --> S8
    S8 -.->|labels flywheel| DB
    S1 -.-> OBJ
    S3 -.-> DB
    S4 -.-> DB
    S5 -.-> DB
    S6 -.-> DB
    S9 -.-> DB
```

| # | Service | Responsibility | Tech | Runs on |
|---|---------|----------------|------|---------|
| 1 | **Ingest API** | Accept/register `.dav` upload, write blob to MinIO, create `clips` row, enqueue job | FastAPI | CPU |
| 2 | **Job Queue** | Orchestrate async chain; 2 separate queues so VLM rate-limits don't block GPU | Arq + Redis | CPU |
| 3 | **Preprocessing** | Decode → sample → blur-filter → dedup → timestamp OCR (Phase 0 core) | PyAV, OpenCV, Tesseract | CPU |
| 4 | **Stage-A CV gate** | YOLO11 detect+pose, at-height gate → mark candidate frames/crops | Ultralytics YOLO11 | **GPU** |
| 5 | **VLM Judge** | Multi-frame burst + clause-filtered rubric → structured JSON verdict | Gemini 2.5 Flash (Claude escalation) | API |
| 6 | **Aggregator** | K-of-N temporal voting + interval clustering → `events` | Pure Python (re-tunable) | CPU |
| 7 | **Alerts** | Push confirmed events (annotated frame + caption) | python-telegram-bot | CPU |
| 8 | **Review-Queue UI** | List pending events, show evidence, Confirm/Dismiss → label flywheel | FastAPI + minimal web | CPU |
| 9 | **Eval harness** | Offline: predictions vs labels → P/R/F1 per violation | Python | CPU |

**Design principles:** DRY single VLM provider-adapter; aggregation is a *pure function* over stored judgments (re-tune without re-calling VLM); review UI *is* the labeler. KISS: Arq not Celery, skip fisheye dewarp/SAHI/SAM2 until proven needed.

---

## 2. Models

### CV models (Stage A — local GPU, pretrained, zero training)
| Model | Purpose | Notes |
|-------|---------|-------|
| YOLO11x (detect) | Person detection | `imgsz≥1280`; add SAHI only if small-worker recall weak |
| YOLO11x-pose | 2D keypoints (feet/torso) | drives at-height gate + posture cues (#2 feet-on-pipe, #3 torso-horizontal) |
| OpenCV LSD/HoughLinesP | Scaffold pipe-line density | heuristic input to at-height gate (UNVALIDATED — spike on real frames) |

### VLM models (Stage B — API, zero-shot judge)
| Model | Role | Trigger |
|-------|------|---------|
| Gemini 2.5 Flash | Default judge, all violations | every candidate burst (~$0.004/burst) |
| Claude Sonnet/Opus | Escalation | hard/occluded #1 harness clips, low-confidence Gemini |

**Burst input:** 3–6 labeled frames spanning candidate window + zoomed worker crop (behavior-magnifier). **Output:** forced JSON via Gemini `responseSchema` / Claude `tool_use`. `raw_response` stored for flywheel.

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
        enum violation_type "no_platform|improper_platform|no_harness"
        bool present
        float confidence
        text evidence_text
        jsonb bbox_hint
        uuid_arr frames_supporting
        text provider "gemini|claude"
        jsonb raw_response "flywheel"
        timestamptz created_at
    }
    events {
        uuid id PK
        uuid clip_id FK
        enum violation_type
        float start_s
        float end_s
        float peak_confidence
        uuid_arr supporting_judgment_ids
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

### `judgments` (raw per-burst VLM verdicts — append-only, never overwrite)
| col | type | notes |
|-----|------|-------|
| id | uuid PK | |
| clip_id | uuid FK | index for aggregation |
| violation_type | enum | `no_platform(#2)\|improper_platform(#3)\|no_harness(#1)` |
| present | bool | |
| confidence | float | |
| evidence_text | text | VLM rationale |
| bbox_hint | jsonb | worker location |
| frames_supporting | uuid[] | frame ids in the burst |
| provider | text | gemini / claude |
| raw_response | jsonb | **flywheel** — full model output |
| created_at | timestamptz | |

### `events` (aggregated — output of voting+clustering)
| col | type | notes |
|-----|------|-------|
| id | uuid PK | |
| clip_id | uuid FK | |
| violation_type | enum | |
| start_s / end_s | float | merged interval |
| peak_confidence | float | |
| supporting_judgment_ids | uuid[] | provenance |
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

Internal (not HTTP — Arq tasks): `extract_frames → cv_prefilter → vlm_judge → aggregate → alert`.

---

## 5. Request Flow (clip → alert)

```mermaid
sequenceDiagram
    participant Cam as Body-cam
    participant API as Ingest API
    participant Q as Arq/Redis
    participant PRE as Preprocess (CPU)
    participant CV as Stage-A CV (GPU)
    participant VLM as VLM Judge (API)
    participant AGG as Aggregator
    participant DB as Postgres/MinIO
    participant TG as Telegram
    participant UI as Review UI

    Cam->>API: POST /clips (.dav)
    API->>DB: clips row (status=received) + blob→MinIO
    API->>Q: enqueue chain
    Q->>PRE: extract_frames
    PRE->>PRE: decode→sample→blur→dedup→OCR
    PRE->>DB: frames rows + device_meta
    Q->>CV: cv_prefilter (GPU queue)
    CV->>CV: YOLO detect+pose + at-height gate
    CV->>DB: mark is_candidate, cv_meta
    Q->>VLM: vlm_judge (VLM queue, candidates only)
    VLM->>VLM: build burst → Gemini JSON (Claude if hard)
    VLM->>DB: judgments rows (+ raw_response)
    Q->>AGG: aggregate
    AGG->>AGG: K-of-N vote + interval cluster
    AGG->>DB: events rows
    alt confirmed & not requires_human
        AGG->>TG: alert (thumbnail + type + site/time)
        TG-->>DB: status=alerted
    else requires_human (e.g. #1 harness)
        AGG->>UI: queue as pending
    end
    UI->>DB: reviewer Confirm/Dismiss → reviews (label flywheel)
```

**Latency budget (minutes OK):** decode+preprocess (CPU, seconds–min) → CV batch (GPU) → VLM bursts (API, candidates only; biggest cost lever) → aggregate (ms) → alert. Two queues decouple GPU throughput from API rate limits.

**Cost lever:** total cost ∝ candidate-burst count, NOT clip-hours. Stage-A gate aggressiveness + dedup are the knobs. 5–20 cams ≈ ~$3–6/day ballpark (revise vs real burst volume).

---

## 6. Evaluation Flow

Two loops: **offline accuracy** (validation set) and **online tuning** (review labels).

### 6.1 Offline accuracy loop (Phase 0 harness)
```
validation set (300-500 hand-labeled frames, MEASURE only — never train)
        │
        ▼
run pipeline (Stage A + VLM judge) on same frames → predictions.json
        │
        ▼
eval/metrics.py: per-violation Precision / Recall / F1  (recall-weighted, safety)
        │
        ▼
tune at-height gate threshold + K-of-N voting + conf thresholds
        │
        └──► re-run (aggregation is pure fn — re-tune WITHOUT re-calling VLM)
```
Targets (Phase 1, #2): recall ≥0.80, precision ≥0.70 · Stage-A reduces VLM calls ≥10×.

### 6.2 Online tuning loop (label flywheel — Phases 1→4)
```
production events → review UI (own team) → Confirm/Dismiss (+corrected_label)
        │                                         │
        ▼                                         ▼
alert dismiss-rate (target <30%)          reviews table accumulates labels
        │                                         │
        ▼                                         ▼
adjust thresholds per violation           Phase 4: export JSONL → distill
(start permissive, tighten w/ data)       cheaper/self-host model (gated trigger)
```

### 6.3 Metrics tracked
| Metric | Source | Target |
|--------|--------|--------|
| Per-violation P/R/F1 | offline harness vs validation set | #2: R≥0.80, P≥0.70 |
| Alert dismiss-rate (1−precision) | reviews | <30% (trust) |
| Stage-A reduction factor | judgments vs total frames | ≥10× |
| VLM cost/day | provider usage | within budget (~$3–6/day @ 5–20 cams) |
| Per-clip latency | job timestamps | minutes |
| Decode success rate | clips status | ≥90% on real `.dav` |

---

## 7. Cross-Cutting

- **Security:** API keys/creds in env/secret store; private MinIO bucket + signed URLs; auth on API + review UI; audit log on reviews; retention policy on frames/crops. (Footage→API approved, but controls still apply.)
- **Idempotency/retry:** Arq jobs idempotent; backoff on transient VLM/API errors; forced JSON schema + parse-validate + retry.
- **Scaling (5–20 cams):** verify 1 GPU sustains throughput at per-clip latency; queue backpressure if not; cost scales with candidate bursts (Phase 4 distillation = cost relief).
- **Greenfield layout:** mirrors `src/` modules in phase files — `api/ workers/ cv/ vlm/ aggregate/ alerts/ db/ storage/ web/ eval/ preprocessing/`.
