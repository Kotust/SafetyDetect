# Phase 3 — Violation #1 (No Harness Hooked: Best-Effort + Mandatory Human Review)

## Context links
- Parent: [plan.md](./plan.md) · Prev: [phase-02-violation-3-improper-platform.md](./phase-02-violation-3-improper-platform.md)
- Research: [researcher-02-vlm-backend.md](./research/researcher-02-vlm-backend.md) (rubric §2, voting §3, review §5, alert §6)
- Deps: Phase 1 (pipeline) + Phase 2 (additive rubric pattern).

## Overview
- Date: 2026-06-15
- Description: Add HARDEST violation #1: worker at height without safety lanyard/hook clipped to structure. Proving the hook is anchored is tiny/fine-grained/almost always occluded on a shaky body-cam. Design = explicit sub-questions, max multi-frame, LOWER threshold (recall), and ALL present=true routed to MANDATORY human review (never auto-alert as violation). Escalate to Claude for these hard clips.
- Priority: P2
- Implementation status: pending
- Review status: not reviewed

## Key Insights
- Realistic capability: "harness straps over shoulders?" = reliable; "hook clipped to structure?" = best-effort, low-confidence. Set manager expectations explicitly.
- VLMs are weak on spatial "is X connected TO structure" — frame as yes/no sub-questions; expect best-effort.
- Multi-frame is THE lever: hook intermittently visible due to body motion; across 4-6 frames seen in >=1 -> "see lanyard, cannot confirm anchor". Instruct: "hazard need only be clearly visible in one frame."
- ALL #1 present=true -> human queue regardless of confidence. NO auto-alert asserting violation. Lower voting bar (recall) since human-gated.
- Escalate #1 bursts to Claude Sonnet/Opus (best fine-grained occluded reasoning); cost acceptable (~10% escalation in cost model).

## Requirements
### Functional
- VLM rubric #1 with explicit sub-questions: (a) harness/straps over shoulders present? (b) lanyard visible? (c) hook/carabiner clipped to scaffold structure? Each yes/no + confidence + evidence.
- Force #1 bursts to escalate provider = Claude (provider adapter routing).
- Larger burst for #1 (up to 6 frames) to fight occlusion.
- Voting: low threshold / single-burst trigger acceptable -> always route to review (recall over precision).
- Review queue: #1 events flagged "NEEDS MANUAL CHECK", show all sub-question answers + evidence; reviewer confirms/dismisses.
- Telegram: #1 alert ONLY after human confirm (not auto). Optional "needs review" nudge to reviewer, not manager-as-violation.

### Non-functional
- Reuse pipeline (DRY). Files <800 lines, kebab-case.
- Cost guard: #1 uses Claude — monitor escalation volume.

## Architecture
Additive. New: #1 rubric + provider-routing rule (#1 -> Claude) + review-flag + alert-gating rule (#1 never auto-alert).

Data flow: same chain; vlm_judge routes #1 burst to Claude with larger frame set; aggregate applies low #1 threshold -> all present=true events status=pending + needs_manual flag; alert step suppresses #1 until review.confirmed.

## Related code files
Create:
- `src/vlm/rubrics/violation-1-no-harness.py` (sub-question schema)
- `tests/test-harness-routing.py` (assert #1 -> Claude + never auto-alert)
Modify:
- `src/vlm/provider-adapter.py` (route #1 -> Claude; allow larger burst)
- `src/vlm/burst-builder.py` (up to 6 frames for #1)
- `src/vlm/judge.py` (register #1 in clause filter)
- `src/aggregate/temporal-voting.py` (low #1 threshold; force needs_manual)
- `src/alerts/telegram-notifier.py` (gate #1 alert behind review.confirmed)
- `src/web/review-queue/` (NEEDS MANUAL CHECK badge + sub-question display)

## Implementation Steps
1. `rubrics/violation-1-no-harness.py`: 3 sub-questions, JSON schema with per-subquestion present/confidence/evidence + overall present (default false when uncertain).
2. `provider-adapter.py`: route violation_type==#1 -> Claude; raise max frames.
3. `burst-builder.py`: support 6-frame burst for #1.
4. `judge.py`: register #1 in clause filter (inject when at-height worker detected).
5. `temporal-voting.py`: #1 low threshold; mark needs_manual=true on all present=true; never confirmed by vote alone.
6. `telegram-notifier.py`: suppress #1 auto-alert; alert only after a confirmed review.
7. Review UI: NEEDS MANUAL CHECK badge, show sub-question breakdown + multi-frame evidence.
8. Label #1 frames in validation set; run eval; measure recall (a)/(b)/(c) separately; document hook-anchor ceiling.
9. Tests (routing + alert-gating) + tester + code-reviewer.

## Todo list
- [ ] #1 rubric (3 sub-questions)
- [ ] route #1 -> Claude in provider-adapter
- [ ] 6-frame burst for #1
- [ ] register #1 clause filter
- [ ] low threshold + needs_manual in voting
- [ ] gate #1 alert behind review.confirmed
- [ ] review UI manual-check badge + sub-questions
- [ ] validation #1 labels + eval (per sub-question recall)
- [ ] tests pass + code-reviewer

## Success Criteria
- "Harness straps present?" (sub-a) recall >=0.80.
- "Hook anchored?" (sub-c) — report best-effort recall; NO precision target asserted (human-gated). Documented ceiling, expectations set with manager.
- 100% of #1 present=true events routed to human review (NONE auto-alerted as violation). Verified by test.
- Escalation cost within budget (monitor Claude burst volume).
- No regression on #2/#3.

## Risk Assessment
- Hook-anchor near-undetectable -> false negatives. Mitigate: best-effort framing, mandatory review, max multi-frame, manager expectation-setting (don't over-promise).
- Over-alerting #1 erodes trust. Mitigate: never auto-alert; review-gated only.
- Claude cost spikes if #1 escalation volume high. Mitigate: monitor, cap, fall back to Gemini if budget exceeded.

## Security Considerations
- Same footage PII + key handling. Claude API now also receives footage -> include in legal basis review (Unresolved Q5).
- Reviewer access control + audit on manual-check decisions (#1 is legally sensitive — safety violation attribution).

## Next steps
- Phase 4: use accumulated #1/#2/#3 review labels to distill cheaper model + cost-optimize.
