# Phase 0 — Foundation

## Context links
- Parent: [plan.md](./plan.md)
- Research: [researcher-01-cv-preprocessing.md](./research/researcher-01-cv-preprocessing.md) (decode §1, frame filter §5, OCR §6), [researcher-02-vlm-backend.md](./research/researcher-02-vlm-backend.md) (DB §4)
- Deps: none (first phase). Blocks Phase 1.

## Overview
- Date: 2026-06-15
- Description: Repo scaffold + preprocessing core (decode, sample, blur-filter, dedup, OCR metadata) + **labeling workflow producing HUNDREDS of labeled frames used for BOTH train+val** (bbox for 4 object classes + per-violation labels) + eval harness. Prove decode works on REAL .dav before anything else.
- Priority: P1 (gating)
- Implementation status: pending
- Review status: not reviewed

## Key Insights
- `.dav` = Dahua proprietary container wrapping standard H.264/H.265. ffmpeg/PyAV demux most single-cam MPT230 clips. A minority may be encrypted/multi-stream — VALIDATE FIRST on real samples (Unresolved Q1).
- SKIP fisheye dewarp v1 (YAGNI) — confirm distortion not breaking edges.
- Cheap filters first to cut GPU: sample -> blur reject -> dedup -> (detector in Phase 1).
- Blur/dedup thresholds are camera-dependent: use per-clip PERCENTILE, not hardcoded absolutes.
- Timestamp OCR is the EASY case: crop fixed top-left ROI, Tesseract `--psm 7` + digit whitelist, once per clip.
- **Labeling capacity = only HUNDREDS of frames.** From-scratch detector needs THOUSANDS → out of scope. These labels FINE-TUNE a pretrained YOLO in Phase 1 (NOT measurement-only anymore). Label two things per frame: (a) **bboxes for 4 object classes** (person, helmet, harness-worn, scaffold-pipe — NO plank/platform class), (b) **per-violation present/absent** labels. Split **~70% train / ~30% clean held-out val** to detect overfit on the small set.
- Relational cues (feet-on-pipe #2, lying #3) come from POSE + geometry layer (Phase 1), NOT a labeled class — so do not try to label "platform".

## Requirements
### Functional
- Decode `.dav` -> iterate frames (PyAV in-process; ffmpeg CLI remux fallback).
- Adaptive frame sampling (~1-2 fps baseline, raise on motion via frame-diff).
- Blur filter: variance-of-Laplacian, per-clip percentile drop.
- Near-dup dedup: pHash Hamming distance on consecutive kept frames.
- OCR burned-in timestamp from cropped top-left ROI -> structured {device_id, user, datetime, tag}.
- CLI to run preprocessing on a clip -> dump sampled frames + metadata JSON.
- **Labeling workflow:** extract frames spanning all 3 violations + negatives; tool (Label Studio or CSV+frame-viewer, KISS) to draw **bboxes for 4 object classes** + tag **per-violation present/absent**; export to YOLO-format dataset + violation-label JSON.
- **Train/val split** helper: deterministic ~70/30 split, clip-disjoint (no frame leakage between splits).
- Eval harness: given predictions + labels -> per-violation precision/recall/F1 (also used by detector mAP eval in Phase 1).

### Non-functional
- Files <800 lines, kebab-case (rules).
- No GPU required in Phase 0 (CPU OpenCV/Tesseract). YOLO fine-tune deferred to Phase 1.
- Reproducible: pinned deps, `.env.example`, README quickstart. Dataset split deterministic (seeded).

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
- `src/labeling/frame-extractor.py` (extract candidate frames for labeling, span violations + negatives)
- `src/labeling/dataset-builder.py` (export YOLO-format bbox dataset + violation-label JSON + train/val split)
- `src/cli/preprocess-clip.py`
- `data/dataset/labels.schema.json` (4 object classes + violation labels)
- `data/dataset/classes.txt` (person, helmet, harness-worn, scaffold-pipe)
- `tests/test-quality-filter.py`, `tests/test-timestamp-ocr.py`, `tests/test-metrics.py`, `tests/test-dataset-split.py`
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
9. Build labeled dataset: `frame-extractor.py` samples hundreds of frames spanning the 3 violations + negatives; set up labeling tool (Label Studio or CSV+frame-viewer, KISS); define `labels.schema.json` (bbox for 4 object classes + per-frame violation_type present bool) + `classes.txt`; hand-label.
10. `dataset-builder.py`: export YOLO-format bbox dataset + violation-label JSON; **deterministic ~70/30 train/val split, clip-disjoint** (no frame leakage). Output ready for Phase 1 fine-tune.
11. Implement `eval/metrics.py`: load labels + predictions -> per-violation P/R/F1 (reused for detector mAP + proposer eval in Phase 1).
12. Tests for quality-filter, OCR parse, metrics, dataset-split (no leakage). Run + ensure pass (tester agent).

## Todo list
- [ ] Repo scaffold + deps + .gitignore + README
- [ ] SPIKE: validate ffmpeg/PyAV decode on real .dav (GATE)
- [ ] dav-decoder.py
- [ ] frame-sampler.py (motion-adaptive)
- [ ] quality-filter.py (Laplacian + pHash, percentile)
- [ ] timestamp-ocr.py (Tesseract ROI)
- [ ] metadata-models.py
- [ ] preprocess-clip.py CLI
- [ ] frame-extractor.py + labeling tool setup
- [ ] hundreds of frames labeled: bbox 4 classes + violation labels + schema/classes.txt
- [ ] dataset-builder.py (YOLO export + 70/30 clip-disjoint split)
- [ ] eval/metrics.py
- [ ] unit tests pass (incl. dataset split no-leakage)
- [ ] code-reviewer pass

## Success Criteria
- Decode succeeds on >=90% of real .dav samples (or documented SDK fallback path).
- Preprocessing reduces frame count >=70% (sampling+blur+dedup) while keeping visibly representative frames.
- Timestamp OCR accuracy >=99% on sampled clips (else escalate to EasyOCR — research §6).
- **Labeled dataset:** hundreds of frames with bbox for 4 object classes + per-violation labels across all 3 violations + negatives; YOLO-format export + clip-disjoint ~70/30 train/val split (verified no leakage).
- Eval harness outputs per-violation P/R/F1 from a predictions file.
- Tests pass.

## Risk Assessment
- .dav encrypted/multi-stream -> decode blocked. Mitigate: SPIKE first (step 2); Dahua NetSDK fallback (defer).
- Distortion breaks edge detection. Mitigate: inspect frames; calibrate once per model only if proven (research §4).
- **Hundreds-only labels -> overfit / weak class.** Mitigate: stratify across violations + negatives; clean held-out val; freeze-backbone + augment in Phase 1; document per-class coverage gaps to grow in Phase 5.
- Train/val leakage (same clip in both) -> inflated metrics. Mitigate: clip-disjoint split + test.

## Security Considerations
- Footage = worker PII. `.gitignore` test_video/, extracted frames, labeled dataset, .env. Never commit footage or keys.
- Local-only processing in Phase 0; no upload yet.
- Document footage retention question (Unresolved Q5) for legal review before Phase 2 cloud/MinIO storage. Labeled dataset is PII (model-training use) — include in legal basis.

## Next steps
- Phase 1 (CV first) consumes the labeled train/val dataset + decoder/filters/eval harness to FINE-TUNE the YOLO detector + build the geometry layer + high-recall proposer.
