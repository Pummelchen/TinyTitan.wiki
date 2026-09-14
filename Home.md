<p align="center">
  <img width="420" alt="TinyTitan — the fastest SSD streamer for AI on Mac"
       src="assets/tinytitan-hero.png" />
</p>

# TinyTitan Wiki

TinyTitan runs compatible **Qwen-based MoE and dense text models** locally on Apple
Silicon using native Swift, Metal, and SSD-streamed mixture-of-experts weights.
Because the experts are streamed rather than resident, it runs models far larger
than the machine's RAM. It provides a Mac app, a CLI, and a loopback
OpenAI-compatible server.

> [!IMPORTANT]
> Current installers support text-only Qwen-based models at 4-bit and 8-bit:
> Qwen3.8-Flash-Next 125B-A6B, KAT-Coder-V2.5-Dev 35B-A3B, Qwen-AgentWorld
> 35B-A3B, Ornith 1.5 35B-A3B and Qwen 3.6 35B-A3B, plus the dense Qwen 3.5
> 2B/4B/9B on either engine. Ornith 1.5 8-bit is the default install and the
> default golden target. Six-bit support was withdrawn in 3.9. Vision is not
> included for any model; native MTP drafts are optional, experimental, and
> disabled by default.

## Start here

1. Check the requirements and install a model with [Getting Started](Getting-Started).
2. Run a local prompt with `TinyTitanCLI` or launch `TinyTitanMac`.
3. To connect Codex, Qwen Code, OpenCode, or another client, use the
   [local server guide](OpenAI-Compatible-Server).
4. Start with 8-bit, standard responses, and Thinking off; change one control
   at a time with [Runtime Controls](Runtime-Controls).

## Guides

| Goal | Page |
| --- | --- |
| Install and run TinyTitan | [Getting Started](Getting-Started) |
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
  (35B 8-bit), about 162 GB for Qwen3.8-Flash-Next 4-bit, or about 220 GB for
  its 8-bit build — each carries its own hashed n-gram table, 95 GB on its own
- RAM is not the limit that model size is: the 125B model runs on 24 GiB
  because only a bounded slice of its experts is resident
- One model process at a time

The server binds only to `127.0.0.1` and has no authentication or TLS. Never
proxy, tunnel, or expose it to another host.
