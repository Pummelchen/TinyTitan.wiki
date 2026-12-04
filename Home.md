<p align="center">
  <img width="420" alt="TinyTitan — the fastest SSD streamer for AI on Mac"
       src="https://github.com/user-attachments/assets/5a8667ac-3403-48e8-9a42-53738013df9a"
</p>

# TinyTitan Wiki

TinyTitan runs **Ornith 1.5 35B-A3B 4-bit and the two Inkling 2 Mini installs**
locally on Apple Silicon, using native Swift, Metal, and SSD-streamed
mixture-of-experts weights. The 35B model runs on a 24 GB Mac because its experts
are streamed rather than resident; the Inklings run at a fast local engine's
pace. It is built for every M-series Mac and provides a CLI, an
installer/repacker, and a loopback OpenAI-compatible server.

Head to head with llama.cpp's Metal build on the same files, the Inkling 2 Mini
path measured **26–40% faster** in the final paired rounds — decode 1.27–1.39×,
prefill 1.26–1.40× on a 24 GB M3. Those figures come from a long series of
paired, parity-checked optimization runs for Apple Silicon: every change kept
token identity before it was kept. The shipped default, Ornith 1.5 35B-A3B
4-bit, decodes at **21.7 tok/s** on the same Mac. Every number is a measurement
on one machine, not a ceiling — [Benchmarks](Benchmarks) has the protocol, and
the [Benchmarking Guide](Benchmarking-Guide) measures your own.

> [!IMPORTANT]
> **Release 7.5 narrows the matrix to three installs: Ornith 1.5 35B-A3B
> 4-bit and the two Inkling 2 Mini installs** (UD-Q4_K_XL, and the original
> NVFP4/MXFP8 checkpoint). A family outside that set is not a supported route;
> one returns only through a fully working pull request using the LLM plugin
> specification. Vision input is not supported —
> every other API surface is. Qwen 4 35B-A3B was added after 7.5 as TT-149 and
> moved to 4-bit experts / bf16 rest in TT-150 and is qualified: 6.21 tok/s at
> 12G/256K, a 15.06G 1M floor, and image input live (API 11/11). Video is still
> open in TT-148. Qwen 4 and Ornith serve images now; **v7.5.1, shipping in a
> few hours, adds Qwen 4 35B-A3B plus image, video and PDF input** (video and
> PDF live gates are the last step; see `docs/handover-vision-media.md`). 8-bit Ornith is not
> shipped. The [Model Support](Model-Support) page tracks the release line, and
> the current speeds are the benchmark table in the
> [README](https://github.com/Pummelchen/TinyTitan#benchmarks).

> [!NOTE]
> **Planned for 7.5 — one engine plugin per model, and nothing else in the
> shipped tree.** Each of the three installs is a standalone TPP/1.1 plugin
> target under `sources/Plugins/` over `TinyTitanPluginAPI` and a generic
> `TinyTitanCore`, checked by `tinytitan catalog --check` and
> `TinyTitanCLI plugin-check`; an install no plugin claims is refused by name.
> The Inklings serve `--kv-bits 4|8|16` affine KV caches and multi-slot
> concurrency, and the launcher (`tools/server_launcher.sh`) also offers Context
> (`16K`–`2M`, auto-enabling YaRN above 256K) and KV-precision selection.
> **Release 7.5 is the long-term support (LTS) line.** No new features or LLM
> models are planned. New models are accepted only through a fully working pull
> request using the
> [LLM plugin specification](https://github.com/Pummelchen/TinyTitan/blob/main/docs/plugin-api-v1.md).
> Beyond that, future resources go into
> **[TinyTitan Datacenter](https://github.com/Pummelchen/TinyTitan_Datacenter)**
> and the main project **[XAIOS](https://github.com/Pummelchen/XAIOS)**. See the
> [Changelog](Changelog).

## Start here

**Nothing installed yet?** [Getting Started](Getting-Started) checks the Mac,
installs the engine and a model, and runs a first prompt.

**Already have a model?** Three commands get you an answer:

```bash
tools/install_models.sh                                     # what is installed
.build/release/TinyTitanCLI --model models/ornith-1.5_35B_A3B_4Bit \
  --prompt "The capital of France is" --max-new 32 --temperature 0
tools/server_launcher.sh --client server --model ornith15    # the API
```

The model directory is whatever `tools/install_models.sh` reports as
`installed`. Generated text goes to **stdout** and timing to **stderr**, so a
pipeline sees only the answer. [Cookbook](Cookbook) has a copy-paste recipe for
each common task — serving the API, connecting a client, JSON output, memory,
long context, repairing a moved model — and says what you should
see.

*Last verified: 2026-11-28 (`v7.4.1` on macOS 27 / Swift 6.4 / arm64). The 7.5
matrix and routing above are the next release; the current published release is
`v7.4.1`.*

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
| See what changed in each release | [Changelog](Changelog) |
| Look at open work | [Project Tracker](Project-Tracker) |

## Requirements

- Apple Silicon (`arm64`), M1 or newer. Every published measurement comes from one
  M3, so the wider range is design intent rather than a tested result — nothing is
  known to be wrong on the other chips, and nothing has been run on them
- macOS 26 or later. Building from source additionally needs **Xcode 27 with
  Swift 6.4** — the only supported toolchain
- SSD space for the installation: about 19.5 GB (Ornith 1.5 35B-A3B 4-bit),
  16.5 GB (Inkling 2 Mini UD-Q4_K_XL) or 18.2 GB (Inkling 2 Mini original)
- RAM is not the limit that model size is: the 35B model runs on 24 GiB because
  only a bounded slice of its experts is resident
- One model process at a time

The server binds only to `127.0.0.1` and has no authentication or TLS. Never
proxy, tunnel, or expose it to another host.
