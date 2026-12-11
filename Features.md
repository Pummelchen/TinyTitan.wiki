<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# Features

TinyTitan is a native Swift 6 and Metal runtime for MoE models far larger than
the machine's RAM on Apple Silicon. **Release 7.6 is the long-term support (LTS)
line and carries four shipped routes: Ornith 1.5 35B-A3B 4-bit, Qwen 4 35B-A3B
4E-16R and the two Inkling 2 Mini installs** (see the README and [Model
Support](Model-Support)). The tree is at 7.6.4; the newest published release is
7.6.3.

## Core capabilities

| Area | What TinyTitan provides |
| --- | --- |
| Models | The shipped matrix — Ornith 1.5 35B-A3B 4-bit, Qwen 4 35B-A3B 4E-16R and the two Inkling 2 Mini installs — each verified against a golden baseline before it is called supported. New models are accepted only through a fully working pull request using the [LLM plugin specification](https://github.com/Pummelchen/TinyTitan/blob/main/docs/plugin-api-v1.md). See [Model Support](Model-Support) |
| Architecture (7.x / TPP/1.2) | Standalone engine plugins under `sources/Engines/` (plus `sources/Plugins/TemplatePlugin`, the golden base) over `TinyTitanPluginAPI` and a generic `TinyTitanCore`, checked by `tinytitan catalog --check` and `TinyTitanCLI plugin-check` (enforcing `--kv-bits 4\|8\|16`, `--max-concurrent-sequences` and the `imageInput`/`videoInput`/`pdfInput` media contract). An install no shipped plugin claims is refused by name |
| Format | Its own high-speed model format and a converter that builds it straight from the original weights — no MLX and no GGUF dependency at runtime (the shipped Unsloth GGUF checkpoint is repacked into `.ssdai` at install) |
| Memory | Bounded SSD streaming for routed experts, with hit/fixup overlap between cache-hit execution and miss reads; the resident expert cache is sized per install from the model's own expert stride and clamped to **a third of physical memory**, so a smaller Mac is not handed a budget tuned on a larger one |
| Performance | Tiled three-stage GPU Top-K sampling, cutting per-token sampling cost from 15.5 ms to 1.4 ms with a token-for-token identical stream; per-install expert-cache sizing and speculative expert prefetch. Prefill runs on the GPU: the Neural Engine arm was measured and retired — both Inklings were slower on the ANE and Ornith fails the identical-greedy quality gate (tracker TT-099), so no shipped install carries a sidecar |
| Interfaces | Command-line generation, installer/verifier, and a loopback OpenAI-compatible server |
| Context | Ornith: native 262K or optional 512K–16M YaRN; Qwen 4: native 1,048,576 (1M); Inkling 2 Mini: native 512K/1M windows, implicit default capped at 128K. Growing 16-, 8-, or 4-bit KV state (8-bit default) |
| Generation | Temperature, Top-K, Top-P, repetition penalty, seed, stop strings, concise mode, and a thinking switch that is off/on |
| Prompt reuse | Exact live and multi-prefix state reuse, with an optional private SSD cache |
| API | Chat Completions and Responses APIs (plus Anthropic Messages), JSON/SSE streaming, function-tool calls, and enforced structured output: `response_format`, `text.format` and `output_config.format` compile to a byte-level grammar that masks the sampler |
| Coding clients | Launch helpers for Codex, Claude Code, Qwen Code, OpenCode and Zed; a chat-only fast alias reduces agent-prompt prefill |
| Residency | Optional lazy model loading, idle unload, and manual unload |

## Important limits

- Image, video and PDF input are served on every route whose vision sidecar is
  present; audio input is not included. See [Multimodal Input](Multimodal-Input).
- One loaded model and one generated choice per server.
- The local server has no remote authentication or TLS.
- Tool calls are returned to the client; TinyTitan never executes or authorizes
  tools itself.
- Native one-layer MTP speculative decoding is **out of the shipped paths**:
  under SSD streaming a verify pass costs more than it saves (owner decision,
  2026-11-27). The Inkling NVFP4 install keeps its bundled DSpark MTP as an
  opt-in aside behind `TINYTITAN_INKLING_MTP=on`. It cannot be combined with
  YaRN.
- Thinking is a chat-template switch: **off or on** for every shipped model.

Start with [Getting Started](Getting-Started), then use
[Runtime Controls](Runtime-Controls) only when the defaults do not fit the
workload.
