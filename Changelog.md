# Changelog

Release notes since 1.0, newest first.

## 3.1.2 (2026-08-11)

- Responses API: accept input items without an explicit type (OpenCode v1.18 compatibility).
- CLI and server: corrected expert-cache-slot help/default (64, up to 128); added `--expert-cache-slots` to the server.
- Prefill-chunk help corrected to the real 4096 Qwen default.
- Test: free-form tool parameter names accepted.

## 3.1 (2026-08-11)

- OpenAI Responses API (`POST /v1/responses`) — current Codex-, Qwen-Code-, and Gemini-style CLIs connect directly, no proxy.
- Reports the OpenAI REST protocol version (`openai-version: 2020-10-01`) on every response.
- Concise mode: merge the prompt into the leading system message (the chat template allows only one).

## 3.0 (2026-08-11)

- Concise mode: per-quantization terse system prompts (server `NVMAI_CONCISE_MODE`, CLI `--concise`, app setting) — answer tokens cut 55-61% (measured 4/6/8-bit).
- Model directories renamed to `qwen3.6_35B_A3B_{4,6,8}Bit`.
- Merged PR #1: manifest family detection + Hugging Face redirect fix.
- Fresh benchmark suite.

## 2.0 (2026-08-08)

- Expert-cache 64 slots/layer + mlock-resident pin: +10% decode (6-bit +15.5%, 8-bit +17%).
- Parallel expert pread fills on the idle CPU cores: +28% decode.
- Routed MoE phase-1 kernel rewrite: routedCB -36%.
- F_RDADVISE read-ahead default: +10.6%.
- 4096-token prefill chunks: ~3.2x faster time-to-first-token.
- NVMAIBench kernel micro-benchmark suite.

## 1.0 (2026-08-06)

- Initial release: Qwen 3.6 35B-A3B inference in 4/6/8-bit on Apple Silicon.
- Bounded-memory streaming experts, installer, CLI, Mac app, OpenAI-compatible server.
- Based on the [turbo-fieldfare](https://github.com/drumih/turbo-fieldfare) fork and upstream Qwen integration [PR #29](https://github.com/drumih/turbo-fieldfare/pull/29).
