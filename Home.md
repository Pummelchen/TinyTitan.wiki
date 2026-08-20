# NVMAI Wiki

NVMAI is a native Swift and Metal runtime for **Qwen 3.6 35B-A3B** on Apple
Silicon. It supports pinned 4-bit and 8-bit MLX Community checkpoints,
converts them to the SSD-streaming `.gturbo` format, and runs them through a
Mac app, command-line interface, or loopback OpenAI-compatible API.

This Wiki is the canonical documentation for
[Pummelchen/NVMAI](https://github.com/Pummelchen/NVMAI). Start with
[Getting Started](Getting-Started), then use the sidebar for task-oriented
guides and engineering references.

> **Is NVMAI at the physical limit of Apple Silicon?** On the 24 GB class it
> is at the limit of the *configuration* — SSD-streaming an expert pool that
> does not fit in RAM — not the chip's compute or memory bandwidth. Decode
> extracts ~43 GB/s of a ~100 GB/s DRAM interface because expert reads are
> served from the internal SSD at ~3.4 GB/s (its measured scattered-read
> ceiling). Faster storage or a resident pool, not more parallelism, is what
> would move the number. See
> [Qwen 3.6 Performance](Qwen-3.6-Performance) and the
> [FAQ](FAQ).
>
> NVMAI minimizes resident model memory by keeping routed experts on SSD and
> loading only the experts selected for each token. Quantization, prompt
> length, SSD performance, memory pressure, and host load all affect speed.

## Choose a path

| Goal | Read |
| --- | --- |
| Install and run Qwen locally | [Getting Started](Getting-Started) |
| Connect OpenCode or another OpenAI client | [OpenAI-Compatible Server](OpenAI-Compatible-Server) |
| Select context, sampling, cache, and prefill settings | [Runtime Controls](Runtime-Controls) |
| Understand SSD streaming and Qwen's hybrid layers | [System Design](System-Design) |
| Compare current and historical performance | [Benchmarks](Benchmarks) |
| Reproduce a result | [Benchmarking Guide](Benchmarking-Guide) |
| Review accepted and rejected optimizations | [Optimization Journey](Optimization-Journey) |

## Supported platform

- Apple M1 through M5
- macOS 26 or later with Metal 4
- Apple Swift 6.3.3 or a newer compatible toolchain
- Qwen 3.6 35B-A3B in 4-bit or 8-bit quantization; 6-bit was withdrawn in 3.9
- Text and function-tool-call generation; no image or audio input
- Context choices from 4K through Qwen's full 262,144-token window using FP16
  KV state

The server binds to `127.0.0.1` and intentionally has no authentication or
TLS. Never expose it through a proxy or tunnel.

## Attribution

NVMAI is a focused fork of
[drumih/turbo-fieldfare](https://github.com/drumih/turbo-fieldfare). The
foundational Qwen integration was authored by
[NeelM0906](https://github.com/NeelM0906) in
[upstream pull request #29](https://github.com/drumih/turbo-fieldfare/pull/29).
