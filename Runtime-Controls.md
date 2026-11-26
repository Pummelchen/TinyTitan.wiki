<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# Runtime Controls

Every knob the CLI, the server and the API expose, with its default and what it
does. Start with the defaults and change one setting at a time; a load-time
control needs the model reloaded, a per-request control does not.

For installation, storage, environment variables and the launcher's own flags,
see [Installation and Configuration](Installation-and-Configuration).

## Generation and sampling

| Control | Where | Default | Meaning |
| --- | --- | --- | --- |
| `--max-new` | CLI | `1024` | Maximum generated tokens |
| `max_completion_tokens` / `max_tokens` | API | — | The same limit per request |
| `--temperature` | CLI + API | Per family (below) | `0` is greedy; positive values sample |
| `--top-k` | CLI + API | `20` | Keep at most K candidates; `0` disables |
| `--top-p` | CLI + API | Per family (below) | Nucleus truncation |
| `--repetition-penalty` | CLI + API | `1.0` | Penalize repeated tokens |
| `--presence-penalty` | CLI + API | Per family (below) | Subtracted once per distinct id already in the history |
| `--seed` | CLI | off | Makes a sampled run repeatable |
| `--stop` | CLI | none | Stop substring; repeat the flag for several |
| `--quiet` | CLI | off | Drop the timing footer from stderr |
| `--concise` | CLI | off | Inject the shorter-answer system prompt |

The sampling defaults are **per family**, and Qwen3.8-Flash-Next has two rows
because its model card specifies different values inside and outside thinking
mode. The row is chosen from the mode the request actually runs in, at both
widths:

| Family / mode | temperature | top-p | top-k | presence | repetition |
| --- | ---: | ---: | ---: | ---: | ---: |
| Qwen3.8 — Thinking (default) | 1.0 | 0.95 | 20 | 0.0 | 1.0 |
| Qwen3.8 — Instruct / non-thinking | 0.7 | 0.80 | 20 | 1.5 | 1.0 |
| Qwen 3.5 and 3.6, Ornith 1.5, AgentWorld | 0.6 | 0.95 | 20 | 0.0 | 1.0 |
| KAT-Coder-V2.5-Dev | 1.0 | 0.95 | 20 | 0.0 | 1.0 |

These are gap-fillers, not overrides: an explicit `--temperature` or a request
field always wins. Min-p is not implemented: the runtime refuses a non-zero
value rather than sampling as if it were zero.

```bash
# Greedy and repeatable
.build/release/TinyTitanCLI --model models/qwen3.5_4B_4Bit \
  --prompt "List four primes." --max-new 32 --temperature 0

# Sampled but reproducible
.build/release/TinyTitanCLI --model models/qwen3.5_4B_4Bit \
  --prompt "List four primes." --max-new 32 --temperature 0.7 --seed 1234

# Stop at a marker, and keep stderr clean for a pipeline
.build/release/TinyTitanCLI --model models/qwen3.5_4B_4Bit \
  --prompt "Write a haiku about disks." --max-new 128 --quiet --stop "---"
```

## Context

| Control | Where | Default | Meaning |
| --- | --- | --- | --- |
| `--max-context` | CLI + server | `262144` native; `1048576` with YaRN | Prompt plus response capacity |
| `--rope-scaling` | CLI + server | `none` | `none` for native RoPE, `yarn` for extended context |
| `--kv-bits` | CLI + server | `8` | KV-cache storage precision: `16`, `8` or `4` |

