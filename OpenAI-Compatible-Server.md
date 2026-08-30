<img src="assets/wordmark.svg" alt="NVMAI" height="34">

# Local OpenAI-Compatible Server

`NVMAIServer` serves one installed model to local OpenAI-compatible clients.
It binds to `127.0.0.1` without authentication or TLS.

> [!CAUTION]
> Keep the server local. Do not proxy, tunnel, or expose it. Before starting,
> verify that no other NVMAI or local-model process is running.

## Start the server

```bash
memory_pressure -Q
pgrep -fl 'NVMAIServer|NVMAIMac|NVMAIDecodeService|NVMAICLI|NVMAIPackageTests|swiftpm-testing-helper|mlx_lm|mlx-lm'
```

Continue only when the process check prints nothing.

```bash
swift build -c release --product NVMAIServer
.build/release/NVMAIServer \
  --model models/ornith-1.5_35B_A3B_8Bit \
  --port 8083
```

Keep that terminal open. Stop the server with Control-C.

Check it from another terminal:

```bash
curl --silent http://127.0.0.1:8083/health
curl --silent http://127.0.0.1:8083/v1/models
```

Send a request:

```bash
curl --silent http://127.0.0.1:8083/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "ornith-1.5-35b-a3b_8-Bit",
    "messages": [{"role": "user", "content": "Reply with exactly READY."}],
    "temperature": 0,
    "max_completion_tokens": 16
  }'
```

The server derives `ornith-1.5-35b-a3b_8-Bit` from the verified manifest unless
`--model-id` overrides it. KV cache precision defaults to 8-bit.

**The model id always ends in the routed-expert width** (`_4-Bit`, `_8-Bit`).
The width is read from the manifest's routed-expert slot rather than parsed from
the name, so a 4-bit and an 8-bit install of the same weights are distinguishable
in `/v1/models` instead of both answering to one id. This is a breaking change:
the bare `ornith-1.5-35b-a3b` is no longer accepted. Ask the server rather than
assuming -- `curl -s http://127.0.0.1:8083/v1/models` lists exactly what it
serves.

An optional prepared Ornith MTP sidecar can be supplied with `--mtp-model`.
It requires greedy requests, native RoPE, and prompt cache off. MTP is
experimental and disabled by default because current M3 measurements show no
speed benefit; preparation is documented in [Getting Started](Getting-Started).

To enable extended context, choose YaRN and optionally override its 1M default
with 512K. Use 4-bit KV when memory is tight:

```bash
.build/release/NVMAIServer \
  --model models/ornith-1.5_35B_A3B_8Bit \
  --port 8083 \
  --rope-scaling yarn \
  --kv-bits 4
```

See [Runtime Controls](Runtime-Controls) for the 512K form and KV memory table.

## Supported API

| Endpoint | Purpose |
| --- | --- |
| `GET /health` | Process health; never loads a lazy model |
| `GET /v1/models` | Lists the base model and its `-fast` alias |
| `POST /v1/chat/completions` | Chat Completions, JSON or SSE streaming |
| `POST /v1/responses` | Responses API, JSON or SSE streaming |
| `POST /v1/models/unload` | Releases a dynamically managed model |

The server supports system, developer, user, assistant, and tool messages;
sampling controls; stop strings; seeds; usage reporting; and function tools.
It does not provide embeddings, multimodal input, legacy Completions, model
switching, batching, log probabilities, or structured-output enforcement.

## Launcher scripts

The repository includes two Ornith-default helpers:

