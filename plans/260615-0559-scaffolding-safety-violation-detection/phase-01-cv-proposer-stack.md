# Phase 1 — CV Proposer Stack (YOLO First)

## Context links
- Parent: [plan.md](./plan.md) · Prev: [phase-00-foundation.md](./phase-00-foundation.md)
- Architecture: [system-architecture.md](./system-architecture.md) §2 (models), §6.1 (CV train/val)
- Research: [researcher-01-cv-preprocessing.md](./research/researcher-01-cv-preprocessing.md) (detect+pose §2, at-height gate §3, distortion §4)
- Deps: Phase 0 (decoder, filters, labeled train/val dataset, eval harness). **Gates Phase 2** (train CV before VLM verifier goes live).

## Overview
- Date: 2026-06-15
- Description: Build the CV **PROPOSER** end-to-end and offline. FINE-TUNE a pretrained construction-PPE/COCO YOLO on the hundreds of Phase-0 labels (4 classes: person/helmet/harness-worn/scaffold-pipe) + pose + geometry layer (feet-on-pipe / torso-horizontal / deck-edge / pipe-density) + per-violation CV classifier tuned HIGH-RECALL (low threshold, over-propose). Eval offline: per-class mAP (detector), per-violation P/R/F1 (proposer). No backend/VLM yet.
- Priority: P1 (gating)
- Implementation status: pending
- Review status: not reviewed

## Key Insights
- **Fine-tune, NOT from scratch.** Hundreds of labels can fine-tune a pretrained detector; from-scratch needs thousands. Start from construction-PPE or COCO YOLO11 weights.
- **Anti-overfit on small data:** freeze backbone (train head only first, optionally unfreeze top layers at low LR), heavy augmentation (mosaic, HSV, flip, scale), early-stop on clean ~30% held-out val. Watch train-vs-val gap.
- **NO plank/platform trained class** — too weak with hundreds of labels. The relational part of #2 (feet-on-round-pipe vs flat deck) and #3 (lying/torso-horizontal + deck-edge) comes from POSE keypoints + GEOMETRY layer + pipe-density heuristic.
- **Proposer = HIGH-RECALL.** Low threshold, over-propose. VLM-final-say (Phase 2) is the precision gate, so a recall-capped proposer would permanently cap end-to-end recall — avoid that.
- At-height gate (no calibration) = vertical-pos + bbox-scale + LSD pipe-density score. Pipe-density heuristic is UNVALIDATED — spike on real frames first (research §3 Q7).
- #1 harness here = detector emits `harness-worn` presence ONLY. Hook-anchored is NOT a CV target (Phase 4 routes to mandatory human review).

