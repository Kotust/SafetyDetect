# Infrastructure & VLM Cost Estimate

Companion to [plan.md](./plan.md) · [system-architecture.md](./system-architecture.md) · [implementation-estimate-and-resourcing.md](./implementation-estimate-and-resourcing.md).
Input: **8 clip-hours/day total** (fleet 5–20 cams, selective recording — NOT 24/7). All prices approximate (2026) — **verify against live pricing pages**. Concise.

---

## 1. Volume model (the cost driver)

8 clip-hours/day = 28,800 s/day.

| Stage | Calc | Result |
|-------|------|--------|
| CV-sampled frames | 2 fps × 28,800 s | 57,600 frames/day |
| After blur+dedup (~60% kept) | CV runs on GPU | ~34,000 frames/day |
| **VLM bursts/day** (high-recall proposer → temporal-grouped windows) | see range ↓ | **driver of API cost** |

**Burst range** = (active-at-height fraction × 28,800 s) ÷ burst-cadence:
| Scenario | At-height % | Cadence | **Bursts/day** |
|----------|-----------|---------|---------------|
| Low | 15% | 1 / 15 s | **~300** |
| **Expected** | 30% | 1 / 10 s | **~900** |
| High | 50% | 1 / 5 s | **~2,900** |

Levers to cut cost: at-height gate aggressiveness, burst cadence, dedup. (Burst = 3–6 frames + 1 crop.)

---

## 2. Compute load → fits ONE 24 GB GPU

| Workload | Estimate | GPU-time/day |
|----------|----------|-------------|
| Stage-A CV (YOLO11 detect+pose, imgsz 1280) | 34k frames ÷ ~40 fps (RTX 4090) | ~15–25 min |
| Self-host VLM (Qwen2.5-VL-7B, if used) | 900 bursts × ~3 s | ~45 min |
| **Total** | per-clip latency = minutes (batchable) | **<1.5 h/day** |

→ **A single RTX 4090 / A10 / L4 (24 GB) handles CV + optional self-host VLM at this volume**, with huge headroom. You already have a local GPU → likely sufficient. Bigger 48 GB (A6000) only if you self-host a 30B+ VLM.

---

## 3. Server / hardware cost

### Option A — On-prem build (recommended; you have a local GPU)
| Item | One-time | Note |
|------|---------|------|
| GPU RTX 4090 24 GB | $1,800 | **$0 if existing GPU reused** (used 3090 24 GB ~$800 alt) |
| CPU 12–16 core + mobo + PSU + case | ~$1,200 | |
| 64 GB RAM | ~$200 | |
| Storage: 2 TB NVMe + 4 TB HDD archive | ~$350 | footage ~8–32 GB/day → ~0.25–1 TB at 30-day retention |
| **CapEx total** | **~$3,550** (**~$1,750 if GPU reused**) | amortized 3 yr → **~$100/mo** (~$50/mo if GPU reused) |
| Electricity | — | ~$20–40/mo (box 24/7) |

### Option B — Cloud
| Item | Monthly | Note |
|------|---------|------|
| Dedicated GPU 24 GB 24/7 (Runpod/Lambda 4090) | ~$320–500 | overkill for <1.5 h/day load |
| **OR** on-demand batch GPU (~2 h/day) | ~$40–60 | latency-minutes allows batching ✅ |
| CPU box (FastAPI/Arq/Postgres/MinIO) | ~$15–60 | Hetzner CPX31 ~$15 / AWS t3.large ~$60 |
| Object storage (S3/MinIO, 0.25–1 TB) | ~$5–25 | |
| **Cloud total (batch GPU)** | **~$60–145/mo** | cheapest cloud path |

**Verdict:** on-prem (GPU reused) ≈ **$70–90/mo all-in** beats cloud for steady 8 clip-h/day. Use cloud only if you want zero CapEx / elastic scaling.

---

## 4. VLM budget — Option 1: 3rd-party API (Gemini default + Claude escalation)

