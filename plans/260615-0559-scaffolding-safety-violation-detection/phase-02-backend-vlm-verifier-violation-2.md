# Phase 2 — Backend + VLM Verifier (Final Say) + Violation #2

## Context links
- Parent: [plan.md](./plan.md) · Prev: [phase-01-cv-proposer-stack.md](./phase-01-cv-proposer-stack.md)
- Architecture: [system-architecture.md](./system-architecture.md) §1 (services), §3 (DB), §5 (flow), §6.2 (end-to-end eval)
- Research: [researcher-02-vlm-backend.md](./research/researcher-02-vlm-backend.md) (VLM §1-2, voting §3, backend §4, review §5, alert §6)
- Deps: Phase 1 (fine-tuned detector + pose + geometry + high-recall proposer). Phase 0 (decode/filters/eval).

## Overview
- Date: 2026-06-15
- Description: Build the FULL reusable backend pipeline end-to-end on the EASIEST violation (#2). Wire CV proposer (Phase 1) into Arq chain → **VLM VERIFIER (FINAL SAY)** verifies/overrides each CV proposal → fusion (VLM verdict wins) → temporal voting → event aggregation → Telegram alert + review-queue UI. FastAPI/Arq/Postgres/MinIO backend. This phase brings the first live alert (~1–2 wk after Phase 1 training).
- Priority: P1
- Implementation status: pending
- Review status: not reviewed

## Key Insights
- **VLM is the VERIFIER with FINAL SAY:** CV proposes #2 (high-recall); VLM confirms/overrides/rejects. `events.violation_type` = VLM verdict; `events.cv_proposed_type` keeps CV provenance.
- High-recall proposer → MORE VLM verify calls than a precision-tuned gate. Cost ∝ CV-proposal count; proposer threshold + dedup are the cost knobs. VLM-final-say is the precision gate (keeps dismiss-rate low without capping recall).
- #2 is most feasible: feet-pose + flat-deck-vs-round-pipe is a clean signal (geometry from Phase 1). Prove the pipeline here.
- Multi-frame burst into VLM = biggest lever vs occlusion/motion-blur. Behavior-magnifier: full frame + zoomed worker crop (+3.45% prec / +8.62% recall per MonitorVLM).
- Clause filter: inject ONLY the rubric(s) for the CV-proposed violation(s) — cheaper, more precise.
- Fusion + temporal voting (K-of-N) = PURE functions over stored judgments → re-tune WITHOUT re-calling VLM (DRY). Both cv_proposer + vlm_verifier rows stored in `judgments` (source enum).
- Force JSON: Gemini `responseSchema` / Claude `tool_use`. Store raw_response for flywheel.
- Arq (async Redis) not Celery (YAGNI). Separate CV-GPU queue from VLM-API queue so API rate limits don't block GPU.

## Requirements
### Functional
- Ingest API: register/upload .dav clip → enqueue job chain.
- Job chain (Arq): `extract_frames → cv_detect_propose → vlm_verify → fuse_aggregate → alert`.
- `cv_detect_propose`: run Phase-1 detector+pose+geometry+proposer (GPU) → store `judgments` rows source=cv_proposer.
- `vlm_verify`: for each CV proposal, build burst (3-6 frames + zoomed crop) → Gemini verify with #2 rubric → JSON verdict (confirm/override/reject) → store `judgments` rows source=vlm_verifier (+raw_response).
- Fusion: VLM verdict wins/overrides CV proposal → resolve violation_type; keep cv_proposed_type for provenance.
- Temporal voting: event only if VLM-confirmed in ≥K of N windows AND mean conf ≥ threshold.
- Event aggregation: greedy interval merge by type+time-gap → one event {type, cv_proposed_type, start, end, peak_conf, supporting ids (both sources)}.
- Persist clips/frames/judgments/events/reviews in Postgres; media in MinIO.
- Telegram alert on confirmed #2 (annotated frame + type + site/time).
- Review-queue web UI: list pending events, show burst+crop+evidence+bbox + CV-proposed vs VLM-verdict, Confirm/Dismiss → writes review (label flywheel).

### Non-functional
- Files <800 lines, kebab-case. 1 mid-tier GPU for CV; VLM is API (no GPU).
- Provider adapter for VLM (Gemini default, Claude escalation) — single verifier module (DRY).
- Per-clip latency minutes OK. Idempotent jobs; retry on transient API errors.
- Validate 1 GPU sustains 5–20 cams at per-clip latency; queue backpressure if not.

## Architecture
Components: `api/` (FastAPI), `workers/` (Arq jobs), `vlm/` (verifier+adapter+rubrics+burst), `aggregate/` (fusion+voting+clustering), `alerts/` (telegram), `db/` (models+migrations), `storage/` (MinIO), `web/` (review UI). Reuses `cv/` from Phase 1.

Data flow:
```
upload .dav -> clips row + MinIO key -> Arq chain:
  extract_frames (Phase0 preprocessing) -> frames rows
  cv_detect_propose (Phase1 detector+pose+geometry+proposer) -> judgments(source=cv_proposer)
  vlm_verify (burst per proposal -> Gemini verify, FINAL SAY) -> judgments(source=vlm_verifier)
  fuse_aggregate (VLM wins + K-of-N vote + interval merge) -> events rows
  alert (Telegram on confirmed #2)
review UI -> reviews rows -> event.status
```

## Related code files
Create:
- `src/vlm/verifier.py` (orchestrator: verify CV proposal, final say), `src/vlm/provider-adapter.py` (gemini+claude), `src/vlm/rubrics/violation-2-no-platform.py`, `src/vlm/burst-builder.py` (frames+crop)
- `src/aggregate/fusion.py` (VLM-final-say: VLM verdict overrides CV proposal)
- `src/aggregate/temporal-voting.py`, `src/aggregate/event-clustering.py`
- `src/alerts/telegram-notifier.py`
- `src/db/models.py` (clips/frames/judgments[source,model_version]/events[cv_proposed_type]/reviews), `src/db/migrations/` (alembic)
- `src/storage/minio-client.py`
- `src/api/main.py`, `src/api/routes-clips.py`, `src/api/routes-events.py`, `src/api/routes-reviews.py`
- `src/workers/job-chain.py` (Arq tasks), `src/workers/settings.py`
- `src/config.py` (env: API keys, DB, MinIO, Redis, Telegram)
- `src/web/review-queue/` (minimal review UI; show CV-proposed vs VLM-verdict)
- `docker-compose.yml` (postgres, redis, minio)
- `tests/test-fusion.py`, `tests/test-temporal-voting.py`, `tests/test-event-clustering.py`, `tests/test-vlm-verifier-schema.py`
Modify: `requirements.txt` (+fastapi, arq, sqlalchemy, alembic, minio, google-genai, anthropic, python-telegram-bot), `README.md`.

## Implementation Steps
1. `docker-compose.yml`: postgres + redis + minio. `config.py` loads env.
2. `db/models.py` + alembic migration for 5 tables (schema in architecture §3); judgments has `source` enum + `model_version`; events has `cv_proposed_type`; indexes events(status,violation_type), judgments(clip_id, source).
3. `storage/minio-client.py`: put/get clips, frames, crops.
4. `workers/job-chain.py` step `cv_detect_propose`: call Phase-1 CV stack → write judgments(source=cv_proposer, model_version) on GPU queue.
5. `vlm/burst-builder.py`: pick 3-6 frames spanning the proposed window + zoomed worker crop; downscale ~768-1024px; label frames.
6. `vlm/provider-adapter.py`: Gemini responseSchema default; Claude tool_use escalation. `vlm/rubrics/violation-2-no-platform.py`: definition + pos/neg examples + JSON schema (verdict: confirm/override/reject + type + conf + evidence). `vlm/verifier.py`: clause-filter by CV-proposed type → call → parse → store judgments(source=vlm_verifier, raw_response).
7. `aggregate/fusion.py`: VLM verdict OVERRIDES CV proposal → final violation_type (+ keep cv_proposed_type). `temporal-voting.py`: K-of-N + mean-conf threshold (start permissive) over VLM-confirmed. `event-clustering.py`: greedy interval merge.
8. `workers/job-chain.py`: wire full Arq chain; CV queue separate from VLM queue; retries/idempotency.
9. `api/`: FastAPI upload/register clip, list events, review actions.
10. `alerts/telegram-notifier.py`: send annotated frame + caption on confirmed #2.
11. `web/review-queue/`: list pending, show burst+crop+evidence+bbox + CV-proposed vs VLM-verdict, Confirm/Dismiss.
12. Run eval harness end-to-end on #2 over val split (CV proposer → VLM verifier final say); tune proposer threshold + voting thresholds.
13. GPU-throughput check: 1 GPU sustains 5–20 cams at per-clip latency; document; backpressure if needed.
14. Tests + tester agent + code-reviewer.

## Todo list
- [ ] docker-compose (pg/redis/minio) + config.py
- [ ] db models + migration (source, model_version, cv_proposed_type) + indexes
- [ ] minio-client
- [ ] job-chain cv_detect_propose (wire Phase-1 CV)
- [ ] burst-builder
- [ ] vlm provider-adapter + verifier + #2 rubric (verdict schema)
- [ ] fusion (VLM final say) + temporal-voting + event-clustering
- [ ] Arq job-chain (separate CV/VLM queues)
- [ ] FastAPI routes (clips/events/reviews)
- [ ] telegram-notifier
- [ ] review-queue web UI (CV-proposed vs VLM-verdict)
- [ ] end-to-end eval #2 + tune thresholds
- [ ] GPU throughput check (5–20 cams)
- [ ] tests pass + code-reviewer

## Success Criteria
- End-to-end: upload .dav → CV proposal → VLM verify (final say) → event → Telegram alert → review → label stored.
- Violation #2 end-to-end on val split: recall ≥0.80, precision ≥0.70 (recall-weighted for safety); tune. VLM override correctly changes final type where CV mis-proposed (verified by test).
- Alert dismiss-rate <30% on pilot (trust threshold).
- VLM cost ~ research model (~$0.004/burst Gemini); within ~$3–6/day budget (note high-recall proposer raises verify volume).
- 1 GPU sustains 5–20 cams at per-clip latency (documented).
- Jobs idempotent + retry; tests pass.

## Risk Assessment
- High-recall proposer floods VLM → cost up. Mitigate: dedup, proposer threshold knob, two-queue backpressure, monitor cost.
- Fusion bug lets CV override VLM. Mitigate: explicit unit test "VLM verdict always wins".
- VLM JSON parse failures. Mitigate: forced schema (responseSchema/tool_use) + validation + retry.
- API rate limits block pipeline. Mitigate: separate queues, backoff, batch.
- Thresholds unknown pre-data. Mitigate: start permissive, tune via eval harness + first reviews.

## Security Considerations
- API keys (Gemini/Claude/Telegram) + DB/MinIO creds in env/secret store, never committed.
- MinIO bucket private; signed URLs for review UI; auth on API + review UI.
- Footage leaves premises to VLM API → confirm legal basis (Unresolved Q5) before enabling cloud verify.
- Audit log on review actions. Retention policy for stored frames/crops.

## Next steps
- Phase 3 reuses pipeline; adds #3 rubric + geometry/posture cues (torso-horizontal, deck-edge).
