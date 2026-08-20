# Benchmarks

> **Why are decode rates 12-14 tok/s on the M3 24 GB?** Not a chip limit —
> a configuration limit: the 18.1 GB expert pool is SSD-streamed because it
> does not fit 24 GB of RAM, and the internal SSD's scattered-read ceiling is
> ~3.4 GB/s (saturated at 4 concurrent readers). The M3's DRAM interface
> (~100 GB/s) and NVMAI's kernels (140-150 GB/s) have headroom; the pool's
> residency does not. See [Qwen 3.6 Performance](Qwen-3.6-Performance).
>
> This page contains both current Qwen measurements and inherited TurboFieldfare
> reference data. Check the model, quantization, hardware, prompt protocol, and
> measurement definition before comparing rows. Results from different
> protocols are not interchangeable.

Each number belongs to the workload shown. Prompt length, generated length,
cache state, quantization, and hardware all change throughput, so ranges across
workloads are not run-to-run variation.

> [!NOTE]
> Six-bit rows are retained as historical measurements. Runtime and installer
> support for 6-bit was withdrawn in 3.9; current supported widths are 4-bit and
> 8-bit.

Each table states its workload and decoding settings. The runtime uses the
model installed by [Getting Started](Getting-Started).
Decode rate excludes model installation, model loading, and prompt prefill.

## NVMAI M3 24 GB coding-agent workload

These are NVMAI's current measurements on a base 8-core Apple M3 MacBook Pro
(`Mac15,3`) with 24 GB unified memory, macOS 26.6, and Swift 6.3.3. The custom
workload used ten coding conversations with an initial request and two
follow-ups: 30 requests per configuration, 4K context, temperature `0.2`,
Top-K `64`, Top-P `0.95`, and at most 128 generated tokens.

| Quant | Prompt-state cache | Decode | End-to-end output | Mean TTFT |
| --- | --- | ---: | ---: | ---: |
| 4-bit | Off | 12.41 tok/s | 7.57 tok/s | 4.59 s |
| 4-bit | On | 9.89 tok/s | 7.44 tok/s | 2.71 s |
| 6-bit | Off | 6.99 tok/s | 4.11 tok/s | 7.35 s |
| 6-bit | On | 5.66 tok/s | 4.15 tok/s | 4.60 s |
| 8-bit | Off | 5.31 tok/s | 3.35 tok/s | 9.02 s |
| 8-bit | On | 5.16 tok/s | 3.80 tok/s | 5.56 s |