- [`tools/server_launcher.sh`](https://github.com/Pummelchen/NVMAI/blob/main/tools/server_launcher.sh)
  starts the server in the foreground and prints the client settings.
- [`tools/cli_launcher.sh`](https://github.com/Pummelchen/NVMAI/blob/main/tools/cli_launcher.sh)
  starts a fresh server and opens Codex, Qwen Code, or OpenCode.

Run either interactively with no arguments, or pass all choices:

```bash
tools/server_launcher.sh [codex|qwen|opencode] [fast|full] [4|8] [default|concise] [off|on]
tools/cli_launcher.sh    [codex|qwen|opencode] [fast|full] [4|8] [default|concise] [off|on]
```

Examples:

```bash
tools/cli_launcher.sh codex full 4 default on
tools/cli_launcher.sh qwen fast 4 concise off
tools/server_launcher.sh opencode full 8 default on
```

With no arguments, Enter selects `codex / full / 8 / default / off` using
Ornith 1.5. The server profile is pinned to native 262,144-token context,
multi-prefix prompt cache, 8-bit KV storage, and no MTP sidecar. Launcher ports
are 8081 for 4-bit and 8083 for 8-bit; `NVMAI_PORT` overrides the port.
The fifth choice is binary because Ornith's official template exposes only
thinking off/on, not Low/Medium/High effort levels.

> [!WARNING]
> The server helper replaces an NVMAI server already using its selected port.
> The CLI helper stops existing processes named `NVMAIServer` before starting
> a fresh one. Start manually when another session must remain available.

## Connect a client

Use this local provider information:

| Setting | Value |
| --- | --- |
| Base URL | `http://127.0.0.1:8083/v1` |
| API key | Any non-empty value when the client requires one |
| Ornith base model | `ornith-1.5-35b-a3b_8-Bit` (or `_4-Bit`) |
| Ornith chat-only alias | `ornith-1.5-35b-a3b_8-Bit-fast` |
| Qwen 3.6 base model, when served manually | `qwen3.6-35b-a3b_8-Bit` (or `_4-Bit`) |
| Qwen 3.6 chat-only alias | `qwen3.6-35b-a3b_8-Bit-fast` |
| Qwen3.8-Flash-Next, when served manually | `qwen3.8-flash-next_4-Bit` |

Codex configuration:

```toml
model = "ornith-1.5-35b-a3b_8-Bit"
model_provider = "nvmai"

[model_providers.nvmai]
name = "NVMAI"
base_url = "http://127.0.0.1:8083/v1"
wire_api = "responses"
```

Set any API key required by the client, for example
`OPENAI_API_KEY=local`. The CLI launcher writes isolated Codex and Qwen Code
configurations automatically; it does not replace their normal config homes.

## Base model or fast alias

Use the selected model's base ID for coding agents and tool loops. Append
`-fast` for direct questions.

The fast alias uses the same weights but removes coding-CLI system prompts,
tool definitions, tool history, and known reminder blocks before prefill. This
can reduce first-response wall time substantially, but it also removes the
information required for tool calls. It is chat-only for that request.

## Prompt reuse

Multi-prefix reuse is enabled by default. Send the complete conversation each
turn. A compatible continuation reports reused tokens in:

```text
usage.prompt_tokens_details.cached_tokens
```

The default cache keeps up to four prefixes in RAM with a 256 MiB snapshot
budget. To persist compatible prefixes across restarts:

```bash
.build/release/NVMAIServer \
  --model models/ornith-1.5_35B_A3B_8Bit \
  --port 8083 \
  --prompt-cache-disk "$HOME/Library/Caches/NVMAI/prompt-cache" \
  --prompt-cache-disk-mib 8192
```

The disk cache can contain conversation text and source code. Keep it private,
local, and unsynchronized. Prompt reuse improves prefill and time to first
token; it does not increase decode tokens per second.

## Model residency

By default the server loads at startup and remains resident. For a shared Mac:

- `--lazy-load` loads on the first inference request.
- `--idle-unload-seconds N` unloads after an idle period and implies lazy load.
- `POST /v1/models/unload` unloads on demand when dynamic residency is enabled.

Pair idle unloading with `--prompt-cache-disk`; unloading discards the
in-memory prompt cache.

## Tool calls

NVMAI returns function-call requests but never executes them. The client must
apply its normal permission policy, execute approved tools, append each result
with the matching `tool_call_id`, and resend the complete history. Only
function tools and automatic or disabled tool choice are supported.

## Next steps

- Essential tuning: [Runtime Controls](Runtime-Controls)
- Common connection problems: [FAQ](FAQ)
- Reproducible measurements: [Benchmarking Guide](Benchmarking-Guide)
