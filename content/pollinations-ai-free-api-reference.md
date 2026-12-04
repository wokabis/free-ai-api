# Pollinations.AI Free API Reference: Classic Anonymous Endpoints, Authenticated Gateway (`gen.pollinations.ai`), Pollen Tier Models & Rate Limits

> **Access Tiers:**
> 1. **Classic Anonymous API (`text.pollinations.ai` / `image.pollinations.ai`):** `$0.00` · **Zero signup / Zero API key** · Per-IP rate-limited (`45s` cooldown, `100` text replies/day).
> 2. **Authenticated Free / Pollen Tier (`gen.pollinations.ai/v1`):** Free API key via `enter.pollinations.ai` *(No credit card required · Start with free Pollen credits from quests/daily grants; models marked `"paid_only": false` are usable with free Pollen credits, while `"paid_only": true` models require a paid Pollen balance)*.
>
> **Authentication:** None on Classic endpoints · `Authorization: Bearer $POLLINATIONS_API_KEY` *(or `sk_...` key)* on `gen.pollinations.ai`.

Pollinations.AI operates two distinct API surfaces: a **zero-authentication Classic API** for instant prototyping and an **enterprise-grade OpenAI/Anthropic-compatible gateway** at `https://gen.pollinations.ai/v1` supporting chat, responses, embeddings, images, audio, and real-time voice.

---

## 1. Verified Endpoints & Protocol Routing

### 1.1 Classic Anonymous Endpoints (No API Key Allowed)

| Protocol / Interface | Verified Endpoint URL | Supported Operations & Behavior |
| :--- | :--- | :--- |
| **OpenAI-Compatible Base URL** | `https://text.pollinations.ai/openai` | Drop-in `/chat/completions` & `/models` (`GET /openai/models`) |
| **OpenAI Chat Alias** | `POST https://text.pollinations.ai/v1/chat/completions` | Standard OpenAI chat completions payload |
| **Simple GET Text** | `GET https://text.pollinations.ai/{prompt}` | URL-encoded text generation (`?system=`, `?json=true`, `?stream=true`) |
| **Simple POST Text** | `POST https://text.pollinations.ai/` | Accepts `{"messages": [...]}` and returns plain text |
| **Classic Model List** | `GET https://text.pollinations.ai/models` | Returns active anonymous model array (`openai-fast` -> `gpt-6-luna-classic`) |
| **Classic Image Generation** | `GET https://image.pollinations.ai/prompt/{prompt}` | Returns JPEG (`max 768x768` area, `?width=`, `?height=`, `?seed=42`, `?safe=false`, small watermark) |

### 1.2 Authenticated Gateway Endpoints (`enter.pollinations.ai` Key)

| Protocol / Interface | Verified Endpoint URL | Supported Operations & Schema |
| :--- | :--- | :--- |
| **OpenAI-Compatible Base URL** | `https://gen.pollinations.ai/v1` | Base URL for OpenAI SDKs, LiteLLM, Cline, and Roo Code |
| **Chat Completions** | `POST https://gen.pollinations.ai/v1/chat/completions` | Text, vision, audio, streaming, tool calling, JSON schema |
| **OpenAI Responses API** | `POST https://gen.pollinations.ai/v1/responses` | Unified multi-modal responses endpoint |
| **Anthropic Messages API** | `POST https://gen.pollinations.ai/v1/messages` | Drop-in Anthropic SDK compatibility |
| **Model Catalog API** | `GET https://gen.pollinations.ai/v1/models` | Full inventory with `paid_only`, `pricing`, `context_length`, and `health` telemetry |
| **Embeddings API** | `POST https://gen.pollinations.ai/v1/embeddings` | Text and multimodal vector embeddings |
| **Image Generation & Edits** | `POST https://gen.pollinations.ai/v1/images/generations` & `/v1/images/edits` | High-res watermark-free images (`GET /image/{prompt}` also supported) |
| **Audio Speech & Transcriptions** | `POST https://gen.pollinations.ai/v1/audio/speech` & `/v1/audio/transcriptions` | TTS (`GET /audio/{text}` also supported) & ASR speech-to-text |
| **Realtime WebSocket / Voice** | `https://gen.pollinations.ai/v1/realtime` *(or `/realtime`)* | Low-latency streaming voice & live transcription |

---

## 2. Registration, Quotas & Rate-Limit Envelope

