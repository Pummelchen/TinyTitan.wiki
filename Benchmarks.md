<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# Benchmarks

TinyTitan performance depends on the Mac, available memory, SSD behaviour, prompt
length, generated tokens, quantization and cache state. Treat everything here as
**measured examples, not hardware limits** — and measure your own machine with
the [Benchmarking Guide](Benchmarking-Guide), because numbers do not transfer
between Macs.

Every figure in the first table was measured on a base 8-core **M3 MacBook Pro
with 24 GB**, at shipped defaults, with one discarded warm-up and fresh processes
per run. The 125B section below states its own protocol, because it has no
discarded warm-up.
The engine keeps changing, so a number here is a starting point, not a promise.

## 7.0: the Ornith 1.5 35B-A3B 4-bit variant

No benchmark table was re-run for the 7.0 cut. The shipped `Ornith35B4Bit`
variant is parity-verified against 6.x by token identity (`OrnithParityTests`),
not by a speed claim. Two documented figures, both on a 24 GB M3:

- **~7.66 tok/s decode** — the server-side host measurement taken during the
  7.0 variant work (`docs/release-notes-v7.0.md`).
- **11.55 tok/s decode** — the qualification record's production benchmark
  (`registry/registry.json`, commit `87d1dad5`; 12/12 answers verified).

They are host measurements on one machine, not a re-certified table; the older
rows below stand labelled by their engine. Measure your own Mac with the
[Benchmarking Guide](Benchmarking-Guide).

### Post-7.0 performance investigation (2026-11-16)

A clean production-profile run of the published v7.0 binary (12 short prompts,
cache-warm, **12/12 answers verified**, no profiling traces) measured **19.65 tok/s**
footer decode on the 24 GB M3 — a quiet-machine host measurement, not a ceiling
(the 11.55 qualification record was taken on a busier host). A paired,
interleaved, parity-checked investigation (`benchmark/minor_wins_ab.py`,
`docs/perf-ornith-post7.md`) then found the engine **near-optimal**:

- Decode is **GPU-compute bound**, not SSD-bound — expert I/O is ~99.5–100% hidden
  by prefetch (loads 2–8 ms), and the Metal GEMV kernels already use bf16 +
  simdgroup. GPU occupancy is ~47.8%.
- The I/O knobs are **measured-optimal**: page-cache-off −15%, readahead-advice-off
  −21%, immediate-submission −27%, combined −19% vs base (0/3 rounds positive).
- Prefill chunk **2048 vs 4096 is a wash** (clean median −0.7%); 4096 stays. (A
  first run under heavy swap showed a spurious +31% — re-running with free memory
  inverted it; paired runs must respect the memory precondition.)

The only remaining headroom is the GPU-occupancy / per-layer CPU barrier, which
needs a deep restructure of the critical decode loop — scoped as future work, not
a shipped change. No parameter change was accepted (all slower or neutral).

## Dense Qwen 3.5 on both 7.0 engines (2026-11-20; family retired 2026-11-28)

*Historical record: the dense Qwen 3.5 family and its GPU/CPU engines left the
matrix with TT-142 (2026-11-28); the numbers below were measured on engines
that no longer ship.*

A same-session sample of the six dense installs on both 7.0 engines, prompt
"Write a short paragraph about the sea." (20 tokens), greedy, `max_tokens=96`,
one warm-up. **The host was busy throughout** (load average 5.79 at the end;
Chrome and WindowServer were the top CPU users), so the absolute figures are
depressed; the GPU/CPU ratios are the stable part. Treat this as a starting
point, not a published rate.

| Model | 4-bit GPU | 4-bit CPU | 8-bit GPU | 8-bit CPU |
| --- | ---: | ---: | ---: | ---: |
| Qwen 3.5 2B | **40.4** | **15.3** | **27.5** | **14.5** |
| Qwen 3.5 4B | **18.6** | **4.8** | **9.9** | **5.4** |
| Qwen 3.5 9B | **10.0** | **3.2** | **6.1** | **2.7** |

