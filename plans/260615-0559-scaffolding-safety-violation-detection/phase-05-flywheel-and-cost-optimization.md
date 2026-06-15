# Phase 5 — Flywheel & Cost Optimization

## Context links
- Parent: [plan.md](./plan.md) · Prev: [phase-04-violation-1-no-harness.md](./phase-04-violation-1-no-harness.md)
- Architecture: [system-architecture.md](./system-architecture.md) §6.3 (online tuning loop), §6.4 (metrics)
- Research: [researcher-02-vlm-backend.md](./research/researcher-02-vlm-backend.md) (flywheel §5, cost model, self-host Qwen2-VL/Molmo)
- Deps: Phases 2-4 in pilot, accumulating review labels (needs real traffic; chicken/egg).

## Overview
- Date: 2026-06-15
- Description: Turn review-queue labels into a growing label dataset; use it to (a) tune thresholds, (b) **GROW labels and RETRAIN the CV detector/proposer** (especially weak classes harness-worn/scaffold-pipe), (c) eval self-hosted VLM (Qwen2-VL/Molmo) for cost/privacy, (d) **narrow the VLM to verify-only / cheaper model** as the retrained CV proposer improves. Optional near-real-time. Pure optimization — only when pilot volume justifies (YAGNI until then).
- Priority: P3
- Implementation status: pending
- Review status: not reviewed

## Key Insights
- Review UI IS the labeler (DRY) — no extra labeling tool. Each review = gold label tied to exact frames (minio_key) + CV proposal + VLM verdict + raw_response.
- **CV retrain is the primary flywheel here** (not just VLM distillation): the Phase-1 detector was fine-tuned on hundreds of labels; review labels grow that toward thousands → retrain to lift per-class mAP + proposer precision (less VLM dependence).
- As CV proposer precision rises, narrow VLM to verify-only on uncertain proposals (or swap Gemini→cheaper model) to cut cost — VLM keeps final say but is called less.
- MonitorVLM: fine-tuned beat zero-shot by +28 F1 — justifies the flywheel.
- Cost scales with CV-PROPOSAL volume, not clip-hours. At pilot scale (~$40-70/mo) self-host NOT justified — revisit only at tens-of-thousands proposals/day.
- Export job: `reviews JOIN judgments(both sources) JOIN frames → jsonl` (CV-retrain set + VLM VQA/distill set).
- Privacy lever: self-host keeps footage on-premises (relevant to Unresolved Q5 legal basis).

## Requirements
### Functional
- Label export job: produce CV-retrain dataset (YOLO bbox, from corrected_label) + VLM JSONL (frames + rubric + CV proposal + VLM verdict + human decision) for retrain / distill / threshold-eval.
- Threshold re-tuning from accumulated labels (per-violation P/R curves → set thresholds).
- **CV retrain pipeline:** when label volume sufficient, re-fine-tune detector/proposer (reuse Phase-1 train-detector.py) on grown dataset; validate per-class mAP + proposer recall non-regressing; promote checkpoint (bump model_version).
- VLM cost narrowing: route VLM verify only on uncertain CV proposals OR swap to cheaper model behind provider-adapter; keep VLM final say.
- Self-host VLM eval: benchmark Qwen2-VL / Molmo-7B on label set vs Gemini/Claude (accuracy + cost + latency).
- Optional: near-real-time path (faster sampling / streaming) IF business needs.

### Non-functional
- Trigger-gated: only retrain/distill when ≥N (e.g. 1-2k) reviewed labels per violation. Until then just export + threshold-tune.
- Reuse Phase-0/1 eval harness for all model comparisons (DRY).
- Cost monitoring metric (per-clip cost, escalation %, VLM-call rate per proposal).

## Architecture
Additive offline components: `export/label-exporter.py`, `training/*` (reuse Phase-1 train-detector.py), `eval/model-compare.py`. Online pipeline unchanged except (a) retrained CV checkpoint swap, (b) optional VLM backend/route swap behind existing provider-adapter (DRY — same interface).

Data flow: `reviews + judgments(both) + frames (Postgres/MinIO) → JSONL/YOLO dataset → [threshold tune | CV retrain | self-host eval | VLM narrowing] → updated config/model → plug into CV stack / provider-adapter`.

