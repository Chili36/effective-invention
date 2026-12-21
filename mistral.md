# 🔵 Mistral AI — Model Cards

> **Last updated:** 2026-12-21
> **Source:** https://docs.mistral.ai/inference/pricing · https://docs.mistral.ai/models · https://docs.mistral.ai/models/overview · https://docs.mistral.ai/inference/model-lifecycle · https://mistral.ai/pricing/ · https://docs.mistral.ai/models/mistral-large-4-0 · https://mistral.ai/news/mistral-5/ · https://docs.mistral.ai/models/mistral-5-flash · https://docs.mistral.ai/models/mistral-5-nano
> **Scraped / verified:** 2026-12-21 — ✅ Re-fetched the live `docs.mistral.ai/inference/pricing`, `docs.mistral.ai/models/overview`, and `mistral.ai/pricing` pages directly. 🆕 **Mistral 5 Flash and Mistral 5 Nano launched December 17, 2026** — the "NemoChonks," a new open-weight MoE family co-developed with NVIDIA's Nemotron Coalition. Flash ($0.21/$0.60/MTok, 422B/24B active) and Nano ($0.105/$0.30/MTok, 95B/6.7B active) are both 🧪 **Public Preview**, 1M-token context, and now feature at the top of Mistral's "Latest models" and "Generalist models" listings — ahead of Mistral Large 4 and GLM-5.4 in prominence, though Large 4 remains the only GA flagship. Covered externally by TechCrunch as Mistral "taking aim at China's open AI dominance." ✅ **Re-confirmed unchanged for everything else:** Mistral Large 4 ($0.70/$2.10), GLM-5.4 ($1.40/$4.40), GLM 5.3 Flash ($0.15/$0.50), DeepSeek V4.1 Flash 1017 ($0.30/$1.20), Mistral Small 4, Ministral 3, Magistral Small/Medium, and the full deprecated-&-retired table match the Dec 15 refresh exactly, including Codestral's Dec 31, 2026 retirement and Mistral Large 3 / Medium 3.5's Apr 30, 2027 retirement. The unresolved Magistral Small/Medium discrepancy (see below) also persists unchanged.

All prices are **USD per million tokens (MTok)** unless noted. Mistral offers a **free experimentation tier** (rate-limited). API and consumer (Vibe) subscriptions are billed **separately**. Batch API gives a flat **50% discount**; cached input tokens reduce cost by up to 90% where published.

> **Mistral's key differentiators:** Native EU data residency (GDPR by default) with regional endpoint choice (+10% uplift), competitive pricing across tiers, Apache 2.0 / Mistral-licensed open-weight models (the 1T-parameter Large 4, plus the new NVIDIA-codeveloped Mistral 5 Flash/Nano "NemoChonks"), a growing roster of third-party hosted open models (GLM-5.4, GLM 5.3, GLM 5.3 Flash, DeepSeek V4.1 Flash), and a 50% batch-processing discount.

---

## ✅ Active / Recommended Models

### 🆕 Mistral 5 Flash *(Preview — Launched December 17, 2026, with NVIDIA)*

> Open-weight MoE model co-developed with NVIDIA's Nemotron Coalition on the DSX AI Factory platform, pretrained jointly by Mistral and Nemotron teams. Part of the "NemoChonks" — Mistral's new Mistral 5 family, pitched as the best open models ever released pound-for-pound. Balances frontier intelligence, speed, and cost for agentic and coding workloads; Mistral says it rivals DeepSeek/GLM/Qwen's latest models at a fraction of their size.

| Field | Value |
|---|---|
| **Provider** | Mistral AI (with NVIDIA / Nemotron Coalition) |
| **Model ID** | `mistral-5-flash` (v5.0) |
| **Status** | 🧪 **Public Preview** — released December 17, 2026 |
| **Input price** | $0.21 / MTok |
| **Cached input price** | $0.025 / MTok |
| **Output price** | $0.60 / MTok |
| **Context window** | 1,000,000 tokens |
| **Max output** | 256,000 tokens |
| **Parameters** | 422.1B total, 24.1B active (MoE) + vision encoder |
| **License** | Mistral Ecosystem Open-Weight License 5 (MEOW-5 — modified MIT; free to use unless hosting the model commercially at scale) |
| **Weights** | [huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview) |
| **Tools** | Chat completions, function calling, structured outputs, agents & conversations, built-in connectors, prefix, batching |
| **Notable** | Scores 40.4 on the Artificial Analysis Intelligence Index among open-weight models; Mistral cites leading open-weight cyberdefense refusal rates; available today on the Mistral platform, OpenRouter, and Mistral Vibe (paid tiers) |

