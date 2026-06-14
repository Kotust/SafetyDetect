# Researcher-01: CV + Preprocessing Stack (Scaffolding Safety, v1 zero-shot)

Date: 2026-06-15 | Scope: per-clip server pipeline, Dahua MPT230 body-worn, Python, 1 mid-tier GPU, NO labels.
Guiding rule: simplest viable option per item (YAGNI/KISS/DRY). Defer anything not load-bearing for v1.

## TL;DR pipeline order
`.dav` -> ffmpeg decode -> adaptive frame sample -> blur/dup filter -> (skip dewarp v1) -> YOLO11 detect+pose -> at-height heuristic gate -> timestamp OCR on crop -> events.

---

## 1. Decoding Dahua `.dav`
`.dav` = proprietary container wrapping standard H.264/H.265 ES (sometimes multiple concatenated streams + Dahua framing/metadata). Modern FFmpeg demuxes most single-camera MPT230 clips directly.

- **Recommended (KISS): FFmpeg CLI** (>= 6.x, prefer 7.0+). Try direct first:
  `ffmpeg -i in.dav -c copy out.mp4`. If MP4 mux fails (framing quirk), remux to MKV: `-c copy out.mkv`, or transcode `-c:v libx264` as last resort. Decode-only for CV: pull frames straight, no remux needed.
- **In-process: PyAV** (`av>=12.0`, ships FFmpeg 6/7 binaries via wheels). Use for frame iteration without temp files: `av.open("in.dav")`. Falls back to same libavformat demuxer as CLI, so reliability == FFmpeg.
- **Reality check**: community tooling (Dav2Mp4, smlx writeup) confirms FFmpeg handles `.dav` but occasionally needs MKV target or stream-index selection; a minority of NVR-exported `.dav` are encrypted/multiplexed.
- **Fallback (DEFER unless decode actually fails): Dahua NetSDK** (`General_NetSDK` C lib + ctypes) `.dav` player/converter. Heavy, Windows-leaning, licensing friction. Only if FFmpeg fails on real samples.

**Decision: FFmpeg/PyAV. Validate on 5-10 real MPT230 clips before building anything else.** SDK is a contingency, not a v1 dep.

## 2. Person detection + 2D pose (small/occluded, batch)
Tradeoff confirmed by sources: ViTPose = top accuracy/slow, RTMPose = best speed/accuracy balance, YOLO-pose = single-pass detect+keypoints.

- **Recommended v1 (KISS, single dep): Ultralytics YOLO11** (`ultralytics>=8.3`). Use `yolo11x.pt` (detect) for max recall on small workers; `yolo11x-pose.pt` for keypoints. One pip install, one model family, GPU batch inference, easy tiling.
  - Small-worker recall: run with `imgsz=1280` (or 1536) + optional **SAHI** sliced inference (`sahi>=0.11`) for tiny people at height. SAHI is the highest-leverage accuracy lever here; add only if recall is low on real frames.
  - Occlusion: COCO-17 pose degrades under heavy pipe occlusion but partial keypoints (head/shoulders/feet) still usable for the height heuristic.
- **Upgrade path (DEFER): RTMPose-m/l** via MMPose (`mmpose>=1.3`, `mmcv>=2.1`) top-down on YOLO boxes — better crowded/occluded mAP (CrowdPose), real-time. Adds MMxx toolchain weight; only if YOLO11-pose keypoint quality insufficient.
- **Skip: ViTPose** for v1 (latency, no accuracy need that justifies it). Reconsider only for offline high-value re-analysis.

**Decision: YOLO11x detect + YOLO11x-pose at imgsz>=1280; add SAHI if small-person recall weak; RTMPose only if pose quality blocks the gate.**

## 3. "At-height" gating WITHOUT calibration
No intrinsics/extrinsics -> use relative/appearance cues, combine into a cheap score (KISS, no ML training):

- **Vertical position + scale cue**: worker bbox high in frame AND small (far/up) vs nearby reference people/objects. Weak alone.
- **Foot-on-structure vs ground**: take ankle keypoints; check what's beneath. On a scaffold deck/pipe the support is elevated, not the dominant ground plane.
- **Surrounded-by-pipes cue (strongest practical signal)**: density of long thin near-parallel/diagonal line segments around the person. Cheap via OpenCV `LSD`/`HoughLinesP` on the person ROI — high line density + regular spacing => scaffold context. No training needed.
- **Pretrained structure segmentation (DEFER, optional)**: no clean off-the-shelf "scaffold pipe" segmenter exists. Options if needed later: **SAM2** (`segment-anything-2`) for promptable masks, or **Grounding DINO + SAM** open-vocab ("scaffold pole","metal pipe") for zero-shot region proposals — heavy, only if line-heuristic underperforms.
- **VLM gate (recommended escalation, KISS for ambiguity)**: for borderline frames, send crop to a VLM (Gemini via existing `ai-multimodal` skill) asking "is this worker elevated on scaffolding?". Cheap per-clip, zero calibration, leverages existing infra.

