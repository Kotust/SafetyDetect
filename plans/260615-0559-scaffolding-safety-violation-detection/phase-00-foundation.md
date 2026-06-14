# Phase 0 — Foundation

## Context links
- Parent: [plan.md](./plan.md)
- Research: [researcher-01-cv-preprocessing.md](./research/researcher-01-cv-preprocessing.md) (decode §1, frame filter §5, OCR §6), [researcher-02-vlm-backend.md](./research/researcher-02-vlm-backend.md) (DB §4)
- Deps: none (first phase). Blocks Phase 1.

## Overview
- Date: 2026-06-15
- Description: Repo scaffold + preprocessing core (decode, sample, blur-filter, dedup, OCR metadata) + hand-labeled validation set (MEASUREMENT only, not training) + eval harness. Prove decode works on REAL .dav before anything else.
- Priority: P1 (gating)
- Implementation status: pending
- Review status: not reviewed

## Key Insights
- `.dav` = Dahua proprietary container wrapping standard H.264/H.265. ffmpeg/PyAV demux most single-cam MPT230 clips. A minority may be encrypted/multi-stream — VALIDATE FIRST on real samples (Unresolved Q1).
- SKIP fisheye dewarp v1 (YAGNI) — confirm distortion not breaking edges.
- Cheap filters first to cut GPU: sample -> blur reject -> dedup -> (detector in Phase 1).
- Blur/dedup thresholds are camera-dependent: use per-clip PERCENTILE, not hardcoded absolutes.
- Timestamp OCR is the EASY case: crop fixed top-left ROI, Tesseract `--psm 7` + digit whitelist, once per clip.
- Validation set (~300-500 frames) measures accuracy so we're not flying blind. Build immediately, do NOT train on it.

## Requirements
### Functional
- Decode `.dav` -> iterate frames (PyAV in-process; ffmpeg CLI remux fallback).
- Adaptive frame sampling (~1-2 fps baseline, raise on motion via frame-diff).
- Blur filter: variance-of-Laplacian, per-clip percentile drop.
- Near-dup dedup: pHash Hamming distance on consecutive kept frames.
- OCR burned-in timestamp from cropped top-left ROI -> structured {device_id, user, datetime, tag}.
- CLI to run preprocessing on a clip -> dump sampled frames + metadata JSON.
- Validation set tooling: extract frames, simple label schema, store labels.
- Eval harness: given predictions + labels -> per-violation precision/recall/F1.

### Non-functional
- Files <800 lines, kebab-case (rules).
- No GPU required in Phase 0 (CPU OpenCV/Tesseract). YOLO deferred to Phase 1.
- Reproducible: pinned deps, `.env.example`, README quickstart.

## Architecture
Components:
- `decode` — PyAV wrapper, yields (frame_idx, ts_offset_s, ndarray).
- `frame-sampler` — motion-adaptive sampling.
- `quality-filter` — Laplacian blur + pHash dedup (percentile thresholds).
- `timestamp-ocr` — ROI crop + Tesseract + parse.
- `eval` — metrics over label vs prediction JSON.

Data flow: `.dav -> decode -> sample -> blur-filter -> dedup -> [frames + ocr metadata] -> disk`.

## Related code files
Create:
- `pyproject.toml` / `requirements.txt` — pinned deps (av, opencv-python, imagehash, pytesseract, numpy, pydantic).
- `.env.example`, `.gitignore`, `README.md`
- `src/preprocessing/dav-decoder.py`
- `src/preprocessing/frame-sampler.py`
- `src/preprocessing/quality-filter.py` (blur + dedup)
- `src/preprocessing/timestamp-ocr.py`
- `src/preprocessing/metadata-models.py` (pydantic clip/frame metadata)
- `src/eval/metrics.py` (precision/recall/F1 per violation)
- `src/eval/validation-set-builder.py` (extract + label-schema helper)
- `src/cli/preprocess-clip.py`
- `data/validation/labels.schema.json`
- `tests/test-quality-filter.py`, `tests/test-timestamp-ocr.py`, `tests/test-metrics.py`
Modify: none (greenfield).

## Implementation Steps
1. Scaffold repo: `src/`, `tests/`, `data/`, deps file, `.env.example`, `.gitignore` (ignore footage/.env/models), README.
2. SPIKE: run `ffmpeg -i <real>.dav` + PyAV `av.open` on 5-10 REAL MPT230 clips in `test_video/`. Confirm decode; if fails, try MKV remux / stream-index / transcode; document outcome. GATE: if encrypted -> escalate (Dahua SDK fallback).
3. Implement `dav-decoder.py`: generator yielding frames + ts_offset; handle multi-stream by index.
4. Implement `frame-sampler.py`: baseline fps + frame-diff motion boost.
5. Implement `quality-filter.py`: Laplacian var (per-clip percentile threshold), pHash dedup (Hamming).
6. Implement `timestamp-ocr.py`: crop top-left ROI, grayscale+threshold+2-3x upscale, Tesseract `--psm 7` digit/`:`/`-` whitelist, parse to datetime. Run once per clip.
7. Define `metadata-models.py` pydantic schemas (Clip, Frame, OcrMeta).
8. CLI `preprocess-clip.py`: clip in -> sampled frames + metadata JSON out.
9. Build validation set: sample ~300-500 frames spanning the 3 violations + negatives; define `labels.schema.json` (frame_id, violation_type, present bool); hand-label.
10. Implement `eval/metrics.py`: load labels + predictions -> per-violation P/R/F1; `validation-set-builder.py` to extract frames.
11. Tests for quality-filter, OCR parse, metrics. Run + ensure pass (tester agent).

## Todo list
- [ ] Repo scaffold + deps + .gitignore + README
- [ ] SPIKE: validate ffmpeg/PyAV decode on real .dav (GATE)
- [ ] dav-decoder.py
- [ ] frame-sampler.py (motion-adaptive)
- [ ] quality-filter.py (Laplacian + pHash, percentile)
- [ ] timestamp-ocr.py (Tesseract ROI)
- [ ] metadata-models.py
- [ ] preprocess-clip.py CLI
- [ ] validation set 300-500 frames hand-labeled + schema
- [ ] eval/metrics.py + validation-set-builder.py
- [ ] unit tests pass
- [ ] code-reviewer pass

## Success Criteria
- Decode succeeds on >=90% of real .dav samples (or documented SDK fallback path).
- Preprocessing reduces frame count >=70% (sampling+blur+dedup) while keeping visibly representative frames.
- Timestamp OCR accuracy >=99% on sampled clips (else escalate to EasyOCR — research §6).
- Validation set: 300-500 frames labeled across all 3 violations + negatives.
- Eval harness outputs per-violation P/R/F1 from a predictions file.
- Tests pass.

## Risk Assessment
- .dav encrypted/multi-stream -> decode blocked. Mitigate: SPIKE first (step 2); Dahua NetSDK fallback (defer).
- Distortion breaks edge detection. Mitigate: inspect frames; calibrate once per model only if proven (research §4).
- Validation set too small/biased -> noisy metrics. Mitigate: span violations + negatives, document coverage gaps.

## Security Considerations
- Footage = worker PII. `.gitignore` test_video/, extracted frames, .env. Never commit footage or keys.
- Local-only processing in Phase 0; no upload yet.
- Document footage retention question (Unresolved Q5) for legal review before Phase 1 cloud/MinIO storage.

## Next steps
- Phase 1 consumes decoder + filters + OCR + eval harness to build full Stage A/B pipeline + backend.