### 🆕 Mistral 5 Nano *(Preview — Launched December 17, 2026, with NVIDIA)*

> Compact sibling of Mistral 5 Flash, built for high-volume, latency- and cost-sensitive reasoning and agentic tasks. Mistral says it outperforms Mistral Large 4 while running over 15× faster and fits on a single NVIDIA Hopper GPU.

| Field | Value |
|---|---|
| **Provider** | Mistral AI (with NVIDIA / Nemotron Coalition) |
| **Model ID** | `mistral-5-nano` (v5.0) |
| **Status** | 🧪 **Public Preview** — released December 17, 2026 |
| **Input price** | $0.105 / MTok |
| **Cached input price** | $0.0125 / MTok |
| **Output price** | $0.30 / MTok |
| **Context window** | 1,000,000 tokens |
| **Max output** | 256,000 tokens |
| **Parameters** | 95.2B total, 6.7B active (MoE) + vision encoder |
| **License** | Mistral Ecosystem Open-Weight License 5 (MEOW-5 — modified MIT) |
| **Weights** | [huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) |
| **Tools** | Chat completions, function calling, structured outputs, agents & conversations, built-in connectors, prefix, batching |
| **Notable** | Highest malicious-task refusal rate of any frontier open-weight model per Mistral's internal + third-party (CyberSecEval 4, StrongREJECT, JailbreakBench) testing |

---

### 🆕 Mistral Large 4 *("ML4" — Generally Available since November 5, 2026)*

> Mistral's flagship open-weight hybrid instruct-and-reasoning MoE, now fully GA. State-of-the-art among open-weight models on cybersecurity, finance, and manufacturing per Mistral, natively fluent in 160+ languages. Replaces both Mistral Large 3 and Mistral Medium 3.5.

| Field | Value |
|---|---|
| **Provider** | Mistral AI |
| **Model ID** | `mistral-large-4-0` (v26.10) · aliases `mistral-large`, `mistral-large-latest` |
| **Status** | ✅ **GA** — released November 5, 2026 (public preview opened Oct 6; open weights live on Hugging Face since Oct 29, 2026) |
| **Input price** | $0.70 / MTok *(down from the October promotional $0.68/list $1.36 — now the single settled GA price)* |
| **Cached input price** | $0.07 / MTok *(0.1× multiplier)* |
| **Output price** | $2.10 / MTok |
| **Context window** | 1,000,000 tokens |
| **Parameters** | 1 trillion total, 52B active (granular MoE) + vision encoder |
| **License** | Mistral Ecosystem Open-Weight License (MEOW) — free to download and self-host; commercial API resale requires a separate license |
| **Weights** | [huggingface.co/mistralai/Mistral-Large-4-1T-A52B](https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B) |
| **Tools** | Structured outputs, function calling, document Q&A, prefix, chat completions, batching, agents & conversations, built-in connectors |
| **Migration target for** | Mistral Large 3 and Mistral Medium 3.5 (both deprecated Oct 31, 2026 → retire Apr 30, 2027) |

---

### 🆕 Z.ai GLM-5.4 *(Third-Party — New Flagship, Loop Transformer Architecture)*

| Field | Value |
|---|---|
| **Provider** | Z.ai (hosted by Mistral) |
| **Model ID** | `zai-glm-5-4` |
| **Status** | ✅ GA — third-party; succeeds GLM 5.3 as Z.ai's flagship on Mistral's platform |
| **Input price** | $1.40 / MTok |
| **Cached input price** | $0.14 / MTok |
| **Output price** | $4.40 / MTok |
| **Context window** | 1,000,000 tokens |
| **Notable** | First model on Z.ai's "Loop Transformer" architecture — adds reasoning depth without adding parameters; multimodal (accepts images, e.g. UI screenshots and architecture diagrams) |

### 🆕 Z.ai GLM 5.3 Flash *(Third-Party — Fast/Cheap Variant)*

