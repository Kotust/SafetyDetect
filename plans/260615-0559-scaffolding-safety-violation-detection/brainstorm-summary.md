# Brainstorm — Scaffolding Safety Violation Detection from Body-Worn Camera

**Date:** 2026-06-15
**Mode:** Advisory / brainstorm only (no implementation)

---

## 1. Problem Statement

Detect 3 scaffolding safety violations from body-worn camera footage (Dahua MPT230-256G,
worn by site safety inspector "PD.TAI"), then push event + evidence to server to alert manager.

Violations:
1. **KHÔNG DÂY AN TOÀN** — worker at height, safety lanyard/hook NOT visibly clipped to scaffold structure.
2. **KHÔNG CÓ SÀN LÀM VIỆC** — worker standing directly on round scaffold pipes, no flat working deck under feet.
3. **SÀN LÀM VIỆC KHÔNG ĐÚNG CÁCH** — platform used/installed wrong: lying on it, missing planks, standing on edge, misaligned deck.

## 2. Footage Analysis (from test_video/)

Body-worn cam, NOT fixed CCTV. Key traits that dominate engineering difficulty:
- **Fisheye / barrel distortion** (pipes curve at frame edges).
- **Severe foreground occlusion** — scaffold pipes constantly cross frame, hide feet+waist (exactly where harness & platform evidence is).
- **Unstable moving viewpoint** — motion blur, no fixed background, no calibration, worker scale varies frame-to-frame.
- **Small targets** — violators often 30–80px tall.
- Burned-in overlay top-left: device id / user / date-time / tag → usable event metadata (OCR or device API).
- `.dav` = Dahua proprietary container (H.264/H.265). ffmpeg read it for frame extraction in this session; must validate on real device output.

## 3. Confirmed Constraints (user decisions)

| Dimension | Decision |
|---|---|
| Latency | **Per-clip (minutes)** — cam uploads clips, server processes & flags |
| Training data | **Only raw videos, no labels** |
| Approach | **Hybrid** — cheap CV trigger → VLM judge |
| Infra | **Custom server we build** |

## 4. Brutal-Honesty Feasibility Ranking

The 3 violations are NOT equally feasible:
- **#2 No platform (on a pipe)** — MOST feasible. Feet-pose + flat-surface-vs-round-pipe is a clean signal. → Phase 1.
- **#3 Improper platform** — MEDIUM. "Lying/prone" = clean pose signal; "missing/misaligned planks" needs scene segmentation. → Phase 2.
- **#1 No harness hooked** — HARDEST. "Wearing a harness" is doable; proving the **hook is clipped to structure** is tiny, fine-grained, almost always occluded on a shaky body-cam. **Set expectations with manager:** realistic = "harness not visible"; "hook verifiably anchored" = best-effort, always human-confirmed. → Phase 3.

## 5. Recommended Architecture — Hybrid 2-Stage Pipeline

Why hybrid wins given "no labels": Stage-A pretrained models need zero training; Stage-B VLM
judges zero-shot. No annotation needed to ship v1. Manager review later generates labels (flywheel).

```
[Body cam] --upload .dav--> [Ingest API / watch folder]
        |
        v
[Decode + sample frames]  ffmpeg; drop blurred (Laplacian var); dedup; optional fisheye dewarp; OCR timestamp
        |
        v
STAGE A — CHEAP CV TRIGGER (every sampled frame, fast/cheap on 1 GPU)
   - Person detection (YOLO11 / RT-DETR)
   - Pose estimation (YOLO-pose / RTMPose) -> keypoints
   - "At-height" gate: person elevated + scaffold pipes around + not on visible ground
   => emits ONLY candidate frames/crops with a worker at height  (filters out most frames)
        |
        v
STAGE B — VLM JUDGE (only on candidates; multi-frame burst per candidate)
   - Multimodal LLM + structured rubric prompt per violation
   - Multi-frame input (neighboring frames) -> beats occlusion + motion blur
   - JSON out: {violation, present, confidence, evidence_text, bbox_hint}
        |
        v
[Temporal voting]  confirm only if sustained across N frames / T seconds  (kills false positives)
        |
        v
[Event aggregation/dedup]  cluster -> 1 event = {type, start/end, peak conf, thumbnail, clip segment}
        |
        v
[Alert + Dashboard + Review queue]  push to manager; store for audit;
                                    manager confirm/dismiss -> labeled data (flywheel)
```

**Why this is the right shape:**
- Stage A cuts VLM cost ~10–50× (most footage = inspector walking / sky / ground / empty scaffold).
- Stage B does the fine-grained reasoning CV can't, with no training data.
- Multi-frame burst into VLM is the single biggest lever against occlusion + motion blur — a hook/foot hidden in frame N may be visible in N±1.
- Temporal voting is the single biggest lever against false-alarm fatigue.

## 6. Per-Violation Detection Strategy

**#2 No working platform**
- Stage A: feet keypoints + surface under feet.
- Stage B prompt: "Are the worker's feet on a flat solid plank/deck, or balancing on a round scaffold pipe?"
- Highest reliability → build first, prove the pipeline.

