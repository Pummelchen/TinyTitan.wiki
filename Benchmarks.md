# Benchmarks

NVMAI performance depends on the Mac, available memory, SSD behavior, prompt
length, generated tokens, quantization, and cache state. Treat these as measured
examples, not hardware limits.

> [!NOTE]
> Six-bit rows are historical. Support was withdrawn in 3.9; current releases
> install and load 4-bit or 8-bit models.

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
