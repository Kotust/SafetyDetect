---
title: "Scaffolding Safety-Violation Detection (body-worn cam, per-clip)"
description: "Hybrid CV-gate + zero-shot VLM-judge pipeline detecting 3 scaffolding violations from Dahua .dav clips, alert via Telegram."
status: pending
priority: P2
effort: 27d
branch: main
tags: [computer-vision, vlm, fastapi, safety, scaffolding, greenfield]
created: 2026-06-15
---

# Scaffolding Safety-Violation Detection — Implementation Plan

Greenfield Python server. Detect 3 scaffolding violations from body-worn cam (.dav) clips.
Per-clip processing (minutes OK). No labels: pretrained CV (YOLO11) + zero-shot VLM (Gemini/Claude).
HYBRID: Stage A cheap CV at-height gate -> Stage B VLM multi-frame JSON judge -> temporal voting -> event -> Telegram alert + review queue (label flywheel).

## Context
- System architecture: [system-architecture.md](./system-architecture.md)
- Brainstorm: [brainstorm-summary.md](./brainstorm-summary.md)
- Research CV/preprocessing: [research/researcher-01-cv-preprocessing.md](./research/researcher-01-cv-preprocessing.md)
- Research VLM/backend: [research/researcher-02-vlm-backend.md](./research/researcher-02-vlm-backend.md)
- Rules: `.claude/rules/development-rules.md`, `documentation-management.md`, `primary-workflow.md`

## Stack (locked)
FastAPI + Arq(Redis) job chain · Postgres · MinIO/S3 · ffmpeg/PyAV decode · Ultralytics YOLO11 detect+pose · OpenCV (Laplacian blur, LSD pipe-density, pHash dedup) · Tesseract OCR · Gemini 2.5 Flash default judge, Claude escalation · Telegram bot alerts.

## Phases

| # | Phase | Status | Effort | File |
|---|-------|--------|--------|------|
| 0 | Foundation: repo scaffold, .dav decode + frame sampling/blur/dedup + OCR + 300-500 frame validation set + eval harness | pending | 5d | [phase-00-foundation.md](./phase-00-foundation.md) |
| 1 | Pipeline + Violation #2 (no-platform / on a pipe): full Stage A+B, temporal voting, FastAPI/Arq/Postgres/MinIO, Telegram, review UI | pending | 10d | [phase-01-pipeline-and-violation-2-no-platform.md](./phase-01-pipeline-and-violation-2-no-platform.md) |
| 2 | Violation #3 (improper platform: lying/missing planks/edge) | pending | 4d | [phase-02-violation-3-improper-platform.md](./phase-02-violation-3-improper-platform.md) |
| 3 | Violation #1 (no-harness-hooked: best-effort + MANDATORY human review) | pending | 4d | [phase-03-violation-1-no-harness.md](./phase-03-violation-1-no-harness.md) |
| 4 | Flywheel & cost optimization: distill cheaper model from review labels, eval self-host VLM, optional near-real-time | pending | 4d | [phase-04-flywheel-and-cost-optimization.md](./phase-04-flywheel-and-cost-optimization.md) |

## Key Dependencies
- Phase 0 is gating: decode + validation set + eval harness MUST work on REAL .dav before Phase 1.
- Phase 1 builds the reusable pipeline; Phases 2/3 add violation rubrics + minimal CV cues on top (DRY).
- Phase 4 needs accumulated review labels from Phases 1-3 (chicken/egg — needs pilot traffic first).
- External: Gemini + Claude API keys; Telegram bot token; 1 mid-tier GPU; real MPT230 .dav samples.

## Validation Summary

**Validated:** 2026-06-15 · **Questions asked:** 4

### Confirmed Decisions
- **Footage privacy:** OK to send footage to third-party VLM API (Gemini/Claude). v1 design stands. (Retention + access-control + key handling still required — see phase Security sections.) → resolves Unresolved Q5.
- **GPU:** 1 local mid-tier GPU available — matches plan assumption. No change.
- **Labeling/flywheel:** Own team labels validation set + staffs review queue. → resolves Unresolved Q7. Phase 0 to include a lightweight labeling workflow.
- **Pilot scale:** Medium, 5–20 cameras. → resolves Unresolved Q4. Above the research cost estimate (~10 cams ≈ $1.3–2.3/day) — revise budget + GPU-throughput check upward.

### Action Items
- [ ] Phase 0: add lightweight labeling workflow/tool for team self-labeling (e.g., Label Studio or a CSV+frame-viewer; keep KISS).
- [ ] Phase 1: validate single mid-tier GPU sustains 5–20 cams at per-clip (minutes) latency; document throughput; queue backpressure if needed.
- [ ] Phase 1: revise VLM budget for 5–20 cams (~$3–6/day ballpark; confirm against real candidate-burst volume).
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