**#3 Improper platform**
- Pose: torso-horizontal → lying/prone; kneeling.
- Scene: planks present/missing, gaps, feet near deck edge.
- Stage B rubric with example descriptions of each sub-case.

**#1 No harness hooked**
- Stage B sub-questions: (a) harness straps over shoulders? (b) lanyard/hook clipped to structure?
- (a) reliable; (b) low-confidence → always route to human review.
- Maximize multi-frame to catch the hook; if never visible → escalate as "needs manual check" rather than asserting violation.

## 7. Tech Stack (proposal)

- **Decode:** ffmpeg; Dahua SDK fallback for stubborn `.dav`.
- **Detection/Pose:** Ultralytics YOLO11 (detect+pose) or RTMPose; PyTorch; 1 mid-tier GPU enough for per-clip batch.
- **VLM judge:** start with API (Claude / Gemini — best fine-grained reasoning) for fast prototype; option to self-host Qwen2-VL / Molmo-7B later for cost/privacy (research shows small VLMs competitive on construction-safety VQA).
- **Backend:** Python + FastAPI; job queue (Celery/Redis or RabbitMQ); Postgres (events); object storage (MinIO/S3) for clips+thumbnails.
- **Alerting:** dashboard (WebSocket) + push. Vietnam context → Zalo/Telegram bot likely better than email.
- **Review UI:** manager confirm/dismiss → writes labels to dataset store.

## 8. Data Strategy (no labels today)

1. v1 ships on pretrained CV + zero-shot VLM → no annotation needed.
2. BUT build a small **hand-labeled validation set (~300–500 frames)** immediately — not to train, just to *measure* accuracy. Without it you're flying blind.
3. Manager review queue = free labels. Accumulate confirmed/dismissed events.
4. Later: fine-tune lightweight specialized model to cut VLM cost (distillation). This is the cost-optimization phase, not v1.

## 9. Risks & Mitigations

| Risk | Mitigation |
|---|---|
| #1 harness-anchor accuracy low | Frame as best-effort + mandatory human review; multi-frame; don't over-promise |
| Occlusion hides evidence | Multi-frame burst into VLM; temporal aggregation |
| Fisheye distortion | Calibrate MPT230 intrinsics → dewarp before inference |
| VLM cost at scale | Stage-A filtering, adaptive sampling, later model distillation |
| False-alarm fatigue → ignored | Temporal voting + confidence threshold + dedup into single events |
| `.dav` decode breaks | Validate ffmpeg on real device output early; Dahua SDK fallback |
| No ground truth to measure | Hand-label small validation set first |
| Worker privacy/consent | Confirm legal basis for body-cam recording (VN labor law); access control on footage |

## 10. Success Metrics

- Per-violation precision/recall on hand-labeled validation set (set targets per phase; recall-weighted for safety).
- Alert precision = 1 − manager-dismiss-rate; target dismiss < ~30% to retain trust.
- At-height worker detection coverage (Stage A recall).
- Cost per processed clip-hour; latency per clip.

## 11. Phased Roadmap

- **Phase 0 — Foundation:** `.dav` decode + frame sampling/dedup/blur-filter + fisheye dewarp + OCR metadata + hand-labeled validation set.
- **Phase 1 — Pipeline + Violation #2:** Stage A (person/pose/at-height) + Stage B VLM for "on a pipe" + temporal voting + dashboard + alerts + review queue. Proves end-to-end value on the easiest violation.
- **Phase 2 — Violation #3** (improper platform: lying/missing planks/edge).
- **Phase 3 — Violation #1** (harness, with explicit best-effort/manual-confirm framing).
- **Phase 4 — Flywheel & cost:** fine-tune distilled model from review labels; evaluate near-real-time/edge if business needs it.

## 12. Open Questions for Next Round

- Expected daily footage volume (clip-hours/day)? Drives GPU sizing + VLM budget.
- VLM: **DECIDED → API to start** (Claude/Gemini); keep self-host (Qwen2-VL/Molmo) as later option for privacy/cost. Confirm legal basis for footage leaving premises.
- Manager alert channel: Zalo / Telegram / web dashboard / Dahua platform?
- Is there an existing reviewer to staff the human-in-the-loop queue (also the label source)?
- MPT230 fisheye calibration params available from Dahua?

---

**Sources (research):**
- [Improved YOLOv8 + edge devices for fall-from-height PPE (ASCE JCEM)](https://ascelibrary.org/doi/abs/10.1061/JCEMD4.COENG-14985)
- [Safety harness detection YOLOv5 + OpenPose (MDPI)](https://www.mdpi.com/2071-1050/14/10/5872)
- [Construction-PPE dataset (Ultralytics)](https://docs.ultralytics.com/datasets/detect/construction-ppe)
- [Are large pre-trained VLMs effective construction safety inspectors? (arXiv 2508.11011)](https://arxiv.org/abs/2508.11011)
- [Real-time safety detection via VLM + NLP (ScienceDirect)](https://www.sciencedirect.com/science/article/abs/pii/S1474034625007827)
- [MonitorVLM: VLM framework for safety violation detection (arXiv 2510.03666)](https://arxiv.org/html/2510.03666v1)
