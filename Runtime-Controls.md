# Runtime controls

The Mac app exposes generation and runtime controls in its fixed right
settings pane. FP16 is the fixed KV format. Generation settings apply to the
next request; load-time settings require a reload.

## Generation controls

The Mac app and CLI expose these generation controls:

| Control | Mac values | CLI flag | Default | Effect |
| --- | --- | --- | --- | --- |
| Maximum response | Automatic | `--max-new` | App: remaining context; CLI: 1,024 tokens | The app can use the context space left after formatting the prompt. The CLI uses its explicit or default `--max-new` limit. |
| Maximum context | 4K, 8K, 16K, 32K, 64K, 128K, 256K | `--max-context` | 4K | Sets prompt plus response capacity, up to 262,144 tokens. The app shows the Qwen FP16 KV-memory delta. |
| Temperature | 0...2 in 0.05 steps | `--temperature` | 0.2 | `0` is greedy; positive values sample. |
| Top-K | Off or 1...256 | `--top-k` | 64 | Keeps at most K candidates. CLI `0` turns it off. |
| Top-P | Off or 0.01...1 | `--top-p` | 0.95 | Applies nucleus truncation before Top-K and is effective only while Top-K is enabled. |

With positive temperature, a CLI Top-P below `1` requires Top-K between `1`
and `256`. To disable both truncation controls, pass `--top-k 0 --top-p 1`.
Generation controls apply to the next request and do not require a model
reload. They are interactive product settings, not the fixed community
benchmark protocol.

The 256K choice is a ceiling rather than an up-front reservation. FP16 KV
storage starts at 8,192 tokens and doubles as the request grows, so selecting
the maximum no longer penalizes short requests. Long contexts can still consume
several GiB; check memory pressure before using them repeatedly.

## Runtime settings

| Control | Values | CLI flag | Production default | Effect |
| --- | --- | --- | --- | --- |
| Expert-cache RAM | Positive byte size such as `8G`, `2G`, `512M` | Server `--ram-budget` | 8 GiB | Derives the slot count from the installed model's expert stride: 128 slots for 4-bit and 64 for 8-bit at the default budget. |
| Expert-cache slots | 8, 16, 24, 32, 64, 96, 128 | `--expert-cache-slots` (CLI and server) | CLI/app: 64; server: derived from RAM budget | Explicit slot counts override the server RAM budget. More slots retain more experts but consume more memory. |
| Expert I/O policy | Bounded or page-cache-backed | `NVMAI_BOUNDED_IO=0` restores page-cache mode | Bounded | Bounded reads bypass the OS page cache, making the slot budget the real process footprint. |
| Prompt prefill | On, off | — | On | On processes known prompt tokens through the chunked prefill path. Off disables that path. |
| Prefill chunk | 32, 64, 128, 256, 512, 1024, 2048, 4096 | `--prefill-chunk` | 4096 (Qwen default) | Larger chunks reduce repeated routed-expert file sweeps and per-chunk route readbacks for long prompts at the cost of temporary GPU memory. The CLI also accepts `auto`, which chooses the smallest supported chunk covering the prompt. |
| RDADVISE | Off, Default, Bounded, Adaptive | `--rdadvise` | Default | Applies F_RDADVISE read-ahead over the routed-expert ranges. Measured on the 4-bit M3 it is about 10% faster than Off (the 18 GB expert pool does not fit the page cache); an M5/8-bit measurement found it neutral, so the effect is host-dependent. |

The CLI applies these settings when it loads the model, so each run uses the
values passed on its command line. Setting `TURBO_FIELDFARE_PHASES=1` makes the
CLI print the decode phase split (`cb1`, expert I/O await, `cb2`, and GPU
waits) and the prefill phase split (route readback, expert fetch and tiles,
tail) after the timing footer; it is a diagnostic and does not change
behavior.

Changing context length, expert-cache slots, or RDADVISE requires a reload.
Some sampling changes also require a reload because greedy and sampled
generation use different output-head paths. Prompt-prefill settings apply to
each request and do not require a reload. Use larger prefill chunks only after
checking memory pressure on the target Mac.

## Run an experiment

1. Start from 4K context, 32 expert-cache slots, prefill on, and the default RDADVISE policy.
2. Keep the prompt and generation controls fixed.
3. Record a baseline after a warmup.
4. Change one runtime control and reload the model.
5. Compare prompt prefill, request TTFT, decode rate, peak memory, and I/O per
   token over repeated runs.
6. Restore the production defaults when the experiment ends.

Use the [community benchmark protocol](Benchmarking-Guide) for a standard
production result. A run with changed runtime controls is experimental and must
name the changed setting.

### Prefill chunk tuning

Chunk size changes prompt prefill time and therefore TTFT. Two measurements
on the base 8-core M3 with 24 GB RAM are on record; they point in opposite
directions, so treat chunk size as workload-dependent:

- A single-run 8-bit comparison on the frozen 2,940-token long-synthesis
  prompt found 1,024 fastest (92.69 s) against 2,048 (127.18 s) and 4,096
  (98.52 s), with 4,096 using the most memory (3.49 GB).
