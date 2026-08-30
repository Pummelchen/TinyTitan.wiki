# Benchmarks

NVMAI performance depends on the Mac, available memory, SSD behavior, prompt
length, generated tokens, quantization, and cache state. Treat these as measured
examples, not hardware limits.

## v4.6 continuous-generation benchmark

On 2026-08-22, a base 8-core M3 MacBook Pro with 24 GB ran Ornith 1.5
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
attention is not byte-identical to the GPU path; each arm's greedy output was
internally deterministic across its runs. It was opt-in when measured and has
since become the default (`NVMAI_PREFILL_ANE=off` opts out), falling back to
the GPU when a model has no exported sidecar.

## v4.1 continuous-generation benchmark

On 2026-08-21, the same base 8-core M3 MacBook Pro with 24 GB ran Ornith 1.5
35B-A3B using the v4.1 hit/fixup runtime with the same prompt and protocol.
This is the baseline the v4.6 table compares against:

| Quantization | Decode runs | Median decode | Median wall time | Change from v4.0 |
| --- | --- | ---: | ---: | ---: |
| 4-bit | 16.372 / 16.454 / 16.471 tok/s | **16.45 tok/s** | 34.24 s | **+7.5%** |
| 8-bit | 8.738 / 8.746 / 8.799 tok/s | **8.75 tok/s** | 63.99 s | **+5.2%** |

The settings were identical to the v4.6 run above. All six measured responses
were byte-identical to their matching v4.0 responses.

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

The 8-bit row is the strongest acceptance case — a three-repetition median
with byte-identical, complete MTP and target-only answers. The 4-bit short and
medium rows were single qualification probes, and the long MTP request
exceeded the fixed 900-second timeout and was recorded as failed rather than
replaced. No tested scenario produced a repeatable benefit on this M3, so MTP
remains opt-in and experimental. It may become worthwhile on different
hardware or longer, highly predictable output, but that is not established by
these measurements.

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
Concise off, Thinking off**, which is therefore the default. This is one
stochastic run per cell, not a quality proof or performance median; the public
and hidden checks make it a stronger default-selection signal than output rate
alone.

## Fast alias latency

The same M3 asked “What is the capital of France?” through three coding CLIs.
The `-fast` alias uses the same weights but removes the clients' agent
scaffolding before prefill.

| Client | Base 4-bit | Fast 4-bit | Fast 8-bit |
| --- | ---: | ---: | ---: |
| Codex | about 250 s | 24.6 s | 32.8 s |
| Qwen Code | over 300 s, stalled | 4.6 s | 12.8 s |
| OpenCode | about 218 s | 5.9 s | 10.2 s |

The fast alias is for direct questions. It strips tool definitions and cannot
perform an agent tool loop; use the base model for file and command work.

## Compare results correctly

- Compare only the same model, quantization, prompt, generated-token count,
  settings, cache state, and stop reason.
- Report decode separately from prefill and total wall time.
- Reject repeated, incomplete, or corrupted output.
- Record the commit, hardware, RAM, macOS, Swift version, exact command, and
  complete timing footer.

Use the [Benchmarking Guide](Benchmarking-Guide) to collect a new result.
