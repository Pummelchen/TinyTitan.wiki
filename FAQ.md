# FAQ

> **Has NVMAI reached the physical limits of the M3?** Not the chip's limits
> — the limits of the 24 GB M3 + internal-SSD *configuration*. Decode is
> bound by SSD streaming of an 18.1 GB expert pool that does not fit in
> 24 GB of RAM, not by the M3's compute or memory bandwidth. The DRAM
> interface can do ~100 GB/s and NVMAI's kernels measure 140-150 GB/s
> (cache-assisted), but decode extracts ~43 GB/s because expert reads are
> served from SSD at ~3.4 GB/s — the internal drive's physical scattered-read
> ceiling, reached at just 4 concurrent readers (measured; more readers add
> nothing). If the full pool were resident, the active-weight math allows
> roughly twice the current 12-14 tok/s. See
> [Qwen 3.6 Performance](Qwen-3.6-Performance) for the full breakdown.

**Q: What is the `<model>-fast` model?**

A: A second model ID (`qwen3.6-35b-a3b-fast`) served by the same weights as
the base model. Before prefill, the server strips the coding-CLI boilerplate
that arrives with every request — the agent system prompt, tool definitions,
and in-message `<system-reminder>` scaffolding — so only the real
user/assistant conversation reaches the model. A few hundred tokens instead
of several thousand.

---

**Q: Why is it so much faster?**

A: Prefill is the bottleneck. Coding CLIs attach ~7.6k tokens of boilerplate
to every request, and on 4-bit that prefill alone takes minutes. Stripping it
cuts per-request prefill by ~90-98%, so wall time drops by the same factor.
Measured on the "What is the capital of France?" question (4-bit): Codex
~250 s → 24.6 s (~10x), OpenCode ~218 s → 5.9 s (~37x), Qwen Code >300 s
(stalled) → 4.6 s (>65x). Same model, same weights, same answers.

---

**Q: Is it a different, worse model?**

A: No. It is the exact same weights, quantization, and sampler as the base
model. Only the prompt content changes: boilerplate is removed before
encoding. Decode speed (tok/s) is identical; the speed-up is wall-clock time
to the answer, because there is almost nothing left to prefill.

---

**Q: What do I lose by using the fast alias?**

A: The CLI's agentic tool loop for that request. Tool definitions and
tool-call history are stripped, so the model cannot emit tool calls — no file
reads, edits, or command execution. Use the base model (`qwen3.6-35b-a3b`)
when the agent's tools are needed (coding work, multi-step tasks) and the
fast alias for direct chat-style questions.

---

**Q: How do I pick the fast alias?**

A: Per request, by model name: send `"model": "qwen3.6-35b-a3b-fast"` (both
names are listed by `GET /v1/models`). Codex, Qwen Code, and OpenCode users
can just point their client at the fast model ID — `tools/cli_launcher.sh`
does this automatically.

---

**Q: Will the strip ever remove my actual question?**

A: No. Two guards make that impossible: a user/assistant message whose
content becomes empty after stripping keeps its original text (slow but
correct, never empty), and a request left with no user/assistant messages at
all is processed unchanged. Worst case is "no speed-up", never "wrong
answer".

---

**Q: What happens when a CLI updates and changes its boilerplate?**

A: The strip is heuristic, so a template rewrite could stop matching. That is
what the per-request strip report is for — every stripped request logs
`strip v2 system=1 tools=59 reminders=5604chars ... prompt=229`. If a CLI
renames its scaffolding blocks, `reminders=` drops to 0 or `prompt=` jumps
back into the thousands, visible in the server log without a model run. Fix
the tag list with `NVMAI_STRIP_TAGS` (comma-separated) or rebuild. A future
break that removed a real question would fail the guards above, not silently
corrupt an answer.

---

**Q: Can I enable stripping for everything, not just the fast alias?**

A: Yes. `NVMAI_STRIP_CLI_PROMPT=1` applies the same heuristic to *all*
requests, independent of the model name. The fast alias is the per-request,
opt-in version of the same code path.

---

**Q: Why does the fast alias matter if prefill caching already exists?**

A: Prompt-state caching helps when a *prefix repeats* (follow-up turns in the
same session, where the CLI boilerplate is already cached). The fast alias
helps the *first* request and every cold start: the boilerplate never reaches
the cache at all. The two compose — a fast-alias follow-up is both tiny and
prefix-cached, so TTFT is near the model's raw prefill floor.

---

**Q: Why does NVMAI only use ~2 GB of RAM?**

A: By design. NVMAI streams expert weights from the model store on demand and
keeps only a working window resident. That is the bounded-memory architecture —
it is what lets it run on 8–16 GB machines without loading a 19.5 GB model into
RAM.

---

**Q: Can I give NVMAI more RAM to get faster tokens/s?**

A: No — and "giving" is not really the mechanism. macOS does not let you assign
RAM to a process; a process uses what it touches. NVMAI will happily use more
RAM if you tell it to hold more of the model resident (expert-cache slots +
resident pin), but beyond a point that does not speed anything up.

---

**Q: Why not? More RAM should mean more speed.**