Native RoPE supports up to 262,144 tokens. YaRN extends that to 524,288,
1,048,576, 2,097,152, 4,194,304, 8,388,608 or 16,777,216; enabling it without
`--max-context` selects 1M. The dense Qwen 3.5 GPU path defaults to a 1M cap and a fixed 1M extension
profile; its threshold keeps positions below 262,144 native, so short answers do
not change. The cap is capacity only (`4M/8M/16M` choose a larger KV budget, not
a different rope function). The dense CPU engine does not implement YaRN and
stays at 262K. The larger rungs are for hosts whose KV budget can carry them —
quality above 2M is unmeasured. The 2M
rung is the LongRoPE-scale 8x over the native window — a position range, not a
quality guarantee — and it costs 12 KB of KV per token at 8-bit (24.6 GB for this
family) before the model, so it is a choice for hosts that can hold it. The KV
cache starts at 8,192 tokens and grows on demand, and since v5.20 so do the
routed-expert
index buffers — which is why lowering `--max-context` is **not** a speed choice:
measured on Qwen3.8-Flash-Next 4-bit at the shipped cache tier, a 32,768 cap moved
decode by −0.10%, inside the run-to-run band, with byte-identical output
(`docs/qwen38-decode-12gb-measurements.md` §5u in the repository). Pick the value
for the prompts you actually send — a request larger than the window is refused,
not truncated — and treat a cap as protection against a long prompt paging the
machine, which is the one effect the flag still has.

| Context | 16-bit KV | 8-bit KV | 4-bit KV |
| ---: | ---: | ---: | ---: |
| 512K | 10.0 GiB | 5.31 GiB | 2.81 GiB |
| 1M | 20.0 GiB | 10.63 GiB | 5.63 GiB |

`--kv-bits` changes only the live attention cache; the installed weights keep
their own 4-bit or 8-bit format. All TPP/1.1 plugins — including both Inkling 2
Mini plugins (`v7.4+`, affine Metal KV kernels, default `8`) — honour
`--kv-bits 4|8|16`. Use 4-bit KV when 1M has to fit on a 24 GB Mac.
The interactive launcher (`tools/server_launcher.sh`) prompts for both **Context
window** (`16K / 32K / 64K / 128K / 256K / 512K / 1M / 2M / Custom / Model
default`, auto-enabling `--rope-scaling yarn` above 256K) and **KV-cache
precision** (`8 / 4 / 16`). The dense GPU threshold keeps short-prompt output
native even at the 1M default; a global YaRN run without the threshold would
not. The CPU path is still native only. YaRN cannot be combined with MTP.

```bash
# Native context
.build/release/TinyTitanCLI --model models/qwen3.5_4B_4Bit \
  --prompt "Summarize this file" --max-context 262144

# 1M with 4-bit KV (1M is YaRN's own default)
.build/release/TinyTitanCLI --model models/qwen3.5_4B_4Bit \
  --prompt "Summarize this file" --rope-scaling yarn --kv-bits 4

# Explicit 512K
.build/release/TinyTitanCLI --model models/qwen3.5_4B_4Bit \
  --prompt "Summarize this file" --rope-scaling yarn \
  --max-context 524288 --kv-bits 8
```

## Thinking and reasoning

Thinking opens the model's reasoning branch before it answers. It can add
substantial output and wall time, so every TinyTitan surface defaults to off.

| Family | Levels |
| --- | --- |
| Ornith 1.5, Qwen 3.6, AgentWorld, KAT-Coder-V2.5-Dev, dense Qwen 3.5 | `off`, `on` — a binary switch |
| Qwen3.8-Flash-Next | `off`, `low`, `medium`, `xhigh` (template default `xhigh`) |

| Surface | Control |
| --- | --- |
| CLI | `--thinking off\|on`, plus `--reasoning-effort low\|medium\|xhigh` on a family that defines them |
| Server | `--reasoning off\|on\|minimal\|low\|medium\|high\|xhigh\|max`; `--thinking` and `--reasoning-effort` still work |
| Launcher | `--thinking off\|on\|<level>` |
| API | `reasoning_effort` on a request (Chat Completions and Messages) |

### Unsupported levels are mapped, never fatal

Coding agents send vocabularies this project never defined — `xhigh` to an
on/off model, `ultra`, `none`. Those are mapped onto the nearest level the served
model can render, the request is served, and the server logs what it applied:

```text
request ornith-1.5-35b-a3b_8-Bit reasoning: reasoning level 'xhigh' is not
supported by this model; applied on instead (supports: off, on)
```