Per-burst (≈5 images @ ~768–1024px + rubric prompt + JSON out), **approx**:
| Provider | Input | Output | **$/burst** |
|----------|-------|--------|------------|
| Gemini 2.5 Flash (default verifier) | ~$0.30/1M | ~$2.50/1M | **~$0.004** |
| Claude Sonnet (escalation, #1 harness ~12% of bursts) | ~$3/1M | ~$15/1M | **~$0.028** |

| Scenario | Gemini (all bursts) | Claude (12% escalate) | **$/day** | **$/mo** |
|----------|--------------------|-----------------------|----------|---------|
| Low (300) | $1.2 | $1.0 | **~$2.2** | **~$66** |
| **Expected (900)** | $3.6 | $3.0 | **~$6.6** | **~$200** |
| High (2,900) | $11.5 | $9.7 | **~$21** | **~$635** |

Note: Claude is ~7× Gemini/burst — escalation %, not Gemini, dominates the high end. Cap escalation to #1-harness + low-confidence only.

---

## 5. VLM budget — Option 2: open-source self-hosted (Qwen2.5-VL-7B / Molmo-7B)

| Item | Cost | Note |
|------|------|------|
| Per-call API | **$0** | no per-burst billing |
| GPU compute | folds into §2/§3 | <1 h/day extra on the same 24 GB GPU |
| Electricity (marginal) | ~$5–15/mo | |
| Extra GPU if dedicated | $0 (shared) – $1,800 (2nd 4090) | only if CV+VLM contention |
| Eng effort (one-time) | ~1 week (Phase 5) | serve via vLLM/Ollama, schema-constrained JSON, eval vs API |

**Effective monthly (GPU reused): ~$5–15/mo** + the one-time build effort.
**Trade-off:** 7B open VLM accuracy < Gemini/Claude on fine-grained occluded cases (esp. #1 harness) — expect a recall/precision drop; must re-validate on the eval set before switching the default.

---

## 6. Side-by-side TCO (8 clip-h/day, expected ~900 bursts, GPU reused)

| Component | API path | Self-host path | Hybrid (recommended) |
|-----------|---------|----------------|---------------------|
| Server (on-prem, amortized) | ~$70/mo | ~$75/mo | ~$75/mo |
| VLM | **~$200/mo** | **~$10/mo** | self-host default + Claude API for #1 → **~$40/mo** |
| **Total/mo** | **~$270/mo** | **~$85/mo** | **~$115/mo** |
| Accuracy | **best** | lower (esp #1) | near-best (#1 via API) |
| Time-to-start | **immediate** | +1 wk build + eval | API now → self-host Phase 5 |

Break-even (if you had to BUY a GPU for self-host, ~$1,800): vs $200/mo API ≈ **~9 months**. Since you already have a GPU, self-host wins on cost immediately — but pay it in accuracy + effort.

---

## 7. Recommendation

1. **Start on API (Gemini 2.5 Flash default + Claude escalation for #1 only).** ~$66–200/mo at your volume — cheap, best accuracy, zero infra effort. Get the system live + harvest labels.
2. **Server: on-prem, reuse your existing GPU.** ~$70–90/mo all-in. One 24 GB GPU covers CV + future self-host with headroom at 8 clip-h/day.
3. **Phase 5: move the DEFAULT verifier to self-hosted Qwen2.5-VL-7B** once volume/cost justifies — but **keep Claude API escalation for #1 harness** (the case open models handle worst). This **hybrid ≈ $115/mo** keeps near-API accuracy at ~half the cost.
4. **Watch the real driver:** bursts/day. If actual at-height fraction or cadence pushes you toward the "high" scenario (~$635/mo API), tighten the at-height gate + dedup before spending — that's free.

### Cost summary (expected scenario)
| Path | Monthly all-in |
|------|---------------|
| API + on-prem server | **~$270** |
| Self-host + on-prem server | **~$85** |
| **Hybrid (recommended)** | **~$115** |

---

## 8. Assumptions & caveats
- 8 clip-h/day is **total fleet**, not per-cam. Per-cam ×N scales VLM + storage **linearly** (server GPU still has headroom to ~40–60 clip-h/day).
- Burst count is the #1 uncertainty — validate active-at-height % on real footage in Phase 1–2; re-tune cadence.
- All API prices approximate (2026) — **confirm current Gemini/Claude pricing** before budgeting.
- Excludes: dev salaries (see resourcing doc), Telegram (free), bandwidth (upload from cams), backup/DR.
- VN-specific: on-prem electricity ~$0.08–0.12/kWh assumed; data-egress to VLM API negligible at downscaled image sizes.
