# Changelog

Release notes since 1.0, newest first.

## 3.3 (2026-08-11)

- **`<model>-fast` alias**: every model also serves a `-fast` variant (e.g.
  `qwen3.6-35b-a3b-fast`) that strips coding-CLI boilerplate — agent system
  prompts, tool definitions, and in-message `<system-reminder>` scaffolding —
  before prefill. Per-request opt-in via the model name; `/v1/models`
  advertises both names. "What is the capital of France?" drops from minutes
  to 4-33 s across 3 CLIs x 3 quants — **~10x (Codex), ~37x (OpenCode), and
  >65x (Qwen Code) faster than the 4-bit base model, a 90-98% wall-time
  reduction** (full matrix in [Benchmarks](Benchmarks)).
- **CLI-strip heuristic** (`CLIStrip`): drops system/developer/tool roles,
  tool definitions, and tool-call history; removes `<system-reminder>` blocks
  (configurable via `NVMAI_STRIP_TAGS`). Guards never empty a user turn or a
  request; each stripped request logs a strip report (`strip v2 ...`) so a
  future CLI template change is visible in the server log.
- `tools/nvmai-cli.sh` launches Codex, Qwen Code, and OpenCode against the
  fast alias by default; disables Qwen Code's post-turn auto-memory subagent
  (`memory.enableManagedAutoMemory=false`) in its dedicated config home.
- `NVMAI_STRIP_CLI_PROMPT=1` still enables the same heuristic for all
  requests as a fallback; the alias is the launcher's default mechanism.

## 3.2 (2026-08-11)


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