- A 4-bit measurement (August 2026) on a 1,280-token prompt found larger
  chunks monotonically faster: 128 (43.3 s), 256 (23.0 s), 512 (19.8 s),
  1,024 (16.7 s), and a single 2,048/4,096 chunk (13.6 s) - about 3.2x
  faster than 128-token chunks. The same 1,280-token comparison confirmed
  the direction on the now-withdrawn 6-bit build (28.9 s at 1,024 vs 25.8 s at
  2,048/4,096) and 8-bit (26.7 s vs 20.3 s, about 24% faster), resolving an earlier single-run
  8-bit outlier that suggested 1,024. Larger chunks amortize the per-chunk
  route readbacks and fetch each distinct expert once per layer instead of
  re-fetching across chunks.

Short prompts (up to the chunk size) are a single chunk either way, so the
default matters only for longer prompts. The Qwen default is 4,096; reduce it
if a workload-specific benchmark on the target hardware shows a smaller chunk
wins, and check memory pressure when raising the chunk size.

## Read the results

- **Decode rate** measures generated tokens per second after prompt prefill.
- **Request TTFT** includes prompt prefill and the wait for the first generated
  token.
- **Peak memory** in Last run is the highest decode-service memory observed
  during the request. The HUD shows the service's current memory instead of the
  much smaller foreground UI process.
- **I/O / token** reports routed-expert read time per generated token.
- **Advanced** shows decode duration and per-token cb1, cb2, and output-head
  time. When RDADVISE runs, it also shows time, calls, data, and skipped advice.

During chunked prefill, the phase label reports exact progress, for example
`Prefill (128/514)`. Errors and unsupported configurations appear only when
they occur. RDADVISE is on by default (policy `default`) because it measured about
10% faster than off on the 4-bit M3; a measured result is a data point,
not a performance ceiling.


## Concise mode

Concise mode injects a per-quantization terse system prompt that strips
preamble, filler, restated questions, and closing codas such as "let me know
if you have questions"; answers lead with the answer. A system prompt you
send yourself is kept, with the concise prompt appended after it. Measured
on M3 24 GB (temp 0, 8 chat questions) it cuts answer tokens 55-61% with no
measurable correctness loss on the sampled questions. The same standard
prompt ships for every quantization for consistent behavior; an experimental
strengthened variant measured 759 tokens (-79%) on 8-bit but was judged too
aggressive to ship. Decode rate is unchanged — tok/s is bound by memory
bandwidth, not the prompt — so concise saves answer *length* and the
time-to-answer shrinks with it (roughly doubling the wall-clock work per
answer on the measured set). See the [FAQ](FAQ) for the bandwidth reasoning.

Terseness can clip nuance on complex answers (the sampled 4-bit prompt
occasionally dropped actionable detail). If an answer seems too clipped,
switch back to default mode.

| Surface | Control |
| --- | --- |
| Mac app | Concise-mode toggle in settings (next request) |
| CLI | `--concise` |
| Server | `NVMAI_CONCISE_MODE=1` |
| Launcher | `default` or `concise` (4th positional arg or menu choice) |

## Reasoning mode

By default NVMAI generates with thinking **off**: the chat template renders
the non-reasoning branch (`enable_thinking=false`), so answers are direct and
fast. Setting `NVMAI_THINKING_MODE=1` switches the generation suffix and tool
template to the thinking branch — the prompt opens a `<think>` block the
model must fill, so replies are preceded by an explicit reasoning pass. The
flag is read once at tokenizer load; off by default.

| Surface | Control |
| --- | --- |
| Mac app | not exposed (server flag only) |
| CLI | `NVMAI_THINKING_MODE=1` (or `--thinking`, not a CLI flag) |
| Server | `NVMAI_THINKING_MODE=1` |
| Launcher | `tools/cli_launcher.sh ... think` (5th positional arg or menu choice) |

Cost: thinking ON adds wall time and answer tokens proportional to the
reasoning depth — leave it off for fast, lean answers and enable it when you
want the model to show its work on hard questions. The flag is stateless on
the tokenizer (no stored property), so it does not change the struct layout.

## Server environment knobs

These env-gated knobs affect the OpenAI-compatible server process. They are
diagnostics or measurement hooks; none change the production defaults.

| Variable | Default | Effect |
| --- | --- | --- |
| `NVMAI_THINKING_MODE` | off | Reasoning mode: the chat template opens a `<think>` block the model must fill before answering (`1`/`on`/`true`/`yes`). Read at tokenizer load; off by default. |
| `NVMAI_PARALLEL_IO` | `1` (parallel) | Expert-cache miss fills run concurrently across the idle CPU cores (`0` restores the serial fills). The decode fetch is single-flight, so the fills are safe to parallelize; measured +28% decode on the 4-bit M3 (9.98 -> 12.80 tok/s on 512-token generations). The prefill uses a separate tile fetch and is unaffected. |
| `NVMAI_RUNNER_STATS` | off | Logs a per-request stage split in the server footer: cb1 / IO / cb2 / head / rdadvise milliseconds per token. |
| `NVMAI_KERNEL_STATS` | off | Logs each decode command buffer's GPU span by role (attention block, softmax, tail+router, head, MoE, embed) plus the GPU share of decode wall, using MTLCommandBuffer gpuStartTime/gpuEndTime. |
