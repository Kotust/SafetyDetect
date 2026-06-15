# Phase 3 — Violation #3 (Improper Platform: Lying / Missing Planks / Edge)

## Context links
- Parent: [plan.md](./plan.md) · Prev: [phase-02-backend-vlm-verifier-violation-2.md](./phase-02-backend-vlm-verifier-violation-2.md)
- Architecture: [system-architecture.md](./system-architecture.md) §2 (geometry layer), §5 (flow)
- Research: [researcher-01-cv-preprocessing.md](./research/researcher-01-cv-preprocessing.md) (pose §2), [researcher-02-vlm-backend.md](./research/researcher-02-vlm-backend.md) (rubric §2, voting §3)
- Deps: Phase 1 (geometry layer + proposer), Phase 2 (full backend + VLM verifier reused as-is).

## Overview
- Date: 2026-06-15
- Description: Add violation #3 to existing pipeline. MEDIUM difficulty. Sub-cases: lying/prone on platform, kneeling, missing/misaligned planks (gaps), standing on deck edge. Mostly = new VLM verify rubric + extend geometry cues (torso-horizontal, deck-edge already prototyped in Phase 1); minimal new CV. Reuse CV proposer / VLM verifier / fusion / voting / aggregation / alert / review (DRY).
- Priority: P2
- Implementation status: pending
- Review status: not reviewed

## Key Insights
- "Lying/prone/kneeling" = clean pose signal (torso/spine angle from Phase-1 geometry layer). Cheap, no new model.
- "Missing/misaligned planks / gaps / edge" needs scene reasoning → defer to VLM verify rubric (no off-the-shelf plank segmenter; NO trained plank class; YAGNI on SAM2).
- CV proposer adds #3 as a HIGH-RECALL proposal (torso-horizontal OR deck-edge cue → propose #3); VLM verifier has FINAL SAY on the 4 sub-cases.
- Pipeline already built — Phase 3 is mostly additive: new rubric module + register #3 in proposer + clause filter + own voting threshold.
- Per-violation threshold: #3 auto-alert path like #2 (precision bar), but lower than #2 due to scene complexity.

## Requirements
### Functional
- Proposer: register #3 — emit #3 proposal when at-height + (torso-horizontal/kneeling OR near deck-edge cue) (high-recall, low threshold).
- VLM verify rubric for #3 with the 4 sub-cases (lying, missing planks, misaligned, edge) + pos/neg examples + verdict schema (confirm/override/reject).
- Clause filter: inject #3 rubric when CV proposes #3.
- Reuse fusion (VLM final say) + temporal voting + clustering with #3-specific threshold.
- Telegram alert + review queue handle #3 (existing UI, new type label; show CV-proposed vs VLM-verdict).

### Non-functional
- No new heavy deps. Reuse Phase 1/2 modules. Files <800 lines, kebab-case.
- Rubric isolated per-violation file (DRY pattern from Phase 2).

## Architecture
Additive to Phases 1/2. New: #3 proposer rule + #3 rubric. Everything else (detector, pose, geometry layer, burst-builder, verifier adapter, fusion, voting, clustering, alert, review) unchanged.

Data flow: same chain; `violation-proposer.py` now also proposes #3 from torso-angle/deck-edge cues; `vlm/verifier.py` injects #3 rubric per clause filter; `fuse_aggregate` uses #3 threshold (VLM final say).

## Related code files
Create:
- `src/vlm/rubrics/violation-3-improper-platform.py`
- `tests/test-proposer-violation-3.py`
Modify:
- `src/cv/violation-proposer.py` (register #3 from torso-horizontal/kneeling + deck-edge cues)
- `src/cv/geometry-layer.py` (harden torso-angle + deck-edge from Phase-1 prototype if needed)
- `src/vlm/verifier.py` (clause filter registers #3)
- `src/aggregate/temporal-voting.py` (add #3 threshold config)
- `src/alerts/telegram-notifier.py` + review UI (handle #3 type/label)
- `data/dataset/labels.schema.json` if needed (already has violation_type)

## Implementation Steps
1. Harden `geometry-layer.py` torso/spine angle (upright/kneeling/horizontal) + deck-edge proximity (prototyped Phase 1).
2. `violation-proposer.py`: register #3 — propose when at-height + (horizontal/kneeling OR near-edge) at LOW threshold (high-recall).
3. `rubrics/violation-3-improper-platform.py`: definitions + pos/neg examples for 4 sub-cases + verdict JSON schema (reuse Phase 2 shape).
4. Register #3 in `verifier.py` clause filter: inject when CV proposes #3.
5. Add #3 threshold to `temporal-voting.py` config (VLM final say in fusion).
6. Extend telegram + review UI labels for #3.
7. Label #3 frames in dataset (ensure sub-case coverage); run end-to-end eval for #3; tune threshold.
8. Tests (proposer #3) + tester + code-reviewer.

## Todo list
- [ ] harden geometry-layer torso-angle + deck-edge
- [ ] register #3 in violation-proposer (high-recall)
- [ ] #3 rubric module (4 sub-cases)
- [ ] register #3 in clause filter
- [ ] #3 voting threshold
- [ ] telegram + review UI handle #3
- [ ] dataset #3 labels + end-to-end eval + tune
- [ ] tests pass + code-reviewer

## Success Criteria
- Violation #3 end-to-end (VLM final say) on val split: recall ≥0.70, precision ≥0.65 (lower than #2 due to scene complexity); tune.
- "Lying/prone" sub-case recall ≥0.80 (clean pose signal).
- No regression on #2 metrics (shared pipeline).
- Dismiss-rate <35% on pilot #3 events.

## Risk Assessment
- "Missing planks" hard from body-cam occlusion → low recall. Mitigate: multi-frame burst, frame as best-effort sub-case, lean on review.
- Posture angle noisy under occlusion (hips hidden). Mitigate: partial keypoints, treat as proposer cue not decision (VLM decides — final say).
- #3 proposal overlaps #2 (deck vs no-deck). Mitigate: clear rubric boundaries + examples; VLM verdict resolves final type (overrides CV).

## Security Considerations
- Same as Phase 2 (footage PII, key handling, access control). No new external surface.

## Next steps
- Phase 4 adds hardest violation #1 (harness) with mandatory human review path.
