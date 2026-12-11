<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# Local Server and API

`TinyTitanServer` serves the installed models to local clients over three
API surfaces at once: OpenAI Chat Completions, the OpenAI Responses API (stored
responses, `previous_response_id`, the full event grammar) and the
Anthropic Messages API (`/v1/messages`, `count_tokens`, streaming).

> [!CAUTION]
> The server binds to `127.0.0.1` only, and it has no authentication or TLS. Keep
> it local: never proxy, tunnel or expose it to another host.

> [!TIP]
> One model process at a time. Before starting, this should print nothing:
>
> ```bash
> pgrep -fl 'TinyTitanServer|TinyTitanCLI'
> ```

## Start the server

**One model:**

```bash
swift build -c release --product TinyTitanServer
.build/release/TinyTitanServer --model models/ornith-1.5_35B_A3B_4Bit --port 8083
```

**Every installed model, one resident at a time** — the mode the launcher uses:

```bash
.build/release/TinyTitanServer --models-dir models --model ornith --port 8080
.build/release/TinyTitanServer --models-dir models --catalog        # list without loading
```

`GET /v1/models` reports exactly what the server will answer to. In catalogue
mode a request naming another install waits for in-flight generations, unloads
the resident model and loads the named one; a single-model server refuses any
name but its own.

Every shipped install runs on its own TPP/1 engine plugin (Ornith 1.5 35B-A3B
4-bit, Qwen 4 35B-A3B 4E-16R and the two Inkling 2 Mini builds, all GPU over
Metal with SSD expert streaming); an install no plugin claims is refused by name
— there is no CPU engine and no fallback.