| Field | Value |
|---|---|
| **Model ID** | `zai-glm-5-3-flash` |
| **Pricing** | $0.15 input / $0.50 output per MTok · $0.03/MTok cached |

### Z.ai GLM 5.3 *(🔄 Replaced by GLM-5.4 — still active)*

| Field | Value |
|---|---|
| **Model ID** | `zai-glm-5-3` |
| **Pricing** | $1.40 input / $4.40 output per MTok · $0.14/MTok cached |
| **Status** | ✅ Active — 🔄 Replaced by GLM-5.4 as Z.ai's flagship on Mistral |

### 🆕 DeepSeek V4.1 Flash 1017 *(Third-Party — New Provider on Mistral's Platform)*

> DeepSeek becomes the second non-Z.ai third-party model family hosted on Mistral's platform.

| Field | Value |
|---|---|
| **Provider** | DeepSeek (hosted by Mistral) |
| **Model ID** | `deepseek-v4-1-flash-1017` |
| **Pricing** | $0.30 input / $1.20 output per MTok · $0.007/MTok cached |
| **Modalities** | Text and image input |

---

### Mistral Small 4 *(✅ Confirmed unchanged)*

| Field | Value |
|---|---|
| **Model ID** | `mistral-small-4-0-26-03` |
| **Input price** | $0.15 / MTok |
| **Output price** | $0.60 / MTok |
| **Cached input** | Not shown on the live pricing page as of this scrape *(previously published at $0.015/MTok)* |
| **Status** | ✅ Active |

### Ministral 3 *(14B / 8B / 3B — unchanged)*

| Model | Input | Output |
|---|---|---|
| Ministral 3 (14B) | $0.20 | $0.20 |
| Ministral 3 (8B) | $0.15 | $0.15 |
| Ministral 3 (3B) | $0.10 | $0.10 |

### Mistral 7B *(Open-weight, hosted pricing)*

$0.25 input / $0.25 output per MTok.

### 🆕 Magistral Small / Magistral Medium *(GA, relaunched — unversioned; see discrepancy note above)*

| Model | Model ID | Input | Output |
|---|---|---|---|
| Magistral Small | `magistral-small` | $0.50 | $1.50 |
| Magistral Medium | `magistral-medium` | $2.00 | $5.00 |

> Both pages are marked "Premier / GA" on Mistral's site, described as "thinking models excelling in domain-specific, transparent, and multilingual reasoning" — identical description to the retired 1.x Magistral models. No version number is shown on either page (unlike other current models, which show e.g. "v26.10"). **Flagged for re-verification next refresh.**

### Codestral *(⚠️ Now DEPRECATED — notice November 30, 2026)*

| Field | Value |
|---|---|
| **Model ID** | `codestral-2508` / `codestral-latest` |
| **Status** | ⚠️ Deprecated Nov 30, 2026 — **retires December 31, 2026** |
| **Last known pricing** | Unchanged from prior refreshes (see Legacy section for historical pricing) |
| **Replacement** | **None listed** on Mistral's official deprecated/retired table |

### Leanstral 1.5 *(✅ RETIRED September 30, 2026, as scheduled)*

Confirmed retired per the official deprecated/retired table — no replacement listed.

### Voxtral "3" family *(🆕 New generation — replaces 26.02/26.03 Voxtral models)*

| Model | Model ID | Pricing |
|---|---|---|
| 🆕 Voxtral Mini Transcribe 3 | `voxtral-mini-transcribe-3-0` | $0.0035 / minute |
| 🆕 Voxtral Mini Transcribe Realtime 3 | `voxtral-mini-transcribe-realtime-3-0` | $0.008 / minute |
| 🆕 Voxtral Small Transcribe 3 | `voxtral-small-transcribe-3-0` | $0.004 / minute |
| 🆕 Voxtral Mini TTS 3 | `voxtral-mini-tts-3-0` | $13 / M characters |
| Voxtral Small *(unchanged)* | `voxtral-small-25-07` | $0.004 / minute input · $0.30 / MTok output |

### OCR Models *(both tiers confirmed active — correcting prior mis-classification)*

| Model | Model ID | Pricing | Status |
|---|---|---|---|
| OCR 4.1 *(flagship)* | `ocr-4-1` | $4.00 / 1,000 pages | ✅ Active |
| OCR 3 | `ocr-3-25-12` (v25.12) | $2.00 / 1,000 pages · $3.00 / 1,000 annotated pages | ✅ Active (GA) — budget tier, **not legacy as previously tracked** |