Prompt-state reuse reduced follow-up computed prefill by 87-88% and follow-up
TTFT by 55-58%. It improved latency for repeated prefixes but did not increase
steady-state decode speed. The complete protocol and raw evidence are stored
in the source repository's
[benchmark-results](https://github.com/Pummelchen/NVMAI/tree/main/benchmark-results).

These rows are a realistic OpenCode/server workload, not the frozen community
CLI protocol below. Do not compare their end-to-end rate with a published
decode-only rate.

## Results at a glance

| Host and runtime | Decode rate | Reported memory |
| --- | ---: | ---: |
| Base M3, NVMAI, Qwen 4-bit | 12.41 tok/s | Workload-dependent |
| Base M3, NVMAI, Qwen 6-bit | 6.99 tok/s | Workload-dependent |
| Base M3, NVMAI, Qwen 8-bit | 5.31 tok/s | Workload-dependent |
| 8 GB M2, TurboFieldfare | 5.10-6.30 tok/s | ~1.9-2.1 GB footprint |
| 24 GB M5 Pro, TurboFieldfare | 31-35 tok/s | ~2.1 GB footprint |
| 24 GB M5 Pro, mlx-lm | 76.33-82.07 tok/s | 8.3-9.8 GB RSS; 14.7-15.3 GB GPU allocation |
| M5, TurboFieldfare, Qwen 3.6 35B-A3B | 18.8-23.1 tok/s | ~1.45 GB footprint |

## Fast-alias CLI matrix (NVMAI 3.3)

**Answers in seconds, not minutes.** The `<model>-fast` alias cuts coding-CLI
response time by **10x-65x** — same model, same weights, ~90-98% less prefill
per request.

Measured on a base 8-core Apple M3 MacBook Pro (`Mac15,3`) with 24 GB unified
memory, macOS 26.6, Swift 6.3.3, commit 14b3f35 + fast-alias change, one
quant per fresh server process, prompt-cache ON / MTP OFF / concise ON. Each
CLI was pointed at the `qwen3.6-35b-a3b-fast` alias and asked
"What is the capital of France?" once; all nine cells answered correctly.
Wall-clock seconds include the CLI's own client overhead; the Qwen Code cells
disable its post-turn auto-memory subagent
(`memory.enableManagedAutoMemory=false`), as `tools/cli_launcher.sh` configures.

| CLI | 4-bit | 6-bit | 8-bit |
| --- | ---: | ---: | ---: |
| Codex `exec` | 24.6 s | 24.7 s | 32.8 s |
| Qwen Code `-p` | 4.6 s | 6.9 s | 12.8 s |
| OpenCode `run` | 5.9 s | 8.2 s | 10.2 s |

Server-side generation for the same request: Codex 16.3 / 28.3 / 28.3 s at
prompt=1,210 tokens (its client adds startup overhead on top); Qwen Code and
OpenCode sent a 19-token prompt after the strip and generated in 2.9-11.8 s.
On 4-bit the fast alias is **~10x (Codex), ~37x (OpenCode), and >65x
(Qwen Code) faster than the base model** — the base model took ~250 s
(Codex), ~218 s (OpenCode), and >300 s (Qwen Code, stalled) for the same
question, a 90-98% wall-time reduction. See the
[fast alias](OpenAI-Compatible-Server#fast-alias) documentation for the
mechanism and its agentic-tool trade-off.

## M2 measured decode

These rows ran on a `Mac14,15` M2 MacBook Air with 8 GB of memory. No
experiment, profiler, or trace mode was active.

| Prompt / generated tokens | Prefill | TTFT | Decode | Peak RSS / footprint |
| --- | ---: | ---: | ---: | ---: |
| 6 / 32 | 7,025 ms | 7,979 ms | 6.30 tok/s | 1,304 / 1,791 MiB |
| 121 / 64 | 7,934 ms | 8,862 ms | 5.10 tok/s | 1,528 / 1,776 MiB |
| 527 / 64 | 21,736 ms | 22,649 ms | 5.90 tok/s | 1,535 / 1,886 MiB |
| 1,017 / 128 | 36,729 ms | 37,656 ms | 5.38 tok/s | 1,455 / 1,971 MiB |

Each workload ran once in a fresh process. The file cache was warm but
uncontrolled, and every row produced the same token IDs as its validation
control. These four points show the production path running under the 8 GB
rule; they do not form a confidence interval or describe sustained long
generation.

### Where the short M2 row spent its time

A separate diagnostic pass on the six-token prompt divided a 162.8 ms decode
step into four broad parts:

| Work | ms/token |
| --- | ---: |
| Expert reads | 83.1 |
| Waiting in the command-buffer pipeline | 55.6 |
| Tied output head | 14.2 |
| Other runtime work | 9.9 |

The diagnostic instrumentation disabled the normal command-buffer pipeline
and reduced throughput to 4.23 tok/s. The breakdown explains where that run
spent time; it does not describe independent speedups or a performance bound.

## M5 measured decode

These rows ran on 2026-07-20 on a 24 GB M5 Pro (`Mac17,8`) with macOS 26.5.1,
Xcode 26.6, and Swift 6.3.3. No profiler or trace mode was active.

The benchmark uses chat-framed prompts and fixed, non-repeating natural
continuations. This keeps the generated text and expert-routing workload stable
without rewarding a model repetition loop. The complete production sampling
and decode path still runs for every token.

One warmup preceded three fresh-process measurements per workload. The table
reports medians; the file cache was warm but uncontrolled. A separate
free-generation smoke reached the end of each model turn without a repetition
loop.

| Prompt / generated tokens | Prefill / TTFT | Decode | Peak RSS / footprint |
| --- | ---: | ---: | ---: |
| 61 / 256 | 5,096 / 5,668 ms | 35.17 tok/s | 1,834 / 2,126 MiB |
| 430 / 256 | 6,762 / 7,325 ms | 34.72 tok/s | 1,851 / 2,142 MiB |
| 3,015 / 256 | 23,038 / 23,610 ms | 31.01 tok/s | 1,835 / 2,126 MiB |

## Qwen 3.6 35B-A3B measured decode

These rows ran on 2026-07-31 on an M5 with 24 GB of memory, macOS 26.5, and
Swift 6.2, against the experimental
[Qwen 3.6 35B-A3B](Qwen-3.6-Performance) path. They follow the
[community benchmark protocol](Benchmarking-Guide): the three frozen
`real-generation-v1` prompts with their fixed seeds, app sampling defaults
(temperature `0.2`, Top-K `64`, Top-P `0.95`), 4K context, 16 expert-cache
slots, one discarded warmup, then one measured run per case in a fresh
process. Every measured footer reported `stop=endOfTurn`.

| Case | Prompt / generated tokens | Prefill | Decode | Peak RSS / footprint |
| --- | --- | ---: | ---: | ---: |
| short-explanation | 62 / 493 | 7.74 s | 23.05 tok/s | 1,139 / 1,447 MiB |
| medium-review | 426 / 697 | 12.71 s | 21.20 tok/s | 1,142 / 1,448 MiB |
| long-synthesis | 2,940 / 700 | 59.16 s | 18.84 tok/s | 1,093 / 1,464 MiB |

Qwen 3.6 decodes slower than Gemma 4 on the same host while using about
0.7 GB less memory. The gap is expert-streaming I/O, not compute: Qwen's
18.1 GB expert pool does not fit the page cache, and its 16 slots cover 6.2%
of a layer's 256 experts against Gemma's 12.5% of 128. The
[performance notes](Qwen-3.6-Performance) break the token down phase by
phase.

### Under an 8 GB working set

The same host was constrained by pinning 16 GB resident in a separate process,
leaving about 8 GB for the OS, page cache, and the model. All three cases were
rerun unchanged, in fresh processes, with the same seeds:

| Case | Decode, 24 GB | Decode, ~8 GB | Footprint, 24 GB | Footprint, ~8 GB | Output |
| --- | ---: | ---: | ---: | ---: | --- |
| short-explanation | 23.05 tok/s | 22.95 tok/s | 1,447 MiB | 1,464 MiB | byte-identical |
| medium-review | 21.20 tok/s | 21.35 tok/s | 1,448 MiB | 1,448 MiB | byte-identical |
| long-synthesis | 18.84 tok/s | 18.62 tok/s | 1,464 MiB | 1,388 MiB | byte-identical |

Every case still reported `stop=endOfTurn`, and each generated file matched its
unconstrained counterpart byte for byte. Throughput and footprint are unchanged
within run-to-run noise, because the 18.1 GB expert pool does not fit the page
cache on either configuration — decode is already streaming from SSD, so
shrinking available memory does not change what the runtime reads.

This is emulated pressure on M5 hardware, not a measurement on a physical 8 GB
Mac; a real 8 GB machine has a slower SSD and GPU and should be expected to
decode more slowly, as the M2 rows above show for Gemma 4.

## Same-host MLX comparison

The same M5 Pro ran MLX 0.32.0 and mlx-lm 0.31.3 against the same checkpoint,
prompt-token IDs, and generated-token counts. MLX measured 82.07, 80.25, and
76.33 tok/s for the 121-, 527-, and 1,017-token prompts.

Treat this as throughput context, not a complete engine comparison:

- The engines ran in separate blocks rather than a balanced, interleaved order.
- Their first-token clocks started at different points, so TTFT is not comparable.
- Generated IDs matched for the shortest prompt but diverged for the two longer prompts.
- TurboFieldfare recorded a 1.89-2.09 GiB physical footprint. MLX reported
  14.66-15.31 GB of peak GPU allocation and 8.27-9.79 GB of peak process RSS.
  Those counters measure different things and should not be compared as a
  direct memory ratio.

The MLX process required the larger host and is not an 8 GB TurboFieldfare
deployment path.

## Reproduce and contribute a result

The [community benchmark guide](Benchmarking-Guide) uses short, medium,
and long chat-framed prompts with fixed seeds. It requires coherent output and
a normal end of turn, so a repetition loop cannot become a published speed
result. The public CLI's timing footer reports decode-only throughput without a
separate research harness.

Community runs generate their own output, while the reference table uses fixed
non-repeating continuations for token-for-token stability. Compare community
submissions only when their prompt and generated token counts match.

A current checkout may not reproduce a historical number after the runtime,
compiler, or operating system changes. Report the commit and all three rows
rather than presenting one run as a general hardware result.

Read [System design](System-Design) for the runtime and resource split,
[Experiments](Optimization-Journey) for the main wins and failures, and the
measurement lessons
for the rules used to evaluate performance changes.
