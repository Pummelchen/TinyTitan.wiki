# Benchmarks

NVMAI performance depends on the Mac, available memory, SSD behavior, prompt
length, generated tokens, quantization, and cache state. Treat these as measured
examples, not hardware limits.

> [!NOTE]
> Six-bit rows are historical. Support was withdrawn in 3.9; current releases
> install and load 4-bit or 8-bit models.

## v4.6 continuous-generation benchmark

On 2026-08-22, the same base 8-core M3 MacBook Pro with 24 GB ran Ornith 1.5
35B-A3B using the v4.6 runtime (tiled Top-K sampling; decode scheduling
unchanged from v4.1). The fixed prompt requested continuous plain English
about an ordinary day in a small town. Each quantization used one discarded
warmup and three measured fresh processes, generating 512 tokens per run:

| Quantization | Decode runs | Median decode | Median wall time | Change from v4.1 |
| --- | --- | ---: | ---: | ---: |
| 4-bit | 22.415 / 22.530 / 22.543 tok/s | **22.53 tok/s** | 25.59 s | **+37.0%** |
| 8-bit | 9.373 / 9.399 / 9.506 tok/s | **9.40 tok/s** | 59.48 s | **+7.4%** |

The settings match the v4.1 protocol: temperature `0.6`, Top-P `0.95`,
Top-K `20`, presence penalty `0.0`, native 262K context, multi-prefix prompt
cache on, 8-bit KV, an 8 GiB expert-cache budget, MTP off, Concise off,
Thinking off, and the base model alias. The gain over v4.1 is the sampler
path; sampled output at a fixed seed is unchanged token-for-token, and
`NVMAI_SAMPLER_PATH=generic` reproduces the old speed for comparison.

### v4.6 experimental ANE prefill

With the opt-in sidecar (`NVMAI_PREFILL_ANE=on`, exported once per model with
`tools/export_ane_prefill.py`), an interleaved gpu/ane/ane/gpu A/B on a
6,103-token prompt, greedy, prompt cache off, fresh server per run:

| Path | Prefill median | Runs | Decode after prefill |
| --- | ---: | --- | ---: |
| GPU | 132.90 s | 132.85 / 132.95 | 8.70 tok/s |
| ANE | **57.52 s** | 57.58 / 57.46 | 8.68 tok/s |

Prefill improved **2.31x** with decode unchanged. The ANE path's fp16
attention is not byte-identical to the GPU path, so it stays off by default;
each arm's greedy output was internally deterministic across its runs.

## v4.1 continuous-generation benchmark

On 2026-08-21, a base 8-core M3 MacBook Pro with 24 GB ran Ornith 1.5
35B-A3B using the v4.1 hit/fixup runtime. The fixed prompt requested continuous
plain English about an ordinary day in a small town. Each quantization used one
discarded warmup and three measured fresh processes, generating 512 tokens per
run:

| Quantization | Decode runs | Median decode | Median wall time | Change from v4.0 |
| --- | --- | ---: | ---: | ---: |
| 4-bit | 16.372 / 16.454 / 16.471 tok/s | **16.45 tok/s** | 34.24 s | **+7.5%** |
| 8-bit | 8.738 / 8.746 / 8.799 tok/s | **8.75 tok/s** | 63.99 s | **+5.2%** |

The settings were temperature `0.6`, Top-P `0.95`, Top-K `20`, presence
penalty `0.0`, native 262K context, multi-prefix prompt cache on, 8-bit KV,
an 8 GiB expert-cache budget, MTP off, Concise off, Thinking off, and the base
model alias. All six measured responses were byte-identical to their matching
v4.0 responses. These rates are workload measurements, not performance limits.

## Ornith 1.5 prompt-length benchmark

