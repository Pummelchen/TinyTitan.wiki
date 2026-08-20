# Local OpenAI-compatible server

`NVMAIServer` exposes a local Chat Completions API for one loaded
model. It binds to `127.0.0.1` without authentication or TLS. Do not expose it
through a proxy or tunnel.

## Start the server

First, install the model with the Mac app or `NVMAIRepack`. Then check
that no other NVMAI model process is running:

```bash
pgrep -fl 'NVMAIServer|NVMAIMac|NVMAIDecodeService|NVMAICLI|NVMAIPackageTests|swiftpm-testing-helper|mlx_lm|mlx-lm'
```

If the command prints a match, do not start the server.

```bash
swift build -c release --product NVMAIServer
.build/release/NVMAIServer \
  --model nvmai/qwen3.6_35B_A3B_8Bit \
  --model-id qwen3.6-35b-a3b \
  --port 8080 \
  --max-context 262144
```

The server loads the model before opening the port. Wait for
`NVMAIServer ready`, then keep the process running while clients use
it.

## Native MTP acceleration

For target-verified greedy generation, add the pinned one-layer MTP sidecar.
Keep the API model ID unchanged, so OpenCode needs no model-name change:

```bash
.build/release/NVMAIServer \
  --model nvmai/qwen3.6_35B_A3B_8Bit \
  --mtp-model nvmai/qwen3.6_35B_A3B_MTP_4Bit \
  --mtp-memory-mib 384 \
  --model-id qwen3.6-35b-a3b \
  --max-context 65536 \
  --port 8080
```

MTP is active only when `temperature` is `0` and repetition penalty is `1`.
Sampling requests and requests beyond the 65,536-token draft window fall back
to the standard target decoder. The draft is always checked by the target, so
no draft-only token can reach the client.

The default 384 MiB incremental budget includes the one-layer resident adapter,
eight streamed expert slots, 128 MiB of draft KV, target Gated-DeltaNet rollback,
and fixed scratch. Accepted proposals verify two tokens in one batched target
prefill traversal. Rejected proposals keep the confirmed target KV row and
restore the recurrent-state checkpoint captured after that row; no backbone
replay is required. The server forces prompt caching off while MTP is loaded
because target and draft state must eventually be persisted atomically.

