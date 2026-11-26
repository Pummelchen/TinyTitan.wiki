<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# Model Support

Which release line runs which model. A 7.x release keeps the 6.x engine path
live, so a model that 6.x ran still runs in 7.x. The difference is the engine
that serves it: either a **7.0 variant engine** (one `EngineVariant` per model
and quantization, qualified against a golden) or the **retained 6.x path**.

*Last verified: 2026-11-26 against `registry/registry.json`, the server's
`ModelCatalog`, the CLI's model routes and the release Changelog, at 7.4.1.*

## Overview

| Model | Bits | 6.x (6.0–6.3) | 7.x (7.0–7.4) | Engine in 7.x | Since |
| --- | --- | :---: | :---: | --- | --- |
| Qwen 3.5 2B / 4B / 9B (dense) | 4, 8 | ✅ | ✅ | 7.0 variants: `DenseGPU` on the GPU and a per-width `CPUEngine` on the CPU (shipped in 7.2) | 5.2 |
| Ornith 1.5 35B-A3B | 4 | ✅ | ✅ | 7.0 variant `Ornith35B4Bit` | 4.0 |
| Ornith 1.5 35B-A3B | 8 | ✅ | ✅ | Retained 6.x path | 4.0 |
| Qwen 3.6 35B-A3B | 4, 8 | ✅ | ✅ | Retained 6.x path | before 4.0 |
| Qwen-AgentWorld 35B-A3B | 4, 8 | ✅ | ✅ | Retained 6.x path | 5.0.1 |
| KAT-Coder-V2.5-Dev 35B-A3B | 4, 8 | ✅ | ✅ | Retained 6.x path | 5.4 |
| Qwen3.8-Flash-Next 125B-A6B | 4, 8 | ✅ | ✅ | Retained 6.x path | 5.0 |
| Qwen3.8-Flash-Next 125B-A6B, UD-IQ3_XXS GGUF as-is (experimental, CLI only) | GGUF | ✅ (6.3) | ✅ | Retained 6.x path | 6.3 |
| Ornith 1.5 122B | 4, 8 | ✅ (6.2+) | ✅ | Retained 6.x path | 6.2 |
| K2-Horizon-MoVA 36B-A4B | 4, 8 | ✅ (6.2+) | ✅ | Probe backend (`K2ProbeBackend`) | 6.2 |
| NVIDIA Nemotron 3.5 Bolt 74B-A9B (CLI only) | 4, 8 | ✅ (6.2+) | ✅ | Its own CLI path (`NemotronModel`) | 6.2 |
| Laguna-S-2.1 118B-A8B (decode probe; not served) | 4, 8 | ✅ (6.2+) | ✅ | Decode probe in `TinyTitanBench` | 6.2 |
| Inkling 2 Mini 26B-A5B, Unsloth (`inkling-q4-k-xl-unsloth`) | UD-Q4_K_XL (`.ssdai`) | — | ✅ (7.4) | 7.4 plugin `Inkling2GGUFQ4Plugin` (`--kv-bits 4|8|16`, multi-slot) | 7.3 |
| Inkling 2 Mini 26B-A5B, Original (`inkling2mini`) | NVFP4/MXFP8 (`.ssdai`) | — | ✅ (7.4) | 7.4 plugin `Inkling2NVFP4Plugin` (`--kv-bits 4|8|16`, multi-slot, opt-in MTP) | 7.3 |

✅ runs in that line · — not available in that line · **Since** is the first
release that ran the model.

## Reading the table

- **7.x only:** Inkling 2 Mini, in both forms. There is no 6.x release that runs
  it.
- **6.x and 7.x on the same path:** every row marked *Retained 6.x path*. The
  7.x release carries that engine unchanged, so behaviour and speed match the
  last 6.x release apart from fixes listed in the [Changelog](Changelog).
- **6.x and 7.x on a new engine:** the dense Qwen 3.5 family and Ornith 1.5
  35B-A3B 4-bit. In 7.x these run on a qualified variant engine, and their
  goldens are checked at every release.
- **6-bit** is a withdrawn legacy format and no longer loads in either line.
- **Vision** is not included for any model.

Speeds and Terminal-Bench scores per model are in the README's
[benchmark table](https://github.com/Pummelchen/TinyTitan#benchmarks) and on
[Benchmarks](Benchmarks).