## Related code files
Create:
- `src/export/label-exporter.py` (DB+MinIO → CV-retrain YOLO dataset + VLM JSONL)
- `src/eval/model-compare.py` (Gemini vs Claude vs self-host on label set, reuse metrics.py)
- `src/training/threshold-tuner.py` (P/R curves → per-violation thresholds)
- `src/metrics/cost-monitor.py` (per-clip cost + escalation % + VLM-calls-per-proposal)
Modify:
- `src/cv/train-detector.py` (retrain on grown dataset; bump model_version) [reuse Phase 1]
- `src/cv/violation-proposer.py` (consume retrained proposer; optionally raise precision threshold)
- `src/vlm/provider-adapter.py` (add self-host/cheaper backend behind same interface; verify-only routing)
- `src/aggregate/temporal-voting.py` (consume tuned thresholds from config)

## Implementation Steps
1. `label-exporter.py`: join reviews+judgments(both sources)+frames → (a) YOLO bbox dataset from corrected_label (CV retrain), (b) JSONL (CV proposal, rubric, VLM verdict, human decision).
2. `threshold-tuner.py`: compute per-violation P/R curves from labels → recommend thresholds → write config; feed temporal-voting.
3. `cost-monitor.py`: track per-clip VLM cost + escalation % + VLM-calls-per-proposal; alert if over budget.
4. GATE: if label volume per class/violation ≥ target → proceed to 5-7, else stop (YAGNI).
5. CV retrain: re-run `train-detector.py` on grown dataset; validate per-class mAP + proposer recall vs Phase-1; promote only if non-regressing; bump model_version.
6. `model-compare.py`: benchmark self-host Qwen2-VL/Molmo-7B vs API on label set (accuracy/cost/latency) using Phase-0 metrics.
7. VLM narrowing: route VLM verify only on uncertain proposals OR swap cheaper backend behind provider-adapter; keep VLM final say + API fallback.
8. (Optional) near-real-time spike if business requires; else skip (YAGNI).
9. Tests + tester + code-reviewer; update docs (roadmap/changelog per documentation-management rules).

## Todo list
- [ ] label-exporter → YOLO dataset + JSONL
- [ ] threshold-tuner (P/R curves → config)
- [ ] cost-monitor (per-clip cost + escalation % + calls/proposal)
- [ ] GATE check label volume
- [ ] CV retrain on grown dataset (reuse train-detector.py) + validate + promote
- [ ] model-compare (self-host vs API)
- [ ] VLM narrowing (verify-only / cheaper backend behind adapter)
- [ ] (optional) near-real-time spike
- [ ] tests pass + code-reviewer + docs update

## Success Criteria
- Label export produces valid YOLO dataset + JSONL consumable by retrain/eval.
- Tuned thresholds improve precision at equal recall vs Phase-2 defaults (measured on held-out labels).
- Retrained CV: per-class mAP + proposer recall non-regressing (better than Phase-1) on held-out val; promoted with bumped model_version.
- If VLM narrowed: lower VLM cost/clip at equal end-to-end P/R (documented); VLM still final say.
- Cost monitor reports per-clip cost + escalation % + calls/proposal.
- No regression on #2/#3/#1 metrics after any swap.

## Risk Assessment
- Insufficient/biased labels → bad retrain. Mitigate: volume GATE; stratify by class/violation + confidence band; keep prior checkpoint + API fallback.
- Retrained CV overfits or regresses a class. Mitigate: held-out val gate; promote only if non-regressing; keep model_version history.
- Narrowing VLM caps precision. Mitigate: keep VLM final say on all proposals above uncertainty band; monitor dismiss-rate; revert if it rises.
- Premature optimization. Mitigate: trigger-gated; pilot cost already cheap (~$40-70/mo).

## Security Considerations
- Label JSONL + YOLO dataset contain worker images → treat as PII; encrypt at rest, access-controlled, retention policy (Unresolved Q5).
- Self-host VLM = footage stays on-premises → strengthens privacy/legal posture; document as mitigation.
- Training data governance: consent/legal basis must cover model-training use (CV retrain + VLM distill), not just detection.

## Next steps
- Steady-state ops: periodic threshold re-tune, retrain CV on new labels, expand to Zalo OA alerts, more cameras. Update `./docs` roadmap/changelog.
