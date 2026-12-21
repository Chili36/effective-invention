# 🤖 LLM Pricing Tracker

Up-to-date pricing and specifications for large language models from **Anthropic**, **OpenAI**, **Google Gemini**, **Mistral AI**, and top **OpenRouter picks**.

> **Last updated:** 2026-12-21 (refresh #44)
> **Sources:** Official provider pricing pages — scraped/verified on date above.
> ✅ **Refresh #44:** Re-verified Anthropic, OpenAI, and Mistral against their live pricing/model pages. **No pricing or lineup changes** for Anthropic since refresh #43 (Dec 15) — every active/legacy price and deprecation date matches exactly; Anthropic's Dec 18 "Expanding our safeguards on AI research" post confirms a next Opus model is coming but gives no name, date, or price. 🆕 **OpenAI:** GPT-Live-1.2 launched **December 18, 2026**, adding native full-duplex live-video understanding; now the default voice model for ChatGPT/Codex/dots at $0.05/min active audio, $0.07/min active audio+video, $0.02/min standby. GPT-Live-1.1 remains active (🔄 replaced as default). All other OpenAI pricing unchanged. 🆕 **Mistral:** Mistral 5 Flash ($0.21/$0.60/MTok) and Mistral 5 Nano ($0.105/$0.30/MTok) — the "NemoChonks" — launched **December 17, 2026** in Public Preview, co-developed with NVIDIA's Nemotron Coalition; both feature at the top of Mistral's model listings. Mistral Large 4 remains the only GA flagship; all other Mistral pricing unchanged.
> ✅ **Refresh #43 (2026-12-15):** Re-verified Anthropic, OpenAI, and Mistral against their live pricing/model pages. **No pricing or lineup changes** for Anthropic or Mistral since refresh #42 (Dec 7) — every active/legacy price and deprecation date matches exactly. 🆕 **OpenAI:** GPT-6.3 Astra launched **December 11, 2026**, OpenAI's new flagship, replacing GPT-6.2 Astra in the model catalog's highlighted lineup about a month after GPT-6.2 Astra's "lukewarm reception" (per OpenAI/CNBC). Same $8/$40 per MTok price; adds native audio+video understanding and a persistent reasoning mode (works up to 24h on one task). Supports Fast mode but not Ultrafast. GPT-6.2 Astra remains fully active and priced. Also confirmed: the `gpt-5`/`gpt-5-mini`/`gpt-5-nano`/`gpt-5-pro`/`o3`/`o3-pro` family's December 11, 2026 shutdown date has now passed (requests fail) and OpenAI's self-serve fine-tuning cutoff was reached today (Dec 15, 2026).
> ✅ **Refresh #42 (2026-12-07):** Re-verified Anthropic, OpenAI, and Mistral against their live pricing/model pages. **No pricing or lineup changes** for Anthropic or Mistral since refresh #41 (Dec 3) — every active/legacy price and deprecation date matches exactly. 🆕 **OpenAI:** one newly-published feature-level deprecation — GPT-5.2, GPT-5.4, and GPT-5.4 mini running **EU data residency with `service_tier: fast`/`priority`** are deprecated (notice Nov 18, 2026), shutting down **January 11, 2027**; this is a narrow endpoint-configuration change, not a model-wide shutdown, and doesn't affect global pricing. All other OpenAI pricing (GPT-6.2 Astra/Sol, GPT-6.1 Terra, GPT-6 Luna/Cyber/Rosalind, Images 2.6, Realtime 2.1) is unchanged.
> ✅ **Refresh #41 (2026-12-03):** Re-verified Anthropic, OpenAI, and Mistral against their live pricing/model pages (first refresh since Oct 12). 🆕 **Anthropic:** Claude Fable 5.2 / Mythos 5.2 launched (Nov 9) at $8/$40, replacing Fable 5.1/Mythos 5.1; Claude Sonnet 4.5 is now RETIRED (Nov 30 date passed); Claude Opus 4.5 newly deprecated (retires Jan 22, 2027). 🆕 **OpenAI:** GPT-6.2 Astra/Sol launched (Nov 17) plus GPT-6.1 Terra, replacing GPT-6 Astra/6.1 Sol/5.6 Terra; GPT-6 Cyber and GPT-6 Rosalind are now live; GPT-4o/4o mini/4.1/4.1 mini newly deprecated (shut down Jan 14, 2027); `gpt-5`/`o3`/`o3-pro` family shuts down Dec 11, 2026 (8 days away). 🆕 **Mistral:** Large 4 is now GA ($0.70/$2.10); Large 3 and Medium 3.5 newly deprecated → Large 4; Codestral newly deprecated with no replacement listed; GLM-5.4 and DeepSeek V4.1 Flash added to the platform.

---


## 📋 Quick-Reference Index — Active Models

### 🟠 Tier 1 — Anthropic Claude

| Model | Input ($/MTok) | Output ($/MTok) | Context Window | Max Output | Availability |
|---|---|---|---|---|---|
| 🆕 **Claude Fable 5.2** *(New Flagship — Released Nov 9, 2026)* | $8.00 | $40.00 | **1M tokens** | 128k | Claude API, Bedrock, Google Cloud, MS Foundry, Claude Platform on AWS |
| 🔒 **Claude Mythos 5.2** *(Trusted Access — Nov 9, 2026)* | $8.00 | $40.00 | **1M tokens** | 128k | CVP / LSVP trusted-access programs |
| **Claude Opus 5.5** *(Recommended default — Sept 22, 2026)* | $4.00 | $20.00 | **1M tokens** | 128k | Claude API, Claude.ai, Claude Code, AWS, Google Cloud, Azure |
| **Claude Sonnet 5.5** *(Sept 28, 2026 — Best Speed/Intelligence Combo)* | $2.00 | $10.00 | **1M tokens** | 128k | Claude API, Claude.ai, Claude Code, Claude Cowork, AWS, Google Cloud, MS Foundry |
| **Claude Fable 5.1** *(🔄 replaced by Fable 5.2 — still active)* | $10.00 | $50.00 | **1M tokens** | 128k | Claude API, Claude.ai, Claude Code, Claude Cowork, AWS, Google Cloud, Azure |
| 🔒 **Claude Mythos 5.1** *(🔄 replaced by Mythos 5.2 — still active)* | $10.00 | $50.00 | **1M tokens** | 128k | CVP / LSVP trusted-access programs |
| **Claude Opus 5** *(🔄 replaced by Opus 5.5 — still active)* | $5.00 | $25.00 | **1M tokens** | 128k sync / 300k Batch | API, AWS Bedrock, Claude Platform on AWS, Google Cloud, MS Foundry |
| **Claude Opus 4.8** *(🔄 replaced by Opus 5 — still active)* | $5.00 | $25.00 | **1M tokens** | 128k sync / 300k Batch | API, AWS Bedrock (Messages API), Vertex AI, MS Foundry (200k ctx) |
| **Claude Sonnet 5** *(🔄 replaced by Sonnet 5.5 — still active)* | $2.00 | $10.00 | **1M tokens** | 128k sync / 300k Batch | API, Claude.ai, Claude Code, AWS Bedrock, Google Cloud, MS Foundry |
| **Claude Sonnet 4.6** *(🔄 replaced by Sonnet 5 as default)* | $3.00 | $15.00 | **1M tokens** | 64k sync / 300k Batch | API, AWS Bedrock, Vertex AI, MS Foundry |
| **Claude Haiku 5.5** *(Oct 7, 2026 — Fastest/Cheapest Small Model)* | $0.10 / $0.50* | $0.50 / $2.50* | **1M tokens** | 128k | Claude API, AWS Bedrock, Google Cloud, MS Foundry, Claude Platform on AWS |
| **Claude Haiku 4.5** *(🔄 replaced by Haiku 5.5 — still active)* | $1.00 | $5.00 | 200K tokens | 64k | API, AWS Bedrock (all regions), Vertex AI, MS Foundry |

> 💡 Batch API: 50% off · Prompt caching: up to 90% off (up to **97.5% off** cache reads on Fable 5.2/Mythos 5.2 and Fable 5.1/Mythos 5.1, **95% off** on Opus 5.5 and Sonnet 5.5; Haiku 5.5 cache reads at $0.01/$0.05 per MTok)
> *Claude Haiku 5.5 tiered pricing: first figure for prompts ≤100,000 tokens, second figure for prompts >100,000 tokens.
> 🆕 **November 9, 2026 — Claude Fable 5.2 and Mythos 5.2 launched**, Anthropic's new flagship pair for "demanding reasoning and long-horizon agentic work." $8.00/$40.00 per MTok — 20% cheaper than Fable 5.1's $10/$50, same 0.025× cache-read multiplier at a lower absolute price ($0.20/MTok). Fable 5.1/Mythos 5.1 are now 🔄 REPLACED (still active).
> 🆕 **November 23, 2026 — Claude Opus 4.5 deprecated**, tentative retirement **January 22, 2027**; migrate to Opus 5.5.
> ✅ **November 30, 2026 — Claude Sonnet 4.5 RETIRED** on Anthropic-operated platforms (still deprecated-but-available on Amazon Bedrock `bedrock-runtime`); migrate to Sonnet 5.5.
> 🆕 **October 7, 2026 — Claude Haiku 5.5 launched**, Anthropic's fastest, cheapest, and most capable small model yet. Tiered pricing: $0.10/$0.50 per MTok for prompts ≤100K tokens, $0.50/$2.50 beyond that. Haiku 4.5 is now 🔄 REPLACED (still active).
> 🆕 **September 28, 2026 — Claude Sonnet 5.5 launched**, the second model in the "Claude 5.5" family. Same $2/$10 price as Sonnet 5, but runs 30%+ faster. Sonnet 5 is now 🔄 REPLACED (still active).
> 🆕 **September 22, 2026 — Claude Opus 5.5 launched**, replacing Claude Opus 5 as Anthropic's leading model at **$4.00/$20.00** per MTok (20% cheaper).

---

### 🟢 Tier 1 — OpenAI (Proprietary)

| Model | Input ($/MTok) | Cached Input ($/MTok) | Output ($/MTok) | Context Window | Availability |
|---|---|---|---|---|---|
| 🆕 **GPT-6.3 Astra** *(New Flagship — Released Dec 11, 2026)* | $8.00 / $16.00* | $0.40 / $0.80* | $40.00 / $60.00* | **1.05M tokens** | ChatGPT Plus/Pro/Business, Codex, GitHub Copilot, API |
| **GPT-6.2 Astra** *(🔄 replaced by GPT-6.3 Astra — still active)* | $8.00 / $16.00* | $0.40 / $0.80* | $40.00 / $60.00* | **1.05M tokens** | ChatGPT Work/Codex, API, Azure/Foundry, AWS Bedrock |
| **GPT-6.2 Sol** *(✅ confirmed unchanged — replaces GPT-6.1 Sol)* | $2.00 / $4.00* | $0.10 / $0.20* | $10.00 / $15.00* | **1.05M tokens** | ChatGPT Work, Codex, API |
| **GPT-6.1 Terra** *(✅ confirmed unchanged — 50% cheaper than GPT-5.6 Terra)* | $1.00 | $0.05 | $5.00 | **1.05M tokens** | API |
| **GPT-6 Astra** *(🔄 replaced by GPT-6.2/6.3 Astra — still active)* | $10.00 / $20.00* | $1.00 / $2.00* | $50.00 / $75.00* | **1.05M tokens** | ChatGPT, API, Azure/Foundry, AWS Bedrock |
| **GPT-6.1 Sol** *(🔄 replaced by GPT-6.2 Sol — still active)* | $2.00 / $4.00* | $0.10 / $0.20* | $10.00 / $15.00* | **1.05M tokens** | ChatGPT Work, Codex, API, GitHub Copilot |
| **GPT-6 Luna** *(✅ confirmed unchanged)* | $0.10 / $0.20* | $0.01 / $0.02* | $0.50 / $0.75* | **1.05M tokens** | ChatGPT Work/Codex/Free-Go desktop, API |
| **GPT-6 Cyber** *(✅ confirmed unchanged — supersedes GPT-5.6 Cyber)* | $20.00 | $2.00 | $100.00 | ~1.05M tokens | Vetted access (Daybreak) |
| **GPT-6 Rosalind** *(✅ confirmed unchanged — Life Sciences)* | $10.00 | $1.00 | $50.00 | — | Trusted-access program only |
| ⚠️ **GPT-4o / GPT-4o mini / GPT-4.1 / GPT-4.1 mini** *(deprecated — shuts down Jan 14, 2027)* | $2.00–$2.50 | $0.10–$0.50 | $0.60–$8.00 | up to 1.04M tokens | API (migrate to GPT-6 Luna) |
| ❌ o3 / o3-pro / gpt-5 family *(SHUT DOWN Dec 11, 2026)* | $2.00 / $20.00 | $0.50 / — | $8.00 / $80.00 | 200K tokens | API — requests now fail, migrate immediately |

> 🆕 **December 11, 2026 — GPT-6.3 Astra launched**, OpenAI's new flagship, replacing GPT-6.2 Astra in the model catalog about a month after GPT-6.2 Astra's "lukewarm reception." Same $8/$40 price as GPT-6.2 Astra; adds native audio+video understanding and a persistent reasoning mode (works up to 24h on one task in Codex/Responses API). Supports Fast mode but **not** Ultrafast. GPT-6.2 Astra remains fully active and priced (including Ultrafast), just no longer the headline flagship.
> ⚠️ **GPT-5.6 Terra, GPT-5.6 Sol, GPT-5.6 Luna, and GPT-5.6 Cyber no longer appear on OpenAI's live pricing/model pages** — superseded by GPT-6.1 Terra, GPT-6.2 Sol, GPT-6 Luna, and GPT-6 Cyber respectively. No formal deprecation notice published for them yet; treat as superseded.
> ⚠️ **GPT-4o, GPT-4o mini, GPT-4.1, and GPT-4.1 mini are deprecated** (notice Oct 14, 2026) — shut down **January 14, 2027** → migrate to `gpt-6-luna`.
> ❌ **`gpt-5`, `gpt-5-mini`, `gpt-5-nano`, `gpt-5-pro`, `o3`, `o3-pro` officially shut down December 11, 2026** — the date has passed; requests now fail → `gpt-6.2-sol` / `gpt-6.1-terra` / `gpt-6-luna`.
> 🆕 **GPT-Image-2.6 Sunburst/Flare launched** (~Nov 2026, same price as 2.5); **GPT-Image-2 now deprecated** (shuts down Feb 10, 2027).
> 💡 Batch API: 50% off all models · Cached inputs: 90–95% off · Regional processing: +10% uplift
> *GPT-6.x long-context pricing (>~272K tokens): standard × 2 input / × 1.5 output
> 🆕 **GPT-Live-1.2 launched December 18, 2026** — new default voice model for ChatGPT/Codex/dots, adding native full-duplex live-video understanding on top of GPT-Live-1.1's audio. $0.05/min active audio, $0.07/min active audio+video, $0.02/min standby. GPT-Live-1.1 remains active (🔄 replaced as default, no formal deprecation notice yet).
> 🔧 **Tools pricing confirmed unchanged:** Web Search $10/1K calls · Computer Use (`computer-use-preview`) $1.50/$6.00 · Containers $0.03–$1.92 per 20-min session · File Search $0.10/GB-day + $2.50/1K calls · Agents API no extra fee · Decisions API $0.10/MTok input only.
> ✅ Re-verified December 21, 2026 against the live `developers.openai.com/api/docs/pricing`, `/api/docs/models`, `/api/docs/models/all`, and `/api/docs/deprecations` — see openai.md for the complete deprecation list, including the Dec 15, 2026 fine-tuning cutoff and newly-published Feb/Jun 2027 shutdown waves.

**Multimodal / Specialized:**

| Model | Pricing |
|---|---|
| 🆕 GPT-Live-1.2 | **New default voice model (Dec 18, 2026)** — $0.05/min active audio, $0.07/min active audio+video, $0.02/min standby — backend model/tools billed separately. Adds live-video understanding + `speech_eagerness` param |
| GPT-Live-1.1 *(🔄 replaced by GPT-Live-1.2 — still active)* | $0.05/min active, $0.02/min standby — backend model/tools billed separately |
| ⚠️ GPT-Live-1 | Deprecated (notice Dec 1, 2026) — shuts down Jun 1, 2027 → GPT-Live-1.1 |
| gpt-realtime-2.1 | Audio $32/$64 · Text $4/$24 · Image $5 input/$0.50 cached (per MTok) |
| gpt-realtime-2.1-mini | Audio $10/$20 · Text $0.60/$2.40 · Image $0.80 input/$0.08 cached (per MTok) |
| ⚠️ gpt-realtime-2 | Deprecated (notice Dec 1, 2026) — shuts down Jun 1, 2027 → gpt-realtime-2.1 |
| gpt-realtime-translate | $0.034 / minute |
| gpt-realtime-whisper | $0.017 / minute |
| gpt-live-transcribe | $0.017 / minute |
| gpt-transcribe | $0.0045 / minute |
| ⚠️ gpt-4o-transcribe / gpt-4o-mini-transcribe / whisper-1 | DEPRECATED Aug 26, 2026 — shut down Feb 26, 2027 → gpt-live-transcribe or gpt-transcribe |
| 🆕 gpt-image-2.6-sunburst / gpt-image-2.6-flare | **New flagship image models** (Images 2.6, ~Nov 2026) — same pricing as 2.5: Image $8 input/$2 cached/$30 output · Text $5 input/$1.25 cached (per MTok) |
| ⚠️ gpt-image-2 | **Newly deprecated** (notice Nov 10, 2026) — shuts down Feb 10, 2027 → gpt-image-2.6-sunburst/flare |
| ⚠️ gpt-image-1.5 / gpt-image-1-mini / chatgpt-image-latest | Shut down Dec 1, 2026 (passed) → gpt-image-2.6-sunburst/flare |
| ⚠️ tts-1 / tts-1-hd / old gpt-4o-mini-tts snapshots | DEPRECATED Oct 1, 2026 — shuts down **Jan 6, 2027** → gpt-realtime-2.1-mini |
| ⚠️ **sora-2 / sora-2-pro / Videos API** | **SHUT DOWN September 24, 2026 — no replacement listed** |
| o3-deep-research | $5.00 input / $20.00 output per MTok |
| o4-mini-deep-research | $1.00 input / $4.00 output per MTok |
| **computer-use-preview** | $1.50 input / $6.00 output per MTok |
| ⚠️ **gpt-rosalind-research / gpt-rosalind-discovery** | Superseded by **GPT-6 Rosalind** ($10/$1/$50 per MTok) — see Tier 1 OpenAI table above |

---

### 🔵 Tier 1 — Google Gemini

| Model | Input ($/MTok) | Output ($/MTok) | Context Window | Notes |
|---|---|---|---|---|
| **Gemini 3.5 Flash** *(Flagship — May 19, 2026)* | $1.50 | $9.00 | **1M tokens** | GA Stable; thinking supported |
| **Gemini 3.1 Pro Preview** | $2.00 / $4.00* | $12.00 / $18.00* | **1M tokens** | *Tiered at >200K; Preview |
| **Gemini 3.1 Flash-Lite** *(Stable GA)* | $0.25 | $1.50 | **1M tokens** | GA Stable (May 2026) |
| **Gemini 2.5 Pro** | $1.25 / $2.50* | $10.00 / $15.00* | **1M tokens** | *Tiered at >200K; GA |
| **Gemini 2.5 Flash** | $0.30 | $2.50 | **1M tokens** | GA; optional thinking mode |
| **Gemini 2.5 Flash-Lite** | $0.10 | $0.40 | **1M tokens** | GA; cheapest Gemini |
| ~~Gemini 2.0 Flash~~ ⚠️ | $0.10 | $0.40 | 1M tokens | ⚠️ **DEPRECATED — Shutdown June 1, 2026** |

> 💡 Batch API: 50% off · Context caching: 90% off repeated prefixes · Free tier via AI Studio
> ℹ️ Gemini pricing not re-verified in this update cycle (out of scope for this refresh — see `gemini.md` for last confirmed figures).

---

### 🟡 Tier 1 — Mistral AI

| Model | Input ($/MTok) | Cached Input ($/MTok) | Output ($/MTok) | Context Window | Availability |
|---|---|---|---|---|---|
| 🆕 **Mistral 5 Flash** *(Preview — "NemoChonk," with NVIDIA, Dec 17, 2026)* | $0.21 | $0.025 | $0.60 | **1M tokens** | API, OpenRouter, Mistral Vibe — open weights (MEOW-5) |
| 🆕 **Mistral 5 Nano** *(Preview — "NemoChonk," with NVIDIA, Dec 17, 2026)* | $0.105 | $0.0125 | $0.30 | **1M tokens** | API, OpenRouter, Mistral Vibe — open weights (MEOW-5) |
| **Mistral Large 4** *(GA since Nov 5, 2026 — only GA flagship)* | $0.70 | $0.07 | $2.10 | **1M tokens** | API — open weights on Hugging Face (MEOW license) |
| 🆕 **Z.ai GLM-5.4** *(new flagship third-party, Loop Transformer arch.)* | $1.40 | $0.14 | $4.40 | **1M tokens** | Mistral AI Studio |
| **Z.ai GLM 5.3** *(🔄 replaced by GLM-5.4 — still active)* | $1.40 | $0.14 | $4.40 | **1M tokens** | Mistral AI Studio |
| 🆕 **Z.ai GLM 5.3 Flash** | $0.15 | $0.03 | $0.50 | **1M tokens** | Mistral AI Studio |
| 🆕 **DeepSeek V4.1 Flash 1017** *(DeepSeek now hosted by Mistral)* | $0.30 | $0.007 | $1.20 | — | Mistral AI Studio |
| **Mistral Small 4** | $0.15 | — | $0.60 | — | API |
| **Ministral 3** (14B / 8B / 3B) | $0.20 / $0.15 / $0.10 | — | $0.20 / $0.15 / $0.10 | — | API |
| **OCR 4.1** *(flagship OCR)* | $4.00/1K pages | — | — | — | API |
| **OCR 3** *(budget tier — confirmed active, not legacy)* | $2.00/1K pages | — | $3.00/1K annotated pages | — | API |
| 🆕 **Voxtral "3" family** (Mini Transcribe 3 / Realtime 3 / Small Transcribe 3 / Mini TTS 3) | $0.0035–$0.008/min, $13/M chars (TTS) | — | — | — | API |
| **Codestral Embed** / **Mistral Embed** | $0.15 / $0.10 | — | — | — | API |
| **Mistral Moderation 2** | Free | — | — | — | API |
| ⚠️ **Mistral Large 3** *(newly deprecated — retires Apr 30, 2027)* | $0.50 | $0.05 | $1.50 | 256K tokens | API — migrate to Large 4 |
| ⚠️ **Mistral Medium 3.5** *(newly deprecated — retires Apr 30, 2027)* | $1.50 | $0.15 | $7.50 | 256K tokens | API — migrate to Large 4 |
| ⚠️ **Codestral** *(newly deprecated — retires Dec 31, 2026, no replacement listed)* | $0.30 | $0.03 | $0.90 | 256K tokens | API |

> 🆕 **Mistral 5 Flash and Mistral 5 Nano launched December 17, 2026** — the "NemoChonks," a new open-weight MoE family co-developed with NVIDIA's Nemotron Coalition. Both are 🧪 Public Preview with 1M-token context; Flash (422B/24B active) is pitched as rivaling DeepSeek/GLM/Qwen's latest at a fraction of the size, Nano (95B/6.7B active) outperforms Mistral Large 4 while running 15×+ faster. Covered externally by TechCrunch as Mistral "taking aim at China's open AI dominance."
> 🆕 **Mistral Large 4 is now Generally Available (November 5, 2026)** — open weights live on Hugging Face since Oct 29, 2026. Settled GA price $0.70/$2.10 per MTok (roughly half the October preview spread). **Replaces both Mistral Large 3 and Mistral Medium 3.5**, which are newly deprecated (notice Oct 31, 2026, retire Apr 30, 2027).
> ⚠️ **Codestral is newly deprecated** (notice Nov 30, 2026) — retires **December 31, 2026** with **no replacement model listed**.
> 🆕 **Z.ai GLM-5.4 added** (new Loop Transformer architecture flagship) plus **GLM 5.3 Flash** and **DeepSeek V4.1 Flash 1017** — DeepSeek is now hosted on Mistral's platform for the first time.
> ✅ **Z.ai GLM 5.2 has fully RETIRED** (Oct 31, 2026 date passed) → GLM 5.3.
> ℹ️ **Correction:** OCR 3 is confirmed still GA/active as a budget tier alongside OCR 4.1 — this tracker previously mis-classified it as legacy.
> 🆕 **Voxtral "3" generation launched** (Mini Transcribe 3, Mini Transcribe Realtime 3, Small Transcribe 3, Mini TTS 3), deprecating the 26.02/26.03 Voxtral models (retire Apr 30, 2027).
> ⚠️ Mistral's pricing page no longer shows a cached-input rate for Small 4, Ministral 3, or Mistral 7B — unconfirmed whether this is a display change or a pricing change.
> 💡 Batch API: 50% off · EU/US Regional Endpoints (+10% surcharge)
> ✅ **December 3, 2026 refresh:** Re-fetched the live `docs.mistral.ai/inference/pricing`, `/models`, and `/inference/model-lifecycle` pages directly — see mistral.md for full detail, including new Clipstral (multimodal embed) and Timestral 1.0 (self-hosted forecasting) additions.

---

### 🟣 Tier 2 — OpenRouter Picks (One Best Model Per Provider)

| Provider | Model | Input ($/MTok) | Output ($/MTok) | Context Window |
|---|---|---|---|---|
| **OpenAI open-weight** | gpt-oss-120b | $0.039 | $0.190 | 131K tokens |
| **DeepSeek** | DeepSeek V3.2 | $0.26 | $0.38 | 163K tokens |
| **Qwen (Alibaba)** | Qwen3.6 Plus | Free (preview)* | Free (preview)* | **1M tokens** |
| **Nvidia** | Nemotron 3 Super 120B | $0.10 | $0.50 | 262K tokens |
| **MiniMax** | MiniMax M2.7 | $0.30 | $1.20 | 205K tokens |
| **xAI (Grok)** | Grok 4.1 Fast | $0.20 | $0.50 | **2M tokens** |

> 💡 *Qwen3.6 Plus free preview ended ~April 7, 2026. Paid pricing TBD. Fallback: Qwen3.5 Plus at $0.26/$1.56.
> ℹ️ OpenRouter picks not re-verified in this update cycle (out of scope) — see `openrouter-picks.md` for last confirmed figures.

---

## 📁 Model Card Files

| Provider | Tier | File | Description |
|---|---|---|---|
| Anthropic | 1 | [anthropic.md](./anthropic.md) | Full model cards — ✅ Re-verified Dec 3: added Claude Fable 5.2/Mythos 5.2 (new flagship, Nov 9); Sonnet 4.5 now retired; Opus 4.5 newly deprecated |
| OpenAI | 1 | [openai.md](./openai.md) | Full model cards — ✅ Re-verified Dec 15: GPT-6.3 Astra launched (Dec 11), new flagship, replaces GPT-6.2 Astra (still active); `gpt-5`/`o3` family confirmed shut down |
| Google Gemini | 1 | [gemini.md](./gemini.md) | Full model cards incl. Gemini 3.5 Flash (new flagship), 3.1 Flash-Lite stable GA, 2.0 Flash deprecation — *not re-verified this refresh* |
| Mistral AI | 1 | [mistral.md](./mistral.md) | Full model cards — ✅ Re-verified Dec 3: Mistral Large 4 now GA ($0.70/$2.10); Large 3/Medium 3.5/Codestral newly deprecated; GLM-5.4 and DeepSeek V4.1 Flash added |
| OpenRouter Picks | 2 | [openrouter-picks.md](./openrouter-picks.md) | One best-performing model per Tier 2 provider, all via OpenRouter — *not re-verified this refresh* |

---

## ⚠️ Legacy / Deprecated / Retired Models

### 🟠 Anthropic — Legacy

| Model | Status | Input ($/MTok) | Output ($/MTok) | Migration Target |
|---|---|---|---|---|
| 🆕 🔄 Claude Fable 5.1 / Mythos 5.1 | **REPLACED** by Fable 5.2 / Mythos 5.2 (Nov 9, 2026) — still fully active | $10.00 | $50.00 | → Claude Fable 5.2 / Mythos 5.2 ($8/$40, 20% cheaper) |
| 🆕 ⚠️ Claude Opus 4.5 | **DEPRECATED Nov 23, 2026 — retires January 22, 2027** | $5.00 | $25.00 | → Claude Opus 5.5 |
| 🔄 Claude Opus 5 | **REPLACED** as leading model by Claude Opus 5.5 (Sept 22, 2026) — still fully active, same-tier fallback target | $5.00 | $25.00 | → Claude Opus 5.5 ($4/$20, 20% cheaper) |
| 🔄 Claude Fable 5 | **REPLACED** by Fable 5.1 (Sept 1, 2026) — still fully active | $10.00 | $50.00 | → Claude Fable 5.1 (same price, ~25–45% cheaper via cache-read discount) |
| 🔄 Claude Mythos 5 | **REPLACED** by Mythos 5.1 (Sept 1, 2026) — still active for approved orgs | $10.00 | $50.00 | → Claude Mythos 5.1 |
| ⚠️ Claude Mythos Preview | **LEGACY** · Superseded by Claude Mythos 5 (June 9, 2026), itself now replaced by Mythos 5.1 | $25.00 | $125.00 | → Claude Mythos 5.1 |
| 🔄 Claude Opus 4.8 | **REPLACED** as default by Claude Opus 5 — still fully active, same $5/$25 price, not deprecated | $5.00 | $25.00 | → Claude Opus 5 or Opus 5.5 |
| 🔄 Claude Sonnet 5 | **REPLACED** by Claude Sonnet 5.5 (Sept 28, 2026) — still fully active, identical $2/$10 price | $2.00 | $10.00 | → Claude Sonnet 5.5 (same price, 30%+ faster) |
| 🔄 Claude Sonnet 4.6 | **REPLACED** as default by Claude Sonnet 5 — still fully active, now the *more expensive* option ($3/$15 vs Sonnet 5's $2/$10) | $3.00 | $15.00 | → Claude Sonnet 5.5 ($2/$10) |
| ⚠️ Claude Opus 4.7 | **LEGACY** · Fast Mode ❌ REMOVED July 24, 2026 | $5.00 | $25.00 | → Claude Opus 5.5, 5, or 4.8 |
| ⚠️ Claude Opus 4.6 | **LEGACY** · Fast Mode ❌ REMOVED June 29, 2026 | $5.00 | $25.00 | → Claude Opus 5.5, 5, or 4.8 |
| 🆕 ⚠️ Claude Sonnet 4.5 | **RETIRED ❌ November 30, 2026** on Anthropic-operated platforms (still deprecated-but-available on Amazon Bedrock `bedrock-runtime`) | $3.00 | $15.00 | → Claude Sonnet 5.5 |
| ⚠️ Claude Opus 4.1 | **RETIRED** August 5, 2026 (Claude API — retired except Bedrock/Google Cloud) | $15.00 | $75.00 | → Claude Opus 5.5, 5, or 4.8 |
| ⚠️ Claude Sonnet 4 | **RETIRED ❌ June 15, 2026** on Claude API (still on Bedrock/Google Cloud) | $3.00 | $15.00 | → Claude Sonnet 5 or Sonnet 4.6 |
| ⚠️ Claude Opus 4 | **RETIRED ❌ June 15, 2026** on Claude API (still on Google Cloud) | $15.00 | $75.00 | → Claude Opus 5.5, 5, or 4.8 |
| 🆕 🔄 Claude Haiku 4.5 | **REPLACED** by Claude Haiku 5.5 (Oct 7, 2026) — still fully active, no retirement date published | $1.00 | $5.00 | → Claude Haiku 5.5 (tiered $0.10/$0.50 ≤100K, 1M context) |
| ⚠️ Claude Haiku 3.5 | **RETIRED Feb 19, 2026 ❌ (Claude API)** | $0.80 | $4.00 | → Claude Haiku 4.5 |
| ⚠️ Claude Haiku 3 | **RETIRED Feb 19, 2026 ❌** | $0.25 | $1.25 | → Claude Haiku 4.5 |
| ⚠️ Claude Sonnet 3.7 | **RETIRED Oct 28, 2025 ❌** | $3.00 | $15.00 | → Claude Sonnet 5 or Sonnet 4.6 |
| ⚠️ Claude 3 Opus | **RETIRED** January 2026 | $15.00 | $75.00 | → Claude Opus 5.5, 5, or 4.8 |
| ⚠️ Claude 3.5 Sonnet | **RETIRED** February 2026 | $3.00 | $15.00 | → Claude Sonnet 5 or Sonnet 4.6 |
| ⚠️ Claude 3 Haiku | **RETIRED** April 2026 | — | — | → Claude Haiku 4.5 |
| ⚠️ Claude 2.x | **RETIRED** | ~$8.00 | ~$24.00 | → Claude Sonnet 5 or Sonnet 4.6 |

### 🟢 OpenAI — Legacy

| Model | Status | Input ($/MTok) | Output ($/MTok) | Migration Target |
|---|---|---|---|---|
| ❌ **Videos API, sora-2, sora-2-pro** | ❌ **SHUT DOWN September 24, 2026 (date passed) — no replacement listed** | $0.10–$0.70/sec | — | None announced |
| 🆕 🔄 GPT-6.2 Astra | **REPLACED** by GPT-6.3 Astra (Dec 11, 2026) — still fully active, including Ultrafast | $8.00 | $40.00 | → GPT-6.3 Astra (same price; adds native audio/video understanding + persistent reasoning mode) |
| 🔄 GPT-6 Astra | **REPLACED** by GPT-6.2 Astra (Nov 17, 2026), itself now replaced by GPT-6.3 Astra — still fully active | $10.00 | $50.00 | → GPT-6.3 Astra ($8/$40, 20% cheaper, deeper cache discount) |
| 🆕 🔄 GPT-6.1 Sol | **REPLACED** by GPT-6.2 Sol (Nov 17, 2026) — still fully active | $2.00 | $10.00 | → GPT-6.2 Sol (same price) |
| 🆕 ⚠️ GPT-4o / GPT-4o mini / GPT-4.1 / GPT-4.1 mini | **Newly DEPRECATED (notice Oct 14, 2026) — shuts down January 14, 2027** | $0.15–$2.50 | $0.60–$8.00 | → `gpt-6-luna` |
| 🆕 ⚠️ GPT-Image-2 | **Newly DEPRECATED (notice Nov 10, 2026) — shuts down February 10, 2027** | $4.00 | $15.00 | → GPT-Image-2.6 Sunburst/Flare |
| 🆕 ⚠️ GPT-5.6 Terra / Sol / Luna / Cyber | **No longer on pricing/model pages** — superseded by GPT-6.1 Terra / GPT-6.2 Sol / GPT-6 Luna / GPT-6 Cyber; no formal shutdown date published yet | $0.10–$12.50 | $0.50–$75.00 | → GPT-6.1 Terra / GPT-6.2 Sol / GPT-6 Luna / GPT-6 Cyber |
| 🆕 ⚠️ gpt-rosalind-research / gpt-rosalind-discovery | **Superseded by GPT-6 Rosalind** (~Oct 30, 2026) | $5.00 | $25.00 | → GPT-6 Rosalind ($10/$50) |
| 🔄 GPT-6 Sol | **REPLACED** by GPT-6.1 Sol (Sept 29, 2026, DevDay) — removed from pricing/model catalog after just 7 days | $2.00 | $10.00 | → GPT-6.1 Sol → GPT-6.2 Sol |
| 🆕 ⚠️ **gpt-5.3-codex, gpt-5.1, gpt-5.4-nano** | **DEPRECATED Oct 1, 2026 — shuts down April 1, 2027** | $1.75 / — / $0.20 | $14.00 / — / $1.25 | → **`gpt-6.2-sol`** (codex, 5.1 — updated this refresh; `gpt-6-sol` itself is now retired) / `gpt-6-luna` (nano) |
| 🆕 ⚠️ **tts-1, tts-1-hd, old gpt-4o-mini-tts snapshots** | **DEPRECATED Oct 1, 2026 — shuts down January 6, 2027** | — | — | → `gpt-realtime-2.1-mini` |
| ❌ **gpt-5-2025-08-07, gpt-5-mini, gpt-5-nano, gpt-5-pro (dated snapshots)** | **SHUT DOWN December 11, 2026** (date passed; notice issued June 11, 2026) | — | — | → **`gpt-6.2-sol`** / **`gpt-6.1-terra`** / `gpt-6-luna` |
| ❌ **o3-2025-04-16, o3-pro-2025-06-10 (dated snapshots)** | **SHUT DOWN December 11, 2026** (date passed) | $2.00 / $20.00 | $8.00 / $80.00 | → **`gpt-6.2-sol`** (o3) / `gpt-6.2-sol` `reasoning.mode: pro` (o3-pro) |
| 🆕 ⚠️ **GPT-4o, GPT-4o mini, GPT-4.1, GPT-4.1 mini** | **DEPRECATED (notice Oct 14, 2026) — shuts down January 14, 2027** | $0.15–$2.50 | $0.60–$8.00 | → `gpt-6-luna` |
| 🆕 ⚠️ **gpt-5.5-cyber-preview** | **DEPRECATED (notice Nov 5, 2026) — shuts down February 1, 2027** | — | — | → most capable cyber model available (`gpt-6-cyber` for Daybreak) |
| 🆕 ⚠️ **GPT-Image-2** | **DEPRECATED (notice Nov 10, 2026) — shuts down February 10, 2027** | $4.00 | $15.00 | → `gpt-image-2.6-sunburst`/`flare` |
| 🆕 ⚠️ **gpt-realtime-2, gpt-live-1** | **DEPRECATED (notice Dec 1, 2026) — shuts down June 1, 2027** | — | — | → `gpt-realtime-2.1` / `gpt-live-1.1` |
| ⚠️ **GPT-5.5** *(product-surface retirement)* | **Retires from ChatGPT, ChatGPT Work, and Codex Oct 14, 2026** — API is NOT affected, does not appear on Deprecations page | $5.00 | $30.00 | → `gpt-6.1-sol` (Codex/ChatGPT users only) |
| ⚠️ **o4-mini** | **DEPRECATED — Shuts down October 23, 2026** (confirmed via official Deprecations page) | $1.10 | $4.40 | → **`gpt-5.6-terra`** (official recommendation) |
| ⚠️ **GPT-4.1 nano** | **DEPRECATED — Shuts down October 23, 2026** (confirmed via official Deprecations page) | $0.10 | $0.40 | → **`gpt-5.6-luna`/`gpt-6-luna`** (official recommendation) |
| ⚠️ **o1** | **DEPRECATED — Shuts down October 23, 2026** | $15.00 | $60.00 | → **`gpt-5.6-sol`/`gpt-6-sol`** (official recommendation) |
| ⚠️ **o3-mini** | **DEPRECATED — Shuts down October 23, 2026** | — | — | → **`gpt-5.6-sol`/`gpt-6-sol`** |
| ⚠️ **o1-pro** | **DEPRECATED — Shuts down October 23, 2026** | — | — | → **`gpt-5.6-sol`** (`reasoning.mode: pro`) |
| ⚠️ **gpt-image-1** | **DEPRECATED — Shuts down October 23, 2026** | — | — | → **`gpt-image-2`** |
| ⚠️ **gpt-5.4-cyber** | **DEPRECATED — Shuts down October 1, 2026** | — | — | → **`gpt-5.6-cyber`** |
| ⚠️ whisper-1 / gpt-4o-transcribe / gpt-4o-mini-transcribe / gpt-4o-transcribe-diarize | **DEPRECATED Aug 26, 2026 — shut down Feb 26, 2027** | varies | varies | → `gpt-live-transcribe` or `gpt-transcribe` |
| ⚠️ gpt-realtime / gpt-audio / gpt-4o-realtime / gpt-realtime-mini / gpt-audio-mini family | **DEPRECATED — shut down Jan 20, 2027** | varies | varies | → `gpt-realtime-2.1`, `gpt-realtime-2.1-mini`, or `gpt-audio-1.5` |
| 🔄 GPT-Image-2 | 📉 **Repriced 50% cheaper**; demoted from flagship to value tier by GPT-Image-2.5 Sunburst/Flare — not deprecated | $4.00 *(was $8.00)* | $15.00 *(was $30.00)* | Still active — no migration needed |
| ⚠️ GPT-Realtime-2 | **LEGACY** · Superseded by `gpt-realtime-2.1` — identical pricing | $4.00 (text) / $32.00 (audio) | $24.00 (text) / $64.00 (audio) | → gpt-realtime-2.1 |
| ⚠️ GPT-Realtime-1.5 | **LEGACY** · Superseded first by gpt-realtime-2, now by gpt-realtime-2.1 | $4.00 (text) / $32.00 (audio) | $16.00 (text) / $64.00 (audio) | → gpt-realtime-2.1 |
| ⚠️ GPT-Realtime-Mini | **LEGACY** · Superseded by `gpt-realtime-2.1-mini` — identical pricing | $0.60 (text) / $10.00 (audio) | $2.40 (text) / $20.00 (audio) | → gpt-realtime-2.1-mini |
| ⚠️ GPT-4o mini TTS | **DEPRECATED** · Explicitly labeled "Deprecated" on live OpenAI models page | — | — | → gpt-realtime-2.1 or current TTS models |
| ⚠️ GPT-Image-1.5 | **DEPRECATED ❌ June 2, 2026 — Shutdown Dec 1, 2026** | $8.00 | $32.00 | → gpt-image-2 |
| ⚠️ GPT-Image-1-mini | **DEPRECATED ❌ June 2, 2026 — Shutdown Dec 1, 2026** | $2.50 | $8.00 | → gpt-image-2 |
| ⚠️ chatgpt-image-latest | **DEPRECATED ❌ June 2, 2026 — Shutdown Dec 1, 2026** | — | — | → gpt-image-2 |
| ⚠️ GPT-5.4 Pro | LEGACY · Superseded by GPT-5.5 Pro (same std price, better perf) | $30.00 | $180.00 | → GPT-5.5 Pro |
| ⚠️ GPT-5.3 / Codex | LEGACY · Phasing out (still available as gpt-5.3-codex, now deprecated Oct 1, 2026) | $1.75 | $14.00 | → GPT-5.6 Terra or GPT-6.1 Sol |
| ⚠️ GPT-5.2 | LEGACY · **All GPT-5.2 retired from ChatGPT June 12, 2026 ❌**; `gpt-5.2-chat-latest` shut down Aug 10, 2026 | $1.75 | $14.00 | → GPT-5.4 or GPT-5.6 Terra |
| ⚠️ GPT-5.1 | **DEPRECATED Oct 1, 2026 — shuts down April 1, 2027** | — | — | → GPT-6.1 Sol / GPT-6 Sol |
| ⚠️ GPT-4o | LEGACY · dated snapshot `gpt-4o-2024-05-13` shuts down Oct 23, 2026; removed from ChatGPT Feb 13, 2026 | $2.50 | $10.00 | → GPT-4.1 or GPT-6.1 Sol |
| ⚠️ GPT-4o mini | LEGACY | $0.15 | $0.60 | → GPT-6 Luna ($0.10/$0.50) or GPT-4.1 nano *(also now deprecated)* |
| ⚠️ GPT-4 Turbo / GPT-4-0613 / gpt-4-1106-preview | **Shuts down October 23, 2026** | — | — | → gpt-5.6-sol / gpt-6.1-sol |
| ⚠️ GPT-3.5 Turbo (`gpt-3.5-turbo-0125`) | **Shuts down October 23, 2026** | — | — | → gpt-5.6-terra |
| ⚠️ gpt-3.5-turbo-instruct / babbage-002 / davinci-002 / gpt-3.5-turbo-1106 | **Shuts down September 28, 2026** | — | — | → gpt-5.6-terra |

### 🔵 Google Gemini — Legacy

| Model | Status | Migration Target |
|---|---|---|
| ⚠️ Gemini 2.0 Flash | **DEPRECATED · Shutdown June 1, 2026** | → Gemini 2.5 Flash or Gemini 3.5 Flash |
| ⚠️ Gemini 2.0 Flash-Lite | **DEPRECATED · Shutdown June 1, 2026** | → Gemini 2.5 Flash-Lite |
| ⚠️ Gemini 3 Pro Preview | **RETIRED** March 9, 2026 | → Gemini 3.5 Flash or Gemini 3.1 Pro Preview |
| ⚠️ Gemini 1.5 Pro | LEGACY | → Gemini 2.5 Pro |
| ⚠️ Gemini 1.5 Flash | LEGACY | → Gemini 2.5 Flash |

### 🟡 Mistral AI — Legacy

| Model | Status | Migration Target |
|---|---|---|
| 🆕 ⚠️ **Mistral Large 3** | **DEPRECATED Oct 31, 2026 — retires April 30, 2027** | → **Mistral Large 4** |
| 🆕 ⚠️ **Mistral Medium 3.5** | **DEPRECATED Oct 31, 2026 — retires April 30, 2027** | → **Mistral Large 4** *(Medium tier folded into Large 4)* |
| 🆕 ⚠️ **Codestral (25.08)** | **DEPRECATED Nov 30, 2026 — retires December 31, 2026, no replacement listed** | — |
| 🆕 ⚠️ **Voxtral Mini Transcribe 2 / Realtime / TTS (26.02/26.03)** | **DEPRECATED Oct 31, 2026 — retire April 30, 2027** | → Voxtral "3" family |
| 🆕 ✅ **Z.ai GLM 5.2** | **RETIRED** — its October 31, 2026 retirement date has passed | → **Z.ai GLM 5.3** (same price) or **GLM-5.4** |
| 🆕 ⚠️ **Mixtral 8×22B** | **RETIRED** *(corrected this refresh — now confirmed in Mistral's official deprecated/retired table; was mistracked as Active)* | → **Mistral Large 3** |
| 🆕 ⚠️ **Mixtral 8×7B** | **RETIRED** *(corrected this refresh — now confirmed in Mistral's official deprecated/retired table; was mistracked as Active)* | → **Mistral Small 4** |
| 🆕 ⚠️ **OCR 4.0** | **DEPRECATED** *(corrected this refresh — now confirmed in Mistral's deprecated table; was "still active for existing integrations")* | → **OCR 4.1** (`mistral-ocr-latest`) — same price |
| 🆕 ✅ **Leanstral 1.5** | **RETIRED September 30, 2026** — confirmed occurred as scheduled | No successor announced yet |
| ⚠️ **Devstral 2** | **RETIRED July 31, 2026** | → **Mistral Medium 3.5** |
| ⚠️ **Devstral Small 2** | **RETIRED July 31, 2026** | → **Mistral Small 4** |
| ⚠️ **Magistral Medium (1.0/1.1/1.2)** | **RETIRED July 31, 2026** | → **Mistral Medium 3.5** with `reasoning_effort=high` |
| ⚠️ **Magistral Small (1.0/1.1/1.2)** | **RETIRED July 31, 2026** | → **Mistral Small 4** with `reasoning_effort=high` |
| ⚠️ **Mistral Medium 3.1** | **RETIRED August 31, 2026** | → **Mistral Medium 3.5** |
| ⚠️ **Mistral Medium 3** | **RETIRED August 31, 2026** | → **Mistral Medium 3.5** |
| ⚠️ **Mistral Small 3.2** | **RETIRED July 31, 2026** | → **Mistral Small 4** |
| ⚠️ **Mistral NeMo 12B** | **RETIRED July 31, 2026** | → **Ministral 3 8B/14B** or **Mistral Small 4** |
| ✅ OCR 3 v25.12 | **CONFIRMED ACTIVE (GA)** — $2.00/1K pages, $3.00/1K annotated pages; correcting this tracker's prior "legacy" mis-classification | Not legacy — budget tier alongside OCR 4.1 |
| 🔄 Leanstral v26.03 | **LEGACY** · Replaced by Leanstral 1.5, which has itself now retired | No successor announced for the line |
| ⚠️ Voxtral Mini 3B v25.07 | **LEGACY** · `voxtral-mini-2507` in legacy table; `voxtral-mini-latest` alias reassigned | → Voxtral Mini Transcribe 2 ($0.003/min) |
| ⚠️ Mistral Small Creative v25.12 | **LEGACY/RETIRED** · Previously-untracked Labs model, confirmed retired | → Verify on console.mistral.ai |
| ⚠️ Pixtral Large | **LEGACY** · Deprecated May 2026 | → Mistral Medium 3.5 or Mistral Small 4 |
| ⚠️ Devstral Small 1.1 / 1.0 | RETIRED | → Mistral Small 4 |
| ⚠️ Devstral Medium 1.0 | RETIRED | → Mistral Medium 3.5 |
| ⚠️ Mistral Small 3.1 / 3.0 | LEGACY | → Mistral Small 4 |
| ⚠️ Mistral Large 2.x | LEGACY | → Mistral Large 3 |
| ⚠️ Codestral 2501 / 24.05 | LEGACY | → Codestral 2508 |
| ⚠️ Mistral Saba, Pixtral 12B, Ministral 3B/8B (24.10), Codestral Mamba, Mathstral, Mistral 7B, Mistral Large/Small/Medium 1.0 | LEGACY | → Current generation equivalents (see mistral.md) |

---

## 🏷️ Price Change Log

| Date | Provider | Model | Change |
|---|---|---|---|
| 2026-12-15 | OpenAI | **GPT-6.3 Astra** | 🆕 **LAUNCHED** (Dec 11, 2026) — new flagship, replaces GPT-6.2 Astra in the catalog's highlighted lineup. Same $8/$40 per MTok price; adds native audio+video understanding and a persistent reasoning mode (up to 24h). Supports Fast mode, not Ultrafast. GPT-6.2 Astra now 🔄 REPLACED (still fully active, including Ultrafast). |
| 2026-12-15 | OpenAI | **gpt-5, gpt-5-mini, gpt-5-nano, gpt-5-pro, o3, o3-pro** | ❌ **CONFIRMED SHUT DOWN** — the December 11, 2026 shutdown date has passed; requests to these model IDs now fail. |
| 2026-12-15 | OpenAI | **Self-serve fine-tuning** | ℹ️ Job creation access restricted as of today — the cutoff OpenAI moved up from Jan 6, 2027 to Dec 15, 2026 has been reached. Inference on existing fine-tuned models continues. |
| 2026-12-15 | Anthropic / Mistral | — | ✅ Re-verified against live pricing/model pages — no changes since the Dec 7 refresh. |
| 2026-12-07 | OpenAI | **GPT-5.2, GPT-5.4, GPT-5.4 mini (EU residency + Fast/Priority)** | ⚠️ **NEWLY DEPRECATED** (notice Nov 18, 2026) — feature-level deprecation shutting down January 11, 2027; affects only EU data-residency endpoints on `service_tier: fast`/`priority`, migrate to the same models on EU residency + Standard tier, or to GPT-6.2. Global pricing unaffected. Anthropic and Mistral unchanged this refresh. |
| 2026-12-03 | Anthropic | **Claude Fable 5.2, Claude Mythos 5.2** | 🆕 **LAUNCHED** (Nov 9, 2026) — new flagship pair, $8.00/$40.00 per MTok (20% cheaper than Fable 5.1/Mythos 5.1's $10/$50), same 0.025× cache-read multiplier at $0.20/MTok. Fable 5.1/Mythos 5.1 now 🔄 REPLACED (still active). |
| 2026-12-03 | Anthropic | **Claude Sonnet 4.5** | ⚠️ **RETIRED** — its Nov 30, 2026 retirement date has passed on Anthropic-operated platforms (still available, deprecated, on Amazon Bedrock `bedrock-runtime`). |
| 2026-12-03 | Anthropic | **Claude Opus 4.5** | ⚠️ **NEWLY DEPRECATED** (notice Nov 23, 2026) — tentative retirement January 22, 2027. |
| 2026-12-03 | OpenAI | **GPT-6.2 Astra, GPT-6.2 Sol** | 🆕 **LAUNCHED** (Nov 17, 2026) — new flagship pair. Astra: $8/$40 per MTok (20% cheaper than GPT-6 Astra, deeper 0.05× cache discount). Sol: $2/$10, same price as GPT-6.1 Sol it replaces. |
| 2026-12-03 | OpenAI | **GPT-6.1 Terra** | 🆕 **LAUNCHED** — new 50%-cheaper flagship-tier model ($1.00/$5.00 vs. GPT-5.6 Terra's $2.00/$12.00). |
| 2026-12-03 | OpenAI | **GPT-6 Cyber, GPT-6 Rosalind** | 🆕 **LAUNCHED** — GPT-6 Cyber supersedes GPT-5.6 Cyber (Daybreak); GPT-Rosalind relaunched as GPT-6 Rosalind at $10/$50 (up from $5/$25). |
| 2026-12-03 | OpenAI | **GPT-4o, GPT-4o mini, GPT-4.1, GPT-4.1 mini** | ⚠️ **NEWLY DEPRECATED** (notice Oct 14, 2026) — shut down January 14, 2027 → `gpt-6-luna`. |
| 2026-12-03 | OpenAI | **GPT-5.6 Terra, Sol, Luna, Cyber** | ⚠️ **NO LONGER ON PRICING/MODEL PAGES** — superseded by GPT-6.1 Terra / GPT-6.2 Sol / GPT-6 Luna / GPT-6 Cyber; no formal deprecation date published yet. |
| 2026-12-03 | OpenAI | **GPT-Image-2.6 Sunburst/Flare** | 🆕 **LAUNCHED** (Images 2.6, ~Nov 2026) — same pricing as 2.5; **GPT-Image-2 newly deprecated** (shuts down Feb 10, 2027). |
| 2026-12-03 | Mistral | **Mistral Large 4** | ✅ **NOW GA** (Nov 5, 2026) — open weights live since Oct 29, 2026; settled price $0.70/$2.10 per MTok (down from October's promo/list spread). |
| 2026-12-03 | Mistral | **Mistral Large 3, Mistral Medium 3.5** | ⚠️ **NEWLY DEPRECATED** (notice Oct 31, 2026) — retire April 30, 2027, both replaced by Mistral Large 4. |
| 2026-12-03 | Mistral | **Codestral** | ⚠️ **NEWLY DEPRECATED** (notice Nov 30, 2026) — retires December 31, 2026, **no replacement listed**. |
| 2026-12-03 | Mistral | **Z.ai GLM-5.4, GLM 5.3 Flash, DeepSeek V4.1 Flash 1017** | 🆕 **NEW MODELS** — GLM-5.4 ($1.40/$4.40) succeeds GLM 5.3 as flagship third-party model; GLM 5.3 Flash ($0.15/$0.50) and DeepSeek V4.1 Flash 1017 ($0.30/$1.20) added — DeepSeek now hosted on Mistral for the first time. |
| 2026-12-03 | Mistral | **Z.ai GLM 5.2** | ✅ **RETIREMENT CONFIRMED** — October 31, 2026 date has passed. |
| 2026-12-03 | Mistral | **OCR 3** | ℹ️ **STATUS CORRECTED** — confirmed still GA/active as a budget tier; previously mis-tracked as legacy. |
| 2026-10-12 | Anthropic | **Claude Sonnet 5.5** | 📉 **PRICE CUT (cache)** — cache-read (cache hit) price corrected from $0.20/MTok to $0.10/MTok; the official pricing table now gives Sonnet 5.5 a 0.05× cache-read multiplier (matching Opus 5.5) instead of the standard 0.1× multiplier. Input/output/cache-write prices unchanged. |
| 2026-10-12 | OpenAI | **GPT-Rosalind Discovery** | 🆕 **FOUND** on the official pricing page — a second trusted-access life-sciences model, priced identically to `gpt-rosalind-research` ($5.00 input / $0.50 cached / $25.00 output per MTok). |
| 2026-10-07 | Anthropic | **Claude Haiku 5.5** | 🆕 **LAUNCHED** — replaces Haiku 4.5; tiered pricing $0.10/$0.50 per MTok (≤100K tokens), $0.50/$2.50 (>100K); 1M-token context window (5× Haiku 4.5's 200K); cheapest absolute cache-read rate of any Claude model ($0.01/MTok ≤100K). Haiku 4.5 now 🔄 REPLACED (still active). |
| 2026-10-07 | Mistral | **Mistral Large 4 ("le Chonk")** | 🆕 **LAUNCHED (public preview)** — 1T-parameter (49B active) natively multimodal hybrid instruct/reasoning MoE, 1M context. Promotional pricing $0.68/$0.07 cached/$2.09 per MTok (list $1.36/$0.14/$4.18). Not yet open-weight; weights due Oct 27, 2026. |
| 2026-10-07 | OpenAI | **Decisions API** | 🆕 **NEW PRODUCT (public beta)** — powered by `gpt-6-luna`, billed input-tokens-only at $0.10/MTok; no cache or output charges. No other OpenAI pricing changes found. |
| 2026-10-05 | OpenAI | **GPT-6.1 Sol** | 🆕 **LAUNCHED at DevDay 2026** — replaces GPT-6 Sol on the pricing/model catalog after just 7 days; same $2/$10 price, cached input cut to $0.10/MTok (95% off). |
| 2026-10-05 | OpenAI | **GPT-6 Astra Ultrafast** | 🆕 **PRICED** — new 6× speed tier: $60/$6/$75/$300 per MTok (short ctx). |
| 2026-10-05 | OpenAI | **GPT-6 Cyber** | ✅ **Did NOT launch at DevDay** despite pre-event reporting — remains unconfirmed, discovery-only. |
| 2026-10-05 | OpenAI | **gpt-5.3-codex, gpt-5.1, gpt-5.4-nano** | 🆕 **DEPRECATED** — shut down April 1, 2027. |
| 2026-10-05 | Anthropic | **Claude Sonnet 5.5** | 🆕 **LAUNCHED** (Sept 28, 2026) — same $2/$10 price as Sonnet 5, 30%+ faster, Terminal-Bench 4.0 70.6%. Sonnet 5 now 🔄 REPLACED. |
| 2026-10-05 | Anthropic | **Claude Sonnet 4.5** | ⚠️ **DEPRECATED** (Sept 30, 2026) — tentative retirement November 30, 2026 on the Claude API. |
| 2026-10-05 | Mistral | **Z.ai GLM 5.2** | ⚠️ **DEPRECATED** (Oct 1, 2026) — retires October 31, 2026; GLM 5.3 now sole active third-party model. |
| 2026-10-05 | Mistral | **Mixtral 8×7B, Mixtral 8×22B** | ⚠️ **CONFIRMED RETIRED** — now in Mistral's official deprecated/retired table; corrects prior "Active" tracking. |
| 2026-10-05 | Mistral | **OCR 4.0** | ⚠️ **CONFIRMED DEPRECATED** — fully superseded by OCR 4.1. |
| 2026-10-05 | Mistral | **Leanstral 1.5** | ✅ **RETIREMENT CONFIRMED** — occurred as scheduled on Sept 30, 2026. |
| 2026-09-28 | OpenAI | **Sora-2, Sora-2-Pro, Videos API** | ❌ **SHUTDOWN NOW IN EFFECT** — the September 24, 2026 date confirmed last cycle has passed; still no replacement model listed. |
| 2026-09-28 | OpenAI | **GPT-6 Cyber** *(discovery-only)* | 🆕 Reported in alpha via Daybreak Red (Fortune, Sept 24); possible DevDay preview Sept 29, 2026. No pricing/model ID published — not tracked as a card. |
| 2026-09-28 | Anthropic | **All active + legacy models** | ✅ RE-VERIFIED — Zero price changes since the September 22 refresh. Sonnet 5.5/Haiku 5.5 still unreleased, unpriced. |
| 2026-09-28 | Mistral | **All active + legacy models** | ✅ RE-VERIFIED — Zero price changes since the September 23 refresh. Leanstral 1.5 retirement now 2 days out. |
| 2026-09-23 | OpenAI | **Sora-2, Sora-2-Pro, Videos API** | 🆕 **CONFIRMED DEPRECATED — shuts down September 24, 2026** (notice issued March 24, 2026). No replacement model listed. |
| 2026-09-23 | OpenAI | **GPT-5.6 Terra** | ✅ **CONFIRMED UNCHANGED** — directly verified via its own model page: $2.00/$12.00, still labeled "Default," no GPT-6 equivalent yet. |
| 2026-09-23 | Anthropic | **All active + legacy models** | ✅ RE-VERIFIED — Zero price changes since the September 22 refresh (Opus 5.5 launch). |
| 2026-09-23 | Mistral | **All active + legacy models** | ✅ RE-VERIFIED — Zero price changes detected since the September 22 refresh. |
| 2026-09-22 | Anthropic | **Claude Opus 5.5** | 🆕 **NEW LEADING MODEL** — Launched Sept 22, 2026 at $4.00/$20.00 per MTok (20% cheaper than Opus 5), $0.20/MTok cache reads (60% cheaper). Anthropic estimates ~40% lower cost than Opus 5 on typical workloads. First model in the new "Claude 5.5" family; Sonnet 5.5 and Haiku 5.5 to follow. Opus 5 is now 🔄 REPLACED but remains fully active. |
| 2026-09-22 | OpenAI | **GPT-6 Sol, GPT-6 Luna** | 🆕 **NEW MODELS** — Launched Sept 22, 2026, expanding the GPT-6 family. Both 50% cheaper than the GPT-5.6 promotional rates they replace: Sol $4.00/$20.00 → **$2.00/$10.00**; Luna $0.20/$1.20 → **$0.10/$0.50**. No GPT-6 Terra — GPT-5.6 Terra ($2.00/$12.00) is unchanged. GPT-5.6 Sol/Luna are now 🔄 REPLACED but remain fully active. |
| 2026-09-22 | OpenAI | **GPT-6 prompt caching** | 🆕 **IMPROVED CACHING MECHANICS** — Higher default cache-hit rates, 30-minute prefix-reuse window, and mid-conversation `configuration_update` reasoning-effort/tool changes that preserve cache. No price change. |
| 2026-09-21 | OpenAI | **o3, o3-pro, GPT-5 snapshot family** | ⚠️ **CONFIRMED DEPRECATED — Shuts down December 11, 2026.** Distinct, later wave (notice issued June 11, 2026) from the October 23 cull. `gpt-5-2025-08-07`→sol, `gpt-5-mini`→terra, `gpt-5-nano`→luna, `gpt-5-pro`/`o3-pro`→sol (reasoning.mode: pro), `o3`→sol. |
| 2026-09-21 | OpenAI | **GPT-5.5** | 🆕 **RETIRING FROM CHATGPT/CODEX Oct 14, 2026** (announced Sept 15) — the OpenAI API is explicitly unaffected; product-surface retirement only. |
| 2026-09-21 | OpenAI | **Astra for Law** | 🆕 **NEW VERTICAL SOLUTION** — GPT-6-Astra-based legal foundation for law firms (Harvey, Legora); no separate SKU, billed at standard Astra rates. |
| 2026-09-21 | Mistral | **Devstral 2, Devstral Small 2, Magistral Medium, Magistral Small** | ⚠️ **CORRECTED TO RETIRED (July 31, 2026)** — previously mistracked as Active in this repo across multiple refreshes. Migrate to Mistral Medium 3.5 / Small 4. |
| 2026-09-21 | Mistral | **Mistral Medium 3, Medium 3.1** | ⚠️ **CORRECTED TO RETIRED (August 31, 2026)** — previously only listed as "Legacy." |
| 2026-09-21 | Mistral | **Mistral Small 3.2, Mistral NeMo 12B** | ⚠️ **CORRECTED TO RETIRED (July 31, 2026)** — NeMo was previously mistracked as still active on the API. |
| 2026-09-21 | Mistral | **Z.ai GLM-5.3** | 🆕 **NEW MODEL** — Mistral's second third-party hosted open model (~Sept 15, 2026), same pricing as GLM-5.2 ($1.40/$4.40, 1M context). |
| 2026-09-21 | Mistral | **Native model cached-input pricing** | 🆕 **NEW PRICING PUBLISHED** — Large 3, Medium 3.5, Small 4, Ministral tiers, Codestral, Codestral Embed, OCR 4.1/4.0, and Voxtral Mini Transcribe 2 all gained a published 90%-off cached-input rate for the first time. |
| 2026-09-21 | Mistral | **Mistral Moderation 2** | 📉 **CORRECTED TO FREE** — previously tracked at $0.10/MTok; live pricing page lists it as Free. |
| 2026-09-21 | Anthropic | **All active + legacy models** | ✅ RE-VERIFIED — Zero price changes detected since Sept 14. New non-pricing items: LSVP beta (Sept 17), Accenture partnership (Sept 18), R&D Automation Index (Sept 17), Cowork/chat merge (Sept 16). |
| 2026-09-14 | OpenAI | **o4-mini, GPT-4.1 nano** | ⚠️ **CONFIRMED DEPRECATED** — Official Deprecations page confirms both shut down **October 23, 2026**. Moved from Active to Legacy. Migrate to `gpt-5.6-terra` (o4-mini) and `gpt-5.6-luna` (GPT-4.1 nano). `o1`, `o3-mini`, `o1-pro`, and `gpt-image-1` are also on the same Oct 23, 2026 shutdown list; `gpt-5.4-cyber` shuts down Oct 1, 2026. |
| 2026-09-14 | OpenAI | **GPT-Live-1** | 🆕 **NOW PRICED IN THE API** — $0.05/minute for the voice layer, launched Sept 10, 2026. Previously ChatGPT-only and unpriced. |
| 2026-09-14 | OpenAI | **Agents API** | 🆕 **NEW PRODUCT** — Public beta launched Sept 10, 2026; managed Codex-harness agent runtime with no additional fees beyond standard token/tool rates. |
| 2026-09-14 | OpenAI | **GPT-Image-2.5 Sunburst / Flare** | 🆕 **NEW FLAGSHIP IMAGE MODELS** — $8/$2 cached/$30 image, $5/$1.25 cached text per MTok — the price GPT-Image-2 used to carry. |
| 2026-09-14 | OpenAI | **GPT-Image-2** | 📉 **REPRICED 50% CHEAPER** — Image $8→$4, cached $2→$1, output $30→$15 per MTok (text similarly halved); demoted from flagship to value tier, not deprecated. |
| 2026-09-14 | OpenAI | **gpt-rosalind-research** | 🆕 **PRICING PUBLISHED** — $5.00/$0.50 cached/$25.00 per MTok; billing begins October 5, 2026. Life Sciences trusted-access model. |
| 2026-09-14 | Anthropic | **All active + legacy models** | ✅ RE-VERIFIED — Zero price changes detected against the live pricing pages since Sept 7. |
| 2026-09-14 | Mistral | **All active + legacy models** | ✅ RE-VERIFIED — Zero price changes detected against the live pricing page since Sept 7. Mistral raised a €3B Series D funding round (Sept 8, 2026) — no pricing impact. |
| 2026-09-07 | OpenAI | **GPT-6 Astra** | 🆕 **NEW FLAGSHIP MODEL** — Launched September 3, 2026 at $10.00/$50.00 per MTok (short context), OpenAI's first model to reach the "Critical" cybersecurity capability threshold under its Preparedness Framework. 1.05M context, 128K max output, Apr 30 2026 knowledge cutoff. Replaces GPT-5.6 Sol as OpenAI's recommended flagship. |
| 2026-09-07 | OpenAI | **GPT-5.6 Sol** | 📉 **PROMOTIONAL PRICE CUT** — $5.00/$30.00 → **$4.00/$20.00** per MTok (short context), as Sol steps down from flagship status in favor of GPT-6 Astra. Promotional pricing available at least through November 21, 2026. Long context: $10.00/$45.00 → $8.00/$30.00. |
| 2026-09-07 | OpenAI | **gpt-5.6-cyber** | 🆕 **PRICING PUBLISHED** — $12.50/$1.25 cached/$75.00 per MTok (short context only), previously unpriced. |
| 2026-09-07 | Anthropic | **Claude Fable 5.1 / Mythos 5.1** | 🆕 **NEW MODELS** — Launched September 1, 2026, replacing Fable 5/Mythos 5 as Anthropic's most advanced models. Same $10.00/$50.00 base price, but cache-read pricing cut 75% (from $1.00/MTok to $0.25/MTok). |
| 2026-09-07 | Anthropic | **Claude Sonnet 5** | ✅ **PRICING CONFIRMED PERMANENT** — The $2.00/$10.00 introductory rate is now permanent; the scheduled September 1, 2026 increase to $3.00/$15.00 will not occur. |
| 2026-09-07 | Mistral | **Z.ai GLM-5.2** | 🆕 **NEW MODEL** — Mistral's first third-party hosted open model (announced Aug 11, 2026), $1.40/$0.14 cached/$4.40 per MTok, 1M context. |
| 2026-09-07 | Mistral | **OCR 4.1** | 🆕 **NEW MODEL** — Supersedes OCR 4.0 as flagship OCR; identical pricing ($4/$2/$5 per 1K pages); adds block-level confidence scores. |
| 2026-08-03 | OpenAI | **GPT-5.6 Terra / Luna** | 📉 **PRICE CUTS** — Terra: $2.50/$15.00 → $2.00/$12.00. Luna: $1.00/$6.00 → $0.20/$1.20 (~80% cut). |
| 2026-07-27 | Anthropic | **Claude Opus 5** | 🆕 **NEW MODEL** — Launched July 24, 2026 at $5.00/$25.00, replacing Opus 4.8 as Max default/strongest-on-Pro. |
| 2026-07-14 | OpenAI | **GPT-5.6 (Sol/Terra/Luna)** | 🆕 **REACHED GENERAL AVAILABILITY — July 9, 2026.** |
| 2026-06-30 | Anthropic | **Claude Sonnet 5** | 🆕 NEW MODEL — Launched June 30, 2026, introductory pricing $2/$10 (later made permanent Sept 1, 2026). |
| 2026-04-29 | Mistral | **Mistral Medium 3.5** | 🆕 LAUNCHED — $1.50/$7.50. 256K context. 128B dense. |

> ℹ️ For the full historical change log (entries prior to July 2026), see the git history of this file or the individual provider model-card files, which retain complete per-refresh detail.

---

## ℹ️ Notes
- 📝 **December 21, 2026 (refresh #44):** Re-verified Anthropic, OpenAI, and Mistral directly against live pricing/model/deprecation pages. **OpenAI:** GPT-Live-1.2 launched (Dec 18, 2026), the new full-duplex voice model with native live-video understanding, now the default voice model for ChatGPT/Codex/dots; $0.05/min active audio, $0.07/min active audio+video, $0.02/min standby; GPT-Live-1.1 remains active (🔄 replaced as default, no formal deprecation notice yet). All other OpenAI pricing (GPT-6.3 Astra, GPT-6.2 Sol, GPT-6.1 Terra, GPT-6 Luna/Cyber/Rosalind, deprecations table) re-confirmed unchanged. **Mistral:** Mistral 5 Flash and Mistral 5 Nano — the "NemoChonks" — launched (Dec 17, 2026) in Public Preview, co-developed with NVIDIA's Nemotron Coalition; Flash at $0.21/$0.60 per MTok, Nano at $0.105/$0.30 per MTok, both with 1M-token context. All other Mistral pricing and the deprecations table re-confirmed unchanged; the Magistral Small/Medium GA-vs-retired discrepancy remains unresolved. **Anthropic:** No pricing or lineup changes — a Dec 18, 2026 safety post confirmed a next Opus model is coming (will block pretraining-research assistance) but gave no name, date, or price. Google Gemini and OpenRouter Picks tables were **not** re-verified this cycle and reflect prior figures.
- 📝 **December 15, 2026 (refresh #43):** Re-verified Anthropic, OpenAI, and Mistral directly against live pricing/model/deprecation pages. **OpenAI:** GPT-6.3 Astra launched (Dec 11, 2026), the new flagship, replacing GPT-6.2 Astra in the model catalog's highlighted lineup at the same $8/$40 per MTok price — adds native audio+video understanding and a persistent reasoning mode (up to 24h); GPT-6.2 Astra remains fully active (now 🔄 replaced, still has Ultrafast); the `gpt-5`/`gpt-5-mini`/`gpt-5-nano`/`gpt-5-pro`/`o3`/`o3-pro` family's Dec 11, 2026 shutdown date has passed (confirmed retired); self-serve fine-tuning job creation access was restricted today per the cutoff moved up to Dec 15, 2026. **Anthropic:** No changes — full active lineup and deprecations table re-confirmed byte-for-byte against the Dec 7 refresh. **Mistral:** No changes — full pricing and deprecations table re-confirmed; the Magistral Small/Medium GA-vs-retired discrepancy remains unresolved. Google Gemini and OpenRouter Picks tables were **not** re-verified this cycle and reflect prior figures.
- 📝 **December 7, 2026 (refresh #42):** Re-verified Anthropic, OpenAI, and Mistral directly against live pricing/model/deprecation pages. **Anthropic and Mistral:** No changes since the Dec 3 refresh. **OpenAI:** one newly-published feature-level deprecation — GPT-5.2, GPT-5.4, and GPT-5.4 mini running EU data residency with `service_tier: fast`/`priority` are deprecated (notice Nov 18, 2026), shutting down January 11, 2027; a narrow endpoint-configuration change that doesn't affect global pricing. Google Gemini and OpenRouter Picks tables were **not** re-verified this cycle and reflect prior figures.
- 📝 **December 3, 2026 (refresh #41):** First refresh since October 12. Re-verified Anthropic, OpenAI, and Mistral directly against live pricing/model/deprecation pages. **Anthropic:** Claude Fable 5.2/Mythos 5.2 launched (Nov 9) replacing Fable 5.1/Mythos 5.1; Claude Sonnet 4.5 is now retired (Nov 30 date passed); Claude Opus 4.5 newly deprecated (retires Jan 22, 2027). **OpenAI:** GPT-6.2 Astra/Sol and GPT-6.1 Terra launched (Nov 17 / ~Nov 2026), replacing GPT-6 Astra, GPT-6.1 Sol, and GPT-5.6 Terra; GPT-6 Cyber and GPT-6 Rosalind are now live; GPT-4o/4o mini/4.1/4.1 mini newly deprecated (shut down Jan 14, 2027); the `gpt-5`/`o3`/`o3-pro` family shuts down Dec 11, 2026; GPT-5.6 Terra/Sol/Luna/Cyber no longer appear on OpenAI's redesigned pricing pages with no formal deprecation notice yet. **Mistral:** Large 4 reached GA (Nov 5) at a settled $0.70/$2.10 price; Large 3 and Medium 3.5 newly deprecated (→ Large 4); Codestral newly deprecated with no replacement listed; GLM-5.4, GLM 5.3 Flash, and DeepSeek V4.1 Flash 1017 added to the platform; OCR 3's status corrected from legacy to confirmed-active. Google Gemini and OpenRouter Picks tables were **not** re-verified this cycle and reflect prior figures.
- All prices are in **USD** per million tokens (MTok) unless stated otherwise.
- **Batch API discounts (50%)** apply at Anthropic, OpenAI, Mistral, and Google Gemini.
- **Prompt/context caching** discounts now apply broadly. As of Sept 21, 2026, **Mistral's own native models publish cached-input pricing for the first time** (90% off) — this was previously exclusive to third-party-hosted GLM models on Mistral's platform. OpenAI's GPT-6/GPT-5.6 generation uses a cache-write-at-1.25× model, with improved default cache-hit rates and a 30-minute reuse window added Sept 22, 2026. Anthropic's Fable 5.1/Mythos 5.1 cut cache-read pricing to 0.025× (from 0.1×), and Opus 5.5 cut cache-read pricing to 0.05× — the cheapest cache reads of any tracked provider remain Fable 5.1/Mythos 5.1.
- Enterprise/volume pricing available from all providers on request.
- **OpenAI GPT-6, GPT-5.6, GPT-5.5, and GPT-5.4** have short-context (<~270–272K) and long-context (>~270–272K) pricing tiers.
- **OpenAI service tiers:** Priority/Fast mode → Standard → Batch/Flex (50% off).
- **OpenAI now has multiple deprecation waves in flight:** September 24, 2026 (Sora-2, Sora-2-Pro, Videos API — no replacement), October 23, 2026 (o1, o3-mini, o1-pro, o4-mini, gpt-4.1-nano, gpt-image-1, legacy GPT-4/3.5 family), and a **separate, later** December 11, 2026 wave (o3, o3-pro, and the original dated GPT-5/mini/nano/pro snapshots).
- **Google Gemini Pro** models double input cost for prompts >200K tokens.
- **Mistral** processes API data in the EU by default, with **Regional Endpoints now GA** for EU/US choice (+10% surcharge), and a new SLA-backed **Priority Tier** in public preview.
- **Anthropic** offers US-only inference at 1.1× pricing via `inference_geo: "us"` parameter.
- **Tool/agent pricing is additive:** Anthropic Web Search ($10/1K searches), Code Execution, Computer/Browser use tools, and Claude Managed Agents ($0.08/session-hour); OpenAI Web Search ($10–25/1K calls), Computer Use, Containers, File Search, GPT-Live-1 sessions ($0.05/min), and the Agents API (no extra fee); Mistral Agent API (Web Search/Code Execution at $30/1K calls, Libraries, Image Generation) all bill on top of standard per-model token rates.
- ⚠️ Models marked **RETIRED** return API errors. **DEPRECATED** = end-of-life published. **LEGACY** = still accessible but in provider's legacy section. **SUSPENDED** = access halted by external directive. **🔄 REPLACED** = superseded by a newer default/recommended model but still active and not deprecated. **🔓 RESTORED** = a previously suspended model has regained access. **📉 PRICE CUT** = confirmed price decrease on an active model.
- 🆕 **Unpriced/discovery-only items** (e.g., Mistral's Shieldstral 1.0 and Robostral Navigate) are noted for awareness but are **not** given a full tracked model card until the provider publishes official pricing/specs.
- 🆕 **September 23, 2026 — OpenAI:** Confirmed a new deprecation — the Videos API, `sora-2`, and `sora-2-pro` shut down September 24, 2026 with no replacement model listed. Also directly verified GPT-5.6 Terra's own model page: unchanged, still labeled "Default," no GPT-6 equivalent.
- 🆕 **September 22, 2026 — Anthropic:** Claude Opus 5.5 launched, replacing Claude Opus 5 as the leading model at $4.00/$20.00 (20% cheaper) with $0.20/MTok cache reads (60% cheaper); Opus 5 is now 🔄 REPLACED but fully active.
- 🆕 **September 22, 2026 — OpenAI:** GPT-6 Sol and GPT-6 Luna launched, each 50% cheaper than the GPT-5.6 promotional rates they replace; GPT-5.6 Terra is unchanged (no GPT-6 Terra yet); improved prompt caching shipped for the whole GPT-6 family (higher hit rates, 30-minute reuse window).
- ⚠️ **September 21, 2026 — major Mistral corrections:** Devstral 2, Devstral Small 2, and the entire Magistral family (all versions) were confirmed **RETIRED July 31, 2026** — this repo had previously (incorrectly) carried them as Active across several refreshes. Mistral Medium 3/3.1 were confirmed **RETIRED August 31, 2026** (previously only "Legacy"). Mistral Small 3.2 and Mistral NeMo 12B were also confirmed RETIRED July 31, 2026.
- 🆕 **September 21, 2026 — OpenAI:** confirmed a second, later deprecation wave shuts down `o3`, `o3-pro`, and the original dated GPT-5 snapshot family on **December 11, 2026** (notice issued June 11, 2026); GPT-5.5 will retire from ChatGPT/ChatGPT Work/Codex on **October 14, 2026** but the API is unaffected; "Astra for Law" launched as a GPT-6-Astra-based vertical solution.
- 🆕 **September 17, 2026:** Anthropic opened its **Life Sciences Verification Program (LSVP)** in beta for Mythos/Opus/Sonnet access with relaxed biology-work safeguards.
- ⚠️ **September 14, 2026:** Confirmed via OpenAI's official Deprecations page that **`o4-mini` and `GPT-4.1 nano` are deprecated and shut down October 23, 2026** — both moved from Active to Legacy, alongside `o1`, `o3-mini`, `o1-pro`, and `gpt-image-1` (same shutdown date) and `gpt-5.4-cyber` (shuts down Oct 1, 2026).
- 🆕 **September 10, 2026:** OpenAI launched **GPT-Live-1 in the API** ($0.05/min) and the new **Agents API** (public beta, no added fees).
- 🆕 **September 3, 2026:** OpenAI launched **GPT-6 Astra**, its new flagship model and first to reach "Critical" cybersecurity capability status; GPT-5.6 Sol was demoted to a promotional $4.00/$20.00 price point.
- 🆕 **September 1, 2026:** Anthropic launched **Claude Fable 5.1 and Mythos 5.1**, cutting cache-read pricing 75% versus Fable 5/Mythos 5; **Claude Sonnet 5's $2/$10 pricing was confirmed permanent.**
- 📝 **October 12, 2026:** This refresh independently re-verified Anthropic, OpenAI, and Mistral pricing directly against each provider's live pricing/docs pages. **Key finding:** Anthropic's official pricing table now shows **Claude Sonnet 5.5's cache-read price cut from $0.20/MTok to $0.10/MTok** (a 0.05× multiplier, matching Opus 5.5, rather than the standard 0.1× multiplier this tracker previously recorded) — all other Sonnet 5.5 prices are unchanged. OpenAI's pricing page surfaced a second life-sciences model, **`gpt-rosalind-discovery`**, priced identically to `gpt-rosalind-research`; GPT-6 Astra/6.1 Sol/6 Luna and GPT-5.6 Terra pricing were otherwise re-confirmed unchanged, and OpenAI's Oct 7 "Intelligent UI" rollout to ChatGPT Chat was confirmed to be a non-pricing product feature. Mistral pricing was re-verified with **zero changes** since the October 6 Large 4 launch. Google Gemini and OpenRouter Picks tables reflect the last confirmed figures from a prior refresh and were not re-verified this cycle.
- 📝 **October 7, 2026:** This refresh independently re-verified Anthropic, OpenAI, and Mistral pricing directly against each provider's live pricing/docs pages. **Key findings:** Anthropic launched **Claude Haiku 5.5**, replacing Haiku 4.5 with tiered $0.10/$0.50 (≤100K tokens) pricing, a 1,000,000-token context window, and the cheapest absolute cache-read rate of any Claude model; Haiku 4.5 is now 🔄 REPLACED but fully active. Mistral launched **Mistral Large 4 ("le Chonk")** in public preview, a 1T-parameter (49B active) natively multimodal hybrid instruct/reasoning MoE at promotional pricing, with open weights due October 27, 2026. OpenAI pricing was re-verified with **zero changes**; a new **Decisions API** (public beta), powered by `gpt-6-luna` and billed input-tokens-only at $0.10/MTok, was added. Google Gemini and OpenRouter Picks tables reflect the last confirmed figures from a prior refresh and were not re-verified this cycle.
- 📝 **October 5, 2026:** This refresh independently re-verified Anthropic, OpenAI, and Mistral pricing directly against each provider's live pricing/docs pages. **Key findings:** Anthropic launched **Claude Sonnet 5.5** (Sept 28) at the same $2/$10 price as Sonnet 5, running 30%+ faster with a 70.6% Terminal-Bench 4.0 score; Sonnet 5 is now 🔄 REPLACED, and Claude Sonnet 4.5 was deprecated (Sept 30) with a November 30, 2026 retirement date. OpenAI held **DevDay 2026** (Sept 29), launching **GPT-6.1 Sol** (replacing GPT-6 Sol after just 7 days — same price, cheaper cached input), a priced **Ultrafast** tier for GPT-6 Astra, **Dots** always-on agents, a **Pro 500** plan, and **Private Intelligence**; `GPT-6 Cyber`, despite pre-event reporting, did **not** appear at DevDay and remains unconfirmed. A new OpenAI deprecation wave (Oct 1) was also confirmed for `gpt-5.3-codex`/`gpt-5.1`/`gpt-5.4-nano` (Apr 1, 2027 shutdown) and legacy TTS models (Jan 6, 2027 shutdown). Mistral deprecated **Z.ai GLM 5.2** (retiring Oct 31, 2026, superseded by GLM 5.3 at the same price), and this refresh additionally discovered that **Mixtral 8×7B/8×22B and OCR 4.0 are now confirmed retired/deprecated** in Mistral's own model-lifecycle table — correcting prior tracking that listed them as active. Mistral's Leanstral 1.5 retirement (Sept 30) is now confirmed to have occurred. Google Gemini and OpenRouter Picks tables reflect the last confirmed figures from a prior refresh and were not re-verified this cycle.
- 📝 **September 28, 2026:** This refresh independently re-verified Anthropic, OpenAI, and Mistral pricing against each provider's live pricing/docs pages and news feeds. **Key finding:** the Sora-2/Sora-2-Pro/Videos API deprecation confirmed last cycle has now actually taken effect (Sept 24 shutdown date passed, no replacement listed); discovered an unpriced report that OpenAI is alpha-testing a fourth cybersecurity model, `GPT-6 Cyber`, with a possible DevDay preview on Sept 29 — not tracked as a card pending official pricing. Anthropic and Mistral pricing were re-verified with **zero changes**; Claude Sonnet 5.5/Haiku 5.5 remain confirmed-but-unpriced, and Mistral's Leanstral 1.5 retirement (Sept 30) is now 2 days out. Google Gemini and OpenRouter Picks tables reflect the last confirmed figures from a prior refresh and were not re-verified this cycle.
- 📝 **September 23, 2026:** This refresh independently re-verified Anthropic, OpenAI, and Mistral pricing against each provider's live pricing/docs pages and news feeds. **Key finding:** OpenAI's Videos API, Sora-2, and Sora-2-Pro are confirmed deprecated, shutting down September 24, 2026 with no replacement model listed; GPT-5.6 Terra was directly re-confirmed unchanged via its own model page. Anthropic and Mistral pricing were re-verified with **zero changes** since the September 22 refresh. Google Gemini and OpenRouter Picks tables reflect the last confirmed figures from a prior refresh and were not re-verified this cycle.
- 📝 **September 22, 2026:** This refresh independently re-verified Anthropic, OpenAI, and Mistral pricing against each provider's live pricing/docs pages and news feeds. **Key changes:** Anthropic launched **Claude Opus 5.5**, replacing Claude Opus 5 as the leading model at $4.00/$20.00 per MTok (20% cheaper) with $0.20/MTok cache reads (60% cheaper) — Opus 5 is now 🔄 REPLACED but remains fully active; Sonnet 5.5 and Haiku 5.5 are announced to follow. OpenAI launched **GPT-6 Sol** ($2.00/$10.00) and **GPT-6 Luna** ($0.10/$0.50), each 50% cheaper than the GPT-5.6 promotional rates they replace, and shipped improved GPT-6 prompt caching (higher hit rates, 30-minute reuse window) — **there is no GPT-6 Terra**, so GPT-5.6 Terra remains OpenAI's un-replaced mid-tier "Default" model. Mistral pricing was re-verified with **zero changes** since the September 21 correction cycle. Google Gemini and OpenRouter Picks tables reflect the last confirmed figures from a prior refresh and were not re-verified this cycle.
- 📝 **September 21, 2026:** This refresh independently re-verified Anthropic, OpenAI, and Mistral pricing against each provider's live pricing/docs pages, plus each provider's news feed and (for OpenAI) the official Deprecations page. **Key changes:** OpenAI confirmed a second Dec 11, 2026 deprecation wave (o3/o3-pro/GPT-5 snapshots) and GPT-5.5's Oct 14 ChatGPT/Codex retirement (API unaffected), plus the new "Astra for Law" vertical; Mistral's tracker received **major corrections** — Devstral/Magistral (all versions), Mistral Medium 3/3.1, Small 3.2, and NeMo 12B are all now correctly marked RETIRED, Z.ai GLM-5.3 was added, native cached-input pricing was discovered, and Mistral Moderation 2 was corrected to Free. Anthropic pricing was re-verified with **zero changes** — its only news was non-pricing (LSVP beta, Accenture partnership, R&D index, Cowork/chat merge). Google Gemini and OpenRouter Picks tables reflect the last confirmed figures from a prior refresh and were not re-verified this cycle.
