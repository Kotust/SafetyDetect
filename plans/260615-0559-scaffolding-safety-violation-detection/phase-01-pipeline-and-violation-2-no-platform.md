# Phase 1 — Pipeline + Violation #2 (No Working Platform / Standing on a Pipe)

## Context links
- Parent: [plan.md](./plan.md) · Prev: [phase-00-foundation.md](./phase-00-foundation.md)
- Research: [researcher-01-cv-preprocessing.md](./research/researcher-01-cv-preprocessing.md) (detect+pose §2, at-height gate §3), [researcher-02-vlm-backend.md](./research/researcher-02-vlm-backend.md) (VLM §1-2, voting §3, backend §4, review §5, alert §6)
- Deps: Phase 0 (decoder, filters, OCR, eval harness).

## Overview
- Date: 2026-06-15
- Description: Build the FULL reusable hybrid pipeline end-to-end on the EASIEST violation (#2). Stage A (YOLO11 detect+pose + at-height gate) -> Stage B (Gemini multi-frame JSON judge "feet on flat plank vs round pipe") -> temporal voting -> event aggregation -> Telegram alert + review-queue UI. FastAPI/Arq/Postgres/MinIO backend.
- Priority: P1
- Implementation status: pending
- Review status: not reviewed

## Key Insights
- #2 is most feasible: feet-pose + flat-deck-vs-round-pipe is a clean signal. Build first to PROVE the pipeline.
- Stage A cuts VLM cost ~10-50x (most footage = walking/sky/ground/empty scaffold).
- At-height gate (no calibration) = vertical-pos + bbox-scale + LSD pipe-line-density score; route borderline to VLM. Pipe-density heuristic is UNVALIDATED — spike on real frames (research §3 Q7).
- Multi-frame burst into VLM = biggest lever vs occlusion/motion-blur. Behavior-magnifier: send full frame + zoomed worker crop (+3.45% prec / +8.62% recall per MonitorVLM).
- Clause filter: inject ONLY rubric(s) for detected objects — cheaper, more precise.
- Temporal voting (K-of-N) = biggest lever vs false-alarm fatigue. Aggregation is a PURE function over stored judgments -> re-tunable without re-calling VLM (DRY).
- Force JSON: Gemini `responseSchema` / Claude `tool_use`. Store raw_response for flywheel.
- Arq (async Redis) not Celery (YAGNI). Separate CV-GPU queue from VLM-API queue so API rate limits don't block GPU.

## Requirements
### Functional
- Ingest API: register/upload .dav clip -> enqueue job chain.
- Job chain (Arq): `ingest -> extract_frames -> cv_prefilter -> vlm_judge -> aggregate -> alert`.
- Stage A: YOLO11x detect (imgsz>=1280) + YOLO11x-pose; at-height gate -> candidate frames/crops only.
- Stage B: build burst (3-6 frames + zoomed crop) -> Gemini judge with #2 rubric -> JSON per burst.
- Temporal voting: event only if present in >=K of N bursts AND mean conf >= threshold.
- Event aggregation: greedy interval merge by type+time-gap -> one event {type,start,end,peak_conf,supporting ids}.
- Persist clips/frames/judgments/events/reviews in Postgres; media in MinIO.
- Telegram alert on confirmed #2 (annotated frame + type + site/time).
- Review-queue web UI: list pending events, show burst+crop+evidence+bbox, Confirm/Dismiss -> writes review (label flywheel).

### Non-functional
- Files <800 lines, kebab-case. 1 mid-tier GPU for CV; VLM is API (no GPU).
- Provider adapter for VLM (Gemini default, Claude escalation) — single judge module (DRY).
- Per-clip latency minutes OK. Idempotent jobs; retry on transient API errors.

## Architecture
Components: `api/` (FastAPI), `workers/` (Arq jobs), `cv/` (detect+pose+gate), `vlm/` (judge+adapter+rubrics), `aggregate/` (voting+clustering), `alerts/` (telegram), `db/` (models+migrations), `storage/` (MinIO client), `web/` (review UI).

Data flow:
```
upload .dav -> clips row + MinIO key -> Arq chain:
  extract_frames (Phase0 preprocessing) -> frames rows
  cv_prefilter (YOLO detect+pose + at-height gate) -> mark is_candidate, cv_meta
  vlm_judge (burst per candidate -> Gemini JSON) -> judgments rows
  aggregate (K-of-N vote + interval merge) -> events rows
  alert (Telegram on confirmed) 
review UI -> reviews rows -> event.status
```

## Related code files
Create:
- `src/cv/person-pose-detector.py` (YOLO11 detect+pose wrapper)
- `src/cv/at-height-gate.py` (vertical-pos + bbox-scale + LSD pipe-density score)
- `src/vlm/judge.py` (orchestrator), `src/vlm/provider-adapter.py` (gemini+claude), `src/vlm/rubrics/violation-2-no-platform.py`, `src/vlm/burst-builder.py` (frames+crop)
- `src/aggregate/temporal-voting.py`, `src/aggregate/event-clustering.py`
- `src/alerts/telegram-notifier.py`
- `src/db/models.py` (clips/frames/judgments/events/reviews), `src/db/migrations/` (alembic)
- `src/storage/minio-client.py`
- `src/api/main.py`, `src/api/routes-clips.py`, `src/api/routes-events.py`, `src/api/routes-reviews.py`
- `src/workers/job-chain.py` (Arq tasks), `src/workers/settings.py`
- `src/config.py` (env: API keys, DB, MinIO, Redis, Telegram)
- `src/web/review-queue/` (minimal review UI)
- `docker-compose.yml` (postgres, redis, minio)
- `tests/test-at-height-gate.py`, `tests/test-temporal-voting.py`, `tests/test-event-clustering.py`, `tests/test-vlm-judge-schema.py`
Modify: `requirements.txt` (+ultralytics, fastapi, arq, sqlalchemy, alembic, minio, google-genai, anthropic, python-telegram-bot), `README.md`.

## Implementation Steps
1. `docker-compose.yml`: postgres + redis + minio. `config.py` loads env.
2. `db/models.py` + alembic migration for 5 tables (schema in research §4); indexes events(status,violation_type), judgments(clip_id).
3. `storage/minio-client.py`: put/get clips, frames, crops.
4. `cv/person-pose-detector.py`: YOLO11x detect (imgsz>=1280) + pose; batch on GPU. (Add SAHI only if small-person recall weak.)
5. `cv/at-height-gate.py`: combine vertical-pos + bbox-scale + LSD/HoughLinesP pipe-density into score; threshold -> candidate; borderline -> VLM gate flag. SPIKE pipe-density signal on real frames first.
6. `vlm/burst-builder.py`: pick 3-6 frames spanning candidate window + zoomed worker crop; downscale ~768-1024px; label frames.
7. `vlm/provider-adapter.py`: Gemini responseSchema default; Claude tool_use escalation. `vlm/rubrics/violation-2-no-platform.py`: definition + pos/neg examples + JSON schema. `vlm/judge.py`: clause-filter -> call -> parse -> store raw_response.
8. `aggregate/temporal-voting.py`: K-of-N + mean-conf threshold (start permissive). `aggregate/event-clustering.py`: greedy interval merge.
9. `workers/job-chain.py`: wire Arq chain; CV queue separate from VLM queue; retries/idempotency.
10. `api/`: FastAPI upload/register clip, list events, review actions.
11. `alerts/telegram-notifier.py`: send annotated frame + caption on confirmed #2.
12. `web/review-queue/`: list pending, show burst+crop+evidence+bbox overlay, Confirm/Dismiss.
13. Run Phase-0 eval harness on #2 over validation set; tune gate + voting thresholds.
14. Tests + tester agent + code-reviewer.

## Todo list
- [ ] docker-compose (pg/redis/minio) + config.py
- [ ] db models + migration + indexes
- [ ] minio-client
- [ ] person-pose-detector (YOLO11)
- [ ] at-height-gate (+ pipe-density spike)
- [ ] burst-builder
- [ ] vlm provider-adapter + judge + #2 rubric
- [ ] temporal-voting + event-clustering
- [ ] Arq job-chain (separate CV/VLM queues)
- [ ] FastAPI routes (clips/events/reviews)
- [ ] telegram-notifier
- [ ] review-queue web UI
- [ ] eval #2 on validation set + tune thresholds
- [ ] tests pass + code-reviewer

## Success Criteria
- End-to-end: upload .dav -> event -> Telegram alert -> review -> label stored.
- Violation #2 on validation set: recall >=0.80, precision >=0.70 (recall-weighted for safety); tune.
- Stage A reduces VLM calls >=10x vs all-frames.
- Alert dismiss-rate <30% on pilot (trust threshold).
- VLM cost ~ research model (~$0.004/burst Gemini); within budget.
- Jobs idempotent + retry; tests pass.

## Risk Assessment
- Pipe-density heuristic underperforms -> gate noisy. Mitigate: spike early; VLM gate fallback; SAM2/GroundingDINO deferred option.
- Small-worker recall low -> missed violations. Mitigate: imgsz 1280/1536, SAHI if needed.
- VLM JSON parse failures. Mitigate: forced schema (responseSchema/tool_use) + validation + retry.
- API rate limits block pipeline. Mitigate: separate queues, backoff, batch.
- Thresholds unknown pre-data. Mitigate: start permissive, tune via eval harness + first reviews.

## Security Considerations
- API keys (Gemini/Claude/Telegram) + DB/MinIO creds in env/secret store, never committed.
- MinIO bucket private; signed URLs for review UI; access control on API + review UI (auth).
- Footage leaves premises to VLM API -> confirm legal basis (Unresolved Q5) before enabling cloud judge.
- Audit log on review actions. Retention policy for stored frames/crops.

## Next steps
- Phase 2 reuses pipeline; adds #3 rubric + pose cues (torso-horizontal) + plank scene cues.