Server flags are listed with their defaults under
[Runtime Controls](Runtime-Controls#server-runtime); the same page covers
context, KV precision and RAM targets.

## Endpoints

| Endpoint | Purpose |
| --- | --- |
| `GET /health` | Process health; never loads a lazy model |
| `GET /v1/models` | The served ids |
| `POST /v1/chat/completions` | Chat Completions, JSON or SSE streaming |
| `POST /v1/responses` | Responses API, JSON or SSE streaming |
| `POST /v1/responses/compact` | Compaction: a conversation in, a compacted input window out |
| `POST /v1/messages` | Anthropic Messages, JSON or SSE streaming |
| `POST /v1/messages/count_tokens` | Anthropic token counting; never generates |
| `POST /v1/models/unload` | Release a dynamically managed model |

Supported: system, developer, user, assistant and tool messages; sampling
controls; stop strings; seeds; usage reporting; function tools; enforced
structured output; and image, video and PDF input on a route whose vision
sidecar is present (see [Multimodal Input](Multimodal-Input)). **Not** provided:
embeddings, audio input, the legacy Completions endpoint, batching, and log
probabilities.

### Chat Completions

```bash
curl --silent http://127.0.0.1:8083/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "ornith-1.5-35b-a3b_4-Bit",
    "messages": [{"role": "user", "content": "Reply with exactly READY."}],
    "temperature": 0,
    "max_completion_tokens": 16
  }'
```

```json
{
  "id": "chatcmpl-…",
  "object": "chat.completion",
  "model": "ornith-1.5-35b-a3b_4-Bit",
  "choices": [{"index": 0,
               "message": {"role": "assistant", "content": "READY"},
               "finish_reason": "stop"}],
  "usage": {"prompt_tokens": 17, "completion_tokens": 2, "total_tokens": 19,
            "completion_tokens_details": {"reasoning_tokens": 0}}
}
```

Add `"stream": true` for Server-Sent Events; the stream ends with
`data: [DONE]`. `finish_reason` is `stop`, `length`, `tool_calls` or `error`.

### Structured output

Ask for JSON and the server compiles the schema into a byte-level grammar that
masks the sampler, so the reply cannot violate it:

| Surface | Field |
| --- | --- |
| Chat Completions | `response_format` |
| Responses | `text.format` |
| Messages | `output_config.format` |

`{"type": "json_object"}` guarantees an object at the top level;
`{"type": "json_schema", "json_schema": {"schema": {…}}}` guarantees the keys,
types and required properties. The supported subset is small and explicit, and
anything outside it is refused by name with the offending keyword — see
[Structured output](https://github.com/Pummelchen/TinyTitan/blob/main/docs/structured-output.md).
A response truncated by `max_tokens` is a truncated document, not a valid one.
Thinking is off for a request that names a JSON format, because the grammar
constrains every token.

### Function tools

Send `tools` in the OpenAI shape; the model answers with `tool_calls` and the
client decides whether to run them. TinyTitan never executes a call itself.
Feed each result back as a `role: "tool"` message to continue the loop. Use the
base model id, not the `-fast` alias, for tool work.

`parallel_tool_calls` is accepted and not enforced: the decoder emits the calls
the model produces, so the server cannot promise them one at a time whichever
way the field is set. The Responses endpoint echoes what it was given; Chat
Completions has no field to echo into, so a request that asks for `true` logs
the deviation instead.

A tool name the request did not list is not a server error: that list constrains
the guided grammar, not the client's policy, so the call is returned and the
client decides whether to run or refuse it.

### Media parts

Image, video and PDF content parts are accepted on a route whose plugin declares
them and whose vision sidecar is present; `GET /v1/models` reports
`capabilities.vision` / `.video` / `.pdf` per install, and an install without
the sidecar refuses image content by name.

| Surface | Part |
| --- | --- |
| Chat Completions | `image_url` with a `data:` URL (an image, or a PDF), `file` with `file_data`, `video_url` with a `data:` URL |
| Chat Completions, OpenAI's Chat spelling | `{"type":"file","file":{"file_data":...}}`, routed by the data URL's MIME |
| Responses | `input_image`, `input_file` |
| Messages | `image` and `document` blocks with base64 sources |

Images are PNG, JPEG, WebP or GIF. Audio is refused (`input_audio`,
`unsupported_content`), as is an unknown media type and a remote URL — the
server does not fetch the network, and a part is never silently dropped. A PDF
page is rendered at 1024 px on the long edge, 32 pages maximum;
`TINYTITAN_PDF_PAGE_EDGE` (512…2048) trades speed for readability. One request
body is capped at 16 MiB by default (`--max-request-mib <1...256>`).

### Thinking and reasoning per request

| Surface | Field |
| --- | --- |
| Chat Completions | `reasoning_effort`, or `chat_template_kwargs` |
| Responses | `reasoning.effort` |
| Messages | `thinking` (`disabled` is a real off; an enabled block's `budget_tokens` picks the rung: `<4096` low, `<16384` medium, else `xhigh`) |

Thinking is off by default and may be changed between requests without a
restart. Thoughts are returned separately from the answer — `reasoning_content`
on the OpenAI surfaces, a `thinking` block on Messages — so a client that wanted
one sentence is not handed a transcript. A level the model does not define is
mapped to the nearest it does and logged; it is never a 400.
`reasoning_budget_tokens` (llama.cpp's per-request thinking budget) is accepted
and not enforced: this runtime bounds thinking by the requested level, not by a
token count, and the request logs that it did. See [Runtime
Controls](Runtime-Controls#thinking-and-reasoning).

## Model ids

The id always ends in the routed-expert width (`_4-Bit` in the shipped
matrix), so take it from `GET /v1/models` rather than typing it:

```bash
curl --silent http://127.0.0.1:8083/v1/models
```

| Suffix | Meaning |
| --- | --- |
| `-fast` | The chat-only alias: coding-CLI boilerplate and tool definitions are stripped before prefill, so a direct question is answered sooner. It cannot run an agent tool loop |

## Connect a client

The launcher starts the server and wires one client's provider config to it:

```bash
tools/server_launcher.sh --client codex --model ornith
tools/server_launcher.sh --client zed --model inkling2mini --context 524288
tools/server_launcher.sh --client server --model inkling-q4-k-xl-unsloth
```

| Client | Configured by |
| --- | --- |
| Codex | `~/.codex-tinytitan/config.toml` — a dedicated home, `wire_api = "responses"` |
| Claude Code | `ANTHROPIC_BASE_URL`, `ANTHROPIC_API_KEY`, `ANTHROPIC_*_MODEL` in the environment |
| Qwen Code | `~/.qwen-tinytitan/settings.json`, stream timeouts disabled |
| OpenCode | a `tinytitan` provider merged into `~/.config/opencode/opencode.jsonc` |
| Zed | an `openai_compatible` provider merged into `~/.config/zed/settings.json` |

The JSONC merges keep every other key, tolerate comments and trailing commas,
and write a `.tinytitan-backup` beside the original first; a file they cannot
parse is left untouched. `--client server` writes no client config at all.

> [!WARNING]
> The launcher stops a TinyTitanServer already listening on its port so it can
> bind, and never touches a process there that is not TinyTitanServer. Start the
> server by hand when another session must stay up.

### Any OpenAI or Anthropic client

| Setting | Value |
| --- | --- |
| Base URL (OpenAI) | `http://127.0.0.1:8080/v1` |
| Base URL (Anthropic) | `http://127.0.0.1:8080` |
| API key | Any non-empty value; the server never authenticates |
| Model | Whatever `GET /v1/models` lists |

```toml
# Codex, hand-written
model = "ornith-1.5-35b-a3b_4-Bit"
model_provider = "tinytitan"

[model_providers.tinytitan]
name = "TinyTitan"
base_url = "http://127.0.0.1:8083/v1"
wire_api = "responses"
```

### OpenCode, hand-written

The repository ships a ready provider file,
[`plugins/opencode-tinytitan/opencode.json`](https://github.com/Pummelchen/TinyTitan/blob/main/plugins/opencode-tinytitan/opencode.json):
provider `tinytitan` ("TinyTitan") on `http://127.0.0.1:8080/v1`, **the four
shipped installs** keyed by their `/v1/models` ids —
`ornith-1.5-35b-a3b_4-Bit` (the default), `qwen4-35b-a3b_4E16R`,
`inkling-2-mini-gguf-q4` and `inkling-2-mini-nvfp4` — with tools on, a
262,144-token (256K) context (128K default for Inkling Q4) and one variant per
thinking level the model renders: `off`, `on`, `low`, `medium`, `high` for
Ornith; `off`, `low`, `high`, `xhigh` for Qwen 4; `off`, `low`, `medium`,
`high`, `xhigh` for Inkling 2 Mini. Each variant sends `reasoning_effort`.
OpenCode shows the full list even where only one install is on disk; a model
whose install is missing serves a 404 until it is installed. Copy it into
`~/.config/opencode/` (or merge its `provider` block), then:

```bash
.build/release/TinyTitanServer --models-dir models \
  --model models/ornith-1.5_35B_A3B_4Bit --max-context 262144
opencode -m tinytitan/ornith-1.5-35b-a3b_4-Bit
```

`--max-context 262144` is the default and is spelled out only to match the
config; `--models-dir` lets OpenCode switch between the installs it actually
reports. A model id the file lists that `/v1/models` does not report is refused
with 404 `model_not_found`, so an entry the server cannot serve is safe to
leave selected but cannot run.

Since `v7.4`, both Inkling 2 Mini builds (`inkling-q4-k-xl-unsloth` and
`inkling2mini`) are standard `.ssdai` installs discovered by `--models-dir` and
served by standalone TPP/1.1 plugins with SSD expert streaming, `--ram-budget`,
multi-slot concurrency, and 8-bit/4-bit affine KV caches (default 8-bit KV, 14G
RAM budget, 128K context for Q4):

```bash
tools/install_models.sh inkling-q4-k-xl-unsloth
tools/server_launcher.sh --model inkling-q4-k-xl-unsloth --client opencode
```

### DeepSeek Harness (retired)

DeepSeek Harness support was retired on 2026-11-26: the `dsh-tinytitan` plugin
and the `dsh_route.sh` writer were removed. Any OpenAI- or Anthropic-compatible
client still reaches this server directly; the OpenCode provider config in
`plugins/opencode-tinytitan/` is unaffected.

## Prompt reuse and residency

Follow-up turns reuse compatible prompt state, so a conversation does not
re-prefill from the start. `--prompt-cache-mode` selects `off`,
`single-prefix` or `multi-prefix` (the default), and `--prompt-cache-disk`
keeps that state across a restart. The RAM that tier is restored from is sized
by the machine — 256 MiB below 48 GiB, 2 GiB above — because prompt state costs
about 0.74 MiB per prefix token, so a long tool-loop prefix would otherwise fall
to the SSD tier on a Mac with plenty of RAM idle; `--prompt-cache-memory-mib`
overrides it. A request that changes model, thinking level,
context or template is a miss and pays full prefill.

One model is resident at a time. `--lazy-load` binds the port before loading,
`--idle-unload-seconds N` releases the weights after an idle period and reloads
transparently on the next request, and `POST /v1/models/unload` releases a
dynamically managed model on demand.

## Errors

| Status | When |
| --- | --- |
| 400 | Malformed JSON, an unsupported message role, a schema keyword the grammar cannot promise, an unknown model on a single-model server |
| 404 | Unknown path, or a model id the server does not serve |
| 429 | More requests than `--max-concurrent-sequences` plus `--queue-limit` allows |
| 500 | A generation failure; the response body names the phase |

Errors use the OpenAI shape (`{"error": {"message": …, "type": …, "param": …, "code": …}}`)
and the Anthropic shape on `/v1/messages`.

## Next steps

- [Cookbook](Cookbook) — recipes with the output to expect.
- [Runtime Controls](Runtime-Controls) — every server and generation flag.
- [Installation and Configuration](Installation-and-Configuration) — the
  launcher, environment variables and model management.
