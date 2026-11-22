<p align="center">
  <img width="420" alt="TinyTitan — the fastest SSD streamer for AI on Mac"
       src="https://github.com/user-attachments/assets/5a8667ac-3403-48e8-9a42-53738013df9a"
</p>

# TinyTitan Wiki

TinyTitan runs a **wide range of open-weight LLMs** — mixture-of-experts and
dense — locally on Apple Silicon using native Swift, Metal, and SSD-streamed
mixture-of-experts weights.
It is built for every M-series Mac. With RAM to spare it keeps more of the
model resident and runs as a fast local engine, made to match or beat the
established Apple Silicon engines on the models it supports: head to head with
llama.cpp's Metal build it measured **1.26–1.40× faster** on decode and prefill
(Inkling 2 Mini, 24 GB M3). With less RAM, because the experts are streamed
rather than resident, it still runs models far larger than the machine's memory.
It provides a CLI, an installer/repacker, and a loopback OpenAI-compatible
server.

> [!IMPORTANT]
> TinyTitan supports a wide range of open-weight text models at 4-bit and 8-bit,
> from small dense models to MoE models far larger than the Mac's RAM. The
> [Model Support](Model-Support) page shows which release line runs each model; the
> current speeds are the benchmark table in the
> [README](https://github.com/Pummelchen/TinyTitan#benchmarks). Vision input is
> not included; native MTP drafts are optional and experimental.

> [!NOTE]
> **New in 7.0 — one engine per model.** The engine is organised as one
> `EngineVariant` target per (model, quantization) under `sources/Engines/`,
> over a generic `TinyTitanCore` that carries no model knowledge, with a single
> registry (`registry/registry.json`) checked by `tinytitan catalog --check`.
> The registry ships **Ornith 1.5 35B-A3B 4-bit** (`Ornith35B4Bit`) and the
> dense Qwen 3.5 2B/4B/9B at 4- and 8-bit on both engines — the shared
> `DenseGPU` on the GPU and one per-width `CPUEngine` variant on the CPU,
> reached by the server, the CLI (`--engine cpu|gpu`) and the library. The dense
> records were qualified on 2026-11-20; 7.2 is the first release to carry them. Every other listed model still
> runs on the proven 6.x path. See the [Changelog](Changelog).

## Start here

**Nothing installed yet?** [Getting Started](Getting-Started) checks the Mac,
installs the engine and a model, and runs a first prompt.

**Already have a model?** Three commands get you an answer:

```bash
tools/install_models.sh                                     # what is installed
.build/release/TinyTitanCLI --model models/qwen3.5_4B_4Bit \
  --prompt "The capital of France is" --max-new 32 --temperature 0
tools/server_launcher.sh --client server --model qwen35-4b --bits 4   # the API
```

The model directory is whatever `tools/install_models.sh` reports as
`installed`. Generated text goes to **stdout** and timing to **stderr**, so a
pipeline sees only the answer. [Cookbook](Cookbook) has a copy-paste recipe for
each common task — serving the API, connecting a client, JSON output, memory,
long context, the CPU engine, repairing a moved model — and says what you should
see.

*Last verified: 2026-09-28 by running these three commands on macOS 27.0 /
Swift 6.4 / arm64. A `--client codex|zed|…` launch additionally rewrites that
client's own provider config, so it was not run here. The 7.0 routing description
below is current as of 2026-11-20.*

Then, in this order:

1. [Getting Started](Getting-Started) — requirements, install, first run.
2. [Installation and Configuration](Installation-and-Configuration) — the model
   catalogue, environment variables, and every tool's own flags.
3. [Cookbook](Cookbook) — the task you are trying to do right now.
4. Start with 8-bit, standard responses, and Thinking off; change one control at
   a time with [Runtime Controls](Runtime-Controls).

## Guides

| Goal | Page |
| --- | --- |
| Install TinyTitan, or build it from source | [Getting Started](Getting-Started) |
| Configure it: model installs, environment variables, launcher and tool flags | [Installation and Configuration](Installation-and-Configuration) |
| Do a specific task, with copy-pasteable commands | [Cookbook](Cookbook) |
| Start the API, or connect a coding client or SDK | [Local Server and API](OpenAI-Compatible-Server) |
| Choose context, sampling, memory, thinking and engine settings | [Runtime Controls](Runtime-Controls) |
| See supported capabilities and their limits | [Features](Features) |
| Understand the runtime | [System Design](System-Design) |
| Solve common problems | [FAQ](FAQ) |
| Know what performance to expect | [Benchmarks](Benchmarks) · [Benchmarking Guide](Benchmarking-Guide) |
| Run DeepSeek Harness with local models | [TinyTitan Plugin](TinyTitan-Plugin) |
| See what changed in each release | [Changelog](Changelog) |
| Look at open work | [Project Tracker](Project-Tracker) |

## Requirements

- Apple Silicon (`arm64`), M1 or newer. Every published measurement comes from one
  M3, so the wider range is design intent rather than a tested result — nothing is
  known to be wrong on the other chips, and nothing has been run on them
- macOS 26 or later. Building from source additionally needs **Xcode 27 with
  Swift 6.4** — the only supported toolchain
- SSD space for the installation: roughly 19.5–20.0 GB (35B 4-bit), 36.9–41.0 GB
  (35B 8-bit), about 164 GB for Qwen3.8-Flash-Next 4-bit, or about 220 GB for
  its 8-bit build — each carries its own hashed n-gram table, 95.4 GiB
  (102.4 GB) for the 125B
- RAM is not the limit that model size is: the 125B model runs on 24 GiB
  because only a bounded slice of its experts is resident
- One model process at a time

The server binds only to `127.0.0.1` and has no authentication or TLS. Never
proxy, tunnel, or expose it to another host.