On 2026-08-20, the base 8-core M3 MacBook Pro with 24 GB ran Ornith
1.5-35B-A3B at source commit
[`dc00b62`](https://github.com/Pummelchen/NVMAI/commit/dc00b6280f0916e5ea06b90b32410aa3bf2fd443),
macOS 26.6.2, and Swift 6.3.3. Each case used one discarded warmup followed by
three measured fresh processes. The table reports medians:

| Quantization | Prompt | Prompt / generated tokens | Prefill | Decode | Wall time |
| --- | --- | ---: | ---: | ---: | ---: |
| 4-bit | Short | 26 / 97 | 2.30 s | 7.15 tok/s | 17.81 s |
| 4-bit | Medium | 907 / 331 | 12.20 s | 6.62 tok/s | 64.07 s |
| 4-bit | Long | 2,397 / 363 | 32.98 s | 5.69 tok/s | 98.72 s |
| 8-bit | Short | 26 / 85 | 5.98 s | 4.09 tok/s | 29.32 s |
| 8-bit | Medium | 907 / 297 | 18.71 s | 4.22 tok/s | 91.66 s |
| 8-bit | Long | 2,397 / 314 | 44.96 s | 3.84 tok/s | 129.65 s |

All 18 measured processes exited `0`, stopped at `endOfTurn`, and produced an
identical output within each quantization/prompt case. Different generated
token counts between 4-bit and 8-bit reflect their different deterministic
token paths.

The shared settings were a 4K context, greedy decoding, seed `1234`, up to 512
generated tokens, the default 64 expert-cache slots, and RDADVISE off. The
short prompt asked for a mutex explanation. The medium prompt supplied the
complete README and requested an 80-word project summary. The long prompt
supplied the complete README and `AGENTS.md` and requested an 80-word summary
of expert streaming, safety constraints, and the install/run workflow. The
source documents are fixed by the linked commit.

```bash
.build/release/NVMAICLI \
  --model models/ornith-1.5_35B_A3B_<4Bit-or-8Bit> \
  --prompt "<fixed prompt>" \
  --max-new 512 --max-context 4096 --temperature 0 --seed 1234
```

<details>
<summary>Measured timing footers</summary>

```text
4-bit short
[stop=endOfTurn prefill=26tok/2.31s new=97tok decode=13.56s tok/s=7.153]
[stop=endOfTurn prefill=26tok/2.30s new=97tok decode=13.21s tok/s=7.342]
[stop=endOfTurn prefill=26tok/2.27s new=97tok decode=14.09s tok/s=6.886]

4-bit medium
[stop=endOfTurn prefill=907tok/12.12s new=331tok decode=49.98s tok/s=6.623]
[stop=endOfTurn prefill=907tok/12.20s new=331tok decode=51.76s tok/s=6.395]
[stop=endOfTurn prefill=907tok/12.27s new=331tok decode=49.78s tok/s=6.649]

4-bit long
[stop=endOfTurn prefill=2397tok/32.98s new=363tok decode=58.20s tok/s=6.237]
[stop=endOfTurn prefill=2397tok/32.92s new=363tok decode=63.83s tok/s=5.687]
[stop=endOfTurn prefill=2397tok/33.01s new=363tok decode=67.03s tok/s=5.415]

8-bit short
[stop=endOfTurn prefill=26tok/5.98s new=85tok decode=20.77s tok/s=4.093]
[stop=endOfTurn prefill=26tok/6.32s new=85tok decode=20.33s tok/s=4.182]
[stop=endOfTurn prefill=26tok/5.84s new=85tok decode=22.55s tok/s=3.769]

8-bit medium
[stop=endOfTurn prefill=907tok/18.62s new=297tok decode=77.74s tok/s=3.820]
[stop=endOfTurn prefill=907tok/18.71s new=297tok decode=70.32s tok/s=4.223]
[stop=endOfTurn prefill=907tok/18.71s new=297tok decode=67.88s tok/s=4.375]

8-bit long
[stop=endOfTurn prefill=2397tok/44.96s new=314tok decode=80.60s tok/s=3.896]
[stop=endOfTurn prefill=2397tok/44.95s new=314tok decode=84.74s tok/s=3.706]
[stop=endOfTurn prefill=2397tok/45.17s new=314tok decode=81.82s tok/s=3.838]
```

</details>

## Ornith native MTP qualification

On 2026-08-20, the same base M3/24 GB machine qualified Ornith's official
one-layer MTP draft against commit
[`982ceb7`](https://github.com/Pummelchen/NVMAI/commit/982ceb7). Both modes used
greedy decoding, prompt cache off, native RoPE, 8-bit KV, a 4-bit MTP sidecar,
and the same bounded SSD expert path. Higher is better:

| Target | Scenario | Target only | Native MTP | Acceptance | Result |
| --- | --- | ---: | ---: | ---: | ---: |
| 4-bit | Short Fibonacci code | 8.425 tok/s | 6.616 tok/s | 67.1% | -21.5% |
| 4-bit | Medium `AsyncLRU` code | 10.326 tok/s | 7.480 tok/s | 65.2% | -27.6% |
| 4-bit | 16,314-token code review | 5.679 tok/s | no response by 900 s | n/a | failed |
| 8-bit | Predictable 53-token function | 6.416 tok/s | 6.288 tok/s | 92.6% | -2.0% |

The 8-bit row is the strongest acceptance case: one discarded warmup followed
by three same-process repetitions. MTP emitted 1.926 tokens per target pass;
the MTP and target-only answers were byte-identical and complete. The reported
rates are medians of `6.080/6.288/6.540` with MTP and
`6.210/6.687/6.416` without it.

The 4-bit short and medium rows were qualification probes, not three-run
medians. Both modes returned context-relevant code, although the capped
medium answers were incomplete. Short prefill was 2.604 s without MTP and
2.716 s with it; medium prefill was 2.002 s and 2.546 s. The long target-only
case prefetched in 743.277 s, completed 256 capped tokens in 788.442 s, and
returned a sensible but truncated review. The matching MTP request exceeded
the fixed 900-second timeout and was recorded as failed rather than replaced.

No tested scenario produced a repeatable benefit on this M3. MTP therefore
remains opt-in and experimental. It may become worthwhile on different
hardware or longer highly predictable output, but that is not established by
these measurements.

## M3 24 GB coding workload

Base 8-core M3 MacBook Pro, macOS 26.6, Swift 6.3.3, ten coding conversations
with an initial request and two follow-ups, 4K context, temperature `0.2`,
Top-K `64`, Top-P `0.95`, and up to 128 generated tokens:

| Quantization | Prompt cache | Decode | End-to-end output | Mean TTFT |
| --- | --- | ---: | ---: | ---: |
| 4-bit | Off | 12.41 tok/s | 7.57 tok/s | 4.59 s |
| 4-bit | On | 9.89 tok/s | 7.44 tok/s | 2.71 s |
| 6-bit (legacy) | Off | 6.99 tok/s | 4.11 tok/s | 7.35 s |
| 6-bit (legacy) | On | 5.66 tok/s | 4.15 tok/s | 4.60 s |
| 8-bit | Off | 5.31 tok/s | 3.35 tok/s | 9.02 s |
| 8-bit | On | 5.16 tok/s | 3.80 tok/s | 5.56 s |

Prompt-state reuse reduced follow-up prefill and time to first token. It did not
increase steady-state decode speed.

## Ornith four-program coding/tooling matrix

On 2026-08-21, the M3/24 GB machine ran eight fresh-server cells across Ornith
4-bit/8-bit, Concise off/on, and Thinking off/on. Each cell repaired and ran
independent Swift, Python 3.14, two-layer TensorFlow LSTM, and PyTorch attention
programs. Every program received a fresh conversation with up to 25 assistant
turns; separate hidden inputs decided the chained final result.

| Weights | Concise | Thinking | Hidden result | Wall time |
| ---: | :---: | :---: | :---: | ---: |
| 4-bit | Off | Off | Pass | 14m 17s |
| 4-bit | Off | On | Fail | 17m 46s |
| 4-bit | On | Off | Fail | 11m 02s |
| 4-bit | On | On | Fail | 13m 13s |
| 8-bit | Off | Off | **Pass** | **13m 37s** |
| 8-bit | Off | On | Pass | 29m 25s |
| 8-bit | On | Off | Pass | 18m 27s |
| 8-bit | On | On | Pass | 23m 22s |

Five of eight cells passed all four hidden checks. All three failed cells were
4-bit attention failures. The fastest correct configuration was **8-bit,
Concise off, Thinking off**, which is therefore the 4.0 default. This is one
stochastic run per cell, not a quality-proof or performance median; the public
and hidden checks make it a stronger default-selection signal than output rate
alone.

## Ornith Concise Mode tool qualification

On 2026-08-21, Ornith 1.5 35B 4-bit was tested from runtime commit
[`aac2ba5`](https://github.com/Pummelchen/NVMAI/commit/aac2ba5), using the harness
committed as [`022240c`](https://github.com/Pummelchen/NVMAI/commit/022240c), on
the same M3/24 GB machine with native 262K context, multi-prefix cache
(256 MiB), an 8 GiB expert cache, 8-bit KV, MTP off, the base model alias, and
the production sampling policy. Rendered reasoning was off so Concise Mode was
the only changed variable.

The published samples came from these two commands; both returned `1` because
the strict harness treats any failed artifact or unfinished tool loop as a
failed qualification:

```bash
python3 benchmark/ornith_concise_tool_ab.py --cases swift python self_scaffold
python3 benchmark/ornith_concise_tool_ab.py --cases swift_core
```

| Case | Concise ON | Concise OFF |
| --- | --- | --- |
| Ordinary Swift parser | Passed and ended cleanly in 117 s / 6 calls | Correct file in 221 s / 12 calls, but hit the turn limit |
| Unicode Swift slugger | Failed held-out diacritic case | Failed to compile |
| Python statistics tool | Missed held-out empty-array fields | Correct file, but hit the turn limit |
| Cross-language self-scaffold | Incomplete after useful curriculum/scaffold progress | Incomplete after repeated invalid write arguments |

Across the four single-run qualification cases, Concise ON produced one
correct artifact and the only clean end-to-end completion. Concise OFF produced
two correct artifacts, but completed no workflow before the 12-turn limit. OFF
used 12,024 completion tokens and 1,906 seconds versus 7,615 tokens and 1,251
seconds for ON—about 58% more output and 52% more wall time.

This earlier 4-bit probe showed that Concise could shorten a bounded execution
loop, but its small sample did not justify a global default. The later
four-program matrix above used both weight precisions and hidden checks; 4.0
therefore defaults to Concise off. For offline self-improvement data generation,
neither mode should be treated as one reliable autonomous loop: use explicit
proposal, scaffold, solution, execution, hidden-evaluation, and reflection
stages. These remain behavioral qualification samples, not multi-run medians.

## Fast alias latency

The same M3 asked “What is the capital of France?” through three coding CLIs.
The `-fast` alias uses the same weights but removes the clients' agent
scaffolding before prefill.

| Client | Base 4-bit | Fast 4-bit | Fast legacy 6-bit | Fast 8-bit |
| --- | ---: | ---: | ---: | ---: |
| Codex | about 250 s | 24.6 s | 24.7 s | 32.8 s |
| Qwen Code | over 300 s, stalled | 4.6 s | 6.9 s | 12.8 s |
| OpenCode | about 218 s | 5.9 s | 8.2 s | 10.2 s |

The fast alias is for direct questions. It strips tool definitions and cannot
perform an agent tool loop; use the base model for file and command work.

## M5 Qwen reference

One M5 with 24 GB, macOS 26.5, and Swift 6.2 ran the 4-bit model with 16 expert
slots, fixed seeds, a 4K context, and one warmup before each measured process:

| Prompt / generated tokens | Prefill | Decode | Peak footprint |
| --- | ---: | ---: | ---: |
| 62 / 493 | 7.74 s | 23.05 tok/s | 1,447 MiB |
| 426 / 697 | 12.71 s | 21.20 tok/s | 1,448 MiB |
| 2,940 / 700 | 59.16 s | 18.84 tok/s | 1,464 MiB |

These historical runs used the settings and I/O policy recorded at the time;
they are not a promise for current defaults.

## Compare results correctly

- Compare only the same model, quantization, prompt, generated-token count,
  settings, cache state, and stop reason.
- Report decode separately from prefill and total wall time.
- Reject repeated, incomplete, or corrupted output.
- Record the commit, hardware, RAM, macOS, Swift version, exact command, and
  complete timing footer.

Use the [Benchmarking Guide](Benchmarking-Guide) to collect a new result.