A: Because tokens/s is bound by memory **bandwidth**, not memory **capacity** —
but be careful which bandwidth. The M3's 100 GB/s is the **physical DRAM
interface peak**, computed as bus width x transfer rate (128-bit LPDDR5-6400
= 102.4 GB/s). That is the theoretical maximum of the memory subsystem, the
same figure every silicon vendor quotes. NVMAI does not achieve it: decode
runs at **~43 GB/s effective measured**. The gap is not the bus — the INT4
GEMV kernels measure 140-150 GB/s at Qwen's shapes, so the memory path can
move data far faster than decode extracts.

The bottleneck is the **access pattern**, not the interface. Decode reads the
active experts' weights per token, scattered across an 18.1 GB pool that does
not fit the 24 GB RAM working set. Bounded mode bypasses the OS page cache and
serves cache misses directly from the SSD model store, so the effective rate is
latency-bound on that SSD/miss pipeline,
not on the DRAM bus. RAM capacity decides whether reads come from RAM or are
re-read from the model store; once the working set is resident, remaining RAM
is idle and there is nothing left to prefetch. This is the project's
streaming design working as intended: bounded memory at the cost of decode
bandwidth. `NVMAI_BOUNDED_IO=0` restores the former page-cache-backed path.

---

**Q: So when *does* more resident memory help?**

A: Only in the "too little resident" regime. That is the measured case: raising
expert-cache slots 32 → 64 (+ resident pin) gave ~+10% decode on 4-bit. Past
the sweet spot the gain saturates — measured, not guessed. See
[Runtime Controls](Runtime-Controls) and
[Optimization Journey](Optimization-Journey) for the numbers.

---

**Q: Would more RAM let the CPU cores help decode?**

A: No. The CPU cores read at ~38 GB/s, barely slower than the GPU's ~43 GB/s
path (both are the project's *achieved* rates for this scattered/SSD-backed
access pattern, not the 100 GB/s DRAM interface peak) — there is no
bandwidth advantage to offload, so there is no RAM-dependent speedup to
unlock there either.

---

**Q: Why does every request report `cached_tokens: 0`?**

A: The prompt cache runs in RAM by default and is **wiped on every server
restart**. If you restart between requests (e.g. to change a mode), the first
request after each restart is always a miss. Enable disk persistence with
`--prompt-cache-disk <dir>` to keep entries across restarts. A hit also
requires the exact same model, runtime profile (slots, policies, prefill
chunk), chat template, tools, and rendered prompt — any difference is a miss.
Hits appear as `usage.prompt_tokens_details.cached_tokens`; two identical
requests in the *same* session should hit.

---

**Q: Why does prefill take minutes, and how do I speed it up?**

A: A long prompt is prefilled in chunks (default **4096** tokens for Qwen), and
each chunk re-reads the routed experts it needs. The best chunk size is
prompt-length- and hardware-dependent: on our M3 4-bit at ~1.3k tokens larger
chunks won (~3.2x faster TTFT), but on M5 at 22.8k tokens a community report
measured smaller chunks winning (256 -> 464 s vs 4096 -> 2028 s). Tune it on
your Mac with the prefill chunk sweep in
[`benchmark/nvmai_m5_sweep.py`](https://github.com/Pummelchen/NVMAI/blob/main/benchmark/nvmai_m5_sweep.py)
(`--sweep chunk --prompt-tokens <your length>`).

---

**Q: How many expert-cache slots should I use?**

A: Prefer a RAM budget on the server: `--ram-budget 8G` is the default and
derives 128 slots for 4-bit or 64 for 8-bit from the installed model's expert
stride. The CLI and app default to 64 explicit slots. You can override either
path with `--expert-cache-slots` from the supported 8–128 range. Under the
bounded I/O policy, misses are served from SSD rather than an invisible second
OS cache, so smaller budgets can reduce memory substantially but also reduce
throughput. Re-sweep on the target Mac before changing the production budget.

---

**Q: Is NVMAI faster than turbo-fieldfare?**

A: Careful with the comparison. NVMAI runs Qwen 3.6 35B-A3B (the Qwen port,
upstream PR #29, is not merged into the original repo — it currently runs
Gemma 4 26B-A4B). Decode tok/s across two *different models* is not an engine
comparison. NVMAI's claimed ~+55–65% is against the fork's *pre-optimization
Qwen* state on the same model and hardware, not against the original's Gemma
runtime. On the metrics that are model-independent, NVMAI leads: prefill
(61 s vs 89 s, 371 s cold at 8k), 256k vs 64k context, 4/8-bit coverage, and
server runtime controls.

---

**Q: Is NVMAI already optimized as much as possible today?**

A: Yes — measured, not claimed, and specifically: optimized up to *this
project's streaming bottleneck*, not the physical bus. We benchmark the
kernels at the lowest level: [NVMAIBench](Benchmarks) times every kernel
(QKV, routed MoE phase-1/2, GDN in-projection, GDN chain, LM head) per GPU
command buffer. The result is that decode extracts ~43 GB/s effective from a
100 GB/s DRAM interface — the gap is the scattered expert reads + SSD-miss
pipeline (see "Why not? More RAM..." above), not the bus, which the
140-150 GB/s kernel measurements show can go much faster. Every further idea
we probed (command-buffer coalescing, kernel rewrites, CPU parallelism,
deeper GPU/IO overlap) was measured and either regressed or won nothing on
top of the wins already shipped — because the remaining lever is the
streaming pattern itself, not a faster kernel on the same pattern. Remaining
gains would need the expert pool resident (more RAM / smaller pool), a faster
storage path, or algorithm-level levers — which is exactly what the MTP
speculative-draft path already targets.
