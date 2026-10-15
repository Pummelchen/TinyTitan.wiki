<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# Benchmarks

TinyTitan performance depends on the Mac, available memory, SSD behaviour, prompt
length, generated tokens, quantization and cache state. Treat everything here as
**measured examples, not hardware limits** — and measure your own machine with
the [Benchmarking Guide](Benchmarking-Guide), because numbers do not transfer
between Macs.

Every figure below was measured on a base 8-core **M3 MacBook Pro with 24 GB**,
at shipped defaults, with one discarded warm-up and fresh processes per run.
The engine keeps changing, so a number here is a starting point, not a promise.

## Decode at shipped defaults

512 tokens of continuous plain English, temperature `0.6`, Top-P `0.95`,
Top-K `20`, native 262K context, multi-prefix prompt cache, 8-bit KV, MTP off:

| Model | Quantization | Median decode |
| --- | --- | ---: |
| Qwen 3.6 35B-A3B | 4-bit | **23.28 tok/s** |
| Ornith 1.5 35B-A3B | 4-bit | **22.65 tok/s** |
| Qwen 3.6 35B-A3B | 8-bit | **12.72 tok/s** |
| Ornith 1.5 35B-A3B | 8-bit | **11.89 tok/s** |
| Qwen3.8-Flash-Next 125B-A6B | 4-bit | **6.82 tok/s** |

**Batch note (2026-10-15).** These five rows come from the v4.7 engine, added on
2026-08-30, and nothing has re-measured them since. Read them against the peak
paragraph below and they contradict each other: four of the five medians above are
*higher* than the peak quoted there for the same model and width, and a median at
shipped defaults cannot exceed a peak taken across every setting. The 125B row is
the clearest case, and the one with current evidence: its `6.82 tok/s` sits above
the `5.5` this page reports as that model's peak and above the README's `5.46` — a
row added six days *after* this table — and measurements on this machine today reach
4.08–5.07 tok/s at the same 96-slot default (greedy 384-token CLI arms, in
`docs/qwen38-decode-12gb-measurements.md` §5r in the repository). Because that
protocol is not the one printed above this table, those figures have not been pasted
into it. The table's own instrument has now been run on the current build — v5.20 at the
shipped 96-slot default, five runs, median **5.713 tok/s** — but the desktop held the GPU
at 50–65% for the whole batch, so it is recorded in
`docs/qwen38-decode-12gb-measurements.md` §5t in the repository and is *not* pasted here
either: a contended median is not a benchmark level, and all five of those runs produced
byte-identical text while their rate rose 12% across the batch.
[TT-049](Project-Tracker) stays open for the same command on a GPU under 15%.

Peak decode per model, across the settings people actually use (from the README's
matrix): a dense 2B reaches ~54 tok/s on the GPU and ~15 tok/s on the CPU; a 4B
~26/~8; a 9B ~15/~4; the 35B-A3B families 17–22 tok/s at 4-bit and 7–12 at
8-bit; the 125B 5.5 at 4-bit and 2.1 at 8-bit.

Expect **less than a third of a second per generated token** for the 35B 4-bit
models and **more for 8-bit**, because 8-bit stores and reads more expert data
per token. Prefill is a separate cost: the first token waits for the whole prompt
to be processed.

## Prefill on the Neural Engine

`TINYTITAN_PREFILL_ANE=on` (the default) runs full-attention prefill blocks on
the Neural Engine. On a 6,103-token prompt, greedy:

| Path | Prefill | Decode after prefill |
| --- | ---: | ---: |
| GPU | 132.90 s | 8.70 tok/s |
| Neural Engine | **57.52 s** | 8.68 tok/s |

That is **2.31× on a 6,103-token prompt** with decode unchanged. The per-model
matrix at a shorter ~4,300-token prompt reports **1.13–1.68×**, because a prompt
just over one 4,096-token chunk is what the ANE path is built for. Short prompts
never reach it and are unaffected.

Steady state, on an 11,948-token prompt with three ANE chunks: prefill 622.5 s →
**187.7 s**, and steady-state decode 7.21 → **7.26 tok/s**. The ANE path costs
nothing measurable in decode. Two caveats: the first ANE prefill in a process
pays a compile warm-up of roughly 2×, and the ANE's fp16 attention is not
byte-identical to the GPU path, so a prompt long enough to reach it can decode to
different — equally valid — greedy text.

## MTP (experimental, off by default)

Native speculative decoding did not pay on this M3. With Ornith 1.5, greedy
decoding and a 4-bit draft head:

| Scenario | Target only | With MTP | Result |
| --- | ---: | ---: | ---: |
| 8-bit, predictable 53-token function | 6.416 tok/s | 6.288 tok/s | −2.0% |
| 4-bit, short code | 8.425 tok/s | 6.616 tok/s | −21.5% |
| 4-bit, medium code | 10.326 tok/s | 7.480 tok/s | −27.6% |

No tested scenario produced a repeatable benefit, which is why MTP is off by
default. It also requires greedy decoding and native RoPE, and it cannot be
combined with YaRN or prompt-cache reuse.

## Which settings to use for coding and tooling

Eight fresh-server cells across Ornith 4-bit/8-bit, concise off/on and thinking
off/on, each repairing and running independent Swift, Python, TensorFlow and
PyTorch programs:

| Weights | Concise | Thinking | Hidden result | Wall time |
| ---: | :---: | :---: | :---: | ---: |
| 8-bit | Off | Off | **Pass** | **13m 37s** |
| 8-bit | Off | On | Pass | 29m 25s |
| 8-bit | On | Off | Pass | 18m 27s |
| 8-bit | On | On | Pass | 23m 22s |
| 4-bit | Off | Off | Pass | 14m 17s |
| 4-bit | Off | On | Fail | 17m 46s |
| 4-bit | On | Off | Fail | 11m 02s |
| 4-bit | On | On | Fail | 13m 13s |

Five of eight cells passed every hidden check, and all three failures were 4-bit
attention failures. The fastest correct configuration was **8-bit, standard
answers, Thinking off**, which is why those are the defaults. This is one run
per cell, not a quality proof.

## The fast alias

Through three coding CLIs, asked "What is the capital of France?":

| Client | Base 4-bit | Fast 4-bit | Fast 8-bit |
| --- | ---: | ---: | ---: |
| Codex | about 250 s | 24.6 s | 32.8 s |
| Qwen Code | over 300 s, stalled | 4.6 s | 12.8 s |
| OpenCode | about 218 s | 5.9 s | 10.2 s |

The `-fast` alias uses the same weights but removes the client's agent
scaffolding before prefill, so a direct question is answered much sooner. It
strips tool definitions and cannot perform a tool loop — use the base model for
file and command work.

## Compare results correctly

- Compare only the same model, quantization, prompt, generated-token count,
  settings, cache state and stop reason.
- Report decode separately from prefill and total wall time.
- Reject repeated, incomplete or corrupted output.
- Record the commit, hardware, RAM, macOS, Swift version, the exact command and
  the whole timing footer.
- Where a difference approaches the run-to-run spread, take more runs before
  believing it.

## Where the raw numbers live

The measurements behind these tables, including per-model matrices with every
reply quoted, are in the repository under `benchmark/benchmark-results/`
(for example `capital-of-paris-20260911T1935/` for the one-prompt-every-model
run) and `benchmark/ane-prefill/` for the Neural Engine sweeps. Use the
[Benchmarking Guide](Benchmarking-Guide) to produce your own.
