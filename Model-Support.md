<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# Model Support

Which model runs on which engine. Since 7.4, **every model is an engine plugin
(TPP/1)**: one standalone plugin target per model, resolved through
`PluginRegistry`. An install no shipped plugin claims is refused by name —
there is no fallback engine.

*Last verified: 2026-11-28 against `registry/registry.json`,
`tools/install_models.sh`, `tools/server_launcher.sh` and the README's matrix
statement, on `main` after the 2026-11-28 merge.*

## The shipped matrix

| Model | Bits | Engine plugin | Install key | Since |
| --- | --- | --- | --- | --- |
| Ornith 1.5 35B-A3B | 4 | `Ornith35B4BitPlugin` | `ornith` (also `ornith15`) | 4.0 |
| Inkling 2 Mini 26B-A5B, Unsloth | UD-Q4_K_XL (`.ssdai`) | `Inkling2GGUFQ4Plugin` (`--kv-bits 4\|8\|16`, multi-slot) | `inkling-q4-k-xl-unsloth` | 7.3 |
| Inkling 2 Mini 26B-A5B, Original | NVFP4/MXFP8 (`.ssdai`) | `Inkling2NVFP4Plugin` (`--kv-bits 4\|8\|16`, multi-slot) | `inkling2mini` | 7.3 |

No additional models beyond the Qwen 4 qualification are planned for 7.5. New
models are accepted only through a fully working pull request using the
[LLM plugin specification](https://github.com/Pummelchen/TinyTitan/blob/main/docs/plugin-api-v1.md).
**Release 7.5 narrows the matrix to these three installs and starts the
long-term support (LTS) line** (see the README and [Home](Home)).

### Qwen 4 35B-A3B (post-7.5, TT-149 — qualified)

| Model | Bits | Engine plugin | Install key | State |
| --- | --- | --- | --- | --- |
| Qwen 4 35B-A3B | routed experts 4, rest 8, fp16 n-gram table | `Qwen4Flash35BPlugin` | `qwen4-35b` | Qualified 2026-12-04: golden, API 10/10, 8.4 tok/s at 12G/256K |

The Qwen 4 route is text-only: the checkpoint has a 27-layer vision tower, but
the converter excludes it and the server does not implement image/video input
(TT-148). Its native window is 1,048,576 tokens; reasoning is
`low|high|xhigh` with `high` the default, and the two sampling rows follow the
published card. Native 1M loads at a measured 12.59G floor with 4-bit KV; the
ANE prefill is 1.28x faster at 6K but its greedy output is not identical, so it
is rejected on quality and kept as `ane_prefill-rejected`. See `docs/qwen4-35b-a3b.md` in the repository.

## Left the matrix (owner decision, 2026-11-27)

The retired families' engines and converters left the tree with TT-142
(2026-11-28); their history is in the release Changelog and the git record:

- Qwen 3.5 2B / 4B / 9B (dense) — the dense GPU/CPU engines went with them
- Qwen 3.6 35B-A3B and Qwen-AgentWorld 35B-A3B
- KAT-Coder-V2.5-Dev 35B-A3B
- Qwen3.8-Flash-Next 125B-A6B, including its experimental as-is GGUF route
- Ornith 1.5 122B and Ornith 1.5 35B-A3B 8-bit (8-bit is not shipped)
- K2-Horizon-MoVA 36B-A4B, NVIDIA Nemotron 3.5 Bolt, Laguna-S-2.1

The shared rule: **a retired model returns only through a fully working pull
request using the LLM plugin specification**, never from a plan.

## Reading the notes

- **6-bit** is a withdrawn legacy format and no longer loads.
- **Vision** is not included for any model.
- Speeds and Terminal-Bench scores per model are in the README's
  [benchmark table](https://github.com/Pummelchen/TinyTitan#benchmarks) and on
  [Benchmarks](Benchmarks).