Ties go to the cheaper level, so a request and a launch flag cannot disagree. A
word that means nothing on any ladder is also not fatal: the model's own default
applies and the log says it was not recognised.

### Switching mid-session

A request that names a level the model offers is honoured, and it can change
while the session is live: **the level takes effect on the next request, with no
restart.** Turning thinking off for one simple turn and back on for the next
works in both directions, and so does moving between effort levels.

Three consequences worth knowing:

- **A switch re-prefills.** The prompt renders differently, so the first request
  after a switch pays full prefill. Stable levels keep every cache benefit.
- **An unrecognised level is not a switch.** It leaves the loaded level in place
  rather than guessing.
- **A model can think anyway.** The switch is a prompt-side instruction, and one
  shipped install ignores it: **Qwen AgentWorld 35B-A3B 8-bit**, asked a
  false-premise question with thinking off, opens a reasoning block of its own
  and spends the whole `max_tokens` inside it. That text arrives as
  `reasoning_content`, never `content`, and the server logs
  `thinking off, but the model wrote N characters of reasoning`. A capped request
  that comes back with empty `content` therefore needs a larger `max_tokens`.

## Answer shape

**Concise mode** shortens answers by adding a terse system prompt. It changes
answer length, not decode speed. If important nuance is missing, turn it off.

| Surface | Control |
| --- | --- |
| CLI | `--concise` |
| Server | `TINYTITAN_CONCISE_MODE=1` |
| Launcher | `--answers concise` |

**Fast versus full (`--mode` on the launcher, `-fast` on the served id).** `fast`
strips known coding-CLI system prompts, tool definitions and reminder
scaffolding before prefill, so a direct question is answered much sooner. It
cannot run an agent tool loop. Use `full` for tool-based work.

## Memory and expert streaming

TinyTitan keeps a bounded set of routed experts resident and streams the rest
from SSD. These controls decide how much is resident.