### Embedding Models *(unchanged)*

| Model | Pricing |
|---|---|
| Codestral Embed | $0.15 / MTok |
| Mistral Embed | $0.10 / MTok |

### 🆕 Clipstral / Mistral Multimodal Embed *(New — Open-Weight Cross-Modal Embedding)*

| Field | Value |
|---|---|
| **Model ID** | Mistral Multimodal Embed ("Clipstral"), v1.0 |
| **License** | Apache 2.0 — open weights on Hugging Face |
| **Parameters** | 1.24B |
| **Pricing** | Not listed on the API pricing page as of this scrape (open-weight; self-host or check Studio for hosted pricing) |
| **Notable** | Embeds images, video, and multilingual text into a shared 1,024-dim space; preserves aspect ratio; variable-resolution input; no fixed text context limit |

### 🆕 Timestral 1.0 *(New — Time-Series Forecasting, Self-Hosted Only)*

| Model | Deploy |
|---|---|
| Timestral 1.0 (209M / 123M / 28M / 5M) | Self-hosted only — not API-metered |

State-of-the-art probabilistic forecasts with covariate support; runs on CPU.

### Mistral Moderation 2 *(Free — unchanged)*

$0.00 — content classifier.

---

## ⚠️ Legacy / Deprecated / Retired Models

> **DEPRECATED** = still accessible until the retirement date. **RETIRED** = no longer served as itself; requests fail or route to a replacement and are billed at the replacement's price.

### ⚠️ DEPRECATED — Mistral Large 3 *(retires April 30, 2027)*

| Field | Value |
|---|---|
| **Model ID** | `mistral-large-2512` (v25.12) |
| **Deprecated** | October 31, 2026 |
| **Replacement** | **Mistral Large 4** |

### ⚠️ DEPRECATED — Mistral Medium 3.5 *(retires April 30, 2027)*

| Field | Value |
|---|---|
| **Model ID** | `mistral-medium-3-5` / `mistral-medium-latest` (v26.04) |
| **Deprecated** | October 31, 2026 |
| **Replacement** | **Mistral Large 4** *(Medium tier folded into Large 4)* |

### ⚠️ DEPRECATED — Codestral *(retires December 31, 2026)*

| Field | Value |
|---|---|
| **Model ID** | `codestral-2508` / `codestral-latest` (v25.08) |
| **Deprecated** | November 30, 2026 |
| **Replacement** | None listed |

### ⚠️ DEPRECATED — Voxtral 26.02 / 26.03 family *(retires April 30, 2027)*

| Model | Model ID | Replacement |
|---|---|---|
| Voxtral Mini Transcribe 2 | `voxtral-mini-2602` | Voxtral Mini Transcribe 3 |
| Voxtral Mini Transcribe Realtime | `voxtral-mini-transcribe-realtime-2602` | Voxtral Mini Transcribe Realtime 3 |
| Voxtral TTS | `voxtral-mini-tts-2603` | Voxtral Mini TTS 3 |

### ✅ RETIRED — OCR 4.0 *(Sept 30, 2026)* → OCR 4.1

### ✅ RETIRED — Z.ai GLM 5.2 *(Oct 31, 2026 — date now passed)* → GLM 5.3

| Field | Value |
|---|---|
| **Model ID** | `zai-glm-5-2` / `glm-5-2` |
| **Status** | ✅ Confirmed retired — deprecated Sept 29, 2026, retirement date (Oct 31, 2026) has passed |

### ⚠️ RETIRED — Mistral NeMo 12B *(July 31, 2026)* → Ministral 3 (8B)

### ⚠️ RETIRED — Mistral Medium 3 / Medium 3.1 *(August 31, 2026)* → Mistral Medium 3.5 *(itself now deprecated → Large 4)*

### ⚠️ RETIRED — Magistral Medium 1.0 / 1.1 / 1.2, Devstral 2 *(July 31, 2026)* → Mistral Medium 3.5 *(itself now deprecated → Large 4)*; see relaunched "Magistral Medium" above (unverified)

