# Implementation Estimate & Resourcing

Companion to [plan.md](./plan.md) + [system-architecture.md](./system-architecture.md).
Estimates the calendar time + allocation to deliver the 6 phases with the given team.
Honest, not padded. Sacrifice grammar for concision.

---

## 1. Team

| Role | Who | Allocation | Drives |
|------|-----|-----------|--------|
| Lead AI Engineer (consultant) | **you** | ~0.35 FTE (part-time) | architecture, spike go/no-go, VLM rubric design, code review, unblock, stakeholder |
| Mid AI Engineer ×2 | M1, M2 | 1.0 FTE each | critical-path components (CV training, VLM verifier, backend, fusion) |
| Junior AI Engineer ×2 | J1, J2 | 1.0 FTE each | scoped tasks: preprocessing, OCR, labeling exec, review UI, alerts, tests, eval |

**Effective weekly capacity** ≈ 2×1.0 (mid) + 2×0.65 (junior, ramping) + 0.35 (lead) = **~3.65 eng-days/working-day → ~18 eng-days/week**.
Junior productivity discounted to 0.65 (ramp + supervision). 5-day weeks.

---

## 2. Effort baseline vs team-allocated

- **Ideal single-senior effort** (from plan.md): P0 6 + P1 8 + P2 9 + P3 4 + P4 4 + P5 4 = **35 eng-days**.
- **Team-allocated effort** (adds coordination, review, junior factor, labeling labor, testing, integration ≈ 2×): **~75 person-days**.
- These two are NOT contradictory — the gap is team overhead, not extra features.

---

## 3. Per-phase plan

Calendar = longest parallel stream + integration tail, NOT effort÷people (critical path dominates).

| Phase | Parallel streams (owner) | Alloc (pd) | Calendar |
|-------|--------------------------|-----------|----------|
| **0 Foundation + labeling** | decode SPIKE+decoder+sampler+QA-filter (M1) · scaffold+OCR+metadata+CLI (J1) · labeling-tool+schema (M2) · label ~400 frames bbox 4cls+violation (J1+J2) · eval harness (M2) · spike go/no-go+schema review (Lead) | ~18 | **2 wks** |
| **1 CV proposer (YOLO first)** | fine-tune construction-PPE YOLO + per-class mAP (M1) · pose+at-height gate (J1) · geometry layer + pipe-density spike (M2) · proposer + high-recall threshold tune (M1+M2) · eval ext mAP/P/R/F1 (J2) | ~18 | **2 wks** |
| **2 Backend + VLM verifier + #2** | backend core: docker/DB/MinIO/FastAPI/Arq (M1) · VLM verifier adapter+burst+rubric#2+judge (M2) · fusion(final-say)+voting+clustering (M2) · Telegram alerts (J1) · review-queue UI (J2) · integration+eval#2+tune (M1+M2+Lead) | ~25 | **3 wks** |
| **3 Violation #3** | geometry/posture cues + #3 rubric (M2) · label #3 examples + eval (J2) · review (Lead) | ~7 | **1.5 wks** (∥ P4) |
| **4 Violation #1 (harness)** | harness-worn + VLM verify + mandatory-review flow + UI gating (M1) · label harness + tests (J1) · rubric+review-policy (Lead) | ~7 | **1.5 wks** (∥ P3) |
| **5 Flywheel + cost** | label export JSONL + retrain CV + narrow VLM to verify-only + cost monitor (M1/M2) · self-host VLM eval spike (J) | ~7 | **1.5 wks** (partly deferred — needs pilot labels) |

---

## 4. Critical path & calendar

```mermaid
gantt
    title Scaffolding Safety Detection — Delivery (5-person team)
    dateFormat YYYY-MM-DD
    axisFormat %b-%d
    section Foundation
    P0 decode spike + labeling   :p0, 2026-06-22, 14d
    section CV proposer
    P1 fine-tune YOLO + geometry :p1, after p0, 14d
    section Backend + Verifier
    P2 backend + VLM + #2        :p2, after p1, 21d
    section Violations
    P3 improper-platform         :p3, after p2, 11d
    P4 no-harness (∥ P3)         :p4, after p2, 11d
    section Optimization
    P5 flywheel + cost           :p5, after p3, 11d
```

