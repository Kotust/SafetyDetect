# Phase 4 — Violation #1 (No Harness Hooked: CV Harness-Worn + VLM Verify + MANDATORY Human Review)

## Context links
- Parent: [plan.md](./plan.md) · Prev: [phase-03-violation-3-improper-platform.md](./phase-03-violation-3-improper-platform.md)
- Architecture: [system-architecture.md](./system-architecture.md) §2 (#1 note), §5 (human-review branch)
- Research: [researcher-02-vlm-backend.md](./research/researcher-02-vlm-backend.md) (rubric §2, voting §3, review §5, alert §6)
- Deps: Phase 1 (detector `harness-worn` class), Phase 2 (pipeline), Phase 3 (additive rubric pattern).

## Overview
- Date: 2026-06-15
- Description: Add HARDEST violation #1: worker at height without safety lanyard/hook clipped to structure. CV detects `harness-worn` presence ONLY (Phase-1 class). Neither CV nor VLM reliably confirms the hook is anchored-to-structure on a shaky body-cam → design = explicit sub-questions, max multi-frame, LOWER threshold (recall), Claude escalation, and ALL #1 present=true routed to **MANDATORY human review — NEVER auto-alert** as a violation.
- Priority: P2
- Implementation status: pending
- Review status: not reviewed

## Key Insights
- CV capability: `harness-worn` detected (Phase 1) = "straps over shoulders" proxy. Hook-anchored is NOT a CV target.
- VLM capability: "harness straps present?" = reliable; "hook clipped to structure?" = best-effort, low-confidence. VLMs weak on spatial "is X connected TO structure". Set manager expectations explicitly.
- **Neither CV nor VLM reliably confirms hook-anchored → ALWAYS mandatory human review, never auto-alert** (locked decision). VLM still has final say on the violation framing, but #1 is human-gated regardless.
- Multi-frame is THE lever: hook intermittently visible due to body motion; across 4-6 frames seen in ≥1 → "see lanyard, cannot confirm anchor". Instruct: "hazard need only be clearly visible in one frame."
- CV proposer: propose #1 when at-height + `harness-worn` absent/uncertain (high-recall). Lower voting bar (recall) since human-gated.
- Escalate #1 bursts to Claude Sonnet/Opus (best fine-grained occluded reasoning); cost acceptable (~10% escalation).

## Requirements
### Functional
- CV proposer: propose #1 when at-height worker + `harness-worn` absent/low-confidence (high-recall, low threshold).
- VLM verify rubric #1 with explicit sub-questions: (a) harness/straps over shoulders? (b) lanyard visible? (c) hook/carabiner clipped to scaffold structure? Each yes/no + confidence + evidence. VLM verdict = final framing but NEVER auto-alert.
- Force #1 bursts to escalate provider = Claude (provider adapter routing).
- Larger burst for #1 (up to 6 frames) to fight occlusion.
- Voting: low threshold / single-burst trigger acceptable → always route to review (recall over precision).
- Review queue: #1 events flagged "NEEDS MANUAL CHECK", show all sub-question answers + CV harness-worn + evidence; reviewer confirms/dismisses.
- Telegram: #1 alert ONLY after human confirm (not auto). Optional "needs review" nudge to reviewer, not manager-as-violation.

### Non-functional
- Reuse pipeline (DRY). Files <800 lines, kebab-case.
- Cost guard: #1 uses Claude — monitor escalation volume.

## Architecture
Additive. New: #1 proposer rule + #1 rubric + provider-routing rule (#1 → Claude) + review-flag + alert-gating rule (#1 never auto-alert).

Data flow: same chain; proposer emits #1 from `harness-worn` absence; `vlm/verifier.py` routes #1 burst to Claude with larger frame set; `fuse_aggregate` applies low #1 threshold → all present=true events status=pending + requires_human=true; alert step suppresses #1 until review.confirmed.

## Related code files
Create:
- `src/vlm/rubrics/violation-1-no-harness.py` (sub-question schema)
- `tests/test-harness-routing.py` (assert #1 → Claude + never auto-alert + always requires_human)
Modify:
- `src/cv/violation-proposer.py` (propose #1 from harness-worn absence/uncertainty)
- `src/vlm/provider-adapter.py` (route #1 → Claude; allow larger burst)
- `src/vlm/burst-builder.py` (up to 6 frames for #1)
- `src/vlm/verifier.py` (register #1 in clause filter)
- `src/aggregate/temporal-voting.py` (low #1 threshold; force requires_human)
- `src/alerts/telegram-notifier.py` (gate #1 alert behind review.confirmed)
- `src/web/review-queue/` (NEEDS MANUAL CHECK badge + sub-question + harness-worn display)

## Implementation Steps
1. `violation-proposer.py`: propose #1 when at-height + `harness-worn` absent/low-confidence (high-recall).
2. `rubrics/violation-1-no-harness.py`: 3 sub-questions, JSON schema with per-subquestion present/confidence/evidence + overall present (default false when uncertain).
3. `provider-adapter.py`: route violation_type==#1 → Claude; raise max frames.
4. `burst-builder.py`: support 6-frame burst for #1.
5. `verifier.py`: register #1 in clause filter (inject when CV proposes #1).
6. `temporal-voting.py`: #1 low threshold; mark requires_human=true on all present=true; never confirmed by vote alone.
7. `telegram-notifier.py`: suppress #1 auto-alert; alert only after a confirmed review.
8. Review UI: NEEDS MANUAL CHECK badge, show sub-question breakdown + CV harness-worn + multi-frame evidence.
9. Label #1 frames in dataset; run eval; measure recall (a)/(b)/(c) separately; document hook-anchor ceiling.
10. Tests (routing + alert-gating + requires_human) + tester + code-reviewer.

## Todo list
- [ ] propose #1 from harness-worn absence in violation-proposer
- [ ] #1 rubric (3 sub-questions)
- [ ] route #1 → Claude in provider-adapter
- [ ] 6-frame burst for #1
- [ ] register #1 clause filter
- [ ] low threshold + requires_human in voting
- [ ] gate #1 alert behind review.confirmed
- [ ] review UI manual-check badge + sub-questions + harness-worn
- [ ] dataset #1 labels + eval (per sub-question recall)
- [ ] tests pass + code-reviewer

## Success Criteria
- CV `harness-worn` detection recall reported (Phase-1 class) on val.
- "Harness straps present?" (VLM sub-a) recall ≥0.80.
- "Hook anchored?" (sub-c) — report best-effort recall; NO precision target asserted (human-gated). Documented ceiling, expectations set with manager.
- 100% of #1 present=true events routed to human review (NONE auto-alerted as violation). Verified by test.
- Escalation cost within budget (monitor Claude burst volume).
- No regression on #2/#3.

## Risk Assessment
- Hook-anchor near-undetectable → false negatives. Mitigate: best-effort framing, mandatory review, max multi-frame, manager expectation-setting (don't over-promise).
- `harness-worn` class weak (few labels). Mitigate: grow labels in Phase 5; lean on VLM sub-a; over-propose (high-recall).
- Over-alerting #1 erodes trust. Mitigate: never auto-alert; review-gated only.
- Claude cost spikes if #1 escalation volume high. Mitigate: monitor, cap, fall back to Gemini if budget exceeded.

## Security Considerations
- Same footage PII + key handling. Claude API now also receives footage → include in legal basis review (Unresolved Q5).
- Reviewer access control + audit on manual-check decisions (#1 is legally sensitive — safety violation attribution).

## Next steps
- Phase 5: use accumulated #1/#2/#3 review labels to grow labels, retrain CV, narrow VLM to verify-only for cost.
