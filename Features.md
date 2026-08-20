# Features

NVMAI is a native Swift 6 and Metal runtime for Qwen 3.6 35B-A3B on Apple
Silicon.

## Core capabilities

| Area | What NVMAI provides |
| --- | --- |
| Models | Verified 4-bit and 8-bit Qwen 3.6 installations; 6-bit is legacy and no longer loads |
| Memory | Bounded SSD streaming for routed experts instead of loading the full model into RAM |
| Interfaces | Mac app, command-line generation, installer/verifier, and loopback OpenAI-compatible server |
| Context | Up to 262,144 prompt-plus-response tokens with FP16 KV state that grows on demand |
| Generation | Temperature, Top-K, Top-P, repetition penalty, seed, stop strings, concise mode, and optional reasoning |
| Prompt reuse | Exact live and multi-prefix state reuse, with an optional private SSD cache |
| API | Chat Completions and Responses APIs, JSON/SSE streaming, and function-tool calls |
| Coding clients | Launch helpers for Codex, Qwen Code, and OpenCode; a chat-only fast alias reduces agent-prompt prefill |
| Residency | Optional lazy model loading, idle unload, and manual unload |

## Important limits

- Text and function calls only; no image or audio input.
- One loaded model and one generated choice per server.
- The local server has no remote authentication or TLS.
- Tool calls are returned to the client; NVMAI never executes or authorizes
  tools itself.
- Native MTP speculative decoding is optional and target-verified, but remains
  experimental rather than the default path.

Start with [Getting Started](Getting-Started), then use
[Runtime Controls](Runtime-Controls) only when the defaults do not fit the
workload.
