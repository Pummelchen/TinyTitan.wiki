# Changelog

Release notes since 1.0, newest first.

## 3.9 (2026-08-17) — Streaming and memory release

[Release v3.9](https://github.com/Pummelchen/NVMAI/releases/tag/v3.9)

- **KV storage now grows on demand.** It starts at 8,192 tokens and doubles as
  needed instead of reserving the complete `--max-context` capacity at load.
  The measured penalty for using the 262,144-token default rather than 8,192
  fell from 1.63x to 1.02x.
- **Routed-expert reads are bounded by default.** They bypass the unified buffer
  cache, so the configured expert-cache budget represents the process's real
  footprint. `NVMAI_BOUNDED_IO=0` restores the former page-cache policy.
- **RAM is the server control.** `--ram-budget <size>` derives the slot count
  from the model's expert stride; the 8 GiB default resolves to 128 slots for
  4-bit and 64 for 8-bit. `--expert-cache-slots` remains an explicit override.
- **Six-bit support was withdrawn.** Its non-power-of-two packing measured
  46.8 GB/s against 60 GB/s for both supported widths, while the approximately
  26 GB model does not fit the 24 GB target configuration. Existing 6-bit
  installations now fail with an explanatory migration message.
- Added a parallel bounded expert reader, C99/NEON hot loops, true GPU-occupancy
  reporting, per-transition idle attribution, and routing traces.
- 711 tests in 128 suites passed; greedy golden output remained identical on
  the supported 4-bit and 8-bit models.

## 3.8 (2026-08-17) — Performance investigation release

[Release v3.8](https://github.com/Pummelchen/NVMAI/releases/tag/v3.8)

- Queued the resident shared MLP before router readback, removing 7.88 ms/token
  of transition idle and improving measured decode throughput by about 7% with
  byte-identical output.
- Corrected GPU occupancy to merge overlapping command-buffer intervals and
  added per-transition gap attribution, active-expert counts, and
  `NVMAI_ROUTE_TRACE`.
- Added a C99/NEON INT4 expert GEMV that measured 3.4x faster than the Swift
  equivalent. It was validated independently but was not placed on the decode
  path in this release.
- Made the MTP expert-cache slot count tunable with
  `NVMAI_MTP_EXPERT_SLOTS`; the measured default remains eight.
- Documented the measured batch-one ceiling: approximately 1.8 GB moved per
  token against about 64 GB/s achievable bandwidth, or roughly 36 tok/s for
  4-bit on the test M3.
- 689 tests in 124 suites passed.

## 3.7 (2026-08-17) — Opus 5 audit release

A full-codebase production audit by Claude Opus 5, covering the runtime, the
Metal kernels, the server, the installer and the Mac app. Seven real bugs, three
enforcement gates, and the reasoning written down rather than left implicit. The
two method pages — [kernel validation audit](Kernel-Validation-Audit) and
[concurrency and resume review](Concurrency-And-Resume-Review) — record the
candidate findings that dissolved on inspection as well as the ones that held,
which is the more useful half for whoever audits this next.

### Correctness

- **Softmax data race could NaN a whole probability row.**
  `logit_softcap_softmax` published its cross-SIMD merge through threadgroup
  memory, but every thread wrote the defaults with no barrier before SIMD-group
  0 stored the real values. A late default store left `final_m = -inf` and
  `final_inv_d = 0`, so the normalize loop produced `exp(z - -inf) * 0` = NaN
  for every entry. Downstream the top-k reduction found no finite mass and the
  draw returned a sentinel as a token id — a garbage token in production. One
  thread now writes the defaults.
- **Sampler selection was never independently validated.** `SampleTopK64Tests`
  compared the specialised kernel against the general one, and `SampleTests`
  checked the general one only by properties. An error in the top-p, top-k,
  temperature or inverse-CDF maths shared by both GPU paths passed everything.
  `SampleSelectionRef` now anchors it on the CPU, matching bit-exactly.
- **A moved model read as a missing one.** The install receipt binds to an
  absolute path, so moving or renaming a model directory made the Mac app report
  it as not installed and offer a 19.5 GB re-download for a model already on
  disk. Integrity and location are now separate checks: a location mismatch
  offers a local re-verify (`NVMAIRepack --verify-install`, no network) instead.
- **A cancelled unload disabled the idle timer.** `POST /v1/models/unload`
  cancels the reaper first; the cancellation path returned without restarting
  it, so a client disconnecting mid-unload turned off `--idle-unload-seconds`
  for the life of the session.

### Enforcement

- `tools/lint.sh` gates three things the compiler cannot: no `as!` / `try!`
  without an audited reason, no new function over 120 lines, and no
  `@unchecked Sendable` without a written invariant. **Both baselines are
  empty** — every long function and all 35 unchecked-Sendable conformances
  carry a reason next to the code.
- Two of those gates exist because the audit's own checks were wrong first: one
  reported "ok" while its scanner had crashed and measured nothing, and the
  Sendable audit matched the declaration line's own text and passed all 35 sites
  when 29 lacked a justification. Every gate now reports what it examined
  (`1047 scanned`, `0 undocumented`) rather than a bare "ok".
- A ThreadSanitizer job runs the suite in CI, in parallel with the main job.
- `tools/golden-baseline.sh` captures and checks deterministic greedy generation
  per quantization — the only check that exercises real inference, since no unit
  test loads a model. It caught a refactor that compiled and passed all 680 unit
  tests while skipping attention on every full-attention layer.

### Readability

The four largest functions, all verified byte-identical against golden output on
4-, 6- and 8-bit:

| | before | after |
| --- | ---: | ---: |
| `executePrefillChunk` | 994 | 186 |
| `produceToken` | 595 | 203 |
| `ServerModelSession.generate` | 467 | 186 |
| `Model.validateRuntimeSchema` | 253 | 40 |

### Tooling

`tools/release.sh` cuts releases the way 3.6 was cut, encoding two mistakes made
while cutting it: `gh` in a fork defaults to the *parent* repository, and an
incremental `swift build` compiles nothing so a warning gate over its output
passes vacuously.

685 tests / 123 suites pass; release build is warning-free.

## 3.6 (2026-08-16)

- **Fast alias keeps its strip on cached follow-up turns.** The prompt cache
  matched and published against the raw request while the KV range it
  describes was prefilled from the *stripped* messages. The direct-prefix
  path compares raw token IDs and stayed correct, but the text-continuation
  path matches on the request's messages and then re-renders the tail — with
  no strip applied. A `-fast` conversation that fell through to that path
  spliced an unstripped tail onto a stripped prefix, so the follow-up turn
  replayed the CLI's `<system-reminder>` scaffolding and silently lost the
  alias's speed-up. The cache now keys on the post-strip view of a request,
  so what it stores matches what was encoded.
- **CI warning gate.** The 0-warnings gate grepped the whole build log for
  `warning:`, which also matches SwiftPM dependency-resolution notices (e.g.
  `warning: 'swift-system': skipping cache due to an error`). A transient
  cache hiccup on the runner failed the build with a misleading message. The
  pattern is anchored to compiler diagnostics and prints the offending lines.
- **`tools/responses_bridge.py` removed.** Unreferenced and superseded: the
  server has implemented `POST /v1/responses` natively since 3.4, so current
  Codex versions connect directly with `wire_api = "responses"` and no proxy.
- **Model residency.** `--lazy-load` defers the model load to the first
  request instead of startup, and `--idle-unload-seconds N` releases it
  after N seconds idle (measured from when the last request finished), so a
  24 GB machine can share memory with other workloads. A manual unload is
  triggered over the API with `POST /v1/models/unload` (e.g.
  `curl -X POST http://127.0.0.1:8081/v1/models/unload`): it waits for
  in-flight requests to drain, then unloads; the next request reloads
  transparently.
- **Sampler could emit an out-of-range token id.** `logit_softcap_softmax`
  published its cross-SIMD merge results through threadgroup memory, but every
  thread wrote the defaults with no barrier before SIMD-group 0 stored the real
  values. A late default store left `final_m = -inf` and `final_inv_d = 0`, and
  the normalize loop then produced `exp(z - -inf) * 0` = NaN for the entire
  probability row. Downstream, the top-k reduction found no finite mass, every
  slot collapsed to the UINT_MAX sentinel, and the draw returned an
  out-of-range id — a garbage token in production, and an intermittent test
  failure under GPU load. One thread now writes the defaults. The sampler also
  clamps its fallback index, so a massless row can no longer escape as an id.
- **Stale install receipts name their fix.** An installed model's
  `verified-install.json` is bound to the absolute path it was installed to, so
  moving or renaming a model directory makes it fail to load. The error now
  names both paths and the `NVMAIRepack --verify-install` command that
  re-issues the receipt in place (re-hashes the payload, no re-download).
- **Production gates.** `tools/lint.sh` enforces two rules CI now runs: no
  `as!` / `try!` under `sources/` without an audited `lint:allow-force
  <reason>`, and no new function over 120 lines (a ratchet over
  `tools/func-length-baseline.txt`, which also fails on exemptions left behind
  after a function is fixed). A ThreadSanitizer job runs the suite in parallel
  with the main one. `tools/golden-baseline.sh` captures and checks
  deterministic greedy generation per quantization — the only check that
  exercises real inference.
- **Tooling and docs.** `benchmark/combos.sh` derives the checkout from its
  own location instead of a hardcoded path (`NVMAI=<path>` still overrides);
  request bodies decode with one copy instead of two; `benchmark/nvmai_m5_sweep.py`
  computes `--max-context` from the prompt instead of relying on the CLI's
  4096 default (its own `--prompt-tokens 8192` default previously failed
  outright), keeps failed runs attributable, and writes to the git-ignored
  `benchmark/benchmark-results/`.
- 680 tests / 121 suites pass; release build is warning-free.

## 3.5 (2026-08-13)

Production-readiness release: full-codebase audit fixes, the complete
test-suite green-up, and benchmark tooling.

- **Tool-call loop.** Responses API streaming announces every tool call
  (previously only the first) with unique item IDs and matching
  `function_call_arguments.done` / `output_item.done` events; `function_call`
  input items require a `call_id`; `store: true` is rejected as unsupported.
- **Decode-service IPC.** The Mac app's response router uses per-request
  signaling (fixing a lost-update race and a shared-semaphore wakeup hazard)
  and only sends a cancel when the consumer actually cancels.
- **Defaults aligned.** Chat-completions temperature default `0.6 -> 0.2` and
  `top_k` default `20 -> 64`, matching the documented/app defaults; the
  launchers' `nothink` choice now actually disables reasoning.
- **Robustness.** Prompt-cache snapshot ceiling corrected to 4 GiB; the
  CLI-strip heuristic drops empty assistant turns and matches reminder tags
  case-insensitively; installer manifest/receipt writes are fsync-durable and
  verified against the format's 16 KB alignment contract; expert-pread
  bookkeeping uses a single lock; shader NaN guards in softmax and decode
  attention; dead code removed.
- **Test suite green.** All 658 tests / 120 suites pass. The fixes that got
  there: `ServerCoordinator` admits up to `queueLimit` (a second request was
  rejected instead of queued); the HTTP handler cancels an active generation
  on a client I/O error so a mid-stream disconnect stops promptly; the
  trusted-receipt policy is strict (a missing/invalid receipt is a hard
  error); the detokenizer recognizes ByteLevel byte tokens and holds back a
  trailing incomplete UTF-8 sequence so multi-byte codepoints never emit
  `U+FFFD`; `PromptSubmissionPolicy` defers to the editor for `.return`
  newline mode.
- **Tooling.** `benchmark/combos.sh` kills only servers on its own ports,
  records failed runs explicitly, no longer edits the user's global OpenCode
  config, and gains a `LIMIT=N` env var to run only the first N
  fastest-first combos; `tools/responses_bridge.py` announces output items
  before streaming and maps `max_output_tokens: 0` to "no cap"; the launcher
  unsets `NVMAI_CONCISE_MODE` for the default mode.

## 3.4 (2026-08-13)

- **No artificial output-token cap.** When a client omits
  `max_output_tokens` / `max_tokens` / `max_completion_tokens` (Codex and
  OpenCode always omit them), generation defaults to the session's context
  window instead of the old 2,048/4,096 defaults — the model replies until
  it is done, bounded only by the available context. Client-sent caps are
  still honored and validated against the context window.
- **Two launchers** replace the per-quantization `launch_*.sh` scripts and
  `tools/nvmai-cli.sh`: `tools/server_launcher.sh` starts the server only
  (foreground, Ctrl-C to stop) and prints the OpenAI API setup (base URL,
  API key, model IDs) once the server is up; `tools/cli_launcher.sh` starts
  any of Codex / Qwen Code / OpenCode. Both ask the same five questions
  (CLI, model, quantization, mode, reasoning) and accept the same
  positional arguments.
- **Reasoning mode** (`NVMAI_THINKING_MODE=1`): the chat template switches
  from `enable_thinking=false` to the thinking branch, so replies are
  preceded by an explicit `<think>` reasoning pass. Off by default (direct,
  fast answers). The flag is read at tokenizer load and stored nowhere on
  the tokenizer, so the struct layout is unchanged. Both launchers add a
  reasoning choice (off/on) and a positional `nothink|think` argument. See
  [Runtime Controls](Runtime-Controls).
- **72-combo coding-CLI benchmark harness** (`benchmark/combos.sh`): runs
  the 3 CLIs x 2 models (`full`/`-fast`) x 3 quantizations x 2 modes x 2
  reasoning combinations, ordered fastest-first and resumable; quality is
  scored per the rubric in `benchmark/quality_rubric.md`.

## 3.3 (2026-08-11)

**Answers in seconds, not minutes.** NVMAI 3.3 introduces a **10x-65x
reduction in response time** for coding CLIs — Codex, Qwen Code, and
OpenCode — with the new `<model>-fast` model alias. Same model, same weights,
same answers: the CLIs' agent boilerplate (system prompt, tools, in-message
`<system-reminder>` scaffolding) is stripped before prefill, so a question
that took minutes now answers in seconds.

The Paris test ("What is the capital of France?", 4-bit wall clock):

| CLI | Base model | `-fast` alias | Speed-up |
| --- | ---: | ---: | --- |
| Codex | ~250 s | 24.6 s | ~10x |
| OpenCode | ~218 s | 5.9 s | ~37x |
| Qwen Code | >300 s (stalled) | 4.6 s | >65x |

- Per-request opt-in via the model name (`qwen3.6-35b-a3b-fast`);
  `/v1/models` advertises both names.
- Full 3-CLI x 3-quant matrix in [Benchmarks](Benchmarks).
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
