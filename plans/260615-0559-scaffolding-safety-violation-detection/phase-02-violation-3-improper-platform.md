# Phase 2 — Violation #3 (Improper Platform: Lying / Missing Planks / Edge)

## Context links
- Parent: [plan.md](./plan.md) · Prev: [phase-01-pipeline-and-violation-2-no-platform.md](./phase-01-pipeline-and-violation-2-no-platform.md)
- Research: [researcher-01-cv-preprocessing.md](./research/researcher-01-cv-preprocessing.md) (pose §2), [researcher-02-vlm-backend.md](./research/researcher-02-vlm-backend.md) (rubric §2, voting §3)
- Deps: Phase 1 (full pipeline reused as-is).

## Overview
- Date: 2026-06-15
- Description: Add violation #3 to existing pipeline. MEDIUM difficulty. Sub-cases: lying/prone on platform, kneeling, missing/misaligned planks (gaps), standing on deck edge. Mostly = new VLM rubric + cheap pose cues; minimal new CV. Reuse Stage A/B/voting/aggregation/alert/review (DRY).
- Priority: P2
- Implementation status: pending
- Review status: not reviewed

## Key Insights
- "Lying/prone/kneeling" = clean pose signal (torso-horizontal angle from keypoints). Cheap, no new model.
- "Missing/misaligned planks / gaps / edge" needs scene reasoning -> defer to VLM rubric (no off-the-shelf plank segmenter; YAGNI on SAM2).
- Pipeline already built — Phase 2 is mostly additive: new rubric module + torso-angle cue + register #3 in clause filter + own voting threshold.
- Per-violation threshold: #3 higher precision bar (auto-alert path), like #2.

## Requirements
### Functional
- Pose cue: compute torso/spine angle -> flag horizontal (lying) / low (kneeling) postures as #3 candidate signal feeding clause filter.
- VLM rubric for #3 with the 4 sub-cases (lying, missing planks, misaligned, edge) + pos/neg examples + evidence definition.
- Register #3 in clause filter (inject rubric when worker at-height detected, esp. with horizontal pose or near deck edge).
- Reuse temporal voting + clustering with #3-specific threshold.
- Telegram alert + review queue handle #3 (existing UI, new type label).

### Non-functional
- No new heavy deps. Reuse Phase 1 modules. Files <800 lines, kebab-case.
- Rubric isolated per-violation file (DRY pattern from Phase 1).

## Architecture
Additive to Phase 1. New: pose-posture-cue + #3 rubric. Everything else (Stage A detect, burst-builder, judge adapter, voting, clustering, alert, review) unchanged.

Data flow: same chain; cv_prefilter now also emits torso-angle in cv_meta; vlm_judge injects #3 rubric per clause filter; aggregate uses #3 threshold.

## Related code files
Create:
- `src/cv/posture-cue.py` (torso/spine angle from pose keypoints -> lying/kneeling flag)
- `src/vlm/rubrics/violation-3-improper-platform.py`
- `tests/test-posture-cue.py`
Modify:
- `src/cv/at-height-gate.py` (emit posture flag into cv_meta)
- `src/vlm/judge.py` (clause filter registers #3)
- `src/aggregate/temporal-voting.py` (add #3 threshold config)
- `src/alerts/telegram-notifier.py` + review UI (handle #3 type/label)
- `data/validation/labels.schema.json` if needed (already has violation_type)

## Implementation Steps
1. `posture-cue.py`: from pose keypoints (shoulders/hips) compute torso angle; classify upright/kneeling/horizontal; expose flag.
2. Wire posture flag into `at-height-gate.py` cv_meta.
3. `rubrics/violation-3-improper-platform.py`: definitions + pos/neg examples for 4 sub-cases + JSON schema (reuse Phase 1 schema shape).
4. Register #3 in `judge.py` clause filter: inject when at-height + (horizontal posture OR near-edge cue).
5. Add #3 threshold to `temporal-voting.py` config.
6. Extend telegram + review UI labels for #3.
7. Label #3 frames in validation set (ensure sub-case coverage); run eval harness for #3; tune threshold.
8. Tests (posture-cue) + tester + code-reviewer.

## Todo list
- [ ] posture-cue.py (torso angle)
- [ ] wire posture flag into at-height-gate cv_meta
- [ ] #3 rubric module (4 sub-cases)
- [ ] register #3 in clause filter
- [ ] #3 voting threshold
- [ ] telegram + review UI handle #3
- [ ] validation set #3 labels + eval + tune
- [ ] tests pass + code-reviewer

## Success Criteria
- Violation #3 on validation set: recall >=0.70, precision >=0.65 (lower than #2 due to scene complexity); tune.
- "Lying/prone" sub-case recall >=0.80 (clean pose signal).
- No regression on #2 metrics (shared pipeline).
- Dismiss-rate <35% on pilot #3 events.

## Risk Assessment
- "Missing planks" hard from body-cam occlusion -> low recall. Mitigate: multi-frame burst, frame as best-effort sub-case, lean on review.
- Posture angle noisy under occlusion (hips hidden). Mitigate: use partial keypoints, treat as cue not decision (VLM decides).
- #3 rubric overlaps #2 (deck vs no-deck). Mitigate: clear rubric boundaries + examples; judge returns array covering both.

## Security Considerations
- Same as Phase 1 (footage PII, key handling, access control). No new external surface.

## Next steps
- Phase 3 adds hardest violation #1 (harness) with mandatory human review path.
