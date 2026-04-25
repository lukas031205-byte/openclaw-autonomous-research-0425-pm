# Scout Results — 0425-PM (60-Day Window: Feb 25 ~ Apr 25, 2026)

> Scout sub-agent. Tavily API hit rate limit; used arxiv.org direct fetch + arxiv search API as fallback.
> GitHub rate-limiting blocked live code-status verification for some papers; noted from abstract/comments where available.

---

## Direction 1: VAE Latent Space / Video Diffusion / Semantic Drift (TrACE-Video)

No new papers specifically on VAE-induced semantic drift in the 60-day window.

**Previously identified (AM scan still valid):**
- **SemanticGen** (2512.20619) — semantic space → VAE latent → pixels two-stage; bypasses VAE drift entirely. No code.
- **LumiVid** (2604.11788) — LogC3 encoding fixes VAE latent mismatch for HDR video; relevant to latent mismatch diagnosis. No code found.
- **S3** (2604.06260) — streaming approach for video generation; ortho to semantic drift but methodologically adjacent.

**Gap:** TrACE-Video's core contribution (decoder-side semantic drift diagnosis/treatment) has no direct followers in the 60-day window. Nova's v7 paper remains the only work tackling this problem.

---

## Direction 2: Test-Time Adaptation / TTA for Diffusion/VLM (KAS PhD方向)

### 1. DOCO — Open-Set Continual Test-Time Adaptation via Domain Compensation
- **arXiv:** 2604.21772 | **Source:** CVPR 2026
- **Code:** ⚠️ placeholder (GitHub hit 429 rate limit; abstract/project page mentions code but not verified)
- **Project page:** ⚠️ none found in abstract
- **Why值得跟:** First work to tackle Open-set Continual TTA (OCTTA) — simultaneous domain shift + unknown class emergence. Introduces structural preservation regularizer preventing semantic distortion during domain compensation. Directly relevant to KAS PhD TTA direction; could inspire decoder-side TTA for video diffusion.

### 2. Ramen — Robust Test-Time Adaptation of Vision-Language Models with Active Sample Selection
- **arXiv:** 2604.21728 | **Source:** arXiv (Apr 23, 2026)
- **Code:** ❌ none found
- **Project page:** ❌ none
- **Why值得跟:** Active sample selection strategy for VLM TTA — selects most informative samples for adaptation at test time. Novel problem framing for VLM adaptation; method is simple and potentially combinable with DOCO's domain compensation.

### 3. GiVA — Gradient-Informed Bases for Vector-Based Adaptation
- **arXiv:** 2604.21901 | **Source:** AISTATS 2026
- **Code:** ❌ none found
- **Project page:** ❌ none
- **Why值得跟:** Gradient-based init for vector-based adaptation (e.g. LORA-style); 8x rank reduction. PEFT method, not TTA, but relevant for understanding efficient adaptation mechanisms.

---

## Direction 3: Video Generation / DiT / Streaming SVG (新代码释放)

### 1. DiT as Real-Time Rerenderer (RTR-DiT)
- **arXiv:** 2604.13509 | **Source:** arXiv (Apr 15, 2026)
- **Code:** ❌ none found
- **Project page:** ⚠️ no page listed in abstract
- **Why值得跟:** Streaming video stylization via few-step autoregressive DiT with reference-preserving KV cache update. Distills teacher model into AR model via Self Forcing + Distribution Matching Distillation. Directly about DiT architecture innovation; streaming KV cache may inspire TrACE-Video's decoder architecture.

### 2. MMControl — Unified Multi-Modal Control for Joint Audio-Video Generation
- **arXiv:** 2604.19679 | **Source:** arXiv (Apr 21-22, 2026)
- **Code:** ⚠️ placeholder — GitHub repo initialized (aim-uofa/MMControl) but code is "Coming soon..."
- **Project page:** ✅ valid — https://aim-uofa.github.io/MMControl/
- **Why值得跟:** Dual-stream conditional injection for joint audio-video DiT. Modality-specific guidance scaling at inference. State-of-the-art audio-video generation with fine-grained control. New code coming (watch for release).

### 3. CoInteract — Physically-Consistent HOI Video Synthesis
- **arXiv:** 2604.19636 | **Source:** arXiv (Apr 21, 2026)
- **Code:** ❌ none found
- **Project page:** ✅ valid — https://xinxiaozhe12345.github.io/CoInteract_Project/
- **Why值得跟:** Human-object interaction video with DiT backbone + MoE routing + HOI structure stream. Spatial routing for hands/faces; zero-overhead inference. Relevant for physical consistency in video generation.

