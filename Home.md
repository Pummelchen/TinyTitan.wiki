# NVMAI Wiki

NVMAI runs compatible **Qwen3.5-MoE 35B-A3B text models** locally on Apple
Silicon using native Swift, Metal, and SSD-streamed mixture-of-experts weights.
It provides a Mac app, a CLI, and a loopback OpenAI-compatible server.

> [!IMPORTANT]
> Current installers support text-only Ornith 1.5 and Qwen 3.6 in 4-bit and
> 8-bit. Ornith 1.5 8-bit is the default. Six-bit support was withdrawn in 3.9.
> Ornith vision is not included; its native MTP draft is optional,
> experimental, and disabled by default.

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
| Review v4.2 runtime experiments | [v4.2 Experiments](V4.2-Experiments) |
| Solve common problems | [FAQ](FAQ) |
| Review releases | [Changelog](Changelog) |

## Requirements

- Apple M1 through M5
- macOS 26 or later
- Swift 6.3 or later
- SSD space for a roughly 19.5 GB 4-bit or 36.9–37.8 GB 8-bit installation
- One model process at a time

The server binds only to `127.0.0.1` and has no authentication or TLS. Never
proxy, tunnel, or expose it to another host.
