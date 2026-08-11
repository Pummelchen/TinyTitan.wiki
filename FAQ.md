# FAQ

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

A: Because tokens/s is bound by memory **bandwidth**, not memory **capacity**.
Every decode step reads the active experts' weights across the unified-memory
bus, and that bus is the ceiling — ~43 GB/s effective on the M3. RAM capacity
only decides whether those reads come from RAM or get re-read from the model
store. Once the working set is resident, the remaining RAM is idle; there is
nothing left to prefetch.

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
path — there is no bandwidth advantage to offload, so there is no RAM-dependent
speedup to unlock there either.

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

A: The default is 64, and you can set 8–128 on both the CLI and the server
(`--expert-cache-slots`, or `NVMAI_EXPERT_CACHE_SLOTS`). More slots raise the
hit rate at the cost of RAM (~1.7 MiB per slot per layer). The sweet spot is
hardware-dependent: on our M3 24 GB decode saturated around 64 (a regression
at 128 was measured), while on an M5 with ~3x the bandwidth the curve was
still climbing at 32. Re-sweep on your Mac (`benchmark/nvmai_m5_sweep.py
--sweep slots`).

---

**Q: Is NVMAI faster than turbo-fieldfare?**

A: Careful with the comparison. NVMAI runs Qwen 3.6 35B-A3B (the Qwen port,
upstream PR #29, is not merged into the original repo — it currently runs
Gemma 4 26B-A4B). Decode tok/s across two *different models* is not an engine
comparison. NVMAI's claimed ~+55–65% is against the fork's *pre-optimization
Qwen* state on the same model and hardware, not against the original's Gemma
runtime. On the metrics that are model-independent, NVMAI leads: prefill
(61 s vs 89 s, 371 s cold at 8k), 256k vs 64k context, 6/8-bit coverage, and
server runtime controls.

---

**Q: Is NVMAI already optimized as much as possible today?**

A: Yes — measured, not claimed. We benchmark the kernels at the lowest level:
[NVMAIBench](Benchmarks) times every kernel (QKV, routed MoE phase-1/2, GDN
in-projection, GDN chain, LM head) per GPU command buffer. The result is that
decode sits at the limit of what Apple Silicon's unified-memory bandwidth
allows — ~43 GB/s effective on the M3, and the CPU cores manage ~38 GB/s, so
there is no faster path to offload to. Every further idea we probed
(command-buffer coalescing, kernel rewrites, CPU parallelism, deeper GPU/IO
overlap) was measured and either regressed or won nothing on top of the wins
already shipped. Remaining gains would need more bandwidth (a different chip)
or algorithm-level levers — which is exactly what the MTP speculative-draft
path already targets.