**Critical path:** P0 → P1 → P2 → (P3 ∥ P4) → P5.
- Core path (P0+P1+P2+P3/P4) = **~8.5 weeks** to first full 3-violation system.
- With P5 = **~10 weeks**.
- **+15% schedule buffer** (spikes: `.dav` decode, pipe-density, per-class mAP, GPU throughput) → **~11–12 weeks ≈ ~2.5–3 months**.

First **live alert (violation #2)** lands end of **P2 ≈ week 7** (the "YOLO-first" sequence cost ~1–2 wks vs a VLM-first path — accepted).

---

## 5. Brutal-honesty staffing note (read this)

**5 people is more than the critical path needs.** This is a 35-ideal-eng-day project with a *serial* spine (decode → CV → backend can't be parallelized away). Throwing 5 FTE at it does NOT yield 35÷5≈7 days — calendar stays ~10–12 wks because of dependencies, and you'll have **idle capacity** (~261 available person-days over 12 wks vs ~75 needed).

Three ways to spend the surplus well — pick one:

| Option | What | Result |
|--------|------|--------|
| **A. Use slack to de-risk (recommended)** | juniors label FAR beyond "hundreds" (→ thousands) during P0–P2 idle; more tests, robustness, eval depth | directly kills Q9 risk; stronger CV; ~same 11–12 wk calendar |
| **B. Lean team** | 1 mid + 1 junior + lead; release M2+J2 to other work | fuller utilization, calendar stretches to ~16–18 wks |
| **C. Widen scope** | add 4th PPE/helmet violation, multi-cam dashboard, near-real-time | more value, +2–4 wks |

Recommendation: **Option A.** The single biggest accuracy lever here is more labeled data; you have spare junior-hours exactly when (P0–P2) more data helps most.

---

## 6. Role allocation summary (RACI-lite)

| Workstream | M1 | M2 | J1 | J2 | Lead |
|------------|----|----|----|----|------|
| `.dav` decode + preprocessing | **R** | | C | | A |
| Labeling (exec + growth) | | C | **R** | **R** | A |
| CV fine-tune + mAP | **R** | C | | C | A |
| Geometry + proposer | C | **R** | C | | A |
| Backend (FastAPI/Arq/DB/MinIO) | **R** | | C | | C |
| VLM verifier + fusion + voting | | **R** | | | **A** (rubric) |
| Alerts + review UI | | | **R** | **R** | C |
| Eval harness | C | C | | **R** | A |
| Violation #3 / #1 | **R**(#1) | **R**(#3) | C | C | A |
| Flywheel + cost | **R** | **R** | C | C | A |

R=does work · A=accountable/approves · C=consulted. (Lead = you, mostly A/C.)

---

## 7. Timeline risks

| Risk | Impact | Mitigation |
|------|--------|-----------|
| `.dav` encrypted/multi-stream | +1–2 wks (Dahua SDK) | P0 spike FIRST; gate before P1 |
| construction-PPE base mAP weak on `harness-worn`/`scaffold-pipe` | CV proposer noisy | VLM-final-say covers; grow labels (Option A); P1 go/grow signal |
| Pipe-density geometry heuristic underperforms | gate noisy | spike early; VLM fallback |
| GPU throughput < 5–20 cams | per-clip latency slips | P2 throughput test; queue backpressure |
| Junior ramp slower than 0.65 | calendar +1 wk | mids pair early; lead review cadence |
| P5 needs pilot review-labels (chicken/egg) | P5 slips post-pilot | start P5 tooling early; full retrain after ~2–4 wks pilot |

---

## 8. Bottom line

- **First live alert (#2):** ~**week 7**.
- **All 3 violations live:** ~**week 9** (10 with buffer).
- **+ flywheel/cost optimization:** ~**week 11–12 (~3 months)**.
- **Team is over-provisioned for the critical path** → spend the slack on label-growth (Option A) to de-risk CV, not on trying to compress the serial spine.