### ⚠️ RETIRED — Magistral Small 1.0 / 1.1 / 1.2, Devstral Small 2, Mistral Small 3.2 *(July 31, 2026)* → Mistral Small 4; see relaunched "Magistral Small" above (unverified)

### ⚠️ RETIRED — Leanstral v26.03 *(June 30, 2026)* → Leanstral 1.5 *(itself retired Sept 30, 2026)*

### ⚠️ RETIRED — Mixtral 8×22B, Mixtral 8×7B

Confirmed in Mistral's official deprecated/retired table from prior refreshes; no current replacement actively promoted.

### ⚠️ LEGACY — Pixtral Large

Superseded by current-generation multimodal support built into Mistral Large 4 / Small 4 / Ministral 3 per Mistral's own description of the current lineup.

### ⚠️ LEGACY — Older Generations

Mistral Large 1.0/2.0/2.1, Mistral Medium 1.0, Mistral 7B 0.1/0.2/0.3, Codestral 24.05, Codestral Mamba 7B, Ministral 3B/8B (24.10) — all superseded by current-generation models; last-known pricing not re-verified this refresh.

---

## 💡 Cost Optimization Notes

| Feature | Savings |
|---|---|
| **🆕 Mistral Large 4 is now GA at its settled price** | $0.70/$2.10 per MTok — roughly half the October promotional/list spread; open weights downloadable (MEOW license) |
| **🆕 Large 4 replaces both Large 3 and Medium 3.5** | Consolidates two deprecated tiers into one model — migrate before April 30, 2027 |
| **🆕 GLM-5.4 and GLM 5.3 Flash give two new third-party price points** | $1.40/$4.40 (flagship) and $0.15/$0.50 (fast/cheap) |
| **🆕 DeepSeek now hosted on Mistral** | DeepSeek V4.1 Flash 1017 at $0.30/$1.20 per MTok — Mistral's first non-Z.ai third-party model |
| **Batch API** | 50% off input + output on all metered models |
| **⚠️ Codestral deprecated with no replacement listed** | Retires Dec 31, 2026 — migrate to Mistral Large 4 or Devstral alternatives proactively |
| **OCR budget tier confirmed active** | OCR 3 at $2/1,000 pages vs. OCR 4.1's $4/1,000 pages — correcting this tracker's prior "legacy" mis-classification |
| **Regional inference (EU/global choice)** | +10% uplift for regional data-processing endpoints on supported models |

---

*Sources last verified: December 15, 2026 against `docs.mistral.ai/inference/pricing`, `docs.mistral.ai/models/overview`, and `mistral.ai/pricing`. **This refresh:** No changes — re-confirmed every generalist, OCR, audio, embedding, and specialist model price, plus the full deprecated-&-retired table, byte-for-byte against the Dec 7, 2026 refresh. The Magistral Small/Medium GA-vs-retired discrepancy remains unresolved: the official pricing and models pages still list both as GA, unversioned entries at unchanged prices, with no new official announcement found explaining the relaunch. Confirmed no new Mistral API model launches since Dec 7 — recent Mistral news (Series D funding, Le Chonk open-weight release, Firefox partnership, NVIDIA collaboration) is non-pricing and does not add to the tracked API lineup.*

*Previous verification: December 3, 2026. Mistral Large 4 confirmed GA (Nov 5, 2026) at its settled $0.70/$2.10 price; Mistral Large 3 and Medium 3.5 newly deprecated (Oct 31, 2026 notice, retire Apr 30, 2027, both replaced by Large 4); Codestral newly deprecated (Nov 30, 2026 notice, retires Dec 31, 2026, no replacement listed); GLM 5.2 retirement date has now passed (confirmed retired). Added three new third-party/first-party models: GLM-5.4, GLM 5.3 Flash, and DeepSeek V4.1 Flash 1017. Added the new Voxtral "3" generation (Mini Transcribe 3, Mini Transcribe Realtime 3, Small Transcribe 3, Mini TTS 3), deprecating their 26.02/26.03 predecessors. Added Clipstral (Mistral Multimodal Embed) and the Timestral 1.0 self-hosted forecasting family. Corrected OCR 3's status from "legacy" to confirmed-active budget tier. Flagged an unresolved discrepancy: Mistral's site currently shows GA, unversioned "Magistral Small"/"Magistral Medium" pricing, while a third-party survey reports the Magistral line as fully retired — needs re-confirmation next refresh.*
