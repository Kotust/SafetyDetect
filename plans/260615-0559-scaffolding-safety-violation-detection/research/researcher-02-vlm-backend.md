# Researcher-02: VLM-Judge Stage + Backend Serving Pipeline

Scope: HYBRID per-clip pipeline (CV pre-filter -> VLM judge multi-frame burst, zero-shot, JSON rubric). NO labels. API-first (Claude/Gemini), self-host later (Qwen2-VL/Molmo). Violations: #2 standing on round pipe / no deck; #3 improper platform; #1 harness not hooked (occluded, best-effort + human review).

## 1. VLM API choice (multi-image + JSON)

Both Claude and Gemini accept MULTIPLE images in one request, analyzed jointly — ideal for a frame burst. Both bill per-token (no flat per-image fee); image tokens scale with resolution.

- Claude (Sonnet 4.6 = workhorse; Opus for hard cases): tokens ~= (W*H)/750. A 2000x2000 img ~5,300 tok ~= $0.015 in @ Sonnet ($3/$15 per M tok). Strong structured output via **tool_use** (force a `report_violations` tool schema -> guaranteed JSON, no parse failures). Rate limits raised hugely May 2026 (Tier 1 ~500K input tok/min). Best for fine-grained occluded reasoning (#1 harness) — use Opus 4.x for those clips only.
- Gemini 2.5 Flash: cheapest ($0.30/$2.50 per M tok); 1024x1024 img = 1,290 tok ~= $0.0004 in. Native `responseSchema` JSON mode. Huge context (good for many frames). Lower per-frame cost = good default for the bulk #2/#3 judging.

Recommendation (KISS): **Gemini 2.5 Flash as default judge** (cost), **escalate low-confidence / harness(#1) clips to Claude Sonnet/Opus**. Single `judge.py` with a provider adapter (DRY). Downscale frames to ~768–1024px longest side before send (CV already localized worker — crop tight).

Paper lessons:
- MonitorVLM (2510.03666): (a) **clause filter** — send only the Top-K relevant rule clauses per image, not the whole rulebook (cuts latency ~13.6%, raises precision). For us: only inject the 1–3 violation rubrics relevant to detected objects. (b) **behavior magnifier** — crop+zoom the worker region; fine-grained action recognition gained +3.45% precision / +8.62% recall. Directly applies: feed BOTH full frame AND a zoomed worker crop. (c) fine-tuned 72B beat unfine-tuned baseline by +28 F1 — confirms zero-shot is a starting point, fine-tune later (justifies the label flywheel, item 5).
- Construction VLM (arXiv 2508.11011 / related 2504.09083, 2511.15720): structured rubric + report-generation framing improves consistency; VLMs weak on spatial "is harness connected TO structure" — frame as explicit yes/no sub-questions, expect best-effort only.

Sources: https://docs.claude.com/en/docs/build-with-claude/vision · https://ai.google.dev/gemini-api/docs/pricing · https://arxiv.org/abs/2510.03666 · https://arxiv.org/abs/2504.09083 · https://arxiv.org/pdf/2511.15720

## 2. Prompt / rubric design (burst -> per-violation JSON)

- Send burst: 3–6 frames spanning the candidate window + per-frame zoomed worker crop (behavior magnifier). Label frames "Frame 1 (t=0.0s) full", "Frame 1 crop", etc. so model can reason temporally.
- System prompt: role = certified scaffold-safety inspector; output ONLY via tool/schema; if uncertain say present=false with low confidence; never guess.
- Inject ONLY the rubrics for violations whose objects CV detected (clause filter). Each rubric = plain-language definition + positive/negative examples + what counts as evidence.
- Force JSON via Claude tool_use / Gemini responseSchema. Schema per violation:
```json
{"violation":"#2_no_working_deck","present":true,"confidence":0.0-1.0,
 "evidence_text":"worker's feet on a single round pipe, no planks visible across frames 2-4",
 "bbox_hint":[x,y,w,h],   // normalized, worker/region, best-effort
 "frames_supporting":[2,3,4]}
```
Return an array covering all queried violations (present true AND false, for negatives -> label data).
- How multi-frame beats occlusion: harness lanyard/hook is intermittently visible due to body motion; across 4–6 frames the model can see it in at least one -> "I see a lanyard but cannot confirm anchor point" vs single-frame false-negative. Instruct: "consider evidence across ALL frames; a hazard need only be clearly visible in one."

## 3. Temporal voting + event aggregation/dedup

Cheap, high-impact false-positive killer (KISS):
- **Sustained-across-N**: emit a candidate event only if violation present in >= K of N judged bursts in a sliding window (e.g. K=2 of 3) AND mean confidence >= threshold (tune per violation; #1 lower bar since human-reviewed).
- **Temporal clustering / dedup**: merge detections of same violation_type within a time gap (e.g. <10s) and overlapping bbox region into ONE event (start_ts, end_ts, peak_confidence, supporting_frame_ids). Simple greedy interval merge — no tracker needed initially.
- Per-violation thresholds: #2/#3 higher (precision), #1 lower (recall, since human gate). Store raw judgments; aggregation is a pure function over them (re-tunable without re-calling VLM — DRY).

## 4. Backend architecture (FastAPI, KISS)

- **API**: Python FastAPI — upload/register clip, list events, review actions.
- **Queue**: **Arq** (async Redis queue, native asyncio, tiny) OR RQ if team prefers sync. **Skip Celery** — overkill here (YAGNI). Pipeline = chained jobs: `ingest -> extract_frames(ffmpeg) -> cv_prefilter(GPU) -> vlm_judge(API) -> aggregate -> alert`.
- **GPU worker**: one process running CV pre-filter (YOLO/pose) on GPU; VLM is an API call so no GPU needed for judge yet (GPU only for self-host phase). Keep CV worker and VLM worker as separate queues so API rate limits don't block GPU.
- **Media**: MinIO (S3-compatible, self-host) — store raw clips + extracted frames + crops; DB holds only object keys.
- **DB**: Postgres.

Schema sketch:
```
clips(id, camera_id, s3_key, started_at, duration_s, status, created_at)
frames(id, clip_id FK, idx, ts_offset_s, s3_key, is_candidate bool, cv_meta jsonb)
judgments(id, clip_id FK, frame_ids int[], provider, model, violation_type,
          present bool, confidence float, evidence_text, bbox_hint jsonb,
          raw_response jsonb, created_at)              -- one row per violation per burst
events(id, clip_id FK, violation_type, start_ts, end_ts, peak_confidence,
       status enum(pending|confirmed|dismissed), supporting_judgment_ids int[], created_at)
reviews(id, event_id FK, reviewer, decision, label jsonb, corrected_bbox jsonb, reviewed_at)
```
Indexes: events(status, violation_type), judgments(clip_id). `raw_response` jsonb keeps full VLM output for the flywheel.

## 5. Human-in-the-loop = label flywheel

- Web review queue lists `events` where status=pending, sorted by violation severity + confidence band (review the uncertain band first). Show the burst frames + crop + VLM evidence_text + bbox_hint overlay.
- Reviewer clicks **Confirm / Dismiss** (+ optional bbox correction). Writes `reviews` row -> updates event.status.
- **Flywheel**: every review = a gold label tied to the exact frames (s3_key) + rubric + VLM raw output. This directly yields (a) a VQA-style fine-tune set (mirrors MonitorVLM's 9k VQA dataset), (b) distillation targets to later train Qwen2-VL/Molmo self-host and drop API cost, (c) threshold-tuning eval set. No extra labeling tooling needed — review UI IS the labeler (DRY). Export job: `reviews JOIN judgments JOIN frames -> jsonl`.
- #1 harness: route ALL present=true to human queue regardless of confidence (best-effort design).

## 6. Alerting (Vietnam context)

Simplest viable: **Telegram bot** — free, instant, official Bot API, sends photo+caption (annotated frame + violation + site/time), group chat per site, zero approval process. Start here (KISS).
- **Zalo Official Account**: highest local adoption among VN managers BUT requires OA registration/business verification, message templates, and ZNS costs/approval — more friction. Migrate to Zalo OA once piloted and manager-facing.
- Web push: needs the manager to keep a browser/PWA open — weakest for field managers. Skip.
Recommendation: Telegram bot now -> Zalo OA when rolling to real site managers. Alert = on event confirmed (or high-confidence #2/#3 auto-alert; #1 only after review).

## Rough VLM cost model

Assumptions: CV pre-filter is aggressive (only flags frames with worker + scaffold). Per candidate event we judge ONE burst = ~5 images (downscaled ~768px ~= ~900 tok each full + crops) -> ~6k input tok + ~1k output tok per burst.

- Gemini 2.5 Flash: ~6k*$0.30/M + 1k*$2.50/M ~= **$0.0043 per burst**.
- Claude Sonnet 4.6: ~6k*$3/M + 1k*$15/M ~= **$0.033 per burst** (~8x).

Scenario: 10 cameras, 10 active hrs/day. CV surfaces, say, ~30 candidate bursts/camera/day = 300 bursts/day.
- All Gemini: 300 * $0.0043 ~= **$1.3/day** (~$40/mo).
- 90% Gemini + 10% Claude escalation: ~$1.2 + ~$1.0 ~= **$2.3/day** (~$70/mo).
- Worst case all-Claude: 300*$0.033 ~= **$10/day** (~$300/mo).

Cost scales with CANDIDATE bursts, not clip-hours — so CV filter aggressiveness + burst dedup (item 3) are the main cost levers. Comfortably cheap at pilot scale; revisit self-host only if bursts/day reaches tens of thousands.

## Unresolved questions

1. CV pre-filter recall: if it misses harness/edge cases, VLM never sees them — needs researcher-01 (CV stage) numbers to validate the cost model's "Y candidate bursts" assumption.
2. Optimal frames-per-burst (3 vs 6) and downscale resolution vs accuracy on occluded #1 — needs empirical eval once a small review set exists.
3. arXiv 2508.11011 exact title/contents not confirmed via search (search surfaced sibling construction-VLM papers 2504.09083, 2511.15720) — verify the precise reference.
4. Per-violation confidence thresholds — cannot set without the first ~100 human-reviewed events (chicken/egg; start permissive, tighten).
5. Zalo OA / ZNS template approval timeline & per-message cost for VN — confirm with provider before committing to Zalo for production alerting.
6. Frame storage retention/PII policy for worker images (legal) — undefined.
