# 🟢 OpenAI — Model Cards

> **Last updated:** 2026-12-21
> **Source:** https://developers.openai.com/api/docs/pricing · https://developers.openai.com/api/docs/models · https://developers.openai.com/api/docs/models/all · https://developers.openai.com/api/docs/models/gpt-6.3-astra · https://developers.openai.com/api/docs/deprecations · https://developers.openai.com/api/docs/guides/latest-model · https://openai.com/index/introducing-gpt-live-1-2/ · https://openai.com/news/
> **Scraped / verified:** 2026-12-21 — ✅ Re-fetched the live `developers.openai.com/api/docs/pricing`, `/api/docs/models`, `/api/docs/models/all`, and `/api/docs/deprecations` pages directly. 🆕 **GPT-Live-1.2 launched December 18, 2026** — OpenAI's new full-duplex voice model, adding native live-video understanding (the model can listen, speak, and see at once) on top of GPT-Live-1.1's full-duplex audio. Priced at **$0.05/minute active audio, $0.07/minute active audio+video, $0.02/minute standby** (billed per second; backend reasoning/tool model billed separately at standard token rates). Now the default voice model for ChatGPT Plus/Pro/Business/Enterprise and powers voice in Codex and dots; a lighter "GPT-Live-1.2 Quip" variant is the default for Free/Go tiers (ChatGPT-only, not separately priced on the API). Adds a new \`speech_eagerness\` API parameter and 10 new API voices (40 total). GPT-Live-1.1 remains ✅ active and priced (unchanged at $0.05/minute active, $0.02/minute standby) but 🔄 **now replaced** as the default/flagship voice model; it has **not** received a formal deprecation notice (only the older \`gpt-live-1\` → \`gpt-live-1.1\` deprecation from Dec 1, 2026 is on the books). ✅ **Re-confirmed unchanged:** GPT-6.3 Astra ($8/$40), GPT-6.2 Sol ($2/$10), GPT-6.1 Terra ($1/$5), GPT-6 Luna ($0.10/$0.50), GPT-6 Cyber ($20/$100), GPT-6 Rosalind ($10/$50), GPT-Image-2.6 pricing, GPT-Realtime-2.1 pricing, and the full deprecations table — no changes since the Dec 15 refresh. ⚠️ GPT-5.6 Terra/Sol/Luna/Cyber, GPT-5.5, GPT-5.5 Pro, and the GPT-5.4 family remain off the live pricing/model pages with no formal deprecation notice published — unchanged from the Dec 15 refresh.

All prices are **USD per million tokens (MTok)** unless noted. Batch API gives a flat **50% discount**. Flex (beta, winding down — not available on GPT-6.1/6.2-generation models) also gives 50% off where still offered. Cached input tokens get **90–95% off** depending on model.

> **Context tiers for GPT-6.x models:** Standard ("short context") pricing applies for prompts **under ~272K tokens**. The long-context tier applies **2× input / 1.5× output** vs. short-context rates.
>
> **Service tiers:** Ultrafast (3× standard for GPT-6.2 Astra/Sol through Feb 28, 2027, then 6×; already 6× for GPT-6 Astra and GPT-6.1 Sol), Fast mode (2× standard; renamed from "Priority processing" July 30, 2026), Standard (default), Batch, and Flex (50% off standard, legacy models only).

> 🆕 **November 17, 2026 — GPT-6.2 Astra and GPT-6.2 Sol launched.** Available immediately in ChatGPT Work and Codex (Plus/Pro/Enterprise/Edu) and via the API (`gpt-6.2-astra`, `gpt-6.2-sol`), with Ultrafast speed available to both from day one — and, for the first time, Ultrafast extended to Pro 200 subscribers (starting with Sol). OpenAI says GPT-6.2 Astra "sets new highs on evals across professional work and scientific research at less than a third of the cost per task of GPT-6 Astra," and that on Agents' Last Exam, 6.2 Astra at `xhigh` scores 5.2 points above GPT-6 Astra at `max`, at under half the cost per task. GPT-6 Astra and GPT-6.1 Sol remain fully active (🔄 now replaced).
>
> 🆕 **GPT-6.1 Terra launched**, a new flagship-tier model "a significant step up from GPT-5.6 Terra," combining visual reasoning, precise computer use, and natural writing. Standard API prices are **50% lower than GPT-5.6 Terra and GPT-6.1 Sol**. At medium effort on Agents' Last Exam, OpenAI reports it scores 15 points higher than GPT-5.6 Terra at about ⅓ the cost, and performs on par with GPT-6 Astra at ~⅒ the price per token.
>
> 🆕 **GPT-6 Cyber launched**, "a major leap in security research," with a 51% relative improvement on ExploitGym over GPT-5.6 Cyber and a "step function" improvement in staying within authorized scope. Available via OpenAI's Daybreak trusted-access program.
>
> 🆕 **GPT-Rosalind relaunched as GPT-6 Rosalind** (~October 30, 2026) — a frontier reasoning model for biology, drug discovery, and translational medicine, running on GPT-6 Astra-class weights with deployment-level refusal relaxation for trusted/vetted organizations (early adopters reported to include Amgen, Moderna, Novo Nordisk, and Thermo Fisher).
>
> 🆕 **Images 2.6 launched** (~early November 2026): GPT-Image-2.6 Sunburst and Flare, generating images up to 50% faster than before, plus new GIF generation. Pricing unchanged from GPT-Image-2.5. GPT-Image-2 is now deprecated (shuts down Feb 10, 2027).
>
> ⚠️ **GPT-4o, GPT-4o mini, GPT-4.1, and GPT-4.1 mini deprecated** (notice Oct 14, 2026) — all four shut down **January 14, 2027**, migrating to `gpt-6-luna`.
>
> ⚠️ **`gpt-5`, `gpt-5-mini`, `gpt-5-nano`, `gpt-5-pro`, `o3`, `o3-pro` shut down December 11, 2026** — OpenAI's updated mapping sends `gpt-5`/`o3`/`o3-pro` → `gpt-6.2-sol`, `gpt-5-mini` → `gpt-6.1-terra`, `gpt-5-nano` → `gpt-6-luna`.

---

## ✅ Active / Recommended Models

### 🆕 GPT-6.3 Astra *(Released December 11, 2026 — New Flagship)*

> OpenAI's flagship model for coding, visual design, and professional work, "designed to solve harder problems with less back-and-forth." Replaces GPT-6.2 Astra as the top recommendation in the model catalog ("if you're not sure where to start, use GPT-6.3 Astra") after OpenAI said it addressed user feedback that 6.2 Astra was hard to work with.

| Field | Value |
|---|---|
| **Model ID** | `gpt-6.3-astra` |
| **Status** | ✅ Active (latest) — **New flagship; replaces GPT-6.2 Astra** |
| **Input price (short ctx <272K)** | $8.00 / MTok *(same as GPT-6.2 Astra)* |
| **Cached input (short)** | $0.40 / MTok *(0.05× multiplier)* |
| **Cache write (30m)** | $10.00 / MTok |
| **Cache write (12h)** | $20.00 / MTok |
| **Output (short ctx)** | $40.00 / MTok *(same as GPT-6.2 Astra)* |
| **Long ctx (>272K input): input / cached / output** | $16.00 / $0.80 / $60.00 *(2× input, 1.5× output)* |
| **Batch (short: input/output)** | $4.00 / $20.00 *(50% off)* |
| **Fast mode (short: input/output)** | $16.00 / $80.00 *(2×)* |
| **Ultrafast** | ❌ **Not supported** *(unlike GPT-6.2 Astra)* |
| **Context window** | 1,050,000 tokens *(922,000 max input)* |
| **Max output** | 128,000 tokens |
| **Knowledge cutoff** | May 18, 2026 |
| **Reasoning effort** | `low`, `medium`, `high`, `xhigh`, `max`; new **persistent mode** lets it work up to 24h on a single hard problem (Codex, Responses API) |
| **Tools** | Functions, Web search, File search, Computer use; 🆕 native audio + video understanding (perceives motion and sound directly, not just transcripts/frames) |
| **Availability** | ChatGPT Plus/Pro/Business/Enterprise (3× usage vs. GPT-6.2 Astra), Codex, GitHub Copilot · OpenAI API (`gpt-6.3-astra`) |
| **Notable** | Doesn't support Flex processing (`service_tier: flex`) or Ultrafast; also powers `gpt-6.3-astra-healthcare` at the same $8/$40 rate |

---

### GPT-6.2 Astra *(🔄 Replaced by GPT-6.3 Astra — still active)*

> Remains fully active and priced, including Ultrafast speed, but no longer appears in the model catalog's highlighted "flagship models" list.

| Field | Value |
|---|---|
| **Model ID** | `gpt-6.2-astra` |
| **Status** | ✅ Active — 🔄 Replaced by GPT-6.3 Astra as flagship (Dec 11, 2026) |
| **Input price (short ctx <272K)** | $8.00 / MTok |
| **Cached input (short)** | $0.40 / MTok *(0.05× multiplier)* |
| **Cache write (30m)** | $10.00 / MTok |
| **Cache write (12h)** | $20.00 / MTok |
| **Output (short ctx)** | $40.00 / MTok |
| **Batch (short: input/output)** | $4.00 / $20.00 *(50% off)* |
| **Fast mode (short: input/output)** | $16.00 / $80.00 *(2×)* |
| **Ultrafast (short: input/output)** | $24.00 / $120.00 *(3× promotional, through Feb 28, 2027)* → $48.00 / $240.00 *(6× list rate from Mar 1, 2027)* |
| **Context window** | 1,050,000 tokens |
| **Max output** | 128,000 tokens |
| **Knowledge cutoff** | May 18, 2026 |
| **Reasoning effort** | `low`, `medium`, `high`, `xhigh`, `max` |
| **Tools** | Functions, Web search, File search, Computer use |
| **Availability** | ChatGPT Work/Codex, Ultrafast on Pro 200+ · OpenAI API (`gpt-6.2-astra`) · Microsoft Azure/Foundry · AWS Bedrock |
| **Notable** | Doesn't support Flex processing (`service_tier: flex`); also powers `gpt-6.2-astra-law` and `gpt-6.2-astra-healthcare` at the same $8/$40 rate |

---

### 🆕 GPT-6.2 Sol *(Released November 17, 2026 — Everyday Work at Lower Cost)*

> OpenAI's "go-to model for everyday work, from coding to powering agents at scale." Replaces GPT-6.1 Sol as the recommended cost/intelligence balance.

| Field | Value |
|---|---|
| **Model ID** | `gpt-6.2-sol` |
| **Status** | ✅ Active — **Replaces GPT-6.1 Sol** |
| **Input price (short ctx)** | $2.00 / MTok *(unchanged from GPT-6.1 Sol)* |
| **Cached input (short)** | $0.10 / MTok *(unchanged — 0.05× multiplier)* |
| **Cache write (30m)** | $2.50 / MTok |
| **Cache write (12h)** | $5.00 / MTok |
| **Output (short ctx)** | $10.00 / MTok *(unchanged from GPT-6.1 Sol)* |
| **Batch (short: input/output)** | $1.00 / $5.00 *(50% off)* |
| **Fast mode (short: input/output)** | $4.00 / $20.00 *(2×)* |
| **Ultrafast (short: input/output)** | $6.00 / $30.00 *(3× promotional, through Feb 28, 2027)* → $12.00 / $60.00 *(6× list rate from Mar 1, 2027)* |
| **Context window** | 1,050,000 tokens |
| **Max output** | 128,000 tokens |
| **Knowledge cutoff** | June 1, 2026 |
| **Reasoning effort** | `low`, `medium`, `high`, `xhigh`, `max` |
| **Tools** | Functions, Web search, File search, Computer use |
| **Availability** | ChatGPT Work/Codex, Ultrafast now also on Pro 200 subscribers · OpenAI API (`gpt-6.2-sol`) |
| **Notable** | Recommended replacement for the deprecated `gpt-5`, `gpt-5-pro`, `o3`, `o3-pro`, `gpt-5.3-codex`, and `gpt-5.1` |

---

### 🆕 GPT-6.1 Terra *(Released ~November 2026 — Fast, Efficient, 50% Cheaper)*

> "A significant step up from GPT-5.6 Terra," built for visual reasoning, precise computer use, and natural writing. Now part of OpenAI's flagship model lineup alongside Astra, Sol, and Luna.

| Field | Value |
|---|---|
| **Model ID** | `gpt-6.1-terra` |
| **Status** | ✅ Active — **Replaces GPT-5.6 Terra as OpenAI's balanced/"Default" model** |
| **Input price (short ctx)** | 📉 **$1.00 / MTok** *(50% cheaper than GPT-5.6 Terra's $2.00)* |
| **Cached input (short)** | $0.05 / MTok |
| **Cache write (30m)** | $1.25 / MTok |
| **Cache write (12h)** | $2.50 / MTok |
| **Output (short ctx)** | 📉 **$5.00 / MTok** *(58% cheaper than GPT-5.6 Terra's $12.00)* |
| **Batch (short: input/output)** | $0.50 / $2.50 *(50% off)* |
| **Context window** | 1,050,000 tokens |
| **Max output** | 128,000 tokens |
| **Knowledge cutoff** | June 1, 2026 |
| **Reasoning effort** | `none`, `low`, `medium`, `high`, `xhigh`, `max` |
| **Tools** | Functions, Web search, File search, Computer use |
| **Notable** | At medium effort, scores 15 points higher than GPT-5.6 Terra on Agents' Last Exam at ~⅓ the cost; matches GPT-6 Astra at ~⅒ the price per token; at max effort, OpenAI says it's 3×+ more token-efficient than Claude Opus 5.5 at ¼ the price/token (~9× lower cost per task). Official migration target for `gpt-5-mini`. |

---

### GPT-6 Astra *(🔄 Replaced by GPT-6.2 Astra — still active)*

| Field | Value |
|---|---|
| **Model ID** | `gpt-6-astra` |
| **Status** | ✅ Active — 🔄 Replaced by GPT-6.2 Astra as flagship (Nov 17, 2026) |
| **Input price (short ctx)** | $10.00 / MTok |
| **Cached input (short)** | $1.00 / MTok |
| **Cache write (30m / 12h)** | $12.50 / $25.00 per MTok |
| **Output (short ctx)** | $50.00 / MTok |
| **Fast mode (short: input/output)** | $20.00 / $100.00 |
| **Ultrafast (short: input/output)** | $60.00 / $300.00 *(6× standard)* |
| **Batch (short: input/output)** | $5.00 / $25.00 |
| **Context window** | 1,050,000 tokens |
| **Max output** | 128,000 tokens |
| **Also powers** | `gpt-6-astra-law` (legal), `gpt-6-astra-healthcare` (healthcare) at the same $10/$50 rate |
| **Availability** | ChatGPT Plus/Pro/Business/Enterprise · OpenAI API · Microsoft Azure/Foundry · AWS Bedrock |

---

### GPT-6.1 Sol *(🔄 Replaced by GPT-6.2 Sol — still active)*

| Field | Value |
|---|---|
| **Model ID** | `gpt-6.1-sol` |
| **Status** | ✅ Active — 🔄 Replaced by GPT-6.2 Sol (Nov 17, 2026) |
| **Input price (short ctx)** | $2.00 / MTok |
| **Cached input (short)** | $0.10 / MTok |
| **Output (short ctx)** | $10.00 / MTok |
| **Batch (short: input/output)** | $1.00 / $5.00 |
| **Fast mode (short: input/output)** | $4.00 / $20.00 |
| **Context window** | 1,050,000 tokens |
| **Also powers** | `gpt-6.1-sol-healthcare` at the same $2/$10 rate |
| **Availability** | ChatGPT Work, Codex, GitHub Copilot, OpenAI API |

---

### GPT-6 Luna *(✅ Confirmed unchanged — Cost-Sensitive, High-Volume)*

| Field | Value |
|---|---|
| **Model ID** | `gpt-6-luna` |
| **Status** | ✅ Active — most efficient flagship-family model; default for ChatGPT Free/Go desktop app |
| **Input (short ctx)** | $0.10 / MTok |
| **Cached input (short)** | $0.01 / MTok |
| **Output (short ctx)** | $0.50 / MTok |
| **Batch (short: input/output)** | $0.05 / $0.25 |
| **Context window** | 1,050,000 tokens |
| **Max output** | 128,000 tokens |
| **Knowledge cutoff** | May 18, 2026 |
| **Reasoning effort** | `none`, `low`, `medium`, `high`, `xhigh`, `max` |
| **Availability** | ChatGPT Free/Go (desktop app) · ChatGPT Work · Codex · OpenAI API |
| **Notable** | Recommended migration target for `gpt-5-nano`, `gpt-4o`, `gpt-4o-mini`, `gpt-4.1`, `gpt-4.1-mini` (all now deprecated); also powers the Decisions API |

---

### 🆕 GPT-6 Cyber *(Launched ~early November 2026 — Daybreak Trusted Access)*

> OpenAI's cybersecurity model for authorized vulnerability research, fix development, and staying within researcher-set scope. Supersedes GPT-5.6 Cyber.

| Field | Value |
|---|---|
| **Model ID** | `gpt-6-cyber` |
| **Status** | ✅ Active — Trusted access via OpenAI Daybreak |
| **Input price** | $20.00 / MTok |
| **Cached input** | $2.00 / MTok |
| **Cache write (30m / 12h)** | $25.00 / $50.00 per MTok |
| **Output price** | $100.00 / MTok |
| **Notable** | 51% relative improvement over GPT-5.6 Cyber on ExploitGym; "step function" improvement in staying within authorized scope; GPT-5.6 Cyber no longer listed on the live pricing/model pages |

---

### 🆕 GPT-6 Rosalind *(Relaunched ~October 30, 2026 — Life Sciences, Trusted Access)*

| Field | Value |
|---|---|
| **Model ID** | `gpt-6-rosalind` |
| **Status** | ✅ Active — Trusted access only; replaces `gpt-rosalind-research` / `gpt-rosalind-discovery` |
| **Input price** | $10.00 / MTok *(up from $5.00 for the prior GPT-Rosalind Research/Discovery models)* |
| **Cached input** | $1.00 / MTok |
| **Cache write (30m / 12h)** | $12.50 / $25.00 per MTok |
| **Output price** | $50.00 / MTok |
| **FedRAMP endpoints** | +10% uplift over global rates |
| **Notable** | Runs on GPT-6 Astra-class weights with refusal policies relaxed by deployment settings for vetted organizations; reported early adopters include Amgen, Moderna, Novo Nordisk, and Thermo Fisher |

---

### Legal & Healthcare model configurations

| Model | Input | Output | Cached | Notes |
|---|---|---|---|---|
| `gpt-6.3-astra-healthcare` | $8.00 | $40.00 | $0.40 | 🆕 New (Dec 11, 2026); promotional pricing through Dec 31, 2026 |
| `gpt-6.2-astra-law` | $8.00 | $40.00 | $0.40 | Promotional pricing through Dec 31, 2026 |
| `gpt-6-astra-law` | $10.00 | $50.00 | $1.00 | Prior generation, still active |
| `gpt-6.2-astra-healthcare` | $8.00 | $40.00 | $0.40 | Promotional pricing through Dec 31, 2026 |
| `gpt-6.2-sol-healthcare` | $2.00 | $10.00 | $0.10 | Promotional pricing through Dec 31, 2026 |
| `gpt-6-astra-healthcare` | $10.00 | $50.00 | $1.00 | Prior generation, still active |
| `gpt-6.1-sol-healthcare` | $2.00 | $10.00 | $0.10 | Prior generation, still active |
| `chat-latest` | $5.00 | $30.00 | $0.50 | ChatGPT-specific model mapping |

---

### ⚠️ GPT-5.6 Terra / Sol / Luna / Cyber *(no longer listed on pricing/model pages — presumed superseded)*

> As of this scrape, GPT-5.6 Terra, GPT-5.6 Sol, GPT-5.6 Luna, and GPT-5.6 Cyber no longer appear anywhere on `developers.openai.com/api/docs/pricing` or `/api/docs/models`, replaced in the flagship/specialized line-ups by GPT-6.1 Terra, GPT-6.2 Sol, GPT-6 Luna, and GPT-6 Cyber respectively. **No dedicated shutdown-date entry for the GPT-5.6 family has appeared on the Deprecations page yet** — their precise lifecycle status (silently retired vs. still callable but unlisted) is unconfirmed. Treat as superseded and migrate.

| Model | Last confirmed pricing (Oct 12, 2026) | Migration |
|---|---|---|
| `gpt-5.6-terra` | $2.00 / $12.00 | → `gpt-6.1-terra` ($1.00/$5.00 — 50%+ cheaper) |
| `gpt-5.6-sol` | $4.00 / $20.00 | → `gpt-6.2-sol` ($2.00/$10.00 — 50% cheaper) |
| `gpt-5.6-luna` | $0.20 / $1.20 | → `gpt-6-luna` ($0.10/$0.50) |
| `gpt-5.6-cyber` | $12.50 / $75.00 | → `gpt-6-cyber` (Daybreak) |

---

### GPT-5.5 *(no longer listed on the live pricing page — last confirmed pricing retained)*

| Field | Value |
|---|---|
| **Model ID** | `gpt-5.5` |
| **Status** | ⚠️ Removed from ChatGPT/ChatGPT Work/Codex Oct 14, 2026; not deprecated on the Deprecations page, but no longer shown on the redesigned pricing/model-catalog pages |
| **Input/Output price (last confirmed)** | $5.00 / $30.00 (short ctx), $10.00 / $45.00 (long ctx) per MTok |
| **Context window** | 1,000,000 tokens |
| **Migration** | → `gpt-6.2-sol` |

### GPT-5.5 Pro / GPT-5.4 family / GPT-4.1 family *(not on the redesigned pricing page — last confirmed pricing; GPT-4.1/4.1 mini now formally deprecated)*

| Model | Input (std/long) | Output (std/long) | Context | Status |
|---|---|---|---|---|
| `gpt-5.5-pro` | $30.00 / $60.00 | $180.00 / $270.00 | 1,000,000 | Last confirmed Oct 12; not on new pricing page |
| `gpt-5.4` | $2.50 / $5.00 | $15.00 / $22.50 | 1,000,000 | Last confirmed Oct 12; not on new pricing page |
| `gpt-5.4-pro` | $30.00 / $60.00 | $180.00 / $270.00 | 1,050,000 | Last confirmed Oct 12; not on new pricing page |
| `gpt-5.4-mini` | $0.75 | $4.50 | 400,000 | Last confirmed Oct 12; not on new pricing page |
| `gpt-5.4-nano` | $0.20 | $1.25 | 400,000 | ⚠️ Deprecated Oct 1, 2026 — shuts down **Apr 1, 2027** → `gpt-6-luna` |
| `gpt-4.1` | $2.00 | $8.00 | 1,040,000 | ⚠️ **Newly deprecated (notice Oct 14, 2026) — shuts down Jan 14, 2027** → `gpt-6-luna` |
| `gpt-4.1-mini` | $0.40 | $1.60 | 1,000,000 | ⚠️ **Newly deprecated (notice Oct 14, 2026) — shuts down Jan 14, 2027** → `gpt-6-luna` |
| `gpt-4o` | — | — | 128,000 | ⚠️ **Newly deprecated (notice Oct 14, 2026) — shuts down Jan 14, 2027** → `gpt-6-luna` |
| `gpt-4o-mini` | — | — | 128,000 | ⚠️ **Newly deprecated (notice Oct 14, 2026) — shuts down Jan 14, 2027** → `gpt-6-luna` |

---

## 🎙️ Multimodal, Realtime & Specialized Models

### 🆕 GPT-Live-1.2 *(Full-Duplex Voice + Live Video — Launched December 18, 2026)*

$0.05/minute active audio, $0.07/minute active audio+video, $0.02/minute standby — billed per second. The extra $0.02 applies only while the caller is sharing video. Backend reasoning/tool-calling model billed separately at standard token rates. Adds native full-duplex live-video understanding (listen, speak, and see at once), a `speech_eagerness` parameter to tune response pace, and 10 new API voices (40 total). Now the default voice model for ChatGPT Plus/Pro/Business/Enterprise, Codex, and dots; a ChatGPT-only "GPT-Live-1.2 Quip" variant serves Free/Go tiers. Model ID: `gpt-live-1.2`.

### GPT-Live-1.1 *(🔄 Replaced by GPT-Live-1.2 as default — still active)*

$0.05/minute active, $0.02/minute standby — billed per second. Backend reasoning/tool-calling model billed separately at standard token rates. No formal deprecation notice yet. `gpt-live-1` deprecated Dec 1, 2026, shuts down Jun 1, 2027 → `gpt-live-1.1`.

### GPT-Realtime-2.1 / GPT-Realtime-2.1-mini

| Model | Modality | Input | Cached | Output |
|---|---|---|---|---|
| `gpt-realtime-2.1` | Audio | $32.00 | $0.40 | $64.00 |
| | Text | $4.00 | $0.40 | $24.00 |
| | Image | $5.00 | $0.50 | — |
| `gpt-realtime-2.1-mini` | Audio | $10.00 | $0.30 | $20.00 |
| | Text | $0.60 | $0.06 | $2.40 |
| | Image | $0.80 | $0.08 | — |

`gpt-realtime-2` deprecated Dec 1, 2026, shuts down Jun 1, 2027 → `gpt-realtime-2.1`.

### GPT-Realtime-Translate *(Streaming speech-to-speech translation)*

$0.034 / minute.

### 🆕 GPT-Image-2.6 Sunburst / Flare *(Launched ~early November 2026 — Images 2.6)*

Image $8.00 in / $2.00 cached / $30.00 out · Text $5.00 in / $1.25 cached (per MTok) — pricing unchanged from GPT-Image-2.5 Sunburst/Flare, which remain active at the same rate. Up to 50% faster generation and new GIF creation support.

### GPT-Image-2 *(⚠️ Deprecated Nov 10, 2026 — shuts down February 10, 2027)*

Image $4.00 in / $1.00 cached / $15.00 out · Text $2.50 in / $0.625 cached (per MTok). Migrate to `gpt-image-2.6-sunburst` or `gpt-image-2.6-flare`.

### ⚠️ Video generation — Sora-2 / Sora-2-Pro *(❌ SHUT DOWN September 24, 2026)*

| Model | Size | Price/sec (standard) | Price/sec (batch) | Shutdown |
|---|---|---|---|---|
| `sora-2` | 720p | $0.10 | $0.05 | ❌ **Sept 24, 2026 (passed)** |
| `sora-2-pro` | 720p/1024p/1080p | $0.30 / $0.50 / $0.70 | $0.15 / $0.25 / $0.35 | ❌ **Sept 24, 2026 (passed)** |

### Transcription Models

| Model | Pricing | Status |
|---|---|---|
| `gpt-transcribe` | $0.0045 / minute | ✅ Active |
| `gpt-live-transcribe` | $0.017 / minute | ✅ Active |
| `gpt-realtime-whisper` | $0.017 / minute | ✅ Active |
| `gpt-4o-transcribe` | $2.50 input / $10.00 output per MTok | ⚠️ Deprecated Aug 26, 2026 — shuts down **Feb 26, 2027** → `gpt-live-transcribe`/`gpt-transcribe` |
| `gpt-4o-mini-transcribe` | $1.25 input / $5.00 output per MTok | ⚠️ Deprecated Aug 26, 2026 — shuts down **Feb 26, 2027** |
| `whisper-1` | — | ⚠️ Deprecated Aug 26, 2026 — shuts down **Feb 26, 2027** → `gpt-live-transcribe`/`gpt-transcribe` |

### Deep Research / Computer Use / Codex

| Model | Input | Output |
|---|---|---|
| `o3-deep-research` | $5.00 | $20.00 |
| `o4-mini-deep-research` | $1.00 | $4.00 |
| `computer-use-preview` | $1.50 | $6.00 |
| `gpt-5.3-codex` | $1.75 (cached $0.175) | $14.00 — ⚠️ deprecated, shuts down **Apr 1, 2027** → `gpt-6.2-sol` |

---

## 🔧 Tools Pricing

| Tool | Pricing |
|---|---|
| **Web search** (all models) | $10.00 / 1K calls + search content tokens at model rates |
| **Web search preview** (non-reasoning, non-preview) | $25.00 / 1K calls; content tokens free |
| **Containers** | $0.03 (1GB) / $0.12 (4GB) / $0.48 (16GB) / $1.92 (64GB) per 20-min session |
| **File search storage / tool call** | $0.10 / GB-day · $2.50 / 1K calls |
| **GPT-Live-1.1 voice sessions** | $0.05/min active, $0.02/min standby |
| **Agents API** | No additional fee — standard token/tool rates apply |
| **Decisions API** | Powered by `gpt-6-luna` — $0.10/MTok input only; no cache-read, cache-write, or output-token charges |
| **Background mode (2h/8h completion window)** | Eligible GPT-6.2 Astra/Sol, GPT-6.1 Terra, and GPT-6 Luna requests: 30% off Standard (2h window), 40% off Standard (8h window) |

---

## 💰 Fine-tuning *(platform winding down — cutoff moved up)*

| Date | Update |
|---|---|
| May 7, 2026 | New-user fine-tuning creation restricted |
| July 2, 2026 | Job creation restricted to orgs with fine-tuned-model inference in the past 60 days |
| **December 15, 2026** | 🆕 **New cutoff** (moved up from Jan 6, 2027): no organization can create new self-serve fine-tuning jobs after this date. Inference on existing fine-tuned models continues until the underlying base model is deprecated. |

---

## ⚠️ Legacy / Deprecated / Retired Models

### ❌ SHUT DOWN — Videos API, Sora-2, Sora-2-Pro *(shut down September 24, 2026)*

No replacement listed.

### ❌ SHUT DOWN — `gpt-5`/`gpt-5-mini`/`gpt-5-nano`/`gpt-5-pro`, `o3`, `o3-pro` *(shut down December 11, 2026)*

| Model ID | Migration |
|---|---|
| `gpt-5`, `gpt-5-2025-08-07` | → `gpt-6.2-sol` |
| `gpt-5-mini`, `gpt-5-mini-2025-08-07` | → `gpt-6.1-terra` |
| `gpt-5-nano`, `gpt-5-nano-2025-08-07` | → `gpt-6-luna` |
| `gpt-5-pro`, `gpt-5-pro-2025-10-06` | → `gpt-6.2-sol` (`reasoning.mode: pro`) |
| `o3`, `o3-2025-04-16` | → `gpt-6.2-sol` |
| `o3-pro`, `o3-pro-2025-06-10` | → `gpt-6.2-sol` (`reasoning.mode: pro`) |

### 🆕 ⚠️ DEPRECATED — GPT-4o / GPT-4.1 family *(notice Oct 14, 2026 — shuts down January 14, 2027)*

| Model ID | Migration |
|---|---|
| `gpt-4o-2024-08-06`, `gpt-4o-2024-11-20` | → `gpt-6-luna` |
| `gpt-4o-mini-2024-07-18` | → `gpt-6-luna` |
| `gpt-4.1-2025-04-14` | → `gpt-6-luna` |
| `gpt-4.1-mini-2025-04-14` | → `gpt-6-luna` |

### 🆕 ⚠️ DEPRECATED — `gpt-5.5-cyber-preview` *(notice Nov 5, 2026 — shuts down February 1, 2027)*

→ "the most capable cyber model available to you" (`gpt-6-cyber` for Daybreak members)

### 🆕 ⚠️ DEPRECATED — `gpt-image-2` *(notice Nov 10, 2026 — shuts down February 10, 2027)*

→ `gpt-image-2.6-sunburst` or `gpt-image-2.6-flare`

### ⚠️ DEPRECATED — October 1, 2026 wave *(shuts down April 1, 2027)*

| Model ID | Migration (updated this refresh) |
|---|---|
| `gpt-5.3-codex` | → `gpt-6.2-sol` *(was `gpt-6-sol`, now retired)* |
| `gpt-5.1` | → `gpt-6.2-sol` *(was `gpt-6-sol`, now retired)* |
| `gpt-5.4-nano` | → `gpt-6-luna` |

### ⚠️ DEPRECATED — Legacy text-to-speech *(shuts down January 6, 2027)*

`tts-1`, `tts-1-hd`, `gpt-4o-mini-tts-2025-03-20`, `gpt-4o-mini-tts-2025-12-15` → `gpt-realtime-2.1-mini`

### ⚠️ DEPRECATED — Legacy audio/realtime/transcription *(shuts down January 20, 2027 / February 26, 2027)*

| Model family | Shutdown | Replacement |
|---|---|---|
| `gpt-realtime`, `gpt-4o-realtime` | Jan 20, 2027 | `gpt-realtime-2.1` |
| `gpt-realtime-mini`, `gpt-4o-mini-realtime` | Jan 20, 2027 | `gpt-realtime-2.1-mini` |
| `gpt-audio`, `gpt-4o-audio`, `gpt-audio-mini`, `gpt-4o-mini-audio` | Jan 20, 2027 | `gpt-audio-1.5` |
| `whisper-1`, `gpt-4o-transcribe`, `gpt-4o-mini-transcribe`, `gpt-4o-transcribe-diarize` | Feb 26, 2027 | `gpt-live-transcribe` or `gpt-transcribe` |

### 🆕 ⚠️ DEPRECATED — `gpt-realtime-2`, `gpt-live-1` *(notice Dec 1, 2026 — shuts down June 1, 2027)*

→ `gpt-realtime-2.1` / `gpt-live-1.1`

### 🆕 ⚠️ DEPRECATED — GPT-5.2 / GPT-5.4 / GPT-5.4 mini with EU data residency + Fast/Priority *(notice Nov 18, 2026 — shuts down January 11, 2027)*

Feature-level deprecation only: affects **EU data residency endpoints running on `service_tier: fast` or `priority`** for these three models. Global pricing and Standard-tier EU endpoints are unaffected. → same models on EU data residency + Standard (`service_tier: default`), or migrate to the GPT-6.2 family.

### 🔄 REPLACED — GPT-6.2 Astra *(superseded by GPT-6.3 Astra, Dec 11, 2026 — still active)*

| Model | Migration |
|---|---|
| GPT-6.2 Astra | → GPT-6.3 Astra — same price, adds native audio/video understanding and persistent reasoning mode (up to 24h); no longer shown in the catalog's flagship list but still fully priced, including Ultrafast |

### 🔄 REPLACED — GPT-6 Astra / GPT-6.1 Sol *(superseded by GPT-6.2 Astra / Sol, Nov 17, 2026 — still active)*

| Model | Migration |
|---|---|
| GPT-6 Astra | → GPT-6.2 Astra (now itself replaced by GPT-6.3 Astra) — 20% cheaper tokens, deeper cache discount (0.05× vs 0.1×) |
| GPT-6.1 Sol | → GPT-6.2 Sol — same headline price, successor model |

### ⚠️ SUPERSEDED (unlisted) — GPT-5.6 Terra / Sol / Luna / Cyber

See the dedicated section above under Active Models — no longer shown on OpenAI's pricing/model-catalog pages, but no formal shutdown date published either.

### ⚠️ LEGACY — Earlier retirement waves (Oct 23, 2026 and before)

| Model ID | Migration |
|---|---|
| `o4-mini`, `ft-o4-mini-2025-04-16` | → `gpt-6.1-terra` *(was `gpt-5.6-terra`)* |
| `gpt-4.1-nano` | → `gpt-6-luna` |
| `o1`, `o1-pro`, `o3-mini` | → `gpt-6.2-sol` |
| `gpt-image-1` | → `gpt-image-2.5-sunburst`/`flare` |
| `gpt-3.5-turbo` family, `gpt-4-0613`/`gpt-4-turbo` family | → `gpt-6.2-sol`/`gpt-6.1-terra` |
| `gpt-5.2-chat-latest`, `gpt-5.3-chat-latest` | → `gpt-6.2-sol` |
| `gpt-image-1-mini`, `gpt-image-1.5`, `chatgpt-image-latest` *(shut down Dec 1, 2026)* | → `gpt-image-2.6-sunburst`/`flare` |

### ❌ SHUT DOWN — Agent Builder, Evals API, `/v1/prompts` *(November 30, 2026)*

| Feature | Replacement |
|---|---|
| Agent Builder | Agents SDK or ChatGPT Workspace Agents |
| Evals API, dashboard, Datasets, prompt optimizer/graders | Promptfoo; Fine-tuning |
| `/v1/prompts` and reusable prompt objects | Move prompts into code |

---

## 💡 Cost Optimization Notes

| Feature | Savings |
|---|---|
| **🆕 GPT-6.3 Astra replaces GPT-6.2 Astra as flagship** | Same $8/$40 per MTok price — upgrade is capability-only (native audio/video understanding, persistent 24h reasoning mode), no cost change; no Ultrafast support though |
| **GPT-6.2 Astra still fully active** | Same $8/$40 pricing, still the only Astra-class model with Ultrafast speed |
| **🆕 GPT-6.1 Terra — 50%-cheaper flagship-tier model** | $1.00/$5.00 per MTok vs. GPT-5.6 Terra's $2.00/$12.00; scores on par with GPT-6 Astra at ~⅒ the price per token (medium effort, per OpenAI) |
| **GPT-6.2 Sol is a like-for-like replacement for GPT-6.1 Sol** | Same $2/$10 price, same $0.10/MTok cached rate |
| **Batch API** | 50% off input + output on all current models |
| **⚠️ GPT-4o / GPT-4o mini / GPT-4.1 / GPT-4.1 mini now deprecated** | Shut down Jan 14, 2027 — migrate to `gpt-6-luna` |
| **❌ `gpt-5`/`o3`/`o3-pro` family shut down Dec 11, 2026** | Date has passed — migrate to `gpt-6.2-sol`/`gpt-6.1-terra`/`gpt-6-luna` immediately if not already done |
| **⚠️ GPT-5.6 Terra/Sol/Luna/Cyber removed from pricing & model pages** | No formal deprecation notice yet — treat as superseded; migrate to GPT-6.1 Terra / GPT-6.2 Sol / GPT-6 Luna / GPT-6 Cyber |
| **⚠️ GPT-Image-2 deprecated** | Shuts down Feb 10, 2027 — migrate to GPT-Image-2.6 Sunburst/Flare (same price as 2.5) |
| **Fine-tuning self-serve access restricted** | No new self-serve jobs as of **Dec 15, 2026** (cutoff reached) |
| **Regional processing** | +10% uplift for GPT-6.x-family data-residency and FedRAMP endpoints released on/after March 5, 2026 |
| **Background mode discounts** | 30% off (2h window) / 40% off (8h window) on eligible GPT-6.3/6.2 Astra, GPT-6.2 Sol, GPT-6.1 Terra, and GPT-6 Luna requests — an alternative to the winding-down Flex tier |

---

*Sources last verified: December 15, 2026 against `developers.openai.com/api/docs/pricing`, `.../api/docs/models`, `.../api/docs/models/all`, `.../api/docs/models/gpt-6.3-astra`, and `.../api/docs/deprecations`. **This refresh:** Added GPT-6.3 Astra, OpenAI's new flagship model (launched Dec 11, 2026, per `community.openai.com` and CNBC), which replaces GPT-6.2 Astra in the model catalog's highlighted "flagship models" list at the same $8/$40 per MTok price. Key additions are capability-only: native audio+video understanding and a persistent reasoning mode (works up to 24h on one task in Codex/Responses API). GPT-6.3 Astra supports Fast mode but **not** Ultrafast. GPT-6.2 Astra remains active and fully priced (including Ultrafast) — marked 🔄 replaced rather than deprecated. Confirmed GPT-6.2 Sol, GPT-6.1 Terra, GPT-6 Luna, GPT-6 Cyber, GPT-6 Rosalind, and GPT-Image-2.6 pricing all unchanged. Updated the `gpt-5`/`gpt-5-mini`/`gpt-5-nano`/`gpt-5-pro`/`o3`/`o3-pro` entry from "deprecated, shuts down Dec 11" to confirmed **shut down** (the date has now passed). Noted self-serve fine-tuning job creation is now restricted as of today's cutoff (Dec 15, 2026, moved up from Jan 6, 2027).*

*Previous verification: December 3, 2026 against `developers.openai.com/api/docs/guides/latest-model` (in addition to the pages above). Added GPT-6.2 Astra and GPT-6.2 Sol (new flagship pair, launched Nov 17, 2026) and GPT-6.1 Terra (new 50%-cheaper flagship-tier model), both replacing GPT-6 Astra/GPT-6.1 Sol and GPT-5.6 Terra respectively. Confirmed GPT-6 Cyber has now officially launched (supersedes GPT-5.6 Cyber) and GPT-Rosalind has relaunched as GPT-6 Rosalind at $10/$50 (up from $5/$25). Added GPT-Image-2.6 Sunburst/Flare and the resulting GPT-Image-2 deprecation. Added newly-published deprecations: GPT-4o/GPT-4o mini/GPT-4.1/GPT-4.1 mini (shut down Jan 14, 2027), `gpt-5.5-cyber-preview` (Feb 1, 2027), `gpt-realtime-2`/`gpt-live-1` (Jun 1, 2027), and the fine-tuning cutoff moving up to Dec 15, 2026. Updated migration targets for the Oct 1, 2026 and Dec 11, 2026 deprecation waves from `gpt-6-sol` (now itself retired) to `gpt-6.2-sol`. Noted that GPT-5.6 Terra/Sol/Luna/Cyber, GPT-5.5, GPT-5.5 Pro, GPT-5.4 family, and GPT-Rosalind Research/Discovery no longer appear on OpenAI's redesigned pricing/model-catalog pages; last-confirmed prices retained where no formal deprecation has been published.*
