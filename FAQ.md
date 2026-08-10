# FAQ

**Q: Why does NVMAI only use ~2 GB of RAM?**

A: By design. NVMAI streams expert weights from the model store on demand and
keeps only a working window resident. That is the bounded-memory architecture —
it is what lets it run on 8–16 GB machines without loading a 19.5 GB model into
RAM.

**Q: Can I give NVMAI more RAM to get faster tokens/s?**

A: No — and "giving" is not really the mechanism. macOS does not let you assign
RAM to a process; a process uses what it touches. NVMAI will happily use more
RAM if you tell it to hold more of the model resident (expert-cache slots +
resident pin), but beyond a point that does not speed anything up.

**Q: Why not? More RAM should mean more speed.**

A: Because tokens/s is bound by memory **bandwidth**, not memory **capacity**.
Every decode step reads the active experts' weights across the unified-memory
bus, and that bus is the ceiling — ~43 GB/s effective on the M3. RAM capacity
only decides whether those reads come from RAM or get re-read from the model
store. Once the working set is resident, the remaining RAM is idle; there is
nothing left to prefetch.

**Q: So when *does* more resident memory help?**

A: Only in the "too little resident" regime. That is the measured case: raising
expert-cache slots 32 → 64 (+ resident pin) gave ~+10% decode on 4-bit. Past
the sweet spot the gain saturates — measured, not guessed. See
[Runtime Controls](Runtime-Controls) and
[Optimization Journey](Optimization-Journey) for the numbers.

**Q: Would more RAM let the CPU cores help decode?**

A: No. The CPU cores read at ~38 GB/s, barely slower than the GPU's ~43 GB/s
path — there is no bandwidth advantage to offload, so there is no RAM-dependent
speedup to unlock there either.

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