### 4. AdaCluster — Adaptive Query-Key Clustering for Sparse Attention in Video Generation
- **arXiv:** 2604.18348 | **Source:** CVPR 2026 poster (Apr 20, 2026)
- **Code:** ❌ none found
- **Project page:** ⚠️ none mentioned in abstract
- **Why值得跟:** Training-free clustering for DiT sparse attention — 1.67-4.31x speedup on CogVideoX-2B, HunyuanVideo, Wan-2.1. Angle-similarity for queries, euclidean for keys. Directly about DiT inference efficiency; CVPR 2026 poster credibility.

---

## Direction 4: LLM Reasoning / VLM Reasoning (KAS PhD方向)

### 1. Thinking with Reasoning Skills: Fewer Tokens, More Accuracy
- **arXiv:** 2604.21764 | **Source:** ACL 2026 Industry Track
- **Code:** ❌ none found
- **Project page:** ❌ none
- **Why值得跟:** ACL 2026 Industry Track — LLM reasoning with fewer tokens but higher accuracy. Dual-process theory for LLMs. Strong NLP venue. Could inspire reasoning-based approaches for VLM.

### 2. MathDuels — Evaluating LLMs as Problem Posers and Solvers
- **arXiv:** 2604.21916 | **Source:** arXiv (Apr 24, 2026)
- **Code:** ❌ none found
- **Project page:** ❌ none
- **Why值得跟:** Self-play benchmark where LLMs both author and solve math problems. Reveals authoring/solving capability decoupling across 19 frontier models. Novel evaluation paradigm for LLM reasoning.

### 3. StructMem — Structured Memory for Long-Horizon Behavior in LLMs
- **arXiv:** 2604.21748 | **Source:** ACL 2026 main conference
- **Code:** ✅ released — https://github.com/zjunlp/LightMem
- **Project page:** ❌ none
- **Why值得跟:** ACL 2026 main — hierarchical structured memory with temporal anchoring and semantic consolidation. Improves multi-hop QA + reduces token usage. 47K GitHub stars in ~2 weeks. Strong code release.

### 4. AEL — Agent Evolving Learning for Open-Ended Environments
- **arXiv:** 2604.21725 | **Source:** arXiv (Apr 23, 2026)
- **Code:** ❌ none found
- **Project page:** ❌ none
- **Why值得跟:** Two-timescale framework — Thompson Sampling bandit for retrieval policy + LLM reflection for causal insight injection. Sharpe ratio 2.13 on sequential portfolio benchmark. Novel self-improving agent framework.

---

## Summary Table

| # | Paper | arXiv ID | Year/Source | Code | Page | Relevance |
|---|-------|----------|-------------|------|------|-----------|
| 1 | DOCO | 2604.21772 | CVPR 2026 | ⚠️ | ⚠️ | TTA/Diffusion/VLM — structural preservation regularizer |
| 2 | Ramen | 2604.21728 | arXiv 2026 | ❌ | ❌ | TTA for VLM — active sample selection |
| 3 | GiVA | 2604.21901 | AISTATS 2026 | ❌ | ❌ | PEFT efficiency — gradient-informed vector adaptation |
| 4 | RTR-DiT | 2604.13509 | arXiv Apr 2026 | ❌ | ⚠️ | Streaming DiT — KV cache, video stylization |
| 5 | MMControl | 2604.19679 | arXiv Apr 2026 | ⚠️ | ✅ | Audio-video DiT — multi-modal control (code coming) |
| 6 | CoInteract | 2604.19636 | arXiv Apr 2026 | ❌ | ✅ | HOI video — DiT + MoE physical consistency |
| 7 | AdaCluster | 2604.18348 | CVPR 2026 | ❌ | ⚠️ | DiT sparse attention — 1.67-4.31x speedup |
| 8 | Thinking w/ Reasoning Skills | 2604.21764 | ACL 2026 Ind | ❌ | ❌ | LLM reasoning efficiency |
| 9 | MathDuels | 2604.21916 | arXiv Apr 2026 | ❌ | ❌ | LLM self-play reasoning evaluation |
| 10 | StructMem | 2604.21748 | ACL 2026 | ✅ | ❌ | LLM long-horizon memory — code released |
| 11 | AEL | 2604.21725 | arXiv Apr 2026 | ❌ | ❌ | Self-improving agent framework |

---

## Top Priorities for KAS

1. **DOCO (2604.21772)** — CVPR 2026 TTA paper; structural preservation regularizer directly relevant to KAS PhD TTA direction + potentially applicable to diffusion decoder adaptation.
2. **StructMem (2604.21748)** — Only ✅ code-released paper with strong venue (ACL 2026); GitHub already popular.
3. **AdaCluster (2604.18348)** — CVPR 2026 poster; DiT inference efficiency is a hot topic; could inspire efficient decoding for TrACE-Video.
4. **Ramen (2604.21728)** — VLM TTA with active sample selection; novel and directly in KAS PhD wheelhouse.
5. **RTR-DiT (2604.13509)** — Streaming DiT architecture; reference-preserving KV cache may inspire TrACE-Video decoder design.
