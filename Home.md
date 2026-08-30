<img src="assets/wordmark.svg" alt="NVMAI" height="34">

# NVMAI Wiki

NVMAI runs compatible **Qwen-based MoE text models** locally on Apple Silicon
using native Swift, Metal, and SSD-streamed mixture-of-experts weights. Because
the experts are streamed rather than resident, it runs models far larger than
the machine's RAM. It provides a Mac app, a CLI, and a loopback
OpenAI-compatible server.

> [!IMPORTANT]
> Current installers support text-only Ornith 1.5 35B-A3B and Qwen 3.6 35B-A3B
> in 4-bit and 8-bit, and Qwen3.8-Flash-Next 125B-A6B in 4-bit. Ornith 1.5
> 8-bit is the default. Six-bit support was withdrawn in 3.9. Vision is not
> included for any model; native MTP drafts are optional, experimental, and
> disabled by default.

## Start here

1. Check the requirements and install a model with [Getting Started](Getting-Started).
2. Run a local prompt with `NVMAICLI` or launch `NVMAIMac`.
3. To connect Codex, Qwen Code, OpenCode, or another client, use the
   [local server guide](OpenAI-Compatible-Server).
4. Start with 8-bit, standard responses, and Thinking off; change one control
   at a time with [Runtime Controls](Runtime-Controls).

## Guides

| Goal | Page |
| --- | --- |
| Install and run NVMAI | [Getting Started](Getting-Started) |
| See supported capabilities | [Features](Features) |
| Start the API or a coding CLI | [Local Server](OpenAI-Compatible-Server) |
| Choose context, sampling, and memory settings | [Runtime Controls](Runtime-Controls) |
| Understand the runtime | [System Design](System-Design) |
| Read or reproduce measurements | [Benchmarks](Benchmarks) · [Benchmarking Guide](Benchmarking-Guide) |
| Solve common problems | [FAQ](FAQ) |
| Review releases | [Changelog](Changelog) |

## Requirements

- Apple M1 through M6
- macOS 26 or later
- Swift 6.3 or later
- SSD space for the installation: roughly 19.5 GB (35B 4-bit), 36.9–37.8 GB
  (35B 8-bit), or about 161 GB for Qwen3.8-Flash-Next 4-bit, whose hashed
  n-gram table alone is 95 GB
- RAM is not the limit that model size is: the 125B model runs on 24 GiB
  because only a bounded slice of its experts is resident
- One model process at a time

The server binds only to `127.0.0.1` and has no authentication or TLS. Never
proxy, tunnel, or expose it to another host.