MTP remains opt-in. The roadmap's 1.25-1.6x goal is not a published NVMAI
result yet. The compact pinned sidecar quantizes its adapter projection and
router to 4-bit; the
[MLX reference discussion](https://github.com/ml-explore/mlx-lm/issues/872)
reports its best acceptance after leaving those tensors unquantized. Clean
paired measurements must demonstrate a net gain before MTP becomes a default.
Each MTP request logs acceptance, target passes, decode tokens per second, and
planned incremental memory.

Without MTP, multi-prefix RAM caching is enabled by default with four entries
and a 256 MiB snapshot budget. To retain compatible prefixes across server
restarts, opt in to the SSD tier explicitly:

```bash
.build/release/NVMAIServer \
  --model nvmai/qwen3.6_35B_A3B_8Bit \
  --model-id qwen3.6-35b-a3b \
  --port 8080 \
  --max-context 262144 \
  --prompt-cache-disk "$HOME/Library/Caches/NVMAI/prompt-cache" \
  --prompt-cache-disk-mib 8192
```

Check the server from another terminal:

```bash
curl --silent --show-error http://127.0.0.1:8080/health
curl --silent --show-error http://127.0.0.1:8080/v1/models
curl --silent --show-error http://127.0.0.1:8080/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "qwen3.6-35b-a3b",
    "messages": [{"role": "user", "content": "Reply with exactly READY."}],
    "temperature": 0,
    "max_completion_tokens": 16
  }'
```

By default, the server runs one generation and queues up to four requests. Use
`--queue-limit` to change the queue size. Press Control-C to stop the server.
The 262,144-token setting is a ceiling, not an up-front allocation: FP16 KV
storage starts at 8,192 tokens and doubles on demand. Long requests can still
consume several GiB, so check `memory_pressure -Q` before sustained large-context
workloads.

## Model residency

By default the server maps the model's weights at startup and holds them for
the process lifetime. Two flags make residency dynamic:

- `--lazy-load` defers the load to the first inference request instead of
  startup, so the server starts with no model memory committed.
- `--idle-unload-seconds N` releases the model after the server has been
  idle for N seconds, measured from when the last request *finished* (a long
  generation does not count against the window). The next request reloads it
  transparently. It implies `--lazy-load`, since loading at boot only to drop
  the weights moments later is incoherent. `0` (the default) disables
  unloading entirely, and with no timeout no idle timer runs at all.

Measured on an M3 24 GB with the 4-bit model and `--max-context 8192`:

| phase | physical footprint |
| --- | ---: |
| idle, before the first request | 2.9 MB |
| after `GET /health` | 3.1 MB (health never triggers a load) |
| after the first inference request | 5.7 GB |
| after the idle unload | 245 MB |

The ~245 MB floor is the process-global tokenizer cache, deliberately kept so
a reload skips rebuilding it.

> **Pair idle unloading with `--prompt-cache-disk`.** The in-memory prefix
> cache lives with the session and is discarded on unload, so without a disk
> cache the first request after each unload pays a full cold prefill. The
> server prints a warning at startup when `--idle-unload-seconds` is set
> without it.

Both are useful on a 24 GB machine that must share memory with other
workloads: the server otherwise maps ~5 GB of weights and holds them for the
process lifetime. Memory is genuinely returned on unload — the weights are an
`mmap` behind an `MTLBuffer` whose deallocator calls `munmap`, and the routed
expert slots are freed. The Metal context is built once and reused, so a
reload does not recompile the shader library.

### Unload on demand

`POST /v1/models/unload` releases the model immediately. It waits for any
in-flight requests to drain first, so a manual unload never fails a
generation, then unloads:

```bash
curl --silent --show-error -X POST http://127.0.0.1:8080/v1/models/unload
# {"status":"ok","unloaded":true}
```

`"unloaded": true` means a resident model was released; `false` means nothing
was loaded (idempotent — safe to call repeatedly). Without
`--lazy-load`/`--idle-unload-seconds` the endpoint is a no-op that always
reports `"unloaded": false`, because a plain session has no residency to
manage. The next request reloads the model on demand.

## Connect a client

The base URL is `http://127.0.0.1:8080/v1`. Some client libraries require an
API key, but the server ignores it.

Python:

```python
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:8080/v1", api_key="local")
response = client.chat.completions.create(
    model="qwen3.6-35b-a3b",
    messages=[{"role": "user", "content": "Say hello in one sentence."}],
)
print(response.choices[0].message.content)
```

OpenCode:

The repository includes a ready-to-use `opencode.jsonc`. Open the NVMAI
repository in OpenCode and it automatically selects the `NVMAI` provider with
the existing `qwen3.6-35b-a3b` model ID. Its effective configuration is:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "nvmai/qwen3.6-35b-a3b",
  "small_model": "nvmai/qwen3.6-35b-a3b",
  "provider": {
    "nvmai": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "NVMAI",
      "options": {
        "baseURL": "http://127.0.0.1:8080/v1",
        "headers": {
          "X-NVMAI-Client": "opencode",
          "X-NVMAI-Profile": "coding-lean"
        }
      },
      "models": {
        "qwen3.6-35b-a3b": {
          "name": "qwen3.6-35b-a3b",
          "limit": {
            "context": 262144,
            "output": 4096
          }
        }
      }
    }
  }
}
```

Select `nvmai/qwen3.6-35b-a3b` in OpenCode. Qwen 3.6 server requests
use a 1,024-token chunked-prefill ceiling by default. `--prefill-chunk` accepts
32 through 4,096 in powers of two; larger chunks reduce repeated expert-file
sweeps for long prompts while using more temporary GPU memory. The advertised
model ID is unchanged, so existing client configuration continues to work.

### OpenCode lean profiles

> Removed in 3.0: the header-based lean profiles (`X-NVMAI-Profile`) no longer
> exist in the server. Use the [fast alias](#fast-alias) instead — select
> `qwen3.6-35b-a3b-fast` in the model picker for the same chat-only speed.

## Prompt reuse

Multi-prefix reuse is on by default. Send the complete message history with
every request. When a request continues a retained conversation exactly, the
server restores the longest compatible prefix and reports the reused tokens in:

```text
usage.prompt_tokens_details.cached_tokens
```

Unlike a response cache, this stores the model's computed inference state. For
Qwen 3.6 that state includes both full-attention K/V rows and every
gated-DeltaNet recurrent matrix and convolution tail. Restoring only K/V would
silently produce incorrect output, so snapshots are accepted only when their
complete layout, model source, runtime profile, context size, KV format, and
chat-template digest match the loaded server.

The default `multi-prefix` mode keeps up to four exact prefixes in a 256 MiB
RAM LRU. A live continuation avoids a copy; another retained branch restores
its state from RAM. Configure the bounds with:

- `--prompt-cache-entries 1...64`
- `--prompt-cache-memory-mib 0...4096`

Qwen's snapshot size is approximately 61.4 MiB of fixed recurrent state plus
20 KiB per cached token. A state larger than every configured tier remains
usable as the live prefix but is not copied into the multi-prefix store.

`--prompt-cache-disk <dir>` enables the optional persistent SSD tier;
`--prompt-cache-disk-mib` bounds it. Each entry is written atomically with
owner-only permissions, checked against its declared size and SHA-256 before
restore, and removed on corruption. SSD hits are slower than RAM hits but avoid
recomputing a long prefix and survive a clean server restart. Disk eviction is
least-recently-used.

The SSD metadata contains the filtered conversation and tool-result lineage
needed for exact continuation matching. It can therefore contain source code
or other prompt content. Use a private local directory, never synchronize or
share it, and omit `--prompt-cache-disk` when persistence is not wanted.

Cache activity is logged without prompt content as `tier=live`, `tier=ram`, or
`tier=ssd`, together with cached-token and state-byte counts. Use
`--prompt-cache-mode single-prefix` for the former one-prefix/live-buffer
behavior or `--prompt-cache-mode off` to disable reuse entirely. Prefix reuse
reduces prefill and time to first token; it does not increase steady-state
decode tokens per second.

## Tool calls

The server can return OpenAI-style function calls, but it cannot authorize or
execute them. The client runs the tool loop:

1. Send function schemas in `tools`.
2. When `finish_reason` is `"tool_calls"`, inspect each function name and JSON
   argument object. Apply the client's normal permission checks before running
   the function.
3. Append the assistant message, including its unchanged `tool_calls`.
4. Append each result as a `role: "tool"` message. Its `tool_call_id` must
   match the call it resolves.
5. Send the complete history and tool schemas again.

The server accepts only function tools. Omit `tool_choice` or set it to `auto`
to allow calls. Set it to `none` to disable them. The server does not support
`required`, named tool selection, or `parallel_tool_calls: false`.

## API version

NVMAI follows OpenAI's REST protocol identifiers: the API major version is
v1 (all endpoints live under `/v1/...`) and every response carries the
`openai-version: 2020-10-01` header, matching the OpenAI API reference. The
machine-readable contract is the rolling
[openai/openai-openapi](https://github.com/openai/openai-openapi)
`openapi.yaml` (OpenAPI 3.1).

## Prompt cache

The server reuses prompt KV across requests (`--prompt-cache-mode multi-prefix`
is the default). It runs in RAM; the cache is **wiped on every server restart**
unless you enable disk persistence with `--prompt-cache-disk <dir>` (plus
`--prompt-cache-disk-mib`). Hits are reported as
`usage.prompt_tokens_details.cached_tokens`. A hit requires the exact same
model, runtime profile (slots, policies, prefill chunk), context size, chat
template, tools, and rendered prompt — any difference is a miss.

The cache keys on the prompt as it was **actually encoded**, after any
[fast-alias strip](#fast-alias). That keeps a cached `-fast` conversation
consistent with a fresh one: a follow-up turn is re-rendered through the same
strip rather than reaching the model with the CLI's `<system-reminder>`
scaffolding restored. Entries from the base model and the `-fast` alias
therefore never match each other, even for the same messages.

## Supported API

Endpoints:

- `GET /health`
- `GET /v1/models`
- `POST /v1/chat/completions`
- `POST /v1/responses`
- `POST /v1/models/unload` (control: release the model's memory on demand)

`POST /v1/models/unload` is a control endpoint, not part of the OpenAI
contract. It releases the model's memory on demand — see
[Model residency](#model-residency) for the trigger, response, and
semantics.

Chat Completions supports JSON and Server-Sent Events responses. Set
`"stream": true` for streaming. Set
`"stream_options": {"include_usage": true}` to receive a final usage chunk.

Requests may contain system, developer, user, assistant, and tool messages.
Supported options include `temperature`, `top_p`, `top_k`,
`repetition_penalty`, `seed`, `stop`, `max_tokens`,
`max_completion_tokens`, and function-tool fields.

The Responses API (`POST /v1/responses`) supports JSON and Server-Sent Events
responses, `instructions`, message / function-call / function-call-output input
items, function tools, and `max_output_tokens` (a default cap of 2048 applies
when omitted). This is what lets current Codex CLI versions (which only speak
the Responses API) connect to NVMAI directly.

The server supports one model and one choice. It does not support legacy
Completions, embeddings, multimodal input, structured output, batching, log
probabilities, or remote model switching.

Context length can be 4K, 8K, 16K, 32K, 64K, 128K, or 256K. The default is
16K, and 256K is exactly 262,144 prompt-plus-response tokens.
Larger FP16 KV contexts use more memory. On an 8 GB Mac, run one model process
at a time and watch memory pressure.

## Codex CLI

Codex CLI (0.101 and later) dropped chat completions and only speaks the
Responses API, so point it at NVMAI directly:

```toml
# ~/.codex/config.toml (or CODEX_HOME=/path/to/dir)
model = "qwen3.6-35b-a3b"
model_provider = "nvmai"

