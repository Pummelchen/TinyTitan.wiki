<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# Features

TinyTitan is a native Swift 6 and Metal runtime for compatible Qwen-based MoE text
models on Apple Silicon, from 35B-A3B up to Qwen3.8-Flash-Next 125B-A6B.

## Core capabilities

| Area | What TinyTitan provides |
| --- | --- |
| Models | Verified 4-bit and 8-bit Ornith 1.5 35B-A3B, Qwen 3.6 35B-A3B, Qwen-AgentWorld 35B-A3B and KAT-Coder-V2.5-Dev 35B-A3B, plus 4-bit and 8-bit Qwen3.8-Flash-Next 125B-A6B (the 4-bit build keeps its routed experts at 4-bit and its resident tensors at 8-bit) and the dense Qwen 3.5 2B/4B/9B on either engine; text-only Ornith 8-bit is the default and 6-bit no longer loads |
| Architecture (7.0) | One engine path per (model, quantization) as an `EngineVariant` target under `sources/Engines/` (the dense GPU is one shared `DenseGPU` target, the dense CPU six per-width variants), a generic `TinyTitanCore` with no model knowledge, and one registry (`registry/registry.json`) checked by `tinytitan catalog --check`. The registry ships Ornith 1.5 35B-A3B 4-bit (`Ornith35B4Bit`) and all six dense Qwen 3.5 2B/4B/9B pairs — shared `DenseGPU` or a per-width `CPUEngine` — with qualification records dated 2026-11-20; the 7.1 artifacts predate the dense records |
| Format | Its own high-speed model format and a converter that builds it straight from the original weights — no MLX and no GGUF dependency |
| GGUF as-is (experimental) | Runs the Unsloth Qwen3.8-Flash-Next UD-IQ3_XXS GGUF shards in place, no conversion, CLI only; same top-1/top-5 tokens as llama.cpp. Decode matches the converted model (4.6 tok/s at `--ram-budget 10G`, 4.8 at `12G` on a 24 GB M3) — a convenience path, not a faster one |
| Memory | Bounded SSD streaming for routed experts, with hit/fixup overlap between cache-hit execution and miss reads; the resident expert cache is sized per family from the model's own expert stride and clamped to **a third of physical memory**, so a smaller Mac is not handed a budget tuned on a larger one |
| Performance | Tiled three-stage GPU Top-K sampling, cutting per-token sampling cost from 15.5 ms to 1.4 ms with a token-for-token identical stream; Neural Engine prefill on by default, running from a one-time exported Core ML sidecar, 2.31× on a 6,103-token prompt with Ornith 35B-A3B 4-bit (1.13–1.68× at ~4,300 tokens), roughly halving long-prompt time to first token while short prompts and decode are untouched, falling back to the GPU when no sidecar is present. Ornith 1.5 35B-A3B is served on the GPU: its sidecar fails the identical-greedy quality gate and the installer no longer exports one (tracker TT-099); per-family expert-cache sizing and speculative expert prefetch |
| Interfaces | Command-line generation, installer/verifier, and a loopback OpenAI-compatible server |
| Context | Native 262K or optional 512K/1M/2M YaRN, with growing 16-, 8-, or 4-bit KV state (8-bit default) |
| Generation | Temperature, Top-K, Top-P, repetition penalty, seed, stop strings, concise mode, and a thinking switch that is off/on everywhere and off/low/medium/xhigh on Qwen3.8-Flash-Next |
| Prompt reuse | Exact live and multi-prefix state reuse, with an optional private SSD cache |
| API | Chat Completions and Responses APIs (plus Anthropic Messages), JSON/SSE streaming, function-tool calls, and enforced structured output: `response_format`, `text.format` and `output_config.format` compile to a byte-level grammar that masks the sampler on both engines |
| Coding clients | Launch helpers for Codex, Claude Code, Qwen Code, OpenCode and Zed; a chat-only fast alias reduces agent-prompt prefill |
| Residency | Optional lazy model loading, idle unload, and manual unload |

## Important limits

- Text and function calls only; Ornith vision and audio input are not included.
- One loaded model and one generated choice per server.
- The local server has no remote authentication or TLS.
- Tool calls are returned to the client; TinyTitan never executes or authorizes
  tools itself.
- Native one-layer MTP speculative decoding is optional for Qwen and Ornith,
  target-verified, and experimental. It cannot be combined with YaRN. Current
  M3 measurements found no Ornith speed benefit, so it remains off by default.
- Thinking is a chat-template switch: **off or on** for Ornith, Qwen 3.6,
  AgentWorld and KAT-Coder, and **off / low / medium / xhigh** for
  Qwen3.8-Flash-Next, which carries real effort levels rather than a binary.

Start with [Getting Started](Getting-Started), then use
[Runtime Controls](Runtime-Controls) only when the defaults do not fit the
workload.
