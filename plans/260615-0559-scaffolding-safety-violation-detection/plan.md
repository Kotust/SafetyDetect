---
title: "Scaffolding Safety-Violation Detection (body-worn cam, per-clip)"
description: "CV proposer (fine-tuned YOLO) + VLM verifier (final say) pipeline detecting 3 scaffolding violations from Dahua .dav clips, alert via Telegram."
status: pending
priority: P2
effort: 35d
branch: main
tags: [computer-vision, vlm, fastapi, safety, scaffolding, greenfield]
created: 2026-06-15
---

# Scaffolding Safety-Violation Detection — Implementation Plan

Greenfield Python server. Detect 3 scaffolding violations from body-worn cam (.dav) clips.
Per-clip processing (minutes OK). Label capacity = only HUNDREDS of frames → **fine-tune a pretrained construction-PPE/COCO YOLO** (NOT train from scratch — that needs thousands).
**CV PROPOSER + VLM VERIFIER (final say):** fine-tuned CV detector (person/helmet/harness-worn/scaffold-pipe) + pose + geometry layer proposes the violation class (HIGH-RECALL, over-propose) -> VLM verifies and **overrides** (final say) -> temporal voting -> event -> Telegram alert + review queue (label flywheel).
**Sequence: train CV first, then VLM verifier goes live** (accept ~1–2 wk delay-to-first-alert).

## Context
- System architecture: [system-architecture.md](./system-architecture.md)
- Brainstorm: [brainstorm-summary.md](./brainstorm-summary.md)
- Research CV/preprocessing: [research/researcher-01-cv-preprocessing.md](./research/researcher-01-cv-preprocessing.md)
- Research VLM/backend: [research/researcher-02-vlm-backend.md](./research/researcher-02-vlm-backend.md)
- Rules: `.claude/rules/development-rules.md`, `documentation-management.md`, `primary-workflow.md`

## Stack (locked)
FastAPI + Arq(Redis) job chain · Postgres · MinIO/S3 · ffmpeg/PyAV decode · **Ultralytics YOLO11 detect FINE-TUNED on hundreds of labels (4 classes: person/helmet/harness-worn/scaffold-pipe; freeze backbone + augment + ~30% held-out val)** + YOLO11-pose · geometry layer (feet-on-pipe / torso-horizontal / deck-edge) · OpenCV (Laplacian blur, LSD pipe-density, pHash dedup) · Tesseract OCR · **Gemini 2.5 Flash default VERIFIER (final say), Claude escalation** · Telegram bot alerts.

## Phases

| # | Phase | Status | Effort | File |
|---|-------|--------|--------|------|
| 0 | Foundation: repo scaffold, .dav decode + sampling/blur/dedup + OCR + **labeling workflow producing hundreds of labeled frames (TRAIN+val split) for 4 object classes + violation labels** + eval harness | pending | 6d | [phase-00-foundation.md](./phase-00-foundation.md) |
| 1 | CV proposer stack (**YOLO first**): fine-tune pretrained detector (4 classes) + pose + geometry layer + per-violation CV classifier (high-recall proposer) + eval (per-class mAP, per-violation P/R/F1) | pending | 8d | [phase-01-cv-proposer-stack.md](./phase-01-cv-proposer-stack.md) |
| 2 | Backend + VLM verifier (final say) + fusion + temporal voting + event aggregation + FastAPI/Arq/Postgres/MinIO + Telegram + review UI — proven on violation #2 | pending | 9d | [phase-02-backend-vlm-verifier-violation-2.md](./phase-02-backend-vlm-verifier-violation-2.md) |
| 3 | Violation #3 (improper platform: lying/missing planks/edge) — geometry/posture cues + rubric | pending | 4d | [phase-03-violation-3-improper-platform.md](./phase-03-violation-3-improper-platform.md) |
| 4 | Violation #1 (no-harness-hooked): CV harness-worn + VLM verify + MANDATORY human review | pending | 4d | [phase-04-violation-1-no-harness.md](./phase-04-violation-1-no-harness.md) |
| 5 | Flywheel & cost optimization: grow labels, retrain CV, eval self-host VLM, narrow VLM to verify-only for cost | pending | 4d | [phase-05-flywheel-and-cost-optimization.md](./phase-05-flywheel-and-cost-optimization.md) |