[model_providers.nvmai]
name = "NVMAI"
base_url = "http://127.0.0.1:8081/v1"
wire_api = "responses"
```

Then `codex exec "task"` talks straight to NVMAI — no proxy. Note that each
Codex turn carries a ~7.6k-token system prompt, so prefill dominates wall
time on local 4-bit (minutes per turn); concise mode (`--concise` / server
`NVMAI_CONCISE_MODE=1`) cuts the answer tokens, not the prefill. For
chat-style questions use the fast alias below to strip that boilerplate
entirely.

## Fast alias

Coding CLIs (Codex, Qwen Code, OpenCode) attach a multi-thousand-token agent
system prompt, tool definitions, and in-message scaffolding to every request.
On local 4-bit the prefill of that boilerplate alone can take minutes — the
fast alias cuts it to seconds: ~10x faster for Codex, ~37x for OpenCode, and
>65x for Qwen Code on the same "What is the capital of France?" question
(90-98% wall-time reduction).

Every model also serves a `-fast` alias — `qwen3.6-35b-a3b-fast` alongside
`qwen3.6-35b-a3b` (both are listed by `GET /v1/models`). It uses the same
weights, but applies the **CLI-strip heuristic** before encoding:

- system/developer guidance is dropped;
- tool definitions and tool-call history are dropped;
- `<system-reminder>` blocks inside user messages are dropped (tag list
  configurable via `NVMAI_STRIP_TAGS`, default `system-reminder`).

What remains is the real user/assistant conversation — a few hundred tokens
instead of thousands. Select the alias per request by sending
`"model": "qwen3.6-35b-a3b-fast"`:

```json
{
  "model": "qwen3.6-35b-a3b-fast",
  "messages": [{"role": "user", "content": "What is the capital of France?"}]
}
```

**Trade-off.** The strip disables the CLI's agentic tool loop for that
request: no tool calls, no file edits. Use the base model when agent tools
are needed, the fast alias for direct chat-style questions.

**Fallback and telemetry.** `NVMAI_STRIP_CLI_PROMPT=1` applies the same
heuristic to *all* requests (server-wide), independent of the model name.
Every stripped request logs a strip report, e.g.:

```
strip v2 system=1 tools=59 reminders=5604chars messageFallback=0 requestFallback=false prompt=229
```

If a CLI rewrites its bloat template, the `reminders=`/`prompt=` counters
change visibly in the server log — the early-warning signal that the
heuristic needs a `NVMAI_STRIP_TAGS` update or a rebuild. Guards ensure the
real prompt is never stripped into an empty turn or an empty request.

**Multi-turn.** The strip applies to every turn, including ones served from
the [prompt cache](#prompt-cache) — the cache keys on the stripped prompt, so
a follow-up question in a `-fast` conversation is re-rendered through the same
heuristic instead of arriving with its scaffolding intact.

`tools/cli_launcher.sh` configures Codex, Qwen Code, and OpenCode against
the fast alias by default (`tools/server_launcher.sh` starts the server
alone). The Qwen Code configuration also disables its post-turn auto-memory
subagent so the answer is the only request.

## Launchers

The repository includes two interactive helpers:

- [`tools/server_launcher.sh`](https://github.com/Pummelchen/NVMAI/blob/main/tools/server_launcher.sh)
  starts `NVMAIServer` in the foreground, waits for `/v1/models`, and prints
  the local API configuration. Use Control-C to stop it.
- [`tools/cli_launcher.sh`](https://github.com/Pummelchen/NVMAI/blob/main/tools/cli_launcher.sh)
  starts a fresh server, writes an isolated provider configuration for Codex or
  Qwen Code (or uses the existing OpenCode configuration), and then opens the
  selected CLI. The server remains running after the CLI exits.

Both helpers ask the same five questions—CLI, model profile, quantization,
answer style, and reasoning—and accept the same positional arguments:

```bash
tools/server_launcher.sh [codex|qwen|opencode] [fast|full] [4|8] [default|concise] [nothink|think]
tools/cli_launcher.sh    [codex|qwen|opencode] [fast|full] [4|8] [default|concise] [nothink|think]
```

With no arguments, pressing Enter through every prompt selects
`codex / full / 4 / default / think`.

| Argument | Choices | Behavior |
| --- | --- | --- |
| CLI | `codex` (default), `qwen`, `opencode` | Selects the client configured after the server starts. |
| Model profile | `full` (default), `fast` | `full` preserves the agent tool loop; `fast` uses the chat-only alias that strips CLI scaffolding before prefill. |
| Quantization | `4` (default), `8` | Loads the matching installed model on port 8081 or 8083. Six-bit support was withdrawn in 3.9. |
| Answer style | `default` (default), `concise` | `concise` injects the shorter-answer system prompt. |
| Reasoning | `think` (default), `nothink` | Enables or suppresses the model's reasoning pass. |

Examples:

```bash
tools/cli_launcher.sh codex fast 4 concise nothink
tools/cli_launcher.sh qwen full 8 default think
tools/server_launcher.sh qwen fast 4 concise think
```

> [!CAUTION]
> These helpers replace existing NVMAI server sessions. The server helper stops
> an `NVMAIServer` already listening on the selected port; the CLI helper stops
> every process named `NVMAIServer` before starting a fresh one. Launch the
> server manually when an existing session must remain available.

The server always binds to `127.0.0.1`. It has no authentication or TLS; do not
proxy, tunnel, or expose it to another host.

### Env overrides

| Variable | Default | Purpose |
| --- | --- | --- |
| `NVMAI_PORT` | per-quantization (4-bit → 8081, 8-bit → 8083) | Port used by the server and generated CLI configuration. |
| `CODEX_HOME_NVMAI` | `~/.codex-nvmai` | Where the Codex config is written (dedicated, so your real `~/.codex` is untouched) |
| `QWEN_HOME_NVMAI` | `~/.qwen-nvmai` | Where the Qwen Code settings are written (dedicated home, real `~/.qwen` untouched) |
| `CODEX`, `QWEN`, `OPENCODE` | default install paths | Override the CLI binary to launch |
| `NVMAI_STRIP_TAGS` | `system-reminder` | Comma-separated in-message scaffolding tags the fast alias strips |
