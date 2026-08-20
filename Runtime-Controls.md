# Runtime Controls

Start with the defaults. Change one setting at a time and reload the model when
changing a load-time control.

## Generation

| Control | CLI | Default | Use |
| --- | --- | ---: | --- |
| Response limit | `--max-new` | 1,024 | Maximum generated tokens |
| Context | `--max-context` | CLI/app: 4K; server: 256K ceiling | Prompt plus response capacity |
| Temperature | `--temperature` | 0.6 | `0` is greedy; positive values sample |
| Top-K | `--top-k` | 20 | Keeps at most K candidates; `0` disables |
| Top-P | `--top-p` | 0.95 | Nucleus truncation |
| Repetition penalty | `--repetition-penalty` | 1.0 | Penalizes repeated tokens |
| Seed | `--seed` | Off | Reproducible sampling |
| Stop text | `--stop` | None | Repeat the flag for multiple strings |
| Concise answers | `--concise` | Off | Adds the shorter-answer system prompt |

The 256K context setting is a ceiling, not an up-front allocation. FP16 KV
storage begins at 8,192 tokens and grows as needed. Long requests can still use
several GiB, so watch memory pressure.

## Model loading and I/O

| Control | Values | Default | Notes |
| --- | --- | --- | --- |
| Server expert RAM | `--ram-budget 8G` or another positive size | 8 GiB | Derives 128 slots for 4-bit or 64 for 8-bit |
| Expert slots | `--expert-cache-slots` = 8, 16, 24, 32, 64, 96, 128 | CLI/app: 64 | Explicit server slots override its RAM budget |
| Prefill chunk | `--prefill-chunk` = 32…4096; CLI also accepts `auto` | Supported 35B models: 4096 | Larger chunks can reduce repeated expert reads but use more temporary memory |
| Read advice | `--rdadvise off|default|bounded|adaptive` | `default` | Host- and workload-dependent read-ahead policy |
| Bounded expert I/O | `NVMAI_BOUNDED_IO=0` opts out | On | Bypasses the OS page cache so the configured budget is real |
| Parallel expert fills | `NVMAI_PARALLEL_IO=0` disables | On | Fills cache misses concurrently |

Smaller expert budgets save memory but can slow decode because more routed
experts must be read from SSD. Larger budgets are not automatically faster;
measure on the target Mac.

## Server controls

| Flag | Default | Purpose |
| --- | --- | --- |
| `--queue-limit` | 4 | Maximum queued requests while one generation runs |
| `--prompt-cache-mode` | `multi-prefix` | `off`, `single-prefix`, or `multi-prefix` state reuse |
| `--prompt-cache-entries` | 4 | Retained prefix count |
| `--prompt-cache-memory-mib` | 256 | RAM snapshot budget |
| `--prompt-cache-disk` | Off | Private persistent cache directory |
| `--lazy-load` | Off | Defer model load until the first inference request |
| `--idle-unload-seconds` | 0 | Unload after an idle period; implies lazy loading |

Run `.build/release/NVMAIServer --help` for the complete accepted ranges.

## Answer modes

**Concise mode** shortens answers by adding a terse system prompt. It changes
answer length, not decode tokens per second. If important nuance is omitted,
turn it off.

| Surface | Control |
| --- | --- |
| Mac app | Concise toggle |
| CLI | `--concise` |
| Server | `NVMAI_CONCISE_MODE=1` |
| Launcher | Fourth argument: `default` or `concise` |

**Reasoning mode** opens the model's thinking branch. It adds tokens and wall
time. The runtime default is off, while the interactive launchers default to
`think`.

| Surface | Control |
| --- | --- |
| CLI or server environment | `NVMAI_THINKING_MODE=1` |
| Launcher | Fifth argument: `nothink` or `think` |

## Practical presets

- General local use: 4-bit, defaults, concise off.
- Direct coding-CLI questions: 4-bit, `fast`, optionally concise and
  `nothink`.
- Agent tool loops: base model (`full`), not the fast alias.
- Shared Mac: server with `--lazy-load --idle-unload-seconds N` and a private
  disk prompt cache.
- Benchmark: fixed prompt, seed, context, and controls; see
  [Benchmarking Guide](Benchmarking-Guide).