**Decision: heuristic score = vertical-position + bbox-scale + LSD pipe-line-density; route uncertain cases to VLM. Defer SAM2/GroundingDINO until heuristic proven inadequate on real data.**

## 4. Fisheye dewarp (no factory intrinsics)
- **Recommended v1: SKIP dewarp.** Body-worn MPT230 is wide-angle but not extreme; detectors/pose tolerate moderate barrel distortion, and modern VLMs handle distorted frames fine. Dewarp without intrinsics risks introducing artifacts that hurt detection. YAGNI.
- If distortion later proves to break detection at edges: **OpenCV `cv2.fisheye`** with a one-time manual calibration from a checkerboard recorded on one physical MPT230 unit (intrinsics are per-model, reusable across units). Auto-calibration from scene lines (`cv2.fisheye` + line-straightening optimization) is fiddly — avoid.

**Decision: no dewarp in v1. Calibrate once per device model only if edge detection demonstrably fails.**

## 5. Frame quality filtering (cheap, OpenCV-only, DRY)
- **Adaptive sampling**: don't process every frame. Sample ~1-2 fps baseline; increase when motion present (frame-diff magnitude > threshold). Body-worn = lots of redundant/jittery frames.
- **Blur filter**: variance of Laplacian (`cv2.Laplacian(gray, CV_64F).var()`). Drop frames below threshold. Threshold is camera/scale dependent — **calibrate per-feed on a sample, don't hardcode**; ~100 is a common starting point for general video but tune. Use relative (per-clip percentile) over absolute to survive lighting changes.
- **Near-dup dedup**: perceptual hash (`imagehash` pHash, Hamming distance) or HSV-histogram correlation between consecutive kept frames; drop near-identical. KISS, no ML.
- Order: sample -> blur reject -> dedup -> detector (cheapest filters first to cut GPU load).

**Decision: OpenCV Laplacian (per-clip percentile threshold) + pHash dedup + motion-adaptive sampling. No deep IQA model.**

## 6. OCR of burned-in timestamp (top-left)
Target is clean, fixed-position, monospaced printed digits — the EASY OCR case. Don't over-engineer.

- **Crop first (biggest win)**: OCR only the fixed top-left ROI, not full frame. Massively faster + more accurate, and only needed on ~1 keyframe per clip/event (timestamp is monotonic).
- **Recommended: Tesseract** (`pytesseract` + Tesseract 5.x) with `--psm 7` (single line) + digit/`:`/`-` whitelist. Sources: fastest (~0.3s init, CPU), best for clean printed text, tiny dep. Perfect fit for fixed overlay.
- **Fallback if font/contrast hurts Tesseract: EasyOCR** (`easyocr`, GPU, ~2.8s init) or **PaddleOCR** (`paddleocr` / PaddleX 3.x, highest precision, heavier PaddlePaddle dep, GPU). Both overkill for a static digit overlay.
- Preprocess crop: grayscale + threshold/upscale 2-3x before OCR to lift digit accuracy.

**Decision: Tesseract on cropped top-left ROI, digit whitelist, once per event. Escalate to EasyOCR only if accuracy <99% on samples.**

---

## Minimal v1 dependency set
`ffmpeg (7.x) / av>=12`, `ultralytics>=8.3` (YOLO11), `opencv-python`, `imagehash`, `pytesseract`+Tesseract5, existing `ai-multimodal` (Gemini VLM gate). Optional-later: `sahi`, `mmpose`+RTMPose, `segment-anything-2`/GroundingDINO.

## Unresolved questions
1. Are real MPT230 `.dav` exports plain H.264/H.265 or encrypted/multi-stream? Must test FFmpeg on actual samples before committing.
2. Actual distortion severity of MPT230 lens — decides whether Section 4 stays "skip". Need sample frames.
3. Typical worker pixel-height at height in real footage — drives the imgsz/SAHI decision and detection feasibility ceiling.
4. Frame rate / clip length / volume per day — drives GPU throughput budget and sampling rate.
5. Is the burned-in timestamp the authoritative event time, or is there sidecar metadata in the `.dav` (would make Section 6 moot)?
6. Acceptable VLM cost/latency per clip for the at-height gate escalation (Section 3) — affects how much heuristic precision is required.
7. Pipe-line-density heuristic (Section 3) is unvalidated — needs a quick spike on real frames to confirm signal before relying on it.

## Sources
- https://github.com/PeterTheobald/Dav2Mp4 ; https://smlx.dev/posts/dahua-pvr-files/ ; https://pyav.org/docs/stable/
- https://blog.roboflow.com/best-pose-estimation-models/ ; https://arxiv.org/pdf/2303.07399 (RTMPose) ; https://datature.io/blog/what-is-pose-estimation-keypoint-detection-explained-2026 ; https://ieeexplore.ieee.org/abstract/document/11084218/ (YOLO11-pose occlusion) ; https://arxiv.org/html/2508.06757v1 (occlusion benchmark)
- https://www.codesota.com/ocr/paddleocr-vs-tesseract ; https://tildalice.io/ocr-tesseract-easyocr-paddleocr-benchmark/ ; https://intuitionlabs.ai/articles/non-llm-ocr-technologies