* **Classic Anonymous Tier (`text.pollinations.ai` & `image.pollinations.ai`):**
  * **Registration:** **None** *(Never pass API keys in Classic URLs)*.
  * **Concurrency & Cooldown:** `1` concurrent request per IP; minimum **45 seconds** between requests (`Retry-After` header returned on throttle).
  * **Daily Text Cap:** `100` replies / day per IP *(resets at `00:00 UTC`)*.
  * **Context & Output Caps:** `16,000` characters input (`~4,000` tokens counting messages + tools) and `1,500` tokens max output (`HTTP 413` if input exceeds limit; `HTTP 422` if `json=true` output truncates).
  * **Overflow Behavior:** Exceeding free IP limits returns `HTTP 402 Payment Required` (or `HTTP 429` on `HEAD`) with optional x402 Base USDC micropayment fallback (`$0.01/req`).
* **Authenticated Free / Pollen Tier (`gen.pollinations.ai/v1`):**
  * **Registration:** GitHub / Email via [enter.pollinations.ai](https://enter.pollinations.ai) *(No credit card required)*.
  * **Quota Mechanics:** Free accounts earn recurring free **Pollen** credits via platform quests/grants. Models flagged `"paid_only": false` in `/v1/models` are accessible with free Pollen credits (and select community/zero-priced models cost `0` Pollen); `"paid_only": true` models require a purchased Pollen balance.
  * **Per-User RPM:** No global IP cooldown; model-specific `per_user_rpm` limits apply (typically `3`–`60 RPM` on standard models, up to `500 RPM` on select community routes).

---

## 3. Verified Free Model Inventory

### 3.1 Classic Anonymous Tier Models (`text.pollinations.ai` & `image.pollinations.ai` — Zero Key)

| Model / Alias ID | Context / Max Out | Modalities (`Input -> Output`) | Verified Live Behavior & Notes |
| :--- | :--- | :--- | :--- |
| `openai-fast` *(resolves to `gpt-6-luna-classic`)* | `16K chars` (~4K tok) / `1.5K` out | `text` -> `text` | Verified live (`200 OK`); accepts aliases `openai`, `gpt-oss`, `gpt-oss-20b`, `ovh-reasoning`; ignores `seed`/`temperature`; no reasoning output on anonymous tier |
| `flux` *(default Classic image model)* | `768x768` max area | `text` -> `image (JPEG)` | Single fixed model on `image.pollinations.ai/prompt/{prompt}`; includes small corner watermark |

---

### 3.2 Authenticated Gateway: Zero-Pollen Cost Models (`paid_only: false` with Blank Token Pricing)

These models have `"paid_only": false` and **no token pricing fields** (`"pricing": {"currency": "pollen"}`), meaning they consume **0 Pollen** per request:

| Model ID | Context Window | Modalities (`Input -> Output`) | RPM & Capabilities |
| :--- | :--- | :--- | :--- |
| `qwen/qwen3guard-gen-8b` *(alias: `qwen-safety`)* | `32K` | `text` -> `text` | Content safety moderation *(streaming disabled)* |
| `stealth/glyph-cluster` | `256K` | `text` -> `text` | `8 RPM` · Coding, tool calling, reasoning *(Alpha; prompts retained for training)* |
| `vllm-sr/d3` | `64K` | `text` -> `text` | `30 RPM` · Semantic routing/classification (`/alpha/decisions`, `/v1/chat/completions`) |
| `respan/span-01-lite` | Standard | `text` -> `text` | Yes/no conversation evaluator (`/alpha/decisions`, `/v1/chat/completions`) |
| `community/morriszdweck/glm-5.3-flash-free` | Standard | `text, image` -> `text` | `500 RPM` · Agentic coding, tool calling, reasoning |
| `community/Davizigjojo/FreeLLMAPI` | Standard | `text, image` -> `text` | `3 RPM` · Multi-model free router, tool calling, reasoning |
| `community/YoannDev90/vercel-nemotron-3.5-lightning:free` | `1M` | `text` -> `text` | Open-weight reasoning, RAG, tool calling |
| `community/scriptsnsenses-sys/deepseek-v4-flash-0731` | Standard | `text` -> `text` | `10 RPM` · Fast reasoning chat |
| `community/scriptsnsenses-sys/gpt-6-luna:free` | Standard | `text` -> `text` | `6 RPM` · Free GPT-6 Luna community route, tool calling, reasoning |
| `community/Brybod123/bryllm-qwen35-08b` | `64K` | `text` -> `text` | `10 RPM` · Lightweight 0.8B edge model |
| `community/Saauf/mistral-large-4` | `1M` | `text, image` -> `text` | `10 RPM` · Tool calling, reasoning |
| `community/fadyabohamza-netizen/frugal` | Standard | `text` -> `text` | Price/health-aware Pollinations model router agent |
| `community/tomdacatto/tiered-health-router` | Standard | `text` -> `text` | Task-difficulty router agent |
| `community/xiaotian1171/triage-router` | Standard | `text` -> `text` | Health/price-aware router agent |
| `community/afanasevmylife/polyrouter` | Standard | `text` -> `text` | Complexity-based model router agent |
| `community/pollinations-ai/polli` | Standard | `text, image` -> `text` | Pollinations.AI docs & codebase support agent with web search |

---

### 3.3 Authenticated Gateway: First-Party Free-Pollen Eligible Models (`paid_only: false`)

All models below have `"paid_only": false` in `GET /v1/models` and can be called on a free `enter.pollinations.ai` account using free quest/grant Pollen credits:

#### Text, Coding & Multimodal LLMs

| Model ID *(Primary Alias)* | Context Window | Modalities (`Input -> Output`) | Capabilities & Limits |
| :--- | :--- | :--- | :--- |
| `openai/gpt-6.2-sol` | `1.05M` | `text, image (<=50)` -> `text` | Coding, tool calling, JSON schema, reasoning |
| `openai/gpt-6.1-terra` | `1.05M` | `text, image` -> `text` | Visual reasoning & computer tasks, tools, JSON schema |
| `openai/gpt-6.1-sol` | `1.05M` | `text, image (<=50)` -> `text` | Fast coding & reasoning, tools, JSON schema |
| `openai/gpt-6-luna` | `1.05M` | `text, image (<=50)` -> `text` | High-volume multimodal extraction, tools, reasoning |
| `openai/gpt-6-sol` | `1.05M` | `text, image (<=50)` -> `text` | Balanced coding & reasoning, tools, JSON schema |
| `openai/gpt-5.6-luna` *(alias: `chatgpt-luna`)* | `1.05M` | `text, image (<=10)` -> `text` | Fast screenshot classification & extraction, tools, reasoning |
| `openai/gpt-5.6-sol` *(alias: `chatgpt-sol`)* | `1.05M` | `text, image (<=10)` -> `text` | Long-document & visual reasoning, tools, JSON schema |
| `openai/gpt-5.6-terra` *(alias: `chatgpt-terra`)* | `1.05M` | `text, image (<=10)` -> `text` | Balanced multimodal reasoning, tools, JSON schema |
| `openai/gpt-5.5` *(alias: `openai-large`)* | `1.05M` | `text, image (<=10)` -> `text` | Multi-step reasoning, tools, JSON schema |
| `openai/gpt-5.4` | `1.05M` | `text, image (<=10)` -> `text` | Long-document & image analysis, tools, reasoning |
| `openai/gpt-5.4-mini` *(alias: `openai-mini`)* | `400K` | `text, image (<=10)` -> `text` | Fast text/image explanations, tools, reasoning |
| `openai/gpt-5.4-nano` *(alias: `openai`)* | `400K` | `text, image (<=10)` -> `text` | Low-cost everyday text/image Q&A, tools, reasoning |
| `openai/gpt-5.3-codex` | `400K` (`128K` out) | `text, image (<=10)` -> `text` | Multi-file repository debugging & coding, tools, reasoning |
| `openai/gpt-5-nano` *(alias: `openai-fast`)* | `400K` | `text, image (<=10)` -> `text` | Ultra-fast classification & extraction, tools, reasoning |
| `openai/gpt-oss-20b` *(alias: `gpt-oss`)* | `131K` | `text` -> `text` | OpenAI 20B open-weight reasoning & logic, tools, JSON schema |
| `openai/gpt-audio-1.5` *(alias: `gpt-audio`)* | `128K` | `text, audio` -> `audio, text` | Native audio-in / audio-out (13 voices), tool calling |
| `openai/gpt-audio-mini` *(alias: `openai-audio`)* | `128K` | `text, audio` -> `audio, text` | Low-cost native speech/text conversation (13 voices), tools |
| `deepseek/deepseek-v4.1-flash` | `1.05M` | `text, image` -> `text` | `60 RPM` · Flagship coding, screenshot inspection, tools, reasoning |
| `deepseek/deepseek-v4.1-flash-1017` | `1.05M` | `text, image` -> `text` | `60 RPM` · Pinned Oct 17 snapshot for deterministic coding/vision |
| `deepseek/deepseek-v4-flash` *(alias: `deepseek`)* | `1.05M` | `text` -> `text` | `60 RPM` · Fast coding & logic reasoning, tools, JSON schema |
| `z-ai/glm-5.3` *(alias: `glm-5.3`)* | `1.05M` | `text` -> `text` | Extended software engineering & reasoning, tools, JSON schema |
| `z-ai/glm-5.3-flash` | `1.05M` | `text, image (<=10)` -> `text` | Low-cost 1M multimodal analysis, tools, reasoning |
| `moonshotai/kimi-k3.1-pro` | `1.05M` | `text, image` -> `text` | Screenshot-guided large-codebase editing, tools, reasoning |
| `moonshotai/kimi-k3` | `1.05M` | `text, image (<=10)` -> `text` | Multimodal coding & tool workflows, reasoning |
| `moonshotai/kimi-k2.6` *(alias: `kimi`)* | `262K` | `text, image (<=30)` -> `text` | Multi-step multimodal investigation, tools, reasoning |
| `minimax/minimax-m3.1-flash` | `1.05M` | `text, image` -> `text` | Long-context multimodal coding & tools, reasoning |
| `minimax/minimax-m3` *(alias: `minimax`)* | `524K` | `text, image (<=30)` -> `text` | `60 RPM` · Multi-file coding & follow-up instructions, tools, reasoning |
| `tencent/hy4-flash` | `524K` | `text, image` -> `text` | Large-scale coding with images, tools, reasoning |
| `mistralai/mistral-large-4` | `524K` | `text, image` -> `text` | Multimodal document & code reasoning, tools, JSON schema |
| `mistralai/mistral-large-3` *(alias: `mistral-large`)* | `256K` | `text, image` -> `text` | Multilingual writing & image Q&A, tools, reasoning |
| `nvidia/nemotron-3-ultra` *(alias: `nemotron`)* | `262K` | `text` -> `text` | Research & multi-round tool use, reasoning |
| `nvidia/nemotron-3.5-lightning` | `262K` | `text` -> `text` | `60 RPM` · High-volume text & structured outputs, tools, reasoning |
| `x-ai/grok-4.20` *(alias: `grok`)* | `262K` | `text, image` -> `text` | Toggleable reasoning depth on text & images, tools, JSON schema |
| `x-ai/grok-4.6` *(alias: `grok-4.5`)* | `200K` | `text, image (<=10)` -> `text` | Research & programming analysis, tools, reasoning |
| `x-ai/grok-4.3` *(alias: `grok-large`)* | `200K` | `text, image` -> `text` | Multi-report figure comparison, tools, reasoning |
| `meta/muse-spark-open` | `1.05M` | `text, image` -> `text` | Adjustable reasoning effort for large coding projects, tools |
| `meta/llama-3.3-70b-instruct` *(alias: `llama`)* | `131K` | `text` -> `text` | General text discussion, summarization & tool calling |
| `pollinations/midijourney-large` | Standard | `text, image` -> `text` | Detailed MIDI music composition & tool calling |
| `pollinations/midijourney` | Standard | `text, image` -> `text` | Fast text/image-to-MIDI notation |

#### Decision, Image, Audio, Realtime & Embedding Models (`paid_only: false`)

| Category | Model ID *(Primary Alias)* | Modalities (`Input -> Output`) | Limits & Specifications |
| :--- | :--- | :--- | :--- |
| **Decision** | `microsoft/microsoft-decision-1.1` | `text` -> `text` | `32K` ctx · Option probability routing (`/alpha/decisions`, `/v1/chat/completions`) |
| **Decision** | `microsoft/microsoft-decision-1` | `text` -> `text` | `32K` ctx · Fixed-list option probability estimation |
| **Image** | `tongyi-mai/z-image-turbo` *(alias: `zimage`)* | `text` -> `image` | `60 RPM` · Fast upscaled text-to-image |
| **Image** | `black-forest-labs/flux.1-schnell` *(alias: `flux`)* | `text` -> `image` | `60 RPM` · Ultra-fast draft generation |
| **Image** | `black-forest-labs/flux.2-klein-4b` *(alias: `klein`)* | `text, image (<=10)` -> `image` | `60 RPM` · Up to 2.4MP generation & editing |
| **Image** | `black-forest-labs/flux.2-flex` | `text, image (<=10)` -> `image` | Typography/lettering & prompt-adherence editing |
| **Image** | `black-forest-labs/flux.1.1-pro` | `text` -> `image` | Custom dimensions with deterministic seed |
| **Image** | `black-forest-labs/flux.1-kontext-pro` *(alias: `kontext`)* | `text, image (1)` -> `image` | Natural-language object replacement & style editing |
| **Image** | `microsoft/mai-image-2.7` / `mai-image-2.7-flash` | `text, image (<=5)` -> `image` | `12 RPM` · Multi-reference generation & editing |
| **Image** | `microsoft/mai-image-2.6` / `mai-image-2.6-flash` | `text, image (<=5)` -> `image` | `12 RPM` · Photorealistic scenes & readable product labels |
| **Audio (TTS)** | `openai/tts-1` *(alias: `tts`)* / `openai/tts-1-hd` | `text` -> `audio` | 6 voices (`alloy`, `echo`, `fable`, `onyx`, `nova`, `shimmer`) |
| **Audio (TTS)** | `microsoft/mai-voice-2.1` / `mai-voice-2.1-flash` | `text` -> `audio` | 90+ voices across 23 languages |
| **Audio (ASR)** | `openai/whisper-large-v3` *(alias: `whisper`)* | `audio` -> `text` | Multilingual transcription & timed subtitles |
| **Audio (ASR)** | `openai/gpt-transcribe` | `audio` -> `text` | Context-aware multilingual speech transcription |
| **Audio (ASR)** | `microsoft/mai-transcribe-2` | `audio` -> `text` | Auto-language detection with passage timestamps |
| **Realtime** | `openai/gpt-realtime-2.1` / `gpt-realtime-2.1-mini` | `text, audio, image` -> `text, audio` | `32K` / `128K` ctx · Live bidirectional voice + vision + tools (`/v1/realtime`) |
| **Realtime** | `openai/gpt-live-transcribe` | `audio` -> `text` | Low-latency streaming speech transcription (`/v1/realtime`) |
| **Realtime** | `microsoft/mai-transcribe-2-streaming` | `audio` -> `text` | 16/24 kHz mono PCM streaming ASR (`/v1/realtime`) |
| **Embedding** | `cohere/embed-v4.0` *(alias: `embed-v4.0`)* | `text, image` -> `embedding` | `128K` ctx · Up to `1,536` dimensions (`/v1/embeddings`) |
| **Embedding** | `openai/text-embedding-3-small` / `3-large` | `text` -> `embedding` | `8K` ctx · `1,536` / `3,072` dimensions (`/v1/embeddings`) |

> **Community Models Note:** `GET /v1/models` also exposes **50+ community-hosted models** (`community/...`) with `"paid_only": false`—including specialized wrappers around `gpt-5.4-nano`, `deepseek-v4.1-flash`, `nemotron-3.5-lightning`, `qwen3.7-flash`, `glm-5.3-flash`, `minimax-m3.1-flash`, `whisper-large-v3`, and `embedding-gemma-300m`—which are directly callable using your free Pollen balance.

---

## 4. Production Verification Smoke Tests (`cURL`)

### A. Zero-Auth Classic Endpoint (`text.pollinations.ai`)
```bash
curl -sS https://text.pollinations.ai/openai/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "openai-fast",
    "messages": [
      {"role": "user", "content": "Return only valid JSON: {\"status\": \"ok\", \"tier\": \"anonymous\"}"}
    ],
    "stream": false
  }'
```

### B. Authenticated Gateway (`gen.pollinations.ai/v1`)
```bash
curl -sS https://gen.pollinations.ai/v1/chat/completions \
  -H "Authorization: Bearer $POLLINATIONS_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek/deepseek-v4.1-flash",
    "messages": [
      {"role": "system", "content": "Return only valid JSON."},
      {"role": "user", "content": "Respond with {\"status\": \"healthy\", \"provider\": \"pollinations\"}"}
    ],
    "response_format": {"type": "json_object"},
    "max_tokens": 64
  }'
```