GPU/CPU ratio: 2B 2.6× / 1.9×, 4B 3.8× / 1.8×, 9B 3.1× / 2.2× (4-bit / 8-bit).
The CPU rows are the per-width `CPUEngine` variants; the GPU rows are the shared
`DenseGPU` engine. The ordering is stable; the absolute figures are not. A
quiet-host interleaved rerun is still pending, and the README table remains the
authority for quoted numbers.

### Ornith 4-bit decode vs RAM budget (2026-11-20, corrected)

Shipped Ornith 1.5 35B-A3B 4-bit install, 192-token greedy generations, three
interleaved runs per cell on a 24 GB M3. `max` means no `--ram-budget` flag.
The first version of this table measured a 32-slot variant that ignored the
budget; after the fix that passes the resolved slot count, the six cells are
distinct again.

| RAM budget | Mean tok/s | Range |
| --- | ---: | ---: |
| 8G | **16.41** | 15.08–17.31 |
| 10G | **19.02** | 17.39–20.20 |
| 12G | **20.10** | 18.78–20.81 |
| 14G | **21.33** | 21.07–21.52 |
| 16G | **20.96** | 20.62–21.60 |
| max (no flag) | **21.35** | 20.81–21.64 |

This now matches the 6.x profile (10 GiB / 128–160 slots, README 21.7 tok/s
after warm-up): the old ~7 tok/s was the 7.0 variant's 32-slot default, not a
kernel difference. The full explanation and per-run values are in
[`docs/ornith-ram-budget-decode-2026-11-20.md`](https://github.com/Pummelchen/TinyTitan/blob/main/docs/ornith-ram-budget-decode-2026-11-20.md).

## Decode at shipped defaults

512 tokens of continuous plain English, temperature `0.6`, Top-P `0.95`,
Top-K `20`, native 262K context, multi-prefix prompt cache, 8-bit KV, MTP off:

| Model | Quantization | Median decode |
| --- | --- | ---: |
| Qwen 3.6 35B-A3B | 4-bit | **23.28 tok/s** |
| Ornith 1.5 35B-A3B | 4-bit | **22.65 tok/s** |
| Qwen 3.6 35B-A3B | 8-bit | **12.72 tok/s** |
| Ornith 1.5 35B-A3B | 8-bit | **11.89 tok/s** |

**Batch note (2026-10-15, still true).** These four rows come from the v4.7
engine, added on 2026-08-30, and nothing has re-measured them since. Read against
the peak paragraph below they contradict it: all four medians are *higher* than
the peak quoted there for the same model and width — 23.28 and 22.65 against
"17–22" at 4-bit, 12.72 against "7–12" at 8-bit — and a median at shipped defaults
cannot exceed a peak taken across every setting. Re-running them needs a 35B
install this machine does not have, and no measurement may fetch one to make a
table look current, so they stand labelled by their engine.

The Qwen3.8-Flash-Next row that used to sit here — **`6.82 tok/s`**, the same
2026-08-30 batch — is **withdrawn**: it sits above the `5.5` this page quotes as
that model's peak, and a median at shipped defaults cannot exceed a peak. Nothing
measured since reproduces it, and this machine has that model installed, so it has
now been re-measured. The next section carries the real numbers.

## Qwen3.8-Flash-Next 125B-A6B, 4-bit on the current build

**Why these figures are not in the table above.** That table's own instrument is
`benchmark/tinytitan_gate0_profile.py` — 512 sampled tokens through a freshly
launched server — and it refuses to start while the GPU is above 15% busy. This
Mac has never been measured below 43% with its desktop running, and
`docs/qwen38-decode-12gb-measurements.md` §5bd found the reason: that reader's
floor *is* the desktop's own compositing, so one sample against an absolute bar is
not a statement about the host (§5s, §5t, §5bd). A clean row from that instrument
needs a preflight that measures TinyTitan's own occupancy, not a quieter evening on
this Mac.

One batch was taken with the preflight overridden: five runs, median **5.713
tok/s**, GPU at 50–65% throughout. It is deliberately *not* published as a level,
because a contended median is not a benchmark number — all five runs produced
byte-identical text while their rate rose 12% across the batch.

What does run here, and what the numbers below come from, is the CLI at greedy
decoding, one fresh process per run — the decode campaign's own control arms,
recorded in `docs/qwen38-decode-12gb-measurements.md` §5bn (2026-10-17) and §5r
(2026-10-15):

```
TINYTITAN_RUNNER_STATS=1 .build/release/TinyTitanCLI \
  --model models/qwen3.8-flash-next_125B_A6B_4Bit \
  --prompt "Write a detailed essay about the history of computing." \
  --max-new 384 --temperature 0
```

Greedy 384 tokens, not sampled 512; `TinyTitanCLI` takes neither `--ram` nor
`--expert-cache-slots`, so the shipped derivation applies and every run logs
`ram profile cache=11.88G slots=96 resident_floor=3.72G estimate=15.60G`. M3
MacBook Pro 24 GB, macOS 27.0.1, Swift 6.4, release build, mains power, one
process at a time, every run in a batch byte-identical in its output text.

| batch | runs of the shipped default | median | mean | range | sd (n−1) |
| --- | ---: | ---: | ---: | ---: | ---: |
| 2026-10-17, `main` at `b6da2d7` (v5.20 + 76) | 15 controls | **5.40 tok/s** | 5.34 | 4.85–5.57 | 4.1% |
| 2026-10-17, same binary, later in the day | 12 controls | 4.13 tok/s | 4.28 | 3.81–4.98 | 10.2% |
| 2026-10-15, `main` at `0242f65` (v5.19 + 38) | 5 runs | 4.63 tok/s | 4.64 | 4.08–5.07 | 9.1% |

None of these is a tagged release: they are `main` builds named by commit, because
that is what the measurements were taken on and a number must name its own build.

The first batch ran 16 controls and one is withdrawn: its counters say it did its
neighbours' work — same 31,293 evictions, same 22,986 reloads, same output text —
while its wall clock tripled in exactly the operations that only wait. That is
this host descheduling the thread, not a knob. Two of its three paired brackets
contain that arm, and each would have reported an effect of 41% or 45% — an
order above anything the campaign ever measured on a real lever.

**Read the three lines as one band, not as three levels.** They are one
configuration, and the 31% between the two 2026-10-17 medians is the machine, not
the engine. Two measured facts govern how to quote them. **The first run after a
model load decodes systematically slower** — a batch of three identical arms rose
4.075 → 4.406 → 4.632 (+13.7%) purely by position, and nothing in this protocol
discards a warm-up. And **qwen38 clocks are not comparable across batches**: the
same configuration measures a third apart between parts of the same day, so only
paired, interleaved arms inside one batch carry a magnitude. The 15-arm batch is
the widest clean sample and by far the tightest; the sparser batches are what this
Mac gives when it is not being held quiet for a campaign.

So the figure for this model on this machine at shipped defaults is **roughly
4–5.5 tok/s, and about 5.4 in a good batch** — which is consistent with the `5.5`
peak quoted in the paragraph below and is not consistent with the withdrawn
`6.82`. What that row implied, a token in under 150 ms, is not what this Mac does
at this size: a token costs 180–245 ms, and the tier is set by how much of the
expert cache fits, which is why the same model at 8-bit is quoted at 2.1.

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
the Neural Engine. On a 6,103-token prompt with an **Ornith 1.5 35B-A3B 4-bit**
install, greedy:

| Path | Prefill | Decode after prefill |
| --- | ---: | ---: |
| GPU | 132.90 s | 8.70 tok/s |
| Neural Engine | **57.52 s** | 8.68 tok/s |

That is **2.31× on a 6,103-token prompt** with decode unchanged. The per-model
matrix at a shorter ~4,300-token prompt reports **1.13–1.68×**, because a prompt
just over one 4,096-token chunk is what the ANE path is built for. Short prompts
never reach it and are unaffected.

Qwen3.8-Flash-Next is the exception, and the ANE does **not** pay there: both
widths were measured at ~4,333 tokens and lose to the GPU (197.5 → 273.5 s,
**0.72×** at 4-bit; 428.3 → 491.8 s, **0.87×** at 8-bit). Its GPU path already
attends to the QSA indexer's ~2,051 selected keys while the ANE graph is dense
over the full 4,096-token chunk, and its per-variant Core ML load measured
6.9–13.6 s. Ornith 35B is currently served on the GPU as well, because its
sidecar fails the identical-greedy quality gate (tracker TT-099).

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