| Control | Where | Default | Meaning |
| --- | --- | --- | --- |
| `--ram-budget <size>` | server | install profile | **Target for the whole server process**, e.g. `4G`, `8G`, `16G` |
| `--ram <n>` | launcher | half of physical memory (its question's default) | The same target in whole GB, GPU models only. Its question offers 4, 6, 8, 10, 12, 14 or 16 GB, a custom whole number, or that half; an unattended run passes nothing and the install profile applies |
| `--expert-cache-slots <n>` | CLI + server | derived | Cache slots per layer: 8, 16, 24, 32, 40, 48, 64, 96, 112, 128, 160, 192, 256 |
| `--prefill-chunk <n\|auto>` | CLI + server | `4096` on supported 35B models | Prompt tokens per sweep: 32–4096, or `auto` (CLI) |
| `TINYTITAN_PREDICTIVE_PREFETCH` | env | per family | `1`/`0` forces the one-read-a-layer predictive prefetch on or off |
| `TINYTITAN_RDADVISE` / `--rdadvise` | CLI | `default` (on) | Read-ahead advice: `off`, `default`, `bounded`, `adaptive` |
| `TINYTITAN_BOUNDED_IO` | env | on | `0` opts out of the bounded-footprint reader — not recommended, see below |

`--ram-budget` is a **process target, not a cache size**: the runtime subtracts
the resident weights and a ~0.5 GB runtime reserve, then steps down the slot
ladder to the largest cache that fits, so the process stays under the number.
The minimum is 4G — below that the weights plus the 8-slot minimum cache are
already ~4.7 GB — and anything over **half** of physical memory is warned about,
because the cache is wired and cannot be paged out. The launcher's question
defaults to that half; note that an *unset* budget is sized by the runtime to the
machine rather than left at the tuned constant: at or above the 24 GiB the family
budgets were tuned on it is the larger of the tuned budget and a third of
physical memory, and below that it is cut to the smaller of the two (5.10
measured a half at 12 GiB / 64 slots on a 24 GiB Mac paging, at 5.58 tok/s
against 7.29 for the third's 40 slots — the cut exists for the small machine).
A 48 GiB Mac therefore gets 16 GiB of expert cache where the tune alone would
have given it 12, and a 64 GiB one 21.3. The growth is a third, never more, so it
cannot reach the half the guard above warns about. See
`docs/qwen38-decode-12gb-measurements.md` §5q: those larger rows are arithmetic
pinned by test, not measurements — this project's install is 24 GiB, where the
rule is a deliberate no-op.

At every start the engine writes what it actually allocated to stderr. Without a
process target — a CLI run, or a launcher run that passed no budget — the line is
a cache figure:

```
TinyTitan ram profile cache=11.88G slots=96 resident_floor=3.72G estimate=15.60G (cache budget, not a process target)
```

With a process target it is the target, and a second line when the footprint
still stands above it:

```
TinyTitan ram target=12.00G cache=11.88G slots=96 derived_slots=64 resident_floor=3.72G estimate=15.60G
TinyTitan ram warning: 12.00G is below this install's 15.60G footprint (3.72G resident + the 96-slot cache named by --expert-cache-slots); the target alone allows 64 slots, so the gap is the override, not the install.
```

`slots=` is always the count in effect. `derived_slots=` appears **only** when
`--expert-cache-slots` replaced the derivation, so seeing it is how you know an
override is what the log is describing — and the warning then names that
override as the cause, because lowering it is the fix within your reach. When
the derivation set the count instead, the warning says the cache is already at
its smallest rung — there is no lower step for the target to reach. Both lines
are clock-independent, so they are the record of which rung ran; the server's own
banner repeats the same applied count.

Per-family defaults, which a bare `--model` load uses:

| Family | Resident expert RAM | Prefetch |
| --- | --- | --- |
| Qwen3.8-Flash-Next 4-bit | 12 GiB (96 slots) on a ≥24 GB Mac; below 24 GB, clamped to a third of physical memory | depth 1 |
| Qwen3.8-Flash-Next 8-bit | 9.5 GiB (40 slots) | depth 1 |
| Qwen 3.6 / Ornith 8-bit | 12 GiB (96 slots) | depth 1 |
| Qwen 3.6 / Ornith 4-bit | 10 GiB (160 slots) | depth 1 |

A smaller budget saves memory but slows decode, because more experts must be
read from SSD; a larger one is not automatically faster. Measure on the target
Mac rather than assuming. `TINYTITAN_BOUNDED_IO=0` measures slightly faster on
Qwen3.8-Flash-Next but grows swap — the declared RAM budget is a product
guarantee, so leaving it on is the supported setting.

```bash
# A server that stays under 8 GB
.build/release/TinyTitanServer --model models/qwen3.5_4B_4Bit --port 8083 --ram-budget 8G

# Pin a slot count instead of a byte target
.build/release/TinyTitanServer --model models/qwen3.8-flash-next_125B_A6B_4Bit \
  --port 8083 --expert-cache-slots 64
```

## Engines

| Control | Where | Default | Meaning |
| --- | --- | --- | --- |
| `TINYTITAN_PREFILL_ANE` | env | `on` | Run full-attention prefill blocks on the Neural Engine from an exported sidecar; falls back to the GPU when a model has none |
| `--cpu` | server | off | Serve a dense install on the CPU from an affine snapshot |
| `--engine <cpu\|gpu>` | CLI | automatic | Dense Qwen 3.5 only: `cpu` runs the per-width `CPUEngine`, `gpu` the 7.0 GPU variant; other families refuse `cpu` by name |
| `--no-cpu-resident` | server | off | With `--cpu`, let the page cache hold residency instead of faulting it in at startup |
| `TINYTITAN_DECODE_EXPERT_EXECUTION` | env | `hit-fixup` | How cached expert work overlaps miss reads: `hit-fixup`, `barrier`, `gpu-residency`. The last is measured, not adopted — see below |
| `TINYTITAN_GPU_KEEPWARM_US` | env | off | Period in 100–20000 microseconds at which a second GPU queue issues a micro-dispatch for the duration of a generation, to hold the clocks up. Measured, not adopted — see below |
| `TINYTITAN_EXPERT_IO_BACKEND` | env | `pread` | `pread` is production; `metal` is experimental |
| `TINYTITAN_SAMPLER_PATH` | env | `tiled` | `tiled` is production; `generic` is the deterministic comparison path |
| `TINYTITAN_MTP_VERIFY` | env | `pair` | MTP verify schedule: `pair` or `tile` |

Only the dense Qwen 3.5 installs run on either engine: both implement the
`qwen3_5_dense` family. The MoE families stream routed experts and are GPU-only.
The CLI reaches the same dense CPU backend through the library's `CPUEngine`
(`--engine cpu`); the server's `--cpu` flag is its own serving path.
ANE prefill output is not byte-identical to the GPU path, because the ANE
reduces attention in fp16 in a different order; prompts shorter than one 4,096
token chunk never reach it.

```bash
# A dense model on the CPU
.build/release/TinyTitanServer --model models/qwen3.5_4B_4Bit --cpu --port 8083

# Turn the Neural Engine off for one run
TINYTITAN_PREFILL_ANE=off .build/release/TinyTitanCLI \
  --model models/qwen3.5_4B_4Bit --prompt "hello" --max-new 8
```

`TINYTITAN_GPU_KEEPWARM_US` is a measurement lever rather than a tuning control.
It exists to ask whether GPU clock state costs tokens, and twenty paired arms on
Qwen3.8-Flash-Next 4-bit at the shipped 96-slot tier answered that it does not:
**+0.48 %**, inside the same machine's own run-to-run drift, with the generation
output byte-identical. Two things to know before trying it. The value is the
*asked* period, not the achieved one — macOS quantises the spinner's sleep to
roughly 2 ms, so `200` runs at about 2 ms. And the spin touches no model tensor,
so it cannot change an answer, only a clock. Nothing is adopted from it, and
unset — the default — creates no queue at all.

`TINYTITAN_DECODE_EXPERT_EXECUTION=gpu-residency` asks the GPU which experts are
already resident and has the host check that answer against its own. It is not a
faster mode. The engine executes the partition it would have executed anyway, so
the bytes it streams, the miss fixups it issues and the prefetches it adopts are
the same ones; the only work it adds is one small dispatch per layer per token and
a readback, and it allocates nothing a default run has not already allocated.
Repeated paired runs on Qwen3.8-Flash-Next 4-bit could not tell its clock apart
from the default's in either direction. The one thing to know before using it is
that its check is fail-closed, and only this mode can reach it: if the device's
answer ever contradicts the host's, that generation throws rather than continuing.

Both controls were then run together, because a combination is the natural next
question and neither had ever run beside the other. It buys nothing: stacked on
keep-warm, residency measured **−3.3 %** on average within the same round, its best
positive round reaching +1.8 % against control spreads of 3.2–11.4 %, and its own
per-token counters came out no better — in the batch that read them round by round,
the stacked arm spent more host wait and more compute time per token than keep-warm
alone in three rounds of three. They are one mechanism: each only keeps the GPU
queue busy. Nothing here changed an answer either — every generation, with one knob
or both, was byte-identical to the default.

## Server runtime

| Flag | Default | Meaning |
| --- | --- | --- |
| `--port <1...65535>` | `8080` | Loopback port |
| `--model-id <id>` | from the manifest | The id clients ask for |
| `--models-dir <dir>` | — | Serve every install under `dir`, one resident at a time; `/v1/models` lists them |
| `--catalog` | — | With `--models-dir`, print the catalogue as JSON and exit |
| `--queue-limit <n>` | `4` | Requests that may wait behind the concurrent width; beyond this the server answers 429 |
| `--max-concurrent-sequences <n>` | `1` | Generations served at once, a power of two up to 256. Above 1 each keeps its own KV cache: memory rises, one GPU is shared, so it buys fairness rather than throughput, and the prompt cache is off |
| `--prompt-cache-mode <mode>` | `multi-prefix` | `off`, `single-prefix` or `multi-prefix` prompt-state reuse |
| `--prompt-cache-entries <1...64>` | `4` | Retained prefixes |
| `--prompt-cache-memory-mib <0...4096>` | `256`, or `2048` on a 48 GiB machine or larger | RAM snapshot budget: the tier a retained prefix is restored from. Prompt state measures ~0.74 MiB per prefix token, so 256 MiB holds about 350 tokens and a longer prefix is restored from the SSD tier instead; the larger default holds roughly 2,800. `tools/server_launcher.sh` no longer names this flag, so a launcher run gets the derived tier |
| `--prompt-cache-disk <dir>` | off on the server; `.cache/prompt-cache` under the checkout when started through `tools/server_launcher.sh`, which also gives it 2048 MiB unless told otherwise | Persist prompt state to SSD so it survives a restart. `--no-prompt-cache-disk` keeps the launcher RAM-only |
| `--prompt-cache-disk-mib <0...65536>` | `8192` | That cache's budget |
| `--lazy-load` | off | Bind the port now, load the model on the first request |
| `--idle-unload-seconds <0...86400>` | `0` | Release the weights after that long idle; implies `--lazy-load` |
| `--mtp-model <dir>` | off | Attach a native speculative draft head (greedy decoding and native RoPE only) |
| `--mtp-memory-mib <256...512>` | `384` | That draft head's budget |
| `--reasoning <level>` | off | Server-wide default reasoning level |

On a Mac you share with other work, `--lazy-load --idle-unload-seconds N` plus
`--prompt-cache-disk` gives a server that is only resident while it is being
used:

```bash
.build/release/TinyTitanServer --models-dir models --model qwen35-4b \
  --port 8080 --lazy-load --idle-unload-seconds 600 \
  --prompt-cache-disk "$HOME/Library/Caches/TinyTitan/prompt-cache"
```

**What the disk tier is worth, measured 2026-10-19** (Ornith 35B-A3B, a
1,656-token prompt): the first turn prefills in 32.25 s at 4-bit and 56.31 s at
8-bit. The follow-up turn on the same server costs 1.33 s / 2.55 s. And the same
conversation resumed **after a server restart** costs **2.48 s at 4-bit and
4.07 s at 8-bit** -- 13x and 13.8x less time to first token than recomputing it.
That is the case this tier exists for: a session that stops and starts again with
the same prefix.

Two things to know before enabling it. The cache stores state derived from the
prompt, so it **writes conversation-derived data to that directory** -- that is
why it is off by default. And it serves *continuations*, not replays: resending
an identical prompt does not hit, because the stored KV ends with the assistant
turn, so the useful shape is a growing transcript with a new question at the
end.

**The expert reader's page-cache opt-in, measured 2026-10-19** (Ornith
35B-A3B, `TINYTITAN_BOUNDED_IO=0`): **+4.47% median decode over six paired
rounds, 6/6 positive** at 8-bit with a short prompt, where a token moves twice
the expert bytes. It does not carry to a long prompt — on a 1.6K-token prompt the
decode delta is ~0 and prefill is unchanged (the prefill working set is 17 GB,
more than a RAM cache can hold) — and it is **−2.1% at 4-bit** (1/6), positive
there only under concurrency (+1.7%).
The reason it is not the default is the RAM rule: the reader's own comment prices
the shipped bounded path at "15-30% of decode throughput", and the opt-in buys
that back by letting the unified buffer cache hold expert pages -- a footprint
the declared budget no longer covers. Enable it when the machine has headroom and
the install is 8-bit.

## Practical presets

- **Launcher, general use:** 8-bit install, `full` mode, standard answers,
  native 262K context, multi-prefix cache, 8-bit KV, MTP off.
- **Direct questions to a coding CLI:** 8-bit, `fast` mode, thinking off.
- **Agent tool loops:** the base model (`full`), never the fast alias.
- **Shared Mac:** `--lazy-load --idle-unload-seconds N` with a private disk
  prompt cache.
- **Long documents:** `--rope-scaling yarn --kv-bits 4` if 1M must fit on 24 GB.
- **A measurement:** fix prompt, seed, context and controls; see the
  [Benchmarking Guide](Benchmarking-Guide).
