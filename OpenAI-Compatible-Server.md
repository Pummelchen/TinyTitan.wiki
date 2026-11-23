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
.build/release/TinyTitanServer --model models/qwen3.5_4B_4Bit --port 8083
```

**Every installed model, one resident at a time** — the mode the launcher uses:

```bash
.build/release/TinyTitanServer --models-dir models --model qwen35-4b --port 8080
.build/release/TinyTitanServer --models-dir models --catalog        # list without loading
```

`GET /v1/models` reports exactly what the server will answer to. In catalogue
mode a request naming another install waits for in-flight generations, unloads
the resident model and loads the named one; a single-model server refuses any
name but its own.

The server runs the shipped 7.0 variant engines for Ornith 1.5 35B-A3B 4-bit
and every dense Qwen 3.5 size/width on both CPU and GPU. Other supported installs
retain their qualified 6.x path. Selection needs no engine-specific client code:
the launcher takes `--engine cpu|gpu`, while catalogue requests name
`<model-id>@cpu` or `<model-id>@gpu`.

**On the CPU**, for a dense Qwen 3.5 install:

```bash
.build/release/TinyTitanServer --model models/qwen3.5_4B_4Bit --cpu --port 8083
# Equivalent launcher selection:
tools/server_launcher.sh --client server --model qwen35-4b --bits 4 --engine cpu
```

Server flags are listed with their defaults under [Runtime Controls](Runtime-
Controls#server-runtime); the same page covers context, KV precision, RAM
targets and the engines.

## Endpoints

| Endpoint | Purpose |
| --- | --- |
| `GET /health` | Process health; never loads a lazy model |
| `GET /v1/models` | The served ids, with `@cpu` where a second engine is a real choice |
| `POST /v1/chat/completions` | Chat Completions, JSON or SSE streaming |
| `POST /v1/responses` | Responses API, JSON or SSE streaming |
| `POST /v1/responses/compact` | Compaction: a conversation in, a compacted input window out |
| `POST /v1/messages` | Anthropic Messages, JSON or SSE streaming |
| `POST /v1/messages/count_tokens` | Anthropic token counting; never generates |
| `POST /v1/models/unload` | Release a dynamically managed model |

Supported: system, developer, user, assistant and tool messages; sampling
controls; stop strings; seeds; usage reporting; function tools; and enforced
structured output. **Not** provided: embeddings, multimodal input, the legacy
Completions endpoint, batching, and log probabilities.

### Chat Completions

```bash
curl --silent http://127.0.0.1:8083/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "qwen3.5-4b_4-Bit",
    "messages": [{"role": "user", "content": "Reply with exactly READY."}],
    "temperature": 0,
    "max_completion_tokens": 16
  }'
```

```json
{
  "id": "chatcmpl-…",
  "object": "chat.completion",
  "model": "qwen3.5-4b_4-Bit",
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

The id always ends in the routed-expert width (`_4-Bit`, `_8-Bit`), so take it
from `GET /v1/models` rather than typing it:

```bash
curl --silent http://127.0.0.1:8083/v1/models
```

| Suffix | Meaning |
| --- | --- |
| `@cpu`, `@gpu` | Pick the engine, for the dense Qwen 3.5 installs that both engines serve. Catalogue mode only; a single-model server serves one id |
| `-fast` | The chat-only alias: coding-CLI boilerplate and tool definitions are stripped before prefill, so a direct question is answered sooner. It cannot run an agent tool loop |

## Connect a client

The launcher starts the server and wires one client's provider config to it:

```bash
tools/server_launcher.sh --client codex --model ornith --bits 8
tools/server_launcher.sh --client zed --model qwen38 4 --context 524288 --yarn
tools/server_launcher.sh --client server --model qwen35-2b --bits 4 --engine cpu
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
model = "ornith-1.5-35b-a3b_8-Bit"
model_provider = "tinytitan"

[model_providers.tinytitan]
name = "TinyTitan"
base_url = "http://127.0.0.1:8083/v1"
wire_api = "responses"
```

### OpenCode, hand-written

The repository ships a ready provider file,
[`plugins/opencode-tinytitan/opencode.json`](https://github.com/Pummelchen/TinyTitan/blob/main/plugins/opencode-tinytitan/opencode.json):
provider `tinytitan` ("TinyTitan") on `http://127.0.0.1:8080/v1`, **all eighteen
models the installer supports** — every family and width, keyed by their
`/v1/models` ids — plus **Inkling 2 Mini** (`inkling-2-mini`), with Ornith 1.5
35B-A3B 4-bit as the default, tools on, a 262,144-token (256K) context and one
variant per thinking level the model renders: `off`, `low`, `medium`, `xhigh` for
Qwen3.8; `off`, `low`, `medium`, `high`, `xhigh` for Inkling 2 Mini; `off`, `on`
for the on/off families. Each variant sends `reasoning_effort`. OpenCode shows the
full list even where only one install is on disk; a model whose install is
missing serves a 404 until it is installed. Copy it into `~/.config/opencode/`
(or merge its `provider` block), then:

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

Inkling 2 Mini runs straight from its GGUF and is not part of `--models-dir`: put
the file in its own folder under `models/` (`hf download unsloth/Inkling-2-Mini-GGUF
Inkling-2-Mini-UD-Q4_K_XL.gguf --local-dir models/inkling-2-mini-gguf`) and serve
that folder on its own. Like every entry it declares a 256K window; the server
allocates what the GPU can hold beside the weights and logs it (32 KB of KV cache
a position: the 9.1 GB Q2 file gets the full 256K on a 24 GB Mac, the 17.6 GB Q4
file about 26K, which is less than OpenCode's ~27K-token first request):

```bash
.build/release/TinyTitanServer --model models/inkling-2-mini-gguf
opencode -m tinytitan/inkling-2-mini
```

### DeepSeek Harness

DeepSeek Harness reaches the server through its own `llm-pi-ai` provider route.
**Do not hand-write that route** — generate it from the installs you have:

```bash
tools/dsh_route.sh                 # print the block
tools/dsh_route.sh --write         # replace the llm-pi-ai section in ~/.dsh/settings.yaml
tools/dsh_route.sh --models qwen38 --reasoning off --write
```

It reads the server's catalogue, so the picker follows `models/`: served ids,
each template's thinking levels, and the three switches that are easy to get
wrong by hand — `compat.thinkingFormat: chat-template`, an `authorization`
header (pi-ai refuses a keyless route), and a raised `streamIdleTimeoutMs` (a
cold local prefill outlives pi-ai's five-minute default). `plugins/dsh-tinytitan`
does the same at harness boot and additionally mounts a compaction backend that
does not think. See [TinyTitan Plugin](TinyTitan-Plugin).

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
