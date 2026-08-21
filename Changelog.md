# Changelog

Compact user-facing release history. Follow the linked GitHub releases for
complete source changes and assets.

## Unreleased

No user-facing changes yet.

## 4.1 — Expert hit/fixup streaming

[Release v4.1](https://github.com/Pummelchen/NVMAI/releases/tag/v4.1)

- Decode now executes phase 1 for already-cached routed experts while missing
  experts are read from SSD, then runs a bounded fixup for those misses. Shared
  expert work remains overlapped with routing and I/O.
- Cache-slot leases prevent in-flight expert buffers from being evicted or
  overwritten. The default pread path still bypasses the macOS page cache and
  preserves the configured RAM bound.
- Added per-run hit/miss, reload, read-latency, hidden-I/O, and hit/fixup-layer
  telemetry plus a deterministic barrier-versus-hit/fixup benchmark.
- Kept the Metal expert-I/O backend experimental; production continues to use
  bounded pread because Metal I/O is not yet a complete faster replacement.
- Fixed command-buffer completion tracking found during release benchmarking.
  Golden output remained identical after the scheduling change.
- On the release M3/24 GB benchmark, median Ornith decode improved from 15.31
  to 16.45 tok/s at 4-bit and from 8.31 to 8.75 tok/s at 8-bit.

## 4.0 — Ornith and extended context

[Release v4.0](https://github.com/Pummelchen/NVMAI/releases/tag/v4.0)

- Added an eight-cell Ornith coding/tooling matrix for 4-bit and 8-bit weights,
  Concise on/off, and Thinking on/off. Four isolated Swift, Python,
  TensorFlow, and PyTorch repairs receive up to 25 turns and must pass both
  public execution and chained hidden validation.
- Exposed Ornith/Qwen thinking consistently as the models' official binary
  `off|on` switch in the server, CLI, Mac app, launchers, and benchmark profile.
  Low/Medium/High modes are not offered because the model templates define no
  effort levels or thinking-token budgets.
- Made Ornith 1.5 35B-A3B 8-bit with Concise off and Thinking off the default
  installer, Mac app, launcher, benchmark, release gate, and real-inference
  golden baseline. Qwen 3.6 and Ornith 4-bit remain explicit options.
- Added pinned, text-only Ornith 1.5 35B-A3B installers for 4-bit and 8-bit.
  Ornith reuses the existing bounded Qwen3.5-MoE runtime and SSD expert
  streaming; its tokenizer and chat template remain model-specific. Vision is
  deferred.
- Added reproducible preparation and local import of Ornith's official native
  one-layer MTP draft. It shares the matching target embedding and head while
  keeping draft experts SSD-streamed and bounded. Cross-model Qwen/Ornith
  pairings are rejected. MTP remains experimental and off by default because
  the first M3 benchmarks found no repeatable speedup.
- Standardized Mac app, CLI, Chat Completions, Responses API, decode-service,
  and benchmark defaults across Qwen and Ornith quantizations: temperature
  `0.6`, Top-P `0.95`, Top-K `20`, and presence penalty `0.0`. Nonzero presence
  penalties remain unsupported; greedy correctness and MTP measurements still
  override temperature to `0` explicitly.
- Added 16-, 8-, and 4-bit KV-cache storage with 8-bit as the default. The
  cache remains bounded and grows on demand independently of model weight
  precision.
- Added optional YaRN context scaling for 512K and 1M contexts. Native RoPE is
  still the default; YaRN defaults to 1M when enabled and currently excludes
  MTP.

## 3.9 — Streaming and memory

[Release v3.9](https://github.com/Pummelchen/NVMAI/releases/tag/v3.9)

- KV state now grows on demand, bounded expert I/O is the default, and the
  server accepts a RAM budget that derives the expert-cache size.
- Six-bit support was withdrawn; current supported installations are 4-bit and
  8-bit.

## 3.8 — Runtime measurement

[Release v3.8](https://github.com/Pummelchen/NVMAI/releases/tag/v3.8)

- Reduced transition idle time and improved decode throughput while preserving
  deterministic output.
- Added clearer GPU occupancy, routing, and runtime timing instrumentation.

## 3.7 — Correctness and release safety

[Release v3.7](https://github.com/Pummelchen/NVMAI/releases/tag/v3.7)

- Fixed sampler, moved-install, unload, and concurrency defects found in a
  production audit.
- Added lint, ThreadSanitizer, and real-inference golden-output gates.

## 3.6 — Model residency

[Release v3.6](https://github.com/Pummelchen/NVMAI/releases/tag/v3.6)

- Added lazy loading, idle unload, and manual model unload.
- Improved receipt recovery and prompt-cache consistency for fast-alias turns.

## 3.5 — Robustness

[Release v3.5](https://github.com/Pummelchen/NVMAI/releases/tag/v3.5)

- Hardened streaming tool calls, cancellation, UTF-8 detokenization, installer
  durability, and server queue behavior.
- Aligned server sampling defaults with the Mac app and CLI.

## 3.4 — Launchers and reasoning

[Release v3.4](https://github.com/Pummelchen/NVMAI/releases/tag/v3.4)

- Added the unified server and coding-CLI launchers.
- Added optional reasoning mode and removed the artificial default response cap
  when clients omit one.

## 3.3 — Fast alias

[Release v3.3](https://github.com/Pummelchen/NVMAI/releases/tag/v3.3)

- Added `qwen3.6-35b-a3b-fast` for chat-only coding-CLI requests with much less
  prompt prefill.

## 3.2 — Runtime controls

[Release v3.2](https://github.com/Pummelchen/NVMAI/releases/tag/v3.2)

- Corrected expert-cache and prefill defaults and improved API compatibility.

## 3.1 — Responses API

[Release v3.1](https://github.com/Pummelchen/NVMAI/releases/tag/v3.1)

- Added native `POST /v1/responses` support and direct Codex connectivity.

## 3.0 — Concise mode

[Release v3.0](https://github.com/Pummelchen/NVMAI/releases/tag/v3.0)

- Added per-model concise prompts and standardized model-directory names.

## 2.0 — Performance controls

[Release v2.0](https://github.com/Pummelchen/NVMAI/releases/tag/v2.0)

- Added parallel expert fills, larger expert caches, read advice, larger
  prefill chunks, and the kernel benchmark suite.

## 0.1 — Initial version

- Released Qwen 3.6 inference with the installer, CLI, Mac app, bounded expert
  streaming, and local OpenAI-compatible server.