## Key Dependencies
- Phase 0 is gating: decode + labeled frames (train+val split) + eval harness MUST work on REAL .dav before Phase 1.
- **Phase 1 (CV first) gates Phase 2:** train YOLO classifier before the VLM verifier goes live (~1–2 wk delay-to-first-alert — accepted tradeoff). CV proposer is high-recall so VLM-final-say doesn't cap recall.
- Phase 2 builds the reusable backend + VLM-verifier pipeline; Phases 3/4 add violation rubrics + geometry cues on top (DRY).
- Phase 5 needs accumulated review labels from Phases 2-4 (chicken/egg — needs pilot traffic first); grows labels to retrain CV.
- External: Gemini + Claude API keys; Telegram bot token; 1 mid-tier GPU; real MPT230 .dav samples; **pretrained construction-PPE YOLO weights** (fine-tune base, locked).
- Resourcing & timeline: [implementation-estimate-and-resourcing.md](./implementation-estimate-and-resourcing.md)
- Infra & VLM cost: [infrastructure-and-vlm-cost-estimate.md](./infrastructure-and-vlm-cost-estimate.md)

## Validation Summary

**Validated:** 2026-06-15 · **Questions asked:** 4

### Confirmed Decisions
- **Footage privacy:** OK to send footage to third-party VLM API (Gemini/Claude). v1 design stands. (Retention + access-control + key handling still required — see phase Security sections.) → resolves Unresolved Q5.
- **GPU:** 1 local mid-tier GPU available — matches plan assumption. No change.
- **Labeling/flywheel:** Own team labels frames + staffs review queue. → resolves Unresolved Q7. **Capacity = only HUNDREDS of frames** → fine-tune pretrained YOLO (not from scratch). Phase 0 labeling workflow now produces TRAIN+val data (bbox for 4 classes + violation labels), not just measurement.
- **Pilot scale:** Medium, 5–20 cameras. → resolves Unresolved Q4. Above the research cost estimate (~10 cams ≈ $1.3–2.3/day) — revise budget + GPU-throughput check upward.

### Action Items
- [ ] Phase 0: labeling workflow/tool (e.g., Label Studio) producing **hundreds of labeled frames** — bbox for 4 object classes (person/helmet/harness-worn/scaffold-pipe) + per-violation labels; TRAIN/VAL split (~70/30, clean held-out val). Keep KISS.
- [ ] Phase 1 (CV first): fine-tune pretrained YOLO with freeze-backbone + augmentation; report per-class mAP + proposer per-violation P/R/F1; tune proposer threshold LOW (high-recall). Accept ~1–2 wk delay-to-first-alert.
- [ ] Phase 2: validate single mid-tier GPU sustains 5–20 cams at per-clip (minutes) latency; document throughput; queue backpressure if needed.
- [ ] Phase 2: revise VLM budget for 5–20 cams (~$3–6/day ballpark; note high-recall proposer raises VLM verify volume — confirm against real proposal volume).
- [ ] All phases: even though API send is approved, implement retention policy + private buckets + signed URLs + auth on review UI (already in Security sections — keep).
- [ ] Remaining open: real `.dav` format/encryption (Q1, Phase 0 SPIKE gates this), distortion severity (Q2), worker pixel size (Q3), sidecar metadata vs OCR (Q6), per-violation thresholds (Q8, tune post-pilot).

## Unresolved Questions
1. Real MPT230 `.dav` format: plain H.264/H.265 or encrypted/multi-stream? Must validate ffmpeg on real exports before Phase 1 (blocks decode).
2. Actual lens distortion severity — confirms "skip dewarp" (YAGNI) decision holds; need sample frames.
3. Typical worker pixel-height at height — drives imgsz/SAHI choice and detection feasibility ceiling.
4. Daily clip volume (clip-hours/day) — drives GPU sizing, sampling rate, VLM budget.
5. Footage privacy legal basis (VN labor law) + worker-image retention/PII policy — undefined, needed before storing footage off-premises.
6. Is burned-in timestamp authoritative, or is there sidecar metadata in `.dav` (would moot OCR)?
7. Existing reviewer to staff human-in-the-loop queue (also the label source)?
8. Per-violation confidence thresholds — cannot set until ~100 human-reviewed events exist; start permissive.
9. ~~Do hundreds of labeled frames suffice for the 4 fine-tune classes?~~ **RESOLVED: yes (assumed sufficient).** Still verify per-class mAP on val in Phase 1; if `harness-worn`/`scaffold-pipe` underperform, grow those labels (Phase 5) or lean harder on VLM verify.
10. ~~Which pretrained base?~~ **RESOLVED: construction-PPE YOLO** (fine-tune from construction-PPE weights, not COCO).
