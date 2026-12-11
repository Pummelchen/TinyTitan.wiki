<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# Changelog

> The project was called NVMAI until 2026-09-14, when it was renamed to
> TinyTitan. Entries below keep the name each release shipped under, and
> their links still resolve (GitHub redirects the old repository name).

Compact user-facing release history. Follow the linked GitHub releases for
complete source changes and assets.

## 7.6.4 (LTS) — the media shapes the clients actually send

Tagged `v7.6.4` on 2026-12-10; **no GitHub Release is published for it yet** — the newest published release is [v7.6.3 LTS](https://github.com/Pummelchen/TinyTitan/releases/tag/v7.6.3).

- **PDF pages render at 1024 px on the long edge by default** (was 512). At 512 the model invented `88472913` for a page whose only answer was 6-point "WALRUS-7"; at 1024 it read the code. `TINYTITAN_PDF_PAGE_EDGE` (512…2048) keeps the cheap raster reachable; the cost on that page was 206 → 766 prompt tokens and 411 s → 1321 s.
- **A PDF sent as an `image_url` part is rendered** — the shape Aider and every litellm-backed client send. It was refused as a bad image, so those PDF rows could only pass by reading the filename.
- **The nested `file` part is accepted** — OpenAI's Chat shape `{"type":"file","file":{"file_data":...}}`, which OpenCode sends. Only the top-level Responses shape was read, so every OpenCode document failed with "file content part has no file_data". The part now routes by the data URL's MIME: PDF pages, image or video, and a mislabelled payload is refused rather than misread.
- **GIF images are accepted** (the whitelist was PNG, JPEG and WebP), and **an unknown tool name no longer aborts the turn** — the call is returned and the client decides, instead of a 500 `unknown_tool`.
- **The corpus is named by CRC32** and `media_test/manifest.json` is the only place the subject lives: a name like `apple.jpg` answered the question by itself, measured against the API with no attachment at all. The client matrix drives all twelve clients, and a client with no video attachment path is recorded `unsupported` rather than as a failed model run.

## 7.6.3 (LTS) — Inkling installs extract their vision sidecar (#38)

[Release v7.6.3 LTS](https://github.com/Pummelchen/TinyTitan/releases/tag/v7.6.3)

- **Both Inkling 2 Mini installs now extract their vision sidecar.** Their direct `repack` path leaves the installer's Python variable unset, so the sidecar step printed the "installed without the vision sidecar" warning instead of extracting. The helper now resolves the interpreter itself (and names the retry command when no usable Python exists). Qwen 4 and Ornith were already correct in 7.6.2.
- No other change: 7.6.2 carries the capability listing, `--max-request-mib`, the Metal vision tower and bounded media decoding.

## 7.6.2 (LTS) — Every fresh install includes its vision tower (#38)

[Release v7.6.2 LTS](https://github.com/Pummelchen/TinyTitan/releases/tag/v7.6.2)

- **Fresh installs include the vision sidecar for every shipped family.** `tools/install_models.sh` now runs `tools/extract_qwen4_vision.py` with each family's pinned repository and revision as the final step: Qwen 4 (333 tensors), Ornith 1.5 (333) and both Inkling 2 Mini installs (422). That is a 0.6-1 GB range fetch; the model download is not repeated. Without it a fresh install was correctly but silently advertised as text-only.
- **A missing sidecar is no longer silent.** The server logs the install path and the extract command; `GET /v1/models` keeps reporting the truth (`vision: false`).

## 7.6.1 (LTS) — Multimodal discovery, a Metal vision tower, and media of any size

[Release v7.6.1 LTS](https://github.com/Pummelchen/TinyTitan/releases/tag/v7.6.1)

- **Clients can discover media (#37).** `GET /v1/models` reports context, input modalities and `capabilities.vision/video/pdf` per install, derived from the plugin and its sidecar; `--max-request-mib` (default 16, use 64 for video) replaces the 1 MiB body ceiling that refused a real image turn with 413.
- **The vision tower runs on Metal.** GEMMs, softmax and per-head attention through MetalPerformanceShaders, CPU kept as the oracle: 135.5 s → 24.6 s end-to-end for one photo, vision encode ~118 s → ~7.3 s, max |diff| 9.9e-06 and identical answers.
- **Arbitrary media sizes.** Images decode at most 2× the processor's target edge, video frames within their per-frame budget, PDFs at 512 px / 32 pages; a container AVFoundation refuses falls back to one ffmpeg transcode; media a template leaves unmarked is appended (fixes Cline).
- **Twelve client recipes** in `plugins/tinytitan-clients/`, a client × media harness, and the wiki [Multimodal Input](Multimodal-Input) page.
- **ANE for media investigated, not enabled** (no sidecar; quality gate; shape eligibility) — `docs/ane-media-prefill-verdict.md`.
- Verified: lint 19/19, `api-feature-check --media --video --pdf` 13/13, the 75-file corpus, and the capability + Metal-parity tests.

## 7.6 (LTS) — Multimodal (Image, Video, PDF), TPP/1.2 plugin contract, and Qwen 4 35B-A3B

[Release v7.6 LTS](https://github.com/Pummelchen/TinyTitan/releases/tag/v7.6)

- **Long-Term Support (LTS) release.** Full 4-install shipped matrix live-verified across text, tools, thinking, Anthropic, Responses, and multimodal inputs: **Ornith 1.5 35B-A3B 4-bit** (image, video, PDF), **Qwen 4 35B-A3B 4E-16R** (image, video, PDF), **Inkling 2 Mini UD-Q4_K_XL** (image, PDF), and **Inkling 2 Mini NVFP4** (image, PDF).
- **TinyTitan Plugin Protocol v1.2 (`TPP/1.2`).** Added explicit `imageInput`, `videoInput`, and `pdfInput` capability declarations to `ParameterSupport` and enforced `media-contract` conformance in `PluginConformance`.
- **Inkling 2 Mini multimodal & 1M-context fixes.** Added bare `<|unused_200054|>` image marker expansion and `MediaEmbeddings` injection to both Inkling plugins, and fixed `no free expert slot in layer N` at `expert_slots=8` (14G/1M) by waiting for in-flight prefetches to land before retrying eviction.
- **Tooling & OpenCode.** Added `--video` and `--pdf` rows to `tools/api-feature-check.py`, tuned `PDFPageRenderer.defaultMaxEdge` to `512` px, fixed `tools/install_models.sh` sourcing, and updated `plugins/opencode-tinytitan/opencode.json` for all 4 installs.

## 7.5 — Standalone TPP/1.1 plugins, native 1M Inkling context, and audit closeout

[Release v7.5](https://github.com/Pummelchen/TinyTitan/releases/tag/v7.5)

- Narrowed the shipped matrix to the three verified `.ssdai` plugins: **Ornith 1.5 35B-A3B 4-bit** (`Ornith35B4BitPlugin`), **Inkling 2 Mini UD-Q4_K_XL (Unsloth)** (`Inkling2GGUFQ4Plugin`), and **Inkling 2 Mini Original (NVFP4/MXFP8)** (`Inkling2NVFP4Plugin`). Retired the 6.x serving paths, dense Qwen 3.5 engines, K2-Horizon, Nemotron 3.5 Bolt, and DSH bundle (`TT-142`; `0` external `import TinyTitan` files remain).
- **Native 1M context for Inkling 2 Mini.** `TinyTitanServer`, `TinyTitanCLI`, and `tools/server_launcher.sh` honour Inkling 2 Mini's native `1048576` context window with `--rope-scaling none` instead of forcing YaRN.
- **Interactive launcher context & KV controls + canonical OpenCode IDs.** `tools/server_launcher.sh` prompts for Context window (`16K`–`2M`, Custom, or Model default) and KV-cache precision (`8`/`4`/`16`), and OpenCode uses canonical API IDs (`inkling-2-mini-gguf-q4`, `inkling-2-mini-nvfp4`).
- **2026-11-26 repository audit closed (`AUD-0001`–`AUD-0119`).** All 119 findings resolved with regression tests.
- **v7.5 LTS benchmarks (24 GB M3, `--ram-budget 14G`, 256 greedy tokens):** Ornith 4-bit **17.0 tok/s**, Inkling Q4 **12.9 tok/s**, Inkling NVFP4 **9.1 tok/s**.

## 7.4.1 — Fix prompt-cache disk eviction wedge on missing entries (#35)

[Release v7.4.1](https://github.com/Pummelchen/TinyTitan/releases/tag/v7.4.1)

- **Prompt-cache disk eviction fix (#35).** `ServerPromptStateStore` and `PromptCheckpointStore` now treat `NSFileNoSuchFileError` / `ENOENT` during disk eviction or cleanup as already removed, releasing the ledger entry instead of wedging LRU eviction and logging `TinyTitan prompt_cache disk_write_failed` on every subsequent turn. Real permission or I/O refusals still keep their byte charge.

## 7.4 — Engine plugins (TPP/1.1), Inkling 2 Mini full support, and Engine 7 phase 2

[Release v7.4](https://github.com/Pummelchen/TinyTitan/releases/tag/v7.4)

- **TinyTitan Plugin Protocol v1.1 (`TPP/1.1`).** Every model installed on disk now runs through its own standalone compiled-in plugin (`Ornith35B4BitPlugin`, `DenseQwen35Plugin`, `Inkling2GGUFQ4Plugin`, `Inkling2NVFP4Plugin`, plus `TemplatePlugin` and an out-of-tree example). Plugins declare their parameter support (`PluginParameterGate` refuses explicit unsupported flags by name and announces default substitutions), reasoning levels, and `ChatDialect` (`ChatMLDialect`, `K2Dialect`, `InklingDialect`). `TinyTitanCLI plugin-check` validates plugins and installs against the conformance contract.
- **Inkling 2 Mini graduates from preview to full `.ssdai` plugins.** Both the original Hugging Face checkpoint (`inkling2mini`, NVFP4/MXFP8) and Unsloth's quant (`inkling-q4-k-xl-unsloth`, UD-Q4_K_XL) convert while downloading with zero source staging, ship golden baselines, pass `api-feature-check.py` 10/10, support **`--kv-bits 4|8|16` affine per-32-channel KV quantization** (default 8-bit is byte-identical to both 16-bit goldens and delivers up to 2.23×–2.94× faster decode at 256K), support `--max-concurrent-sequences` multi-slot batching, default to a 32K context under `--ram-budget` (preserving expert slots), and retire the legacy side routes. Word-wide CPU repack + E4M3 lookup tables cut NVFP4 repack off the critical path; an opt-in DSpark MTP speculative decode path (`TINYTITAN_INKLING_MTP=on`, default OFF) is verified byte-for-byte identical.
- **Ornith 1.5 35B-A3B 4-bit re-qualified at the 160-slot default.** Registry qualification updated from the old 32-slot `11.55 tok/s` to **15.69 tok/s** median (`14.31 / 15.69 / 15.80`) with byte-identical golden output.
- **Engine 7 phase 2.** External 6.x `import TinyTitan` sites dropped from 78 to 23; `TinyTitanVariants`, `TinyTitanCPUEngine`, `TinyTitanValidationSupport`, and the `TinyTitanServer` entry point no longer import `TinyTitan`.
- **Dense CPU (`--cpu`) tool calls & dense 4-bit GPU KV fix.** The dense CPU engine now renders tool templates and returns tool calls, and the dense 4-bit GPU decoder reads 8-bit K/V weights accurately.
  count, it answered `1, 2, 2, 3, 3, 7…`. The 2B, 4B and 9B 4-bit now answer as
  the CPU engine does. The 8-bit installs and the MoE models were not affected.
- **OpenCode lists Inkling 2 Mini.** `plugins/opencode-tinytitan/opencode.json`
  carries `inkling-2-mini` with five thinking levels.
- **Inkling-2-Mini GGUF: no fixed context cap.** The route was capped at 16K. It
  now takes the requested window (256K by default, up to the model's 1M) and
  allocates what the GPU can hold beside the weights, logging the result, so a
  long request is refused cleanly instead of failing with a Metal out-of-memory
  error. A 27K-token prompt answers like llama.cpp. On a 24 GB Mac the Q2 file
  gets the full 256K; the Q4 file gets about 26K.

## 7.3 — Inkling-2-Mini GGUFs run natively; dense Qwen 3.5 gets a 1M default

[Release v7.3](https://github.com/Pummelchen/TinyTitan/releases/tag/v7.3)

### Faster than llama.cpp on Apple Silicon

Inkling-2-Mini GGUFs now run on TinyTitan's own Swift/Metal decoder, and on
Apple Silicon they beat llama.cpp by **26–40%** in every final paired round, with
the same greedy tokens (96/96 on both files):

| 24 GB M3, same rounds | Q2_K_XL | Q4_K_XL |
| --- | ---: | ---: |
| Decode | **21.7 vs 16.8 tok/s — 1.28–1.31×** | **19.2 vs 14.2 tok/s — 1.34–1.38×** |
| Prefill, 64 tokens | **1.26–1.36× llama.cpp** | **1.26–1.28× llama.cpp** |
| Prefill, 512 tokens | **1.33–1.38× llama.cpp** | **1.39–1.40× llama.cpp** |

Measured paired against `llama-bench -ngl 99 -fa 1` (llama.cpp's Metal
backend) in the same rounds. The gain comes from kernels written for the
M-series GPU: per-tensor block decoders for IQ1–IQ4, K-quants, NVFP4 and
MXFP4; simdgroup-MMA tiles for prefill; a tiled attention kernel; and
parallel loop controllers.

- **Inkling-2-Mini GGUFs run natively (preview):** `--model <file.gguf>` runs
  Unsloth's `UD-Q2_K_XL` and `UD-Q4_K_XL` in place, from the CLI and the
  loopback server. The server route is text only (no tool calls or stop
  strings), serves one request at a time, and caps context at 16K.
- **Inkling-2-Mini from the original checkpoint (experimental):**
  `--model models/inkling-2-mini` runs the NVFP4/MXFP8 safetensors text-only,
  with experts streamed from disk.
- **Dense Qwen 3.5 gets a thresholded 1M default:** the dense GPU path now
  defaults to a 1M cap with a fixed 1M extension profile. Positions below the
  native 262K use native frequencies, so short answers are unchanged, and the
  cap only changes capacity. Rungs run 512K–16M. The dense CPU engine has no
  YaRN and stays at 262K.

## 7.2 — Ornith decode restored; dense Qwen 3.5 qualified and shipped

[Release v7.2](https://github.com/Pummelchen/TinyTitan/releases/tag/v7.2)

- **Ornith 4-bit honors the cache budget again:** the 7.0 variant had been
  loading a fixed 32-slot expert cache and ignored `--ram-budget` /
  `--expert-cache-slots`, so it decoded at ~7 tok/s against 6.x's ~21. The
  resolved slot count now reaches the variant's model load
  (`EngineFactory.buildModelWithSlots`); the corrected 192-token sweep is
  16.4 tok/s at 8G, 19.0 at 10G, 20.1 at 12G and 21.0–21.4 at 14G–max. The
  `ornith-4` golden is unchanged.
- **Stable log-softmax adopted:** `StableLogSoftmax` uses the
  arXiv:2610.31642 margin form and pins its `[9,-9,-9]` case; the CPU NLL
  scorer delegates to it. No logprobs API exists yet.
- **Dead declarations removed:** the three unreferenced deprecated helpers in
  the 6.x runtime and the Ornith/DenseGPU copies are gone (TT-050).
- **Dense Qwen 3.5 is qualified and registry-shipped:** twelve records (2B/4B/9B
  at 4 and 8 bits, CPU and GPU) carry the golden body SHA-256, a two-run
  64-token decode mean, hardware and date; six CPU goldens were captured with
  `tools/golden-baseline.sh --engine cpu`, and the release gate now checks both
  the GPU and CPU dense baselines. This release ships it.

## 7.1 — The CPU engine reaches the library and the CLI

[Release v7.1](https://github.com/Pummelchen/TinyTitan/releases/tag/v7.1)

- **The CPU engine reaches the library and the CLI:** `CPUModelBackend` moved to
  `TinyTitanCPUEngine`, `Session` runs over any backend, and the new public
  `CPUEngine` gives embedders the same facade as `Engine`. `TinyTitanCLI
  --engine cpu|gpu` selects it; the CPU backend now reports prefill/decode
  seconds. Dense 2B/4B/9B installs work on both engines from all three surfaces
  (TT-102).
- **The 7.0 factory surface ships in the library product:**
  `TinyTitanVariants` is part of the `TinyTitanLib` product, so the CLI and an
  embedder can construct a variant engine with `routingFactory` instead of
  reaching into the server (TT-101).
- **A local Apple M3 build:** `tools/build_m3.sh` builds every product with
  `-target-cpu apple-m3` / `-mcpu=apple-m3` into `.build/m3`, verifies the flags
  and arch, and is never wired into the release. A 3-pair 4B decode measured no
  difference outside noise; the shipped artifacts stay portable.
- **The DSH plugin pins harness 0.2.2-rc.5:** version, peers and support gate
  moved together; the rc.5 removal of `parentAgent` is handled through the
  session's `parentSession`/`delegationDepth`.
- **Gate and script audit for the four-target product:** `stdout-clean` walks
  the whole product closure, `library-facade` allowlists `CPUEngine`, the CPU
  verifier exercises `--engine cpu`, and the stale library module count is gone.
- **Dense installs repaired:** the 2B 4-bit/8-bit installs were rebuilt after
  the zeroed-payload defect (and the converter now probes content), and the 4B
  8-bit install was rebuilt from 99.98% zero blocks; parity and the dense
  goldens pass.
- **Startup aliases fixed:** `--model <id>@cpu` / `@gpu` resolves to the base
  catalog entry instead of failing as an unknown model id.
- **Shipped builds stay generic arm64:** both release builders refuse a
  `-target-cpu`/`-mcpu` flag, so the local M3 build cannot leak into a release.
- **Engine-agnostic server and shipped variant routing:** the server's engines
  are injectable and selectable per model through shared Core contracts. Ornith
  1.5 35B-A3B 4-bit and all six dense Qwen 3.5 installs now run on their shipped
  7.0 variant engines on CPU and GPU, including eager, managed and catalogue
  launches; other supported models retain their qualified 6.x path. Dense GPU is
  token-identical to the 6.x GPU oracle on every size/width, including the
  tool-prompt regression probe (Project Tracker TT-097).
- **Batched dense CPU prefill:** for prompts of 16+ tokens, each projection is dequantized once and multiplied with Accelerate SGEMM; smaller prompts and decode keep the per-token GEMV. Measured 1.7-2.9x at M=16 and 5.7-6.2x at M=64 on the projection/FFN microbenchmark, with 4/4 + 5/5 parity suites green. Full-model golden/timing is not checked (no dense installs).
- **Catalog cleanup:** removed `ornith15-bf16dense`, `ornith15-mtp` and `qwen36-mtp` from the installer and startup scripts. The shared catalog now drives identical model keys and display names across both (including width suffixes and legacy aliases), with 139/139 installer/launcher tests green.

- **Post-7.0 Ornith 4-bit performance investigation** (measured, no shipped change):
  a clean production run of v7.0 measured **19.65 tok/s** decode (12/12 verified,
  24 GB M3). Paired parity-checked A/B found the engine near-optimal — decode is
  GPU-compute bound with expert I/O ~100% hidden; the I/O knobs (page cache,
  readahead advice, immediate submission) and prefill chunk 2048 are all
  measured slower-or-neutral vs the shipped defaults. The GPU-occupancy lever (early attention-CB commit) was
  attempted and measured-rejected: +13% under swap load but -16% under clean
  conditions, so reverted. No accepted perf change; the engine is near-optimal
  clean. See `docs/perf-ornith-post7.md`.

## 7.0 — one engine per model: the EngineVariant redesign, shipping Ornith 1.5 35B-A3B 4-bit

[Release v7.0](https://github.com/Pummelchen/TinyTitan/releases/tag/v7.0)

- **The 7.0 architecture lands**: one engine path per (model, quantization)
  as an `EngineVariant` target under `sources/Engines/`, a generic
  `TinyTitanCore` with no model knowledge, and two new lint gates
  (`core-purity`, `variant-isolation`) that enforce the boundary.
- **One registry, checked**: `registry/registry.json` is the single
  inventory of supported pairs (9 models, 19 pairs), and
  `tinytitan catalog --check` refuses a missing target, an orphan variant,
  or a shipped-but-unqualified variant.
- **The shipped variant is Ornith 1.5 35B-A3B 4-bit** (`Ornith35B4Bit`):
  the GPU engine with SSD expert streaming, parity-verified against 6.x —
  identical greedy tokens on the same install (`OrnithParityTests`). About
  19.5 GiB installed; the qualification benchmark measured **11.55 tok/s**
  average decode (12.57 warm, 12/12 answers verified) on a 24 GB M3 — an
  earlier server-side measurement during the work was ~7.66 tok/s.
- **Dense Qwen 3.5 ports landed** (now served at runtime; dense qualification and shipping are TT-081):
  the 4B/9B variants at 4 and 8 bits produce greedy output identical to the
  6.x engine (`DenseParityTests`, all four passed); the release still ships only
  Ornith 4-bit.
- The 6.x runtime, CLI, server and installer keep working unchanged; the
  repacker's manifest `family` rawValue bug is fixed, and the full serial
  suite is green (2,372 tests).

## 6.3 — the as-is GGUF path, the Qwen3.8 4/8/16 install, opt-in drafting

[Release v6.3](https://github.com/Pummelchen/TinyTitan/releases/tag/v6.3)

- **The as-is GGUF path ships** (experimental, CLI only): a directory of
  Unsloth Qwen3.8-Flash-Next-UD-IQ3_XXS `.gguf` shards passed to `--model`
  runs in place with no conversion, same top-1/top-5 tokens as llama.cpp, at
  the converted model's speed (4.6-4.8 tok/s at 10-12 GB on a 24 GB M3).
- **Qwen3.8-Flash-Next ships two install types with fixed recipes**: the 4-bit
  build is the 4/8/16 hybrid (routed experts 4-bit, every resident tensor
  8-bit, n-gram fp16, about 164 GB); the 8-bit build is uniform. The MTP draft
  head is no longer an install type.
- **OpenCode shows every installer model**: the checked-in provider file lists
  all nineteen models the installer supports, keyed by the server's
  `/v1/models` ids; a missing install serves a 404 until installed.
- **Warm expert start** (`TINYTITAN_WARM_EXPERTS=<n>`, off by default) preloads
  the expert slot cache from the routing profile; **bf16-rest installs** run.
- **Wide verify** (`TINYTITAN_WIDE_VERIFY=1`, experimental): multi-row
  speculative drafting in the decode loop; identity not fully closed, text can
  change — off by default for that reason.
- The Qwen 4.0 Flash family is ported as a code path (no checkpoint published
  yet); the 2026-10-06 audit records were removed with their docs-gate
  machinery, and 38 unreferenced files were swept from the tree.

## 6.2 — bf16 dense blocks, Ornith 1.5 122B, and one DSH plugin

[Release v6.2](https://github.com/Pummelchen/TinyTitan/releases/tag/v6.2)

- **Attention, GDN and the shared expert can hold bf16 weights.** The runtime
  picks its kernels from each tensor's dtype, the repacker names promoted tensors
  in the manifest instead of widening a slot, and the bf16 prefill path issues one
  multirow GEMV per chunk instead of one per token.
- **Ornith 1.5 122B is supported at 4-bit and 8-bit**: hidden 3072 over 48 layers,
  256 experts top-8, one width per conversion, held to the 12 GB process target
  with 48/24 expert slots and its own golden baselines.
- **Ornith 1.5 35B-A3B (bf16 dense)** joins the catalogue as
  `ornith15-bf16dense`: attention, GDN and the shared expert run at the
  checkpoint's own bf16 while the routed experts stay 4-bit. It is ~22 GB
  installed, about 7% slower to decode than the 4-bit row, and has no
  quantization error in the always-on blocks. One width only — there is no
  8-bit sibling — and it is a separate ~70 GB conversion from the same source.
- **The DSH plugin moves to DeepSeek Harness `0.2.2-alpha.2`.** `dsh-tinytitan`
  now requires Node 24.9+ and is verified against that release: the route
  refresh, the `tinytitan` preset and quiet compaction still work, and the
  version gate still refuses any other harness.
- **The LAN manager was removed.** `dsh-lan-manager` and the `ttlanmanager`
  dashboard it drove are no longer part of the project; `dsh-tinytitan` is the
  only DeepSeek Harness plugin here. This is a breaking change for that API. The
  release-notes entries below still describe the versions that shipped it.

## 6.1 — hardening, shared prefixes, and the first Kapitsa adoptions

**Released 2026-10-24.** The prebuilt binaries and their checksums are on the
[release page](https://github.com/Pummelchen/TinyTitan/releases/tag/v6.1).

- **A second audit fixed 40 concrete defects**: cancellation forwarding, stalled
  request bodies, PLE prefill bounds, checkpoint validation/quarantine/eviction,
  one disk budget for the two prompt stores, calibration provenance, rANS/LZFSE
  publishing, and port validation before model load.
- **New sessions reuse the system prefix.** The system-end checkpoint is shared
  across sessions keyed by the rendered prefix, so only the user suffix is
  prefilled; the output is byte-identical to a full prefill, and a mismatch falls
  back safely.
- **`tinytitan doctor`** reports the machine, capabilities, installed models and
  fit, cache policy and calibration status, in text or JSON.
- **Quality-gated benchmark tooling**: a logit noise floor and a workload-aware
  `bench compare`; a performance change that lowers quality is rejected.
- **Tensor-op prefill now covers QKV and FFN** on M4/M5/M6, behind the
  capability switch; on M3 the scalar path is unchanged and golden-identical.
  The M4+ win is unverified on this host.
- **Tree speculation rejected** on the cost model, and the **2-bit low-memory
  profile reverted** because its speed came with degraded text.
- **DSH 0.2.1-rc.3 plugins**, and the private bundled harness is removed.

## 6.0 — checkpoints, calibration, and a machine-size cache policy

**Released 2026-10-22.** The prebuilt binaries and their checksums are on the
[release page](https://github.com/Pummelchen/TinyTitan/releases/tag/v6.0).

- **An edited last turn no longer re-prefills the conversation.** Interior
  checkpoints restore the prefix before the edit: Ornith 4-bit **1,119.3 s →
  3.07 s** (365×) and Qwen3.8-Flash-Next 4-bit **44.38 s → 2.76 s** (16.1×),
  with byte-identical text. Qwen3.8’s QSA/PLE state travels beside the snapshot,
  and the same payload makes the turn cache restore after a restart (**2.30×**
  prefill). The first request pays for the extra snapshot work; one edit
  recovers it.
- **Qwen3.8-Flash-Next 4-bit drops to a 2,048-token prefill chunk.** Decode is
  5–16 % faster at the same prefill; the 8-bit row keeps 4,096, and
  `--prefill-chunk 4096` remains available.
- **`tinytitan calibrate` measures a machine and keeps only knobs that clear a
  3 % floor.** Profiles are validated against machine, context and model;
  explicit flags win. The first Qwen3.8 run kept no knobs.
- **Page cache follows RAM.** Experts stay bounded unless RAM is at least twice
  the install size; the rule fails closed and `TINYTITAN_BOUNDED_IO` still
  overrides it. Nothing changes on a 24 GB host.
- **Qwen3.8 serves one sequence at a time** until its QSA/PLE state is
  slot-keyed; concurrent width 2 produced different text. MTP and the fused
  decode loop remain off after measurement.

## 5.30 — prefill, 31 % faster

**Released 2026-10-20.** The prebuilt binaries and their checksums are on the
[release page](https://github.com/Pummelchen/TinyTitan/releases/tag/v5.30).

- **Time to first token drops by a third on an agent-shaped prompt.** Prefill on
  a 2.2K-token prompt falls from **~48.5 s to ~33.4 s** with the two paths below,
  paired A/B against the previous default. Decode is unchanged.
- **Prefill attention reads each K/V row once per eight queries.** The scalar
  kernel launched one threadgroup per (query, head) and re-read every visible
  row for each; the new kernel puts eight queries in a threadgroup with one
  simdgroup each and a `simd_sum` reduction. Full-attention GPU **17.7 s → 7.8 s**,
  prefill **43.4 s → 33.4 s**. The kernel also improves the 8-bit install
  (10.61 s → 9.71 s prefill on a short prompt). `TINYTITAN_PREFILL_ATTN_Q8=0`
  restores the old path; it is held off ringed contexts, where constant 76 makes
  it wrong.
- **The shared expert stops dispatching once per token.** It called the decode
  GEMV 2,505 times a layer; it now runs one batched matmul per layer with the
  existing activation. Shared-expert GPU **8.9 s → 4.6 s**, prefill **−13.3 %**.
- **The routed tiles keep two tiles in flight.** One-tile lookahead → two:
  **51.65 s → 49.95 s** over four order-rotated rounds.
- **2-bit and 3-bit expert tiers were built, measured and rejected.** Both
  shrink an install (22 % and 11 %) and both eventually produce NaN logits on
  this model: 2-bit at eight tiered layers, 3-bit at forty, because hidden states
  sit near the fp16 ceiling. The tooling and the full record ship in
  `docs/residency-and-bottleneck-verdict-2026-10-20.md`.

## 5.21 — the prefill gather stops queueing

**Released 2026-10-18.** The prebuilt binaries and their checksums are on the
[release page](https://github.com/Pummelchen/TinyTitan/releases/tag/v5.21).

- **Prefill stops waiting on the n-gram table, one read at a time.** Each token
  needs 16 rows of 320 B and the prefill issued them serially — 6,592 reads for a
  412-token prompt, on the critical path before layer 0. The rows are still
  resolved in token order and are now fetched on eight workers: **660 ms → ~110
  ms**, 2.3% of prefill, scaling with prompt length. `gather_ms` also covers the
  prefill path now, so the cost is visible instead of inferred.
- **A 2M context rung.** `--rope-scaling yarn --max-context 2097152` is accepted
  (the 8x over native that LongRoPE reports without fine-tuning); 262144 stays
  the native default and 1048576 the YaRN default. At 12 KB/token of KV, 2M needs
  24.6 GB at 8-bit, and the loader's memory guard is what refuses on a host that
  cannot hold it.
- **Three decode levers, inert unless set.** `TINYTITAN_GPU_KEEPWARM_US`,
  `TINYTITAN_EXPERT_IO_TIMELINE=per-layer` and `TINYTITAN_EXPERT_USE_CAP` arrive
  off by default; no shipping default moved, and the 96-slot cache policy is
  byte-for-byte 5.20's when they are unset.
- **An install survives a bad network day.** The shard URL resolve retries
  instead of ending a 19 GB session on one failed HEAD, `install_models` finds
  its converters from any directory, and `prepare_agentworld` streams shards with
  twenty fetchers (+47%).
- **The DSH bundles move to harness 0.2.1-rc.2**, with the previous release
  becoming a refusal rather than a permission in both plugin suites.

## 5.20 — the 125B's tuned cache becomes the default

**Released 2026-10-15.** The prebuilt binaries and their checksums are on the
[release page](https://github.com/Pummelchen/TinyTitan/releases/tag/v5.20).

- **Qwen3.8-Flash-Next 125B decodes faster at no flags.** The expert-cache
  ceiling is now floored at the 24 GiB the budgets were tuned on, so the model
  gets its tuned 12 GiB — 96 expert slots instead of a clamped 64 — and the
  default no longer reserves 0.94 GiB of attention-indexer buffers it only
  needs at long context. Measured on a 24 GiB M3: 4.81 → 5.05 tok/s with no
  flags, 5.16 at 96 slots and full context, and +0.38/+0.78 tok/s in paired
  384-token runs. Greedy output is byte-identical and the stored golden
  baseline compares identical.
- **Expert reads are split, and the fixup overlaps the disk.** A streamed
  expert's gate+up half now runs on the GPU while its down half is still being
  read: +2.5 % decode, 11.5 % less per-layer wait, cache bytes unchanged.
- **Bigger Macs get bigger caches.** 48 / 64 / 128 GiB machines now derive
  128 / 160 / 256 expert slots and a 2 GiB prompt-cache tier instead of being
  handed the 24 GiB tune; the launcher no longer pins the prompt tier, so the
  derivation is reachable. Machines under 24 GiB keep the old clamp.
- **The RAM log lines tell the truth about your flags.** `ram profile` and the
  target warning report the slot count actually allocated when you pass
  `--expert-cache-slots`, and name the override — not the install — when the
  override is what misses your `--ram-budget`.

## 5.19 — the audit release

**Released 2026-10-11.** The prebuilt binaries and their checksums are on the
[release page](https://github.com/Pummelchen/TinyTitan/releases/tag/v5.19).

- **The installer installs again.** It verifies all three archives it
  downloads (engine, library, tools); v5.18 published only two, so the
  closed installer refused the newest release. 5.19 publishes the tools
  archive and is the first release `tools/install_tinytitan.sh` accepts.
- **Sampling knobs agree on both engines.** `repetition_penalty` and
  `presence_penalty` are applied by the CPU serving path the way the GPU
  sampler does, and the wire refuses out-of-range values with one answer on
  both surfaces instead of accepting them and applying none.
- **The server closes the doors the audit found.** Request bodies are parsed
  under a depth cap, a corrupted sidecar is refused instead of trapping, a
  pending model switch can no longer be overtaken by work for the resident
  model, and the LAN guards (Origin, content-type, unload form POST, peer
  buffering, group key) hold on every route.
- **Cut at the close of a 210-finding independent audit** (2026-10-06 to
  2026-10-11): 209 closed during the audit, this release closes the last.
  The generation path did not move — the stored golden baseline compares
  byte-identical.

## 5.18 — the launcher installs what you ask for

**Released 2026-10-05.** The prebuilt binaries and their checksums are on the
[release page](https://github.com/Pummelchen/TinyTitan/releases/tag/v5.18).

- **A model you ask for is downloaded and converted, not refused.**
  `tools/server_launcher.sh --model katcoder --bits 4` asks once and then
  fetches, converts and starts; `--install` answers ahead of time. A piped or
  `--dry-run` run never downloads — it prints the `tools/install_models.sh`
  command instead.
- **The menu offers what you do not have yet.** Run the launcher with no
  arguments and the models this checkout supports but does not have are listed as
  extra rows, marked `not installed`; picking one fetches it first.
- **Downloads, conversions and repacks report a percentage.** One line, rewritten
  in place on a terminal (ETA included) and one line per 10% in a log or pipe;
  `TINYTITAN_NO_PROGRESS=1` silences it. The repack draws its own copy/verify
  percentage for the first time.
- **The DeepSeek Harness plugin keeps a long session going.** `dsh-tinytitan`
  gains `autoGoal`, `autonomy` and `handoff`, the last moving an unfinished
  objective to a fresh child context when the budget is spent; the budget follows
  the routed model's declared window. All three ship **off** and a profile opts
  in.

## 5.17 — the katcoder install works again

**Released 2026-10-04.** The prebuilt binaries and their checksums are on the
[release page](https://github.com/Pummelchen/TinyTitan/releases/tag/v5.17).

- **`tools/install_models.sh katcoder` and `katcoder both` install again.** Every
  fresh conversion since 5.4 stopped at the first routed expert with
  `duplicate source tensor …`, because the converter's guard against a repeated
  tensor was keyed on the tensor's name and not on the width it was being
  written at (issue #19). Installs already under `models/` were never affected.
- **An interrupted conversion stops when you stop it.** Ctrl-C, a `pkill` or a
  dying parent now ends the download in under a second, with no orphan `curl`
  and no crash report; before, the fetcher threads outlived the process and
  macOS recorded an abort. Nothing is lost either way — a stopped download
  resumes from the shards already on disk.
- **The user documentation lives in the wiki.** The README is the front page:
  what the repository delivers, one worked example, the benchmark table, the
  supported models and the links. The guides — getting started, cookbook,
  installation and configuration, runtime controls, the server protocol, FAQ —
  are wiki pages.

## 5.16 — the engine is a library

**Released 2026-10-03.** The prebuilt binaries, the library archive and their
checksums are on the
[release page](https://github.com/Pummelchen/TinyTitan/releases/tag/v5.16).

- **`TinyTitanLib` is a supported Swift package** you embed in your own program:
  an `Engine` and a `Session` over the same kernels, format reader and sampler
  the engine uses — streaming, cancellation, `unload()` and tools, with no
  subprocess and no HTTP. `examples/embedded` is a consumer you can read.
- **Every release now ships the library as binaries too**: `libTinyTitanLib.a`,
  `libTinyTitanLib.dylib`, the module set and its module maps, the Metal shader
  sources, and two demo apps — one per link form — for a consumer that cannot or
  will not build from source.
- **Tools work in both directions**: offer them with `respond(tools:)`, read the
  model's calls as events, and close the loop by replaying the turn that asked
  plus the tool's result.
- **Building needs Xcode 27 with Swift 6.4 — exactly.** Nothing else is tested,
  and the installer now says so rather than accepting a newer Swift silently.
- **CLI fixes**: dense Qwen 3.5 prefills in 4,096-token chunks again (which also
  puts it back on the ANE), a fifth `--stop` string works again, and `--quiet`
  silences the library's own lines as well.
- **No engine output changed**: the seven installed golden baselines are
  byte-identical, and the CLI matches its pre-5.16 output byte for byte.

## 5.15 — the model format is renamed `.ssdai`

**Released 2026-10-02.** The prebuilt binaries and their checksum are on the
[release page](https://github.com/Pummelchen/TinyTitan/releases/tag/v5.15).

- **The install format is `.ssdai`** (it was `.gturbo`): the manifest magic, the
  Swift vocabulary, the CLI, the tools and the docs all carry the new name.
- **Your existing installs keep working, untouched.** Reads accept the legacy
  `GTURBO` magic for one release, and no manifest is rewritten in place — the
  receipt binds the manifest's digest and the directory path, so an install
  moves to the new magic only when it is next rebuilt.
- **`--input-ssdai` is the flag**; `--input-gturbo` is still accepted as a
  deprecated alias. The directory suffix is a convention, so a folder still
  named `something.gturbo` works exactly as before.
- **No engine behaviour changed** — the seven installed golden baselines are
  byte-identical, and each of them loads a manifest that still carries the
  legacy magic.

## 5.14 — the browser window moves to DeepSeek Harness 0.2.0-rc.2

**Released 2026-10-01.** The prebuilt binaries and their checksum are on the
[release page](https://github.com/Pummelchen/TinyTitan/releases/tag/v5.14).

- **The browser chat window runs on DeepSeek Harness 0.2.0-rc.2.**
  `tools/dsh_local.sh` installs that release and `tools/server_launcher.sh --web`
  opens it with the TinyTitan route already in place. The route now goes through
  the harness's own settings service and the agent preset is registered with its
  preset registry — 0.2.0 removed the `settings.yaml` and preset files the bundle
  used to write. The preset keeps its id, so sessions already on it keep working;
  it becomes the default only while nothing else is selected.
- **Installing a model while the window is open reaches the model picker without
  restarting the harness** — the watcher had been refreshing through the old file
  path, which 0.2.0 cannot satisfy.
- **`compactionHeadroomTokens`** lets you place the compaction trigger: leave it
  unset for the harness's policy, `0` to let the 0.8 ratio govern, or a token
  count for a guard. The stock 65,536-token headroom holds the trigger near 62%
  of a 262,144-token window, and on a narrow declared window it stops compaction
  altogether.
- **`tools/dsh_local.sh status` now says which harness version is installed**,
  not just which one is pinned, and the bundle's README and wiki page describe
  what it actually writes after the 0.2.0 move.
- **No engine behaviour changed**; the seven installed golden baselines are
  byte-identical. The internal-speed record is optional from this release on (a
  machine under load moves the numbers further than the 10% threshold), so no
  timing record accompanies 5.14.

## 5.13 — a wrong model path names itself, and a wiki written for users

**Released 2026-09-29.** The prebuilt binaries and their checksum are on the
[release page](https://github.com/Pummelchen/TinyTitan/releases/tag/v5.13).

- **A `--model` path that does not exist now says so.** Any typo used to fail
  with `installed tokenizer is missing chat_template.jinja; reinstall the model`,
  which sent you to reinstall a model that was simply not at that path. It now
  says `model directory not found: <absolute path>` — at the CLI, the server and
  the token-counting endpoint alike.
- **The wiki is a user guide.** Every page now explains how to use TinyTitan: a
  new **Installation and Configuration** page (every model key, the launcher's
  flags, all the environment variables in one place), a rewritten **Runtime
  Controls** (every CLI, server and API parameter with its default), **Local
  Server and API** (endpoints, examples, structured output, function tools,
  client wiring), a larger **Cookbook**, and **Benchmarks** reduced to what to
  expect on an M3. The engineering record and the closed audit findings left the
  wiki.
- **The README is a verified quickstart** — what TinyTitan is and who it is for,
  prerequisites, install, a complete worked example and troubleshooting, with a
  `Last verified` line naming the commands that were actually run.
- **No engine behaviour changed.** 50 source files were split under the 500-line
  rule as pure code motion, each moved block verified byte-for-byte with the full
  suite green after every split; sampling, kernels, defaults and the API are
  untouched.

## 5.12 — the pre-production audit: no crash paths left, and gates that cannot pass silently

**Released 2026-09-25.** The prebuilt binaries and their checksum are on the
[release page](https://github.com/Pummelchen/TinyTitan/releases/tag/v5.12).

- **A bad state reports itself instead of killing the process.** Every force
  unwrap is gone — 171 sites in the engine and 139 in tests and benchmarks — so
  the engine returns a typed error where it used to trap. Chunked prefill against
  a producer that cannot run it now returns the existing `chunkedUnsupported`
  error rather than crashing.
- **The project verifies itself with eleven pinned gates** — SwiftLint and
  swift-format, strict C99, Ruff, eslint/prettier per plugin package, shellcheck,
  and the size/architecture/scanner checks — run by the same command locally and
  in CI. Each fails when its tool is missing or is a different version, so none
  can pass by skipping.
- **Swift code scanning works again.** CodeQL had failed before compiling a
  single file since the toolchain moved; it now scans 249 of 464 Swift files,
  including the memory, validation and Fleet modules, with no alerts.
- **The DeepSeek-V4.1-Flash port reference** (`docs/deepseek-v41-flash-port.md`,
  `docs/deepseek-v41-flash-reference.md`) documents what that checkpoint is, its
  byte and quantization layout, and the two conversion paths available here.
- **No model, kernel or API behaviour was retargeted.** This is a hardening
  release: 4,479 SwiftLint findings and 442 files of formatting drift went to
  zero, and the audit that found them is closed, with its evidence and deliberate
  decisions live in the closing commits of that work.

## 5.11 — a browser chat window that installs without a registry, and an installer that refuses what cannot finish

**Released 2026-09-25.** The prebuilt binaries and their checksum are on the
[release page](https://github.com/Pummelchen/TinyTitan/releases/tag/v5.11).

- **The chat window is `dsh-tinytitan`, a local DeepSeek Harness bundle.** The Mac
  app is gone; this points the harness at the TinyTitan server, keeps the route
  current as models are installed, and stops the harness's own compaction calls from
  thinking on a local reasoning model. It is configuration only — the harness's own
  adapter serves the models, nothing is patched, and it composes with a harness you
  already run.
  *Install:* run the installer and accept the chat window (a model must be
  installed), then start it with `~/.local/bin/tinytitan-web`. Harness and bundle
  both come from the release's source archive, so **no npm account is needed on
  either side**.
  *Benefits:* one command sets up engine, models, window and route; the harness is
  private and pinned under `~/.tinytitan/dsh`, so yours is never read, written or
  stopped, caches included.
  *Limits:* exactly one harness release (`0.1.6-alpha.2`) and it refuses any other;
  loopback only; session titles are not covered by the compaction row; macOS Apple
  Silicon only; binaries not notarized. More:
  [TinyTitan Plugin](TinyTitan-Plugin).
- **The model installer refuses a download that cannot finish**, before fetching a
  byte. It prints what each volume needs, the two ways out (free space, or
  `TINYTITAN_WORK_DIR` on another volume) and `TINYTITAN_SKIP_DISK_CHECK=1`.
- **Staging stays inside the install root and is reclaimed as widths complete.** It
  used to be a relative `.build/…` — for a factory-new install, `~/.build` in the
  user's home; `install_models.sh clean` reclaims what is left.
- **An EOF at the model menu installs nothing**, where Ctrl-D used to fall through
  to the recommended 36.9 GB download.
- **Memory keeps one address per fact.** Two sessions in one project could distil at
  once, so the later read a store the earlier had not written and invented a
  parallel key; distillations are now chained per project.
- **`--ram` help now says what it accepts**: any whole GB from 4 up, not only the
  interactive menu's 4/8/16/32. No behaviour change.

## 5.10 — the RAM flag means the whole process, and Qwen3.8's sampling rows are real

**Released 2026-09-24.** The prebuilt binaries and their checksum are on the
[release page](https://github.com/Pummelchen/TinyTitan/releases/tag/v5.10).

- **`--ram` is a target for the whole process, not just the expert cache.** The
  flag used to bound the cache alone, so `--ram 8` produced a process using
  11.63 GiB. It now budgets the process — the cache gets the target minus the
  weight file and a measured 512 MiB reserve — steps *down* to the largest slot
  rung that fits, refuses anything below a 4 GB floor, and prints
  `ram target=… cache=… slots=… resident_floor=… estimate=…` at every start.
  **This changes an existing flag**: `--ram 8` now gives 32 slots where it gave
  64, so it is slower than it was on 5.9; `--ram 12` reproduces the old 64-slot
  cache. Peak RSS is now within 0.2 GiB of the printed estimate.
- **Qwen3.8's instruct row is real.** The engine refused every non-zero presence
  penalty; it now applies one in the same pre-softmax window as the repetition
  penalty, ships two explicit Qwen3.8 rows (thinking 1.0/0.95/20; instruct
  0.7/0.80/20 with presence 1.5), picks the row from the request's thinking mode,
  and exposes `--presence-penalty` on the CLI. `min_p` is accepted but must be
  zero — the filter does not exist, and refusing beats ignoring.
- **The C kernels compile at `-O2`.** The CPU int8 GEMV runs 1.21× faster
  (2.35 → 1.94 ms, identical checksum); the internal-speed re-record reads decode
  +2.5%, prefill +6.5%, first token −6.1%.
- **The expert-cache ceiling is a third of physical memory, not a half**, which
  is what stopped a 24 GiB machine from swapping (855 → 1,610 MB before; flat
  swap and 7.29 tok/s after, against 5.58 tok/s at the old cap).
- **Twelve decode switches that measured a wash or a loss are gone** — including
  `TINYTITAN_PREFETCH_PER_EXPERT`, `…_AHEAD`, `…_TOP_M`, `…_MIN_MARGIN`,
  `…_IO_TIER`, `…_EXPERT_CACHE_POLICY`, `…_EXPERT_CACHE_LAYOUT`,
  `…_EARLY_HITS`, `…_KEEP_WIRED`, `…_PARALLEL_IO` and `…_PREFILL_LAYER_MAJOR`.
  Setting one is now inert; the winning default is what runs.
- **Converting Qwen3.8 resumes and works through mirrors.** An interrupted
  conversion keeps the output shards it finished and fetches only what is
  missing; `HF_ENDPOINT` (or `--endpoint`) points the whole fetch at a mirror on
  the Hub's URL layout; a truncated shard is never adopted; the finished 102 GB
  n-gram table is reused in place or copied across filesystems; downloads retry
  with a real timeout and restart a file when a mirror refuses ranges; and a
  directory left between the shard rename and the index write is refused rather
  than duplicated. Thirty-six fault-injection cases back it and run in CI.
- **Prefetch depth 1 is the Qwen3.8 profile default** (+15.7% decode at a short
  prompt, +14.6% at ~500 tokens, responses byte-identical).

## 5.9 — the GDN pair loads at the slot's width, and memory's value is measured

**Released 2026-09-20.** The prebuilt binaries and their checksum are on the
[release page](https://github.com/Pummelchen/TinyTitan/releases/tag/v5.9).

- **An install whose manifest names the GDN pair explicitly serves again.** A
  manifest that carries `linear_attn.in_proj_a`/`in_proj_b` at the attention
  slot's own width was refused on load as if it were corrupt, which broke a
  `qwen38flash` 4-bit install completely ([issue
  #16](https://github.com/Pummelchen/TinyTitan/issues/16)). The validator now
  honours the slot's width and bf16, and names the width it accepts when it still
  refuses another.
- **The ten master prompts are runnable end to end.** Long-session worlds as
  data, with foundation and carryable key sets derived from the truth rather than
  authored beside it, a scorer over the stored answers, and a driver that runs
  all ten. The result that matters is the baseline: a client's own 200-word
  summary wins or ties on three of the first four scenarios, so memory is argued
  against that, not against memory-off. Where the fact set is dense, arbitrary
  and revised, memory carries 20 of 20 against the summary's 14.
- **Which model judges the side-engine's tasks is a measurement.**
  `benchmark/side_engine_judges.py` runs the same cases through the resident 4B
  on the CPU and the model already on the engine: the 35B is better at the reply
  check the 4B cannot do (100% against 62%) and *worse* at duplication (75%
  against 100%), and the pair beats either alone.
- **A T7 retrieval hint is queued before the search returns.** The background
  caller's registration was fire-and-forget, so a caller that observed the hint
  immediately after a search could arrive before the question was queued — the
  race the thread-sanitizer gate caught. Nothing on the request path waits on a
  judgement either way.
- **The plugin is catalogued.** `dsh-tinytitan` is listed in
  `awesome-dsh-plugin`; the npm publish remains the operator's step.

## 5.8 — a memory side-engine, and a LAN manager for a fleet

**Released 2026-09-19.** The prebuilt binaries and their checksum are on the
[release page](https://github.com/Pummelchen/TinyTitan/releases/tag/v5.8).

- **Agent memory has a resident side-engine.** A 4B runs on the CPU and answers
  one closed question at a time — keep this fact, do these two say the same
  thing, do they disagree, which kind of change is this — while the main model
  keeps the GPU. Durability, duplication, contradiction and supersession are
  wired into consolidation under a budget of six questions; `nil` means no
  decision, so an absent engine leaves the old path alone. The 4B is the
  default, the 9B optional, the 2B unused.
- **A stored rule can hold a write back.** `rules/eyes` now stops
  `characters/marcus/eyes` from changing, found by key with no model call; only
  model-derived facts are checked, so the person always overrules a rule.
- **Retrieval ranks by rarity.** Weighting each term by inverse document
  frequency takes the authored paraphrase set from recall@1 1 of 4 to 3 of 4,
  and T7 — the one scorer that reaches the semantic miss — now works in the
  background during idle windows instead of on the request path.
- **The 102 GB n-gram table is shared between builds**, not copied per
  quantization, with a gate that refuses a table whose constants do not match.
- **Per-tensor bit widths resolve in the resident index**, the enabler for a
  ~10 MB precision promotion. Its quality case was measured twice and is absent
  (18/20 against 18/20; 0.0097 ± 0.0067 nats, inside the instrument's floor), so
  the converter policy is deliberately not built.
- **A LAN manager for a DeepSeek Harness fleet.** `dsh-lan-manager` adds a
  LAN-scoped API for workspaces, sessions and prompts, and `ttlanmanager` is a
  terminal dashboard over it; reaching it from another machine is blocked until
  the harness allows a non-loopback bind.
- **Both DSH plugins pin exactly `0.1.6-alpha.2`** and refuse to run on any
  other release rather than write into a harness home they cannot identify.

## 5.7 — one command installs a built engine, and the app is gone

**Released 2026-09-17.** The prebuilt binaries and their checksum are on the
[release page](https://github.com/Pummelchen/TinyTitan/releases/tag/v5.7).

- **The install builds nothing.** `tools/install_tinytitan.sh` downloads the
  published arm64 executables, verifies their sha256, unpacks them under
  `~/.tinytitan` and asks one question — which model. No Xcode, Homebrew, Python
  or Node is needed, and `--version TAG` pins a release while `--from-source`
  keeps the clone-and-build path. See [Getting Started](Getting-Started).
- **The model is a menu.** All 16 builds are listed with their installed size and
  what each is for; Enter takes the default, `--model NAME` skips the menu, and
  through a pipe the installer takes the default and says so rather than hanging.
- **Every script runs on the shell a factory Mac actually has.** `/bin/bash`
  there is **3.2.57**, and these scripts had only ever run under Homebrew's 5.x.
  Three classes were closed: a heredoc apostrophe that stopped 3.2 *parsing* the
  launcher at all, `${v^^}`/`mapfile` that died mid-menu, and `"${a[@]}"` on an
  empty array (`unbound variable` under `set -u`), which broke the default
  `--web` path. `tools/lint.sh shell` now fails on all three.
- **An optional browser chat window**, isolated from any DeepSeek Harness you
  run: its own home, npm prefix, pnpm store and port, under `~/.tinytitan`. The
  launcher's `--web` opens it already pointed at your model, with a chat preset
  that cuts a nine-word question from 4222 to 124 prompt tokens and a warm expert
  cache, so the first answer lands in 8.3 s instead of 161 s on the 35B.
- **The Mac app is removed.** The engine and its loopback server are the product;
  the supported clients are the ones you already have, plus the browser window as
  a client of the loopback server. This also leaves `ServerVersion.current` as the
  tree's single version literal, which `release.sh` enforces.
- **`POST /v1/responses/compact`** returns one opaque state item standing in for
  a conversation, preserving the system prompt and the core reasoning. The note is
  metered with the server's own tokenizer and compressed rather than truncated
  when it is over budget. Verified on the 4B and 9B.
- **The concurrent width is any power of two up to 256** (the default stays 1),
  with the per-load memory budget doing the clamping and saying so in the log.
- **Repository cleanup:** the forum article series is gone with the forum, and
  adding a model is eight wiring points now that the app descriptor is not one.

## 5.6 — the three reported bugs, and an ANE answer of "no"

**Released 2026-09-17.** The prebuilt binaries and their checksum are on the
[release page](https://github.com/Pummelchen/TinyTitan/releases/tag/v5.6).

- **The app can change models.** **Model → Change Model** now lists every
  selectable build and records the choice; a banner says to reopen, because the
  model directory, its settings file and the decode-service process are bound at
  launch. Previously the app read a model preference it had no way to write.
- **The model installer finds its own binary.** `tools/install_models.sh` used a
  target-triple build path that exists only when SwiftPM's triple matches the
  toolchain, and can point at a stale tree when it does. It uses the stable
  product path now, and a lint gate fails any build path that hardcodes a triple.
- **A sidecar the Neural Engine refused can no longer be written or run.** The
  exporter checks the compile markers, loads every function it records, and asks
  the compute plan which device each operation is assigned to — the refused
  Qwen 3.8 `h12288` measures 0 of 173 operations on the ANE. The runtime declines
  a sidecar that lacks `aneCompileVerified`, so an old sidecar costs a GPU
  prefill instead of a ~38× slower CPU one.
- **Qwen 3.8's sparse attention is correct on the ANE, and still stays on the
  GPU.** The runtime folds the indexer's key selection into the mask the sidecar
  already takes — 0.47% against an independent reference, where a causal-only
  mask is off by 7.6%. Measured, the ANE is 0.72× the GPU at 4-bit and 0.87× at
  8-bit, so no sidecar is installed for it; the gather-graph variant that would
  have removed the extra arithmetic was sized and rejected.
- **Building from source needs Swift 6.4 (Xcode 27).** The manifest floor now
  matches the toolchain the project is built and tested on.
- **The dense Qwen 3.5 installs reach the ANE.** They were on the 128-token
  default prefill chunk, which never matches the sidecar's fixed 4,096-token
  program; at 4,096 the 2B prefill measured 1.30× faster at ~2,500 tokens.
- **The server has per-session KV and GDN state** and admits up to four sessions,
  but serves them **one at a time**: width > 1 produced degenerate output on the
  real 2B and 4B, so the batched width is held at 1 until multi-session output is
  verified correct. The Responses API now echoes the sampling the server used
  instead of `null`.
- **The wiki is a user guide.** New: a [Cookbook](Cookbook) of copy-paste recipes
  with the output to expect; the engineering write-ups it used to index live under
  `docs/` in the repository.
- **Repository cleanup:** the processed deep-audit register was removed, the
  project tracker no longer carries a closure log, and three oversized source
  files were split as pure code motion with the build and 1,566 tests verified.
- **Internal speeds are a release gate** with a committed baseline, so a kernel
  or bandwidth regression fails a release instead of being noticed later.

## 5.5 — the project is TinyTitan, and JSON is enforced by a grammar

**Released 2026-09-14.** The prebuilt binaries and their checksum are on the
[release page](https://github.com/Pummelchen/TinyTitan/releases/tag/v5.5).

- **The project is TinyTitan everywhere** — package, targets, executables,
  environment variables, repository and app. The binaries are
  `TinyTitanServer`, `TinyTitanMac`, `TinyTitanCLI`, `TinyTitanRepack`,
  `TinyTitanDecodeService` and `TinyTitanBench`; the environment variables are
  `TINYTITAN_*`; the app installs as `TinyTitan.app`; and the archive is
  `tinytitan-5.5-macos-arm64.tar.gz`. The old repository URL redirects, and
  releases before this one keep the name they shipped under.
- **JSON output is enforced, not requested.** `response_format` on Chat
  Completions, `text.format` on the Responses API and `output_config.format` on
  Messages compile into a byte-level grammar that masks the sampler, so the
  model can only emit a document the schema allows. The supported subset is
  small and explicit, and everything outside it is refused by name.
- **Thinking is the request's own on every surface.** On `/v1/messages`,
  `thinking.disabled` really turns it off, `adaptive` still means "you decide",
  and an `enabled` budget maps onto the levels the served model renders. Chat
  Completions gained the same per-request control, and reasoning tokens are
  reported in usage.
- **A `developer` message no longer fails with HTTP 500.** It renders as the
  system turn it stands for — what a harness that switches to that role once a
  model reasons needs.
- **The launcher lists only installed models**, and warns in red above 40% of
  this Mac's physical memory before using a larger `--ram` anyway.
- **One client list for the launcher and the coder harness** — Codex, Claude
  Code, Qwen Code, OpenCode and the Zed editor — with `--round clients` checking
  every client's wiring **without loading a model**.
- **DeepSeek Harness support.** `tools/dsh_route.sh` generates the harness's
  `llm-pi-ai` route from the installed models, and `plugins/dsh-tinytitan/` keeps
  it current at boot and mounts a compaction backend that does not think.
- **The six dense Qwen 3.5 installs have golden baselines**, so a release now
  re-checks 2B/4B/9B at both widths instead of declaring them exceptions.
- **The README is one benchmark table** with a reproducible GPU-versus-CPU column
  for the dense models and no per-release callout — this page is the announcement.

## 5.4 — KAT-Coder-V2.5-Dev, and verification that never fetches a model

**Released 2026-09-14.** The prebuilt binaries and their checksum are on the
[release page](https://github.com/Pummelchen/NVMAI/releases/tag/v5.4). This
release first ships the 5.3 work to users (see the note below), together with
the release-verification policy and a native app icon.

- **KAT-Coder-V2.5-Dev 35B-A3B is supported** at 4-bit and 8-bit — Kwaipilot's
  agentic-coding fine-tune of Qwen 3.6, with its own temperature (1.0) rather
  than the series' 0.6. **17.86 tok/s** at 4-bit, **6.91** at 8-bit, with the
  three verified continuations and a golden baseline per width.
- **Routed experts are filed by index, not by arrival order.** KAT is the first
  converted checkpoint whose experts ship one tensor per expert; fusing them in
  arrival order silently paired each routing decision with a different expert's
  weights. The install loaded, matched the checkpoint byte for byte, passed
  every structural check, and answered nonsense. A `tools/lint.sh` gate now
  fails if the order regresses.
- **Both widths install from one download:**
  `tools/install_models.sh <model> both` converts 4-bit and 8-bit in a single
  pass over one ~70 GB checkpoint, and a later second width reuses the snapshot
  instead of re-fetching it.
- **Three size caps that refused legitimate files are fixed** — the snapshot
  index (4 MiB against KAT's 9.7 MB, copied into both install paths), the
  resident index (a 1 MB staging budget applied to a ~28 MB output), and the
  runtime's manifest cap (4 MiB against the 6.25 MB file `--verify-install` had
  just accepted).
- **The downloader survives a truncating link**: length-verified 64 MiB ranges,
  a small connection pool, HTTP/1.1, stall detection, and no resume that could
  append to a truncated prefix.
- **The tools resolve their own Python** by capability rather than a pinned
  version.
- **Release verification uses only the models already installed.** The golden
  gate reports every target it could not check instead of skipping it silently,
  an installed model that no gate covers is an error, and the gate fails if it
  changes `models/` at all — so a release is never made to pass by downloading,
  converting or re-installing a model.
- **A native NVMAI app icon**, replacing the upstream fork's bird: the wordmark's
  own palette, and reproducible with `tools/make_app_icon.py`.
- **The binary archive carries `NOTICE`** alongside `LICENSE` and
  `THIRD_PARTY_NOTICES.md`.

## 5.3 — tagged, never published

5.3 was prepared and tagged (`v5.3`) but never published, because the golden
gate could not complete on the machine it was cut from: a storage provider had
left most installs online-only and reading them failed. Nothing was missing from
the release itself, so its content first shipped to users in
[5.4](https://github.com/Pummelchen/NVMAI/releases/tag/v5.4). The tag is kept as
the history it records.

## 5.2 — one server for every model, dense Qwen 3.5 on both engines

[Release v5.2](https://github.com/Pummelchen/NVMAI/releases/tag/v5.2)

- **One server serves every installed model.** `--models-dir` serves the whole
  catalogue on one port with one model resident at a time; `/v1/models` lists
  them and a request naming another switches to it. One launcher replaces the
  eight per-model start scripts and the separate client launcher: it starts the
  API alone or with Codex, Claude Code, Qwen Code, OpenCode or Zed, and asks
  what to launch, the answer style, the model, the thinking level and — only
  where a model has an expert cache — the RAM limit.
- **The dense Qwen 3.5 2B / 4B / 9B run on the GPU as well as the CPU**, and
  the engine is a per-request choice for them: the bare id is the GPU spelling
  and `<id>@cpu` / `<id>@gpu` name an engine explicitly. The refusal was lifted
  only after the GPU's logits matched the CPU engine's on the real install,
  layer by layer — which is the gate that caught `k_proj`/`v_proj` being read at
  the attention slot's 4-bit width while the install stores them at 8, a
  plausible wrong answer rather than an error.
- **Optional agent memory:** `NVMAI_MEMORY=1` gives a model durable facts scoped
  to the repository a client is working in, inside the server process, with no
  database to install. The extraction marks whether the person asserted a fact
  or the model inferred it, and the guard (on by default where memory is on)
  stops an inferred fact from silently superseding an asserted one: unguarded
  the store answered 61% of a recorded session's questions, guarded 98%.
- **Thinking is not the answer.** Reasoning reaches clients as
  `reasoning_content`, apart from `content`, on every surface, and each model
  offers only the levels its template renders. A thought the *model* opens while
  thinking is off is now split out too — Qwen-AgentWorld 8-bit does exactly
  that, and its scaffold used to arrive as the answer — and the server logs it.
- **The APIs coding agents speak:** the OpenAI Responses API in full and the
  Anthropic Messages API, both exercised against the real Codex and Claude Code
  CLIs rather than only against test doubles.
- **A deep audit of the whole tree:** 89 code findings and 8 documentation
  defects, 0 open. The worst were silent rather than loud — an out-of-bounds
  router write on Qwen3.8-Flash-Next, a prompt-cache restore that left the
  sparse indexer holding the previous conversation's keys, and a fused kernel
  that could never be built, so every measurement of that path had measured the
  unfused one.
- **Watchdogs, off by default:** `NVMAI_WATCHDOGS=1` watches for a repetition
  loop, a stall, a stub answer and a ping-pong turn, and names which of them may
  stop a generation rather than only report it.
- **Structure and language baseline:** the 2,599-line HTTP server is eight
  files, the test tree mirrors the source tree, the compiler warning count is
  zero, and the three upcoming Swift features the tree was already clean under
  are now enforced (the three with a real migration cost are recorded as
  deliberate, with what they would cost).
- This release's own measurements — every model, both engines, three repeats,
  every reply quoted verbatim, including the install that thinks with the
  switch off — are in `benchmark/benchmark-results/capital-of-paris-20260911T1935/` in the repository.
  The 512-token story table under [Benchmarks](Benchmarks) was measured at 5.1
  and has not been re-run.

## 5.1 — the 35B models decode 10-13% faster at 8-bit

[Release v5.1](https://github.com/Pummelchen/NVMAI/releases/tag/v5.1)

- **The expert prefetch ring was clogged and is now repaired.** A reclaim
  rule introduced in 5.0.2 freed a speculative slot only once its layer
  index had passed, so a prediction made for the last layer of a token was
  never freed and the ring ran with almost no free slots. Every prefetch
  measurement since compared variants of a mechanism that was not running.
- **Prefetch is on again for the 35B models**, one read deep, measured per
  install: Qwen 3.6 +1.8% at 4-bit and +11.3% at 8-bit, Ornith 1.5 +1.8% /
  +12.6%, Qwen-AgentWorld +1.4% / +11.4%. Qwen3.8-Flash-Next keeps it off,
  where the repaired ring loses at every setting: its experts are larger
  and arrive after the layer that would have used them.
- **The expert cache stays wired through prefill.** It used to be released
  at prefill, swapped out under memory pressure, and faulted back in by the
  first decode token, costing 1.6-4.7 s per request. Short answers gain
  5-7%; long ones about 1%; prefill is unaffected.
- **A start script per model and quantization**, eight in all, each on its
  own port so two can run at once. The interactive launchers and the start
  scripts now share one catalogue of models, paths and ports, and both read
  the served model id from the running server rather than assuming it.
- **The Mac app recognizes the models you have installed.** Its catalogue
  listed only MLX repacks, so after 5.0.1 moved installs to bf16-sourced
  builds it treated all of them as foreign checkpoints. It now fingerprints
  each of the eight, and where it cannot download a build itself it prints
  the installer command instead of a Download button.
- New decode diagnostics, and three levers measured and left off by
  default: early expert hits, a probe-weight prefetch gate, and a
  decayed-frequency cache policy.
- Story benchmark, base M3 24 GB: AgentWorld 21.74 / 12.28 tok/s
  (4 / 8-bit), Ornith 21.65 / 11.93, Qwen 3.6 21.41 / 12.37, Qwen 3.8
  5.46 / 2.10.

## 5.0.2 — per-model tuning profiles, bigger expert caches for the 35B family

[Release v5.0.2](https://github.com/Pummelchen/NVMAI/releases/tag/v5.0.2)

- **Every installed model and width has its own tuning row** (expert-cache
  budget, prefetch depth and disk I/O tier, prefill chunk, sampling defaults,
  kernel switches), resolved family default, then row, then environment.
  Editing one install never moves another; `NVMAI_*` variables still override.
- **The 35B-A3B models get bigger expert caches.** A per-role split showed a
  fifth of the 4-bit token and over a third of the 8-bit token waiting on
  expert reads at the old 128 / 64 slots per layer. Qwen 3.6, Ornith 1.5 and
  Qwen-AgentWorld now ship 160 slots at 4-bit (10 GiB) and 96 at 8-bit
  (12 GiB), measured on each install with swap sampled: +9% at 4-bit and +15%
  at 8-bit, output byte-identical. 192 slots at 4-bit measured +4% more but
  starts paging on a 24 GB machine; `--ram-budget 12G` selects it.
- **Qwen3.8-Flash-Next:** 4-bit prefetch runs two deep on the utility disk
  I/O tier (+3%); 8-bit takes 40 slots (+8%). Two-layer-ahead prefetch and
  the fused hyper-connection gates measured washes and stay opt-in.
- Ornith 1.5 is rebuilt from its bf16 release through the shared converter;
  no third-party quantization remains in the installer.
- Story benchmark, base M3 24 GB: AgentWorld 21.28 / 11.16 tok/s (4 / 8-bit),
  Ornith 20.99 / 10.89, Qwen 3.6 20.95 / 11.23, Qwen 3.8 5.40 / 2.06.

## 5.0.1 — 35B decode regression fix, Qwen-AgentWorld

[Release v5.0.1](https://github.com/Pummelchen/NVMAI/releases/tag/v5.0.1)

- Fixed a 5.0 decode regression on the 35B models: per-kernel environment
  reads (about 800 per token) cost most of a 45 ms token. Qwen 3.6 4-bit went
  from 6.67 back to 19.21 tok/s; output unchanged on every golden.
- Added **Qwen-AgentWorld 35B-A3B** (4-bit and 8-bit), installed straight
  from Qwen's bf16 release: one download quantized a shard at a time into
  both widths, router, shared-expert gate, DeltaNet gating projections and
  every norm kept at bf16.
- Every install now comes from its own bf16 release through one converter;
  the embedding and head stay 8-bit for quality (`--head-bits 4` exists and
  is worth about 20% on 35B 4-bit builds).
- Top-8 routing uses the one-simdgroup selector (byte-identical, a few
  percent on the 35B family).

## 5.0 — Qwen3.8-Flash-Next, and per-family decode tuning

[Release v5.0](https://github.com/Pummelchen/NVMAI/releases/tag/v5.0)


- Added **Qwen3.8-Flash-Next 125B-A6B** in 4-bit: 48 layers of gated DeltaNet
  with sparse-indexed attention, 512 experts at top-10, hyper-connection
  residual streams, a QSA key indexer, and hashed n-gram embeddings at layer 1.
  Text-only; the checkpoint's vision tower is not repacked. An install is about
  161 GB on SSD, of which the n-gram table alone is 95 GB, and it runs on a
  24 GiB machine because only a bounded slice of its experts is resident.
- **The expert-cache budget and expert prefetch are now tuned per family and
  quantization** rather than being one number for the catalogue. Both are
  governed by how much of the token is expert I/O, and that varies by nearly 3x
  across the shipped models. Qwen3.8-Flash-Next takes a 12 GiB budget (96 slots)
  and depth-1 prefetch, worth +21.3% together (5.735 to 6.957 tok/s); Qwen 3.6
  and Ornith take depth-1 prefetch at 8-bit (+5.5% / +5.9%) and no prefetch at
  4-bit, where it measured -4.2% / -3.9%. The tuned budget is clamped to half of
  physical memory, so a 16 GiB Mac is not handed a budget measured on a 24 GiB
  one. `--ram-budget` and `NVMAI_PREDICTIVE_PREFETCH` override both, in either
  direction.
- Speculative prefetch now filters the predicted experts by residency *before*
  capping the ring rather than after, so the budget is aimed at experts that
  would otherwise miss instead of being spent on ones already cached. Ring depth
  is a bandwidth decision and is sharply peaked at one read in flight: depth 1
  measured +12.2% where depth 4 measured -9.8%.
- **ANE prefill is now the default** (`NVMAI_PREFILL_ANE=off` opts out). Models
  without an exported sidecar fall back to the GPU automatically.
- **Breaking:** API model ids now always end in the routed-expert width, for
  example `ornith-1.5-35b-a3b_8-Bit`. The width comes from the manifest rather
  than the name, so two quantizations of the same weights are distinguishable in
  `/v1/models`. The bare id is no longer accepted.
- `NVMAICLI` now derives its expert-cache slots the way the server does instead
  of defaulting to a flat 64 for every model, so the two front ends agree.

## 4.6 — Sampler rewrite and ANE prefill

[Release v4.6](https://github.com/Pummelchen/NVMAI/releases/tag/v4.6)

- Production sampling (Top-K 1...64, which includes the default Top-K 20) now
  runs through the tiled three-stage GPU reduction instead of a
  single-threadgroup kernel that re-scanned the full vocabulary once per
  kept candidate. Sampled output at a fixed seed is unchanged
  token-for-token; the per-token sampling cost fell from 15.5 ms to 1.4 ms.
  `NVMAI_SAMPLER_PATH=generic` keeps the old kernel as a measured control.
- Added the experimental opt-in ANE prefill path (`NVMAI_PREFILL_ANE=on`):
  full-attention prefill blocks run on the Neural Engine from a Core ML
  sidecar exported once per model with `tools/export_ane_prefill.py`. A
  6,103-token prompt measured 2.31x faster prefill (132.90 s to 57.52 s)
  with decode unchanged. Off by default because its fp16 attention is not
  byte-identical to the GPU path; the greedy golden baseline runs with it
  off. Short prompts, prompt-cache resumes, and MTP chunks stay on the GPU
  automatically.
- The MTP verify pass now plans both rows' experts as one union, overlaps one
  parallel miss fetch with the shared expert, and reads the lm_head once per
  pass. Faster than the old width-4096 tile scheduler at width 2 with
  byte-identical output; `NVMAI_MTP_VERIFY=tile` retains the old schedule.
  MTP itself remains off: re-qualification still failed promotion at both
  quantizations even at 84-86% draft acceptance.
- Sampling is now visible to `NVMAI_KERNEL_STATS` as its own role, and MTP
  runs report per-pass phase attribution under `NVMAI_RUNNER_STATS`.
- Retained the v4.2 control-plane and v4.3 predictive-prefetch experiments as
  documented, non-default controls; production decode scheduling is
  unchanged from v4.1.
- On the release M3/24 GB benchmark, median Ornith decode improved from 16.45
  to 22.53 tok/s at 4-bit and from 8.75 to 9.40 tok/s at 8-bit.

## 4.1 — Expert hit/fixup streaming

[Release v4.1](https://github.com/Pummelchen/NVMAI/releases/tag/v4.1)

- Decode now executes phase 1 for already-cached routed experts while missing
  experts are read from SSD, then runs a bounded fixup for those misses. Shared
  expert work remains overlapped with routing and I/O.
- Cache-slot leases prevent in-flight expert buffers from being evicted or
  overwritten. The default pread path still bypasses the macOS page cache and
  preserves the configured RAM bound.
- Added per-run hit/miss, reload, read-latency, hidden-I/O, and hit/fixup-layer
  telemetry plus a deterministic barrier-versus-hit/fixup benchmark.
- Kept the Metal expert-I/O backend experimental; production continues to use
  bounded pread because Metal I/O is not yet a complete faster replacement.
- Fixed command-buffer completion tracking found during release benchmarking.
  Golden output remained identical after the scheduling change.
- On the release M3/24 GB benchmark, median Ornith decode improved from 15.31
  to 16.45 tok/s at 4-bit and from 8.31 to 8.75 tok/s at 8-bit.

## 4.0 — Ornith and extended context

[Release v4.0](https://github.com/Pummelchen/NVMAI/releases/tag/v4.0)

- Added an eight-cell Ornith coding/tooling matrix for 4-bit and 8-bit weights,
  Concise on/off, and Thinking on/off. Four isolated Swift, Python,
  TensorFlow, and PyTorch repairs receive up to 25 turns and must pass both
  public execution and chained hidden validation.
- Exposed Ornith/Qwen thinking consistently as the models' official binary
  `off|on` switch in the server, CLI, Mac app, launchers, and benchmark profile.
  Low/Medium/High modes are not offered because the model templates define no
  effort levels or thinking-token budgets.
- Made Ornith 1.5 35B-A3B 8-bit with Concise off and Thinking off the default
  installer, Mac app, launcher, benchmark, release gate, and real-inference
  golden baseline. Qwen 3.6 and Ornith 4-bit remain explicit options.
- Added pinned, text-only Ornith 1.5 35B-A3B installers for 4-bit and 8-bit.
  Ornith reuses the existing bounded Qwen3.5-MoE runtime and SSD expert
  streaming; its tokenizer and chat template remain model-specific. Vision is
  deferred.
- Added reproducible preparation and local import of Ornith's official native
  one-layer MTP draft. It shares the matching target embedding and head while
  keeping draft experts SSD-streamed and bounded. Cross-model Qwen/Ornith
  pairings are rejected. MTP remains experimental and off by default because
  the first M3 benchmarks found no repeatable speedup.
- Standardized Mac app, CLI, Chat Completions, Responses API, decode-service,
  and benchmark defaults across Qwen and Ornith quantizations: temperature
  `0.6`, Top-P `0.95`, Top-K `20`, and presence penalty `0.0`. Nonzero presence
  penalties remain unsupported; greedy correctness and MTP measurements still
  override temperature to `0` explicitly.
- Added 16-, 8-, and 4-bit KV-cache storage with 8-bit as the default. The
  cache remains bounded and grows on demand independently of model weight
  precision.
- Added optional YaRN context scaling for 512K and 1M contexts. Native RoPE is
  still the default; YaRN defaults to 1M when enabled and currently excludes
  MTP.

## 3.9 — Streaming and memory

[Release v3.9](https://github.com/Pummelchen/NVMAI/releases/tag/v3.9)

- KV state now grows on demand, bounded expert I/O is the default, and the
  server accepts a RAM budget that derives the expert-cache size.
- Six-bit support was withdrawn; current supported installations are 4-bit and
  8-bit.

## 3.8 — Runtime measurement

[Release v3.8](https://github.com/Pummelchen/NVMAI/releases/tag/v3.8)

- Reduced transition idle time and improved decode throughput while preserving
  deterministic output.
- Added clearer GPU occupancy, routing, and runtime timing instrumentation.

## 3.7 — Correctness and release safety

[Release v3.7](https://github.com/Pummelchen/NVMAI/releases/tag/v3.7)

- Fixed sampler, moved-install, unload, and concurrency defects found in a
  production audit.
- Added lint, ThreadSanitizer, and real-inference golden-output gates.

## 3.6 — Model residency

[Release v3.6](https://github.com/Pummelchen/NVMAI/releases/tag/v3.6)

- Added lazy loading, idle unload, and manual model unload.
- Improved receipt recovery and prompt-cache consistency for fast-alias turns.

## 3.5 — Robustness

[Release v3.5](https://github.com/Pummelchen/NVMAI/releases/tag/v3.5)

- Hardened streaming tool calls, cancellation, UTF-8 detokenization, installer
  durability, and server queue behavior.
- Aligned server sampling defaults with the Mac app and CLI.

## 3.4 — Launchers and reasoning

[Release v3.4](https://github.com/Pummelchen/NVMAI/releases/tag/v3.4)

- Added the unified server and coding-CLI launchers.
- Added optional reasoning mode and removed the artificial default response cap
  when clients omit one.

## 3.3 — Fast alias

[Release v3.3](https://github.com/Pummelchen/NVMAI/releases/tag/v3.3)

- Added `qwen3.6-35b-a3b-fast` for chat-only coding-CLI requests with much less
  prompt prefill.

## 3.2 — Runtime controls

[Release v3.2](https://github.com/Pummelchen/NVMAI/releases/tag/v3.2)

- Corrected expert-cache and prefill defaults and improved API compatibility.

## 3.1 — Responses API

[Release v3.1](https://github.com/Pummelchen/NVMAI/releases/tag/v3.1)

- Added native `POST /v1/responses` support and direct Codex connectivity.

## 3.0 — Concise mode

[Release v3.0](https://github.com/Pummelchen/NVMAI/releases/tag/v3.0)

- Added per-model concise prompts and standardized model-directory names.

## 2.0 — Performance controls

[Release v2.0](https://github.com/Pummelchen/NVMAI/releases/tag/v2.0)

- Added parallel expert fills, larger expert caches, read advice, larger
  prefill chunks, and the kernel benchmark suite.

## 0.1 — Initial version

- Released Qwen 3.6 inference with the installer, CLI, Mac app, bounded expert
  streaming, and local OpenAI-compatible server.