## Requirements
### Functional
- Fine-tune YOLO11 detect on Phase-0 dataset (4 classes); freeze backbone + augmentation; produce checkpoint + version string.
- YOLO11-pose inference for feet/torso/hip keypoints.
- Geometry layer: feet-on-round-pipe vs flat-deck cue (#2); torso/spine angle → horizontal/kneeling (#3); deck-edge proximity cue (#3); LSD/HoughLinesP pipe-density score (at-height + #2).
- At-height gate combining vertical-pos + bbox-scale + pipe-density → candidate.
- Per-violation CV classifier (proposer): map detector + pose + geometry features → proposed violation_type + confidence; LOW threshold (high-recall, over-propose).
- Offline runner: dataset frames → CV proposals JSON (no DB/VLM yet).
- Eval: detector per-class mAP; proposer per-violation P/R/F1 on val split; tune proposer threshold for recall.

### Non-functional
- Files <800 lines, kebab-case. 1 mid-tier GPU for fine-tune + inference. VLM/backend out of scope (Phase 2).
- Deterministic, reproducible training (seed, pinned ultralytics); checkpoint + metrics saved with version string for `judgments.model_version`.
- Honor ~1–2 wk delay-to-first-alert: this phase blocks first live alert — keep training loop tight.

## Architecture
Offline CV stack, no server. Components: `cv/` (fine-tune + detect + pose + geometry + proposer), `eval/` (mAP + proposer metrics), `cli/` runner.

Data flow:
```
Phase-0 dataset (train/val) -> fine-tune YOLO -> detector ckpt
clip frames -> detector (4 classes) + pose -> geometry layer (feet-on-pipe / torso-angle / deck-edge / pipe-density)
            -> at-height gate -> per-violation proposer (LOW threshold) -> proposals JSON
val split  -> eval: per-class mAP + per-violation P/R/F1 -> tune proposer threshold (high-recall)
```

## Related code files
Create:
- `src/cv/train-detector.py` (fine-tune YOLO11 detect; freeze-backbone + augment; emits ckpt + model_version)
- `src/cv/person-pose-detector.py` (YOLO11 detect + pose inference wrapper)
- `src/cv/geometry-layer.py` (feet-on-pipe, torso/spine angle, deck-edge proximity, pipe-density via LSD/HoughLinesP)
- `src/cv/at-height-gate.py` (vertical-pos + bbox-scale + pipe-density → candidate score)
- `src/cv/violation-proposer.py` (features → proposed violation_type + confidence; high-recall, low threshold; per-violation config)
- `src/eval/detector-map.py` (per-class mAP on val split, reuse ultralytics val)
- `src/eval/proposer-eval.py` (per-violation P/R/F1, reuse Phase-0 metrics.py)
- `src/cli/run-cv-proposer.py` (frames → proposals JSON)
- `tests/test-geometry-layer.py`, `tests/test-at-height-gate.py`, `tests/test-violation-proposer.py`
Modify:
- `requirements.txt` (+ultralytics, torch)
- `README.md` (fine-tune + proposer quickstart)
- `data/dataset/` data.yaml for ultralytics (from Phase-0 export)

## Implementation Steps
1. Add `data.yaml` (ultralytics) pointing at Phase-0 train/val split + `classes.txt`.
2. `train-detector.py`: load pretrained construction-PPE/COCO YOLO11; freeze backbone; augment (mosaic/HSV/flip/scale); fine-tune; early-stop on val; SPIKE both base weights, keep best val mAP (Unresolved Q10). Save ckpt + `model_version` string.
3. `person-pose-detector.py`: wrap fine-tuned detect (imgsz≥1280) + YOLO11-pose; batch on GPU. SAHI only if small-worker recall weak.
4. `geometry-layer.py`: SPIKE pipe-density (LSD/Hough) on real frames first; implement feet-on-round-pipe cue, torso/spine angle (upright/kneeling/horizontal), deck-edge proximity. Treat all as CUES, not decisions.
5. `at-height-gate.py`: combine vertical-pos + bbox-scale + pipe-density → score → candidate flag; borderline kept (over-propose).
6. `violation-proposer.py`: per-violation rule/classifier mapping features → proposed type + confidence; LOW thresholds (high-recall). #1 = `harness-worn` absence cue only.
7. `run-cv-proposer.py`: frames → proposals JSON (type, conf, bbox, supporting frames) for eval + Phase-2 ingest.
8. `detector-map.py` + `proposer-eval.py`: report per-class mAP + per-violation P/R/F1 on val; **tune proposer threshold LOW until recall ≥0.90** (accept low precision — VLM fixes it).
9. Tests (geometry, gate, proposer) + tester agent + code-reviewer.

## Todo list
- [ ] data.yaml from Phase-0 split
- [ ] train-detector.py (fine-tune, freeze backbone, augment) + ckpt/version
- [ ] person-pose-detector.py (detect + pose)
- [ ] geometry-layer.py (+ pipe-density spike, torso angle, deck-edge)
- [ ] at-height-gate.py
- [ ] violation-proposer.py (high-recall, low threshold)
- [ ] run-cv-proposer.py (proposals JSON)
- [ ] detector-map.py + proposer-eval.py + threshold tuning
- [ ] tests pass + code-reviewer

## Success Criteria
- Fine-tuned detector: per-class mAP reported on val (person/helmet/harness-worn/scaffold-pipe); train-vs-val gap documented (overfit check).
- Proposer per-violation recall ≥0.90 on val (over-propose); precision may be low — VLM verifier is the precision gate.
- Pipe-density / geometry cues validated on real frames (spike) or fallback documented.
- Proposals JSON consumable by Phase-2 ingest.
- Tests pass.

## Risk Assessment
- Few labels → weak class (esp. harness-worn / scaffold-pipe). Mitigate: freeze-backbone + augment; report per-class mAP; grow labels for weak class in Phase 5; lean on VLM verify meanwhile.
- Overfit on hundreds of frames. Mitigate: clean held-out val, early-stop, augmentation, monitor train/val gap.
- Pipe-density heuristic underperforms → gate noisy. Mitigate: spike early; keep gate permissive (over-propose); SAM2/GroundingDINO deferred.
- Small-worker recall low. Mitigate: imgsz 1280/1536, SAHI if needed.
- Wrong base weights chosen. Mitigate: spike both, pick by val mAP (Q10).

## Security Considerations
- Labeled dataset + checkpoints = PII-derived. `.gitignore` dataset, weights, .env. Encrypt at rest; access-controlled. Local-only (no upload yet).
- Document model-training consent/legal basis (Unresolved Q5) — training use, not just detection.

## Next steps
- Phase 2 ingests CV proposals into the backend, adds the VLM verifier (final say) + fusion + temporal voting + event aggregation + FastAPI/Arq/Postgres/MinIO + Telegram + review UI, proven on violation #2.
