# Features

NVMAI is a native Swift 6 and Metal runtime for compatible Qwen3.5-MoE
35B-A3B text models on Apple Silicon.

## Core capabilities

| Area | What NVMAI provides |
| --- | --- |
| Models | Verified 4-bit and 8-bit Ornith 1.5 and Qwen 3.6 installations; text-only Ornith 8-bit is the default and 6-bit no longer loads |
| Memory | Bounded SSD streaming for routed experts, with hit/fixup overlap between cache-hit execution and miss reads |
| Performance | Tiled three-stage GPU Top-K sampling, plus an experimental opt-in Neural Engine prefill path that roughly halves long-prompt time to first token |
| Interfaces | Mac app, command-line generation, installer/verifier, and loopback OpenAI-compatible server |
| Context | Native 262K or optional 512K/1M YaRN, with growing 16-, 8-, or 4-bit KV state (8-bit default) |
| Generation | Temperature, Top-K, Top-P, repetition penalty, seed, stop strings, concise mode, and binary thinking off/on |
| Prompt reuse | Exact live and multi-prefix state reuse, with an optional private SSD cache |
| API | Chat Completions and Responses APIs, JSON/SSE streaming, and function-tool calls |
| Coding clients | Launch helpers for Codex, Qwen Code, and OpenCode; a chat-only fast alias reduces agent-prompt prefill |
| Residency | Optional lazy model loading, idle unload, and manual unload |

## Important limits

- Text and function calls only; Ornith vision and audio input are not included.
- One loaded model and one generated choice per server.
- The local server has no remote authentication or TLS.
- Tool calls are returned to the client; NVMAI never executes or authorizes
  tools itself.
- Native one-layer MTP speculative decoding is optional for Qwen and Ornith,
  target-verified, and experimental. It cannot be combined with YaRN. Current
  M3 measurements found no Ornith speed benefit, so it remains off by default.
- Ornith and Qwen expose thinking as a binary chat-template switch. NVMAI does
  not label prompt tricks as Low/Medium/High reasoning effort.

Start with [Getting Started](Getting-Started), then use
[Runtime Controls](Runtime-Controls) only when the defaults do not fit the
workload.
