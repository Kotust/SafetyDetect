# Phase 4 — Flywheel & Cost Optimization

## Context links
- Parent: [plan.md](./plan.md) · Prev: [phase-03-violation-1-no-harness.md](./phase-03-violation-1-no-harness.md)
- Research: [researcher-02-vlm-backend.md](./research/researcher-02-vlm-backend.md) (flywheel §5, cost model, self-host Qwen2-VL/Molmo)
- Deps: Phases 1-3 in pilot, accumulating review labels (needs real traffic; chicken/egg).

## Overview
- Date: 2026-06-15
- Description: Turn review-queue labels into a label dataset; use it to (a) tune thresholds, (b) fine-tune/distill a CHEAPER model to cut VLM cost, (c) evaluate self-hosted VLM (Qwen2-VL/Molmo) for cost/privacy. Optional near-real-time. Pure optimization — only do when pilot volume justifies (YAGNI until then).
- Priority: P3
- Implementation status: pending
- Review status: not reviewed

## Key Insights
- Review UI IS the labeler (DRY) — no extra labeling tool. Each review = gold label tied to exact frames (s3_key) + rubric + VLM raw_response.
- MonitorVLM: fine-tuned 72B beat zero-shot by +28 F1 — justifies the flywheel. Distillation targets a smaller/cheaper model.
- Cost scales with CANDIDATE bursts, not clip-hours. At pilot scale (~$40-70/mo) self-host NOT justified — revisit only at tens-of-thousands bursts/day.
- Export job: `reviews JOIN judgments JOIN frames -> jsonl` (VQA-style + distillation set).
- Privacy lever: self-host keeps footage on-premises (relevant to Unresolved Q5 legal basis).

## Requirements
### Functional
- Label export job: produce JSONL (frames + rubric + VLM output + human decision/corrected bbox) for VQA fine-tune / distillation / threshold-eval.
- Threshold re-tuning from accumulated labels (per-violation P/R curves -> set thresholds).
- Distillation pipeline (when label volume sufficient): fine-tune lightweight VLM or train specialized CV classifier to replace/pre-filter expensive VLM calls for #2/#3.
- Self-host VLM eval: benchmark Qwen2-VL / Molmo-7B on label set vs Gemini/Claude (accuracy + cost + latency).
- Optional: near-real-time path (faster sampling / streaming) IF business needs.

### Non-functional
- Trigger-gated: only run distillation when >=N (e.g. 1-2k) reviewed labels per violation. Until then just export + threshold-tune.
- Reuse eval harness (Phase 0) for all model comparisons (DRY).
- Cost monitoring dashboard/metric (per-clip cost, escalation %).

## Architecture
Additive offline components: `export/label-exporter.py`, `training/distill-*.py`, `eval/model-compare.py`. Online pipeline unchanged except optional swap of judge backend behind existing provider-adapter (DRY — same interface).

Data flow: `reviews+judgments+frames (Postgres/MinIO) -> JSONL -> [threshold tune | fine-tune | self-host eval] -> updated config/model -> plug into provider-adapter`.

## Related code files
Create:
- `src/export/label-exporter.py` (DB+MinIO -> JSONL)
- `src/eval/model-compare.py` (Gemini vs Claude vs self-host on label set, reuse metrics.py)
- `src/training/distill-vlm.py` (fine-tune/distill; gated)
- `src/training/threshold-tuner.py` (P/R curves -> per-violation thresholds)
- `src/metrics/cost-monitor.py` (per-clip cost + escalation %)
Modify:
- `src/vlm/provider-adapter.py` (add self-host/distilled backend option behind same interface)
- `src/aggregate/temporal-voting.py` (consume tuned thresholds from config)

## Implementation Steps
1. `label-exporter.py`: join reviews+judgments+frames -> JSONL (image keys, rubric, VLM raw, human decision, corrected bbox).
2. `threshold-tuner.py`: compute per-violation P/R curves from labels -> recommend thresholds -> write config; feed temporal-voting.
3. `cost-monitor.py`: track per-clip VLM cost + escalation %; alert if over budget.
4. GATE: if label volume per violation >= target -> proceed to 5/6, else stop (YAGNI).
5. `model-compare.py`: benchmark self-host Qwen2-VL/Molmo-7B vs API on label set (accuracy/cost/latency) using Phase-0 metrics.
6. `distill-vlm.py`: fine-tune/distill cheaper model on JSONL for #2/#3 (highest-volume); validate vs API on eval harness; only promote if non-regressing.
7. Plug winning backend behind provider-adapter; keep API as fallback.
8. (Optional) near-real-time spike if business requires; else skip (YAGNI).
9. Tests + tester + code-reviewer; update docs (roadmap/changelog per documentation-management rules).

## Todo list
- [ ] label-exporter -> JSONL
- [ ] threshold-tuner (P/R curves -> config)
- [ ] cost-monitor (per-clip cost + escalation %)
- [ ] GATE check label volume
- [ ] model-compare (self-host vs API)
- [ ] distill-vlm (gated) + validate
- [ ] backend swap behind provider-adapter
- [ ] (optional) near-real-time spike
- [ ] tests pass + code-reviewer + docs update

## Success Criteria
- Label export produces valid JSONL consumable by training/eval.
- Tuned thresholds improve precision at equal recall vs Phase-1 defaults (measured on held-out labels).
- If distillation done: cheaper backend matches API within agreed accuracy delta at lower cost/clip (documented).
- Cost monitor reports per-clip cost + escalation %.
- No regression on #2/#3/#1 metrics after any backend swap.

## Risk Assessment
- Insufficient/biased labels -> bad distillation. Mitigate: volume GATE; stratify by violation + confidence band; keep API fallback.
- Distilled model underperforms on rare cases. Mitigate: hybrid — distilled pre-filter + API on uncertain; never drop API entirely.
- Premature optimization. Mitigate: trigger-gated; pilot cost already cheap (~$40-70/mo) — only optimize when volume demands.

## Security Considerations
- Label JSONL contains worker images -> treat as PII; encrypt at rest, access-controlled, retention policy (Unresolved Q5).
- Self-host VLM = footage stays on-premises -> strengthens privacy/legal posture; document as mitigation.
- Training data governance: consent/legal basis must cover model-training use, not just detection.

## Next steps
- Steady-state ops: periodic threshold re-tune, retrain on new labels, expand to Zalo OA alerts, more cameras. Update `./docs` roadmap/changelog.
