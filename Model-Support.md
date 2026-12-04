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

Ornith also serves image input: its 333-tensor vision sidecar is copied into
the install and `api-feature-check --media` is **11/11** (a red PNG answers
"Red"). Inkling's class-token tower and image marker are verified; its installs
are downloading.

No additional models beyond the Qwen 4 qualification are planned for 7.5. New
models are accepted only through a fully working pull request using the
[LLM plugin specification](https://github.com/Pummelchen/TinyTitan/blob/main/docs/plugin-api-v1.md).
**Release 7.5 narrows the matrix to these three installs and starts the
long-term support (LTS) line** (see the README and [Home](Home)).

### Qwen 4 35B-A3B (post-7.5, TT-149; re-quantified in TT-150)

| Model | Bits | Engine plugin | Install key | State |
| --- | --- | --- | --- | --- |
| Qwen 4 35B-A3B | routed experts 4, rest bf16, fp16 n-gram table | `Qwen4Flash35BPlugin` | `qwen4-35b` | Qualified 2026-12-04: golden, API 11/11 (incl. image), 6.21 tok/s at 12G/256K, 15.06G 1M floor |

The owner changed the recipe on 2026-12-04 from 8-bit rest to the checkpoint's
own bf16 for every non-expert weight; the n-gram table stays fp16. The 4E-16R
qualification is golden-identical, API 11/11 (including image input), 6.21 tok/s
at 12G/256K and a 15.06G 1M floor; the 8-bit-rest build's 8.4 tok/s and 12.59G
floor are the superseded predecessor measurement.
Image input is live: the native tower, PIL-exact resize, `<|image_pad|>`
expansion, per-chunk embedding injection and OpenAI/Anthropic/Responses image
parts pass a live red-PNG check. Ornith shares the tower; Inkling's class-token
tower is reference-exact but its prompt marker path is still open. Video is not
implemented (TT-148). Its native window is 1,048,576 tokens; reasoning is
`low|high|xhigh` with `high` the default, and the two sampling rows follow the
published card. The ANE prefill is 1.28x faster at 6K but its greedy output is
not identical, so it is rejected on quality and kept as `ane_prefill-rejected`.
See `docs/qwen4-35b-a3b.md` and `docs/plan-qwen4-vision.md` in the repository.


## Media support (2026-12-04)

| Install | Image | Video | PDF |
| --- | --- | --- | --- |
| Qwen 4 35B-A3B 4E-16R | **live**, `api-feature-check --media` 11/11 | code wired; live gate pending | 4K page rendering, unit-tested; live gate pending |
| Ornith 1.5 35B-A3B 4-bit | **live**, 11/11 | code wired; live gate pending | generic image path; live gate pending |
| Inkling 2 Mini UD-Q4_K_XL | tower and marker verified; install interrupted | not supported (no protocol) | renders to images; unverified |
| Inkling 2 Mini NVFP4 | same, not installed | not supported | same |

PDF is not a native tensor input: `PDFPageRenderer` renders each page at up to
4K and the page image goes through the vision tower. Video samples frames with
AVFoundation (2 fps, 4–768 frames), packs temporal pairs, and attends per frame
with timestamped group markers. The full remaining list and the resume prompt
are in `docs/handover-vision-media.md`.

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
