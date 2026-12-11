<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# FAQ

*Current as of 2026-12-11 (`main` at 7.6.4; the newest published release is
`v7.6.3`): the matrix answers reflect the 2026-11-27 owner decision, TT-142 and
TT-149 — the shipped set is Ornith 1.5 35B-A3B 4-bit, Qwen 4 35B-A3B 4E-16R and
the two Inkling 2 Mini installs, and the 6.x engine path and the dense CPU
engine left the tree. The standing recipes below (the moved-model receipt, the
model-process check) are unchanged. See [Model Support](Model-Support) for the
matrix and [Home](Home) for the long-term support (LTS) note.*

## Which model should I install?

Ornith 1.5 35B-A3B 4-bit is the default installer, launcher, benchmark, and
real-inference baseline, and the only Ornith width shipped. Choose one of the
two Inkling 2 Mini installs when a smaller footprint matters — the Unsloth
GGUF build (`inkling-q4-k-xl-unsloth`) and the Original NVFP4 build
(`inkling2mini`). No additional models are planned. New models are accepted
only through a fully working pull request using the
[LLM plugin specification](https://github.com/Pummelchen/TinyTitan/blob/main/docs/plugin-api-v1.md).

## Can I choose the CPU or the GPU?

No. Since 2026-11-28 (TT-142) every shipped model runs on the GPU over Metal,
with routed experts streamed from SSD; the dense CPU engine and its
`--engine cpu` / `--cpu` / `<id>@cpu` routes were removed. There is one
generation path, and an install no plugin claims is refused by name.

## Can I still use 6-bit?

No. TinyTitan supports 4-bit only in the shipped matrix. An existing 6-bit
file is not necessarily corrupt, but nothing installs or serves it.

## Why does TinyTitan stream from SSD?

The routed expert pool is larger than the desired resident working set.
TinyTitan keeps shared weights and a bounded expert cache resident, then reads only
the experts selected for each token. This keeps memory use controlled at the
cost of storage-dependent decode speed.

## Why is the first token slow?

The prompt must be prefilled before decode begins. Large coding clients can
send thousands of tokens of instructions and tools. Use prompt-state reuse for
continued conversations, or the chat-only fast alias for direct questions.

## What is the fast alias?

`ornith-1.5-35b-a3b_4-Bit-fast` uses the same model weights but removes known
coding-CLI system prompts, tool definitions, and reminder scaffolding before
prefill. It can answer direct questions much sooner, but it cannot perform the
stripped agent tool loop. Use `ornith-1.5-35b-a3b_4-Bit` for tool-based work.
Every id ends in the routed-expert width, so check `/v1/models` rather than
assuming the bare name.

## Why are cached tokens still zero?

The first request is a miss. A hit requires an exact compatible prefix and the
same model, runtime profile, context, template, and tools. RAM entries disappear
when the server restarts or unloads. Configure `--prompt-cache-disk` when
compatible state must survive restarts.

## Can more RAM make it faster?

Sometimes, when the expert cache is too small. Beyond that point, more slots
add memory pressure without helping. The default is a shipped per-install entry,
measured on that install rather than derived by a rule: **Ornith 4-bit ships
160 slots**, and the Inkling Q4 install defaults to **96 slots** when its
planned footprint fits the GPU's working set, keeping the 8 GiB (69-slot)
fallback on a smaller Mac; the NVFP4 install keeps its own 8 GiB default
because its larger slots put the same byte count into swap. The 35B family has
flattened above a 90% hit rate, where extra slots buy little. The budget is
clamped to a third of physical memory, so a smaller Mac falls back rather than
over-committing. Benchmark before changing it with `--ram-budget`.

## Does TinyTitan need MLX, or an MLX release of a model?

No to both. TinyTitan has no MLX dependency: inference is native Swift over
hand-written Metal kernels, and the package depends only on a tokenizer and an
HTTP server.

What it needs is a *quantization layout* — affine, group size 64, BF16 scale and
bias, packed into `u32`. MLX happens to write exactly that, which is why an
`mlx-community` release can be repacked directly. It is a convenient supply of
checkpoints, not a requirement.

An ordinary bf16 or fp16 safetensors checkpoint works too, and is usually the
better source: quantizing once from the original weights beats inheriting
somebody else's quantization error. The quantizer is in this repository
(`quantize_affine()` in `tools/prepare_ornith_mtp.py`). GGUF is the weakest
source, because its k-quants would have to be dequantized and re-quantized —
lossy twice. The shipped Inkling Q4 install is the one GGUF-sourced row: the
installer repacks the Unsloth `UD-Q4_K_XL` checkpoint into `.ssdai` at install
time, so nothing reads GGUF at runtime.

The real cost of adding a model is the architecture, not the file format. A
model that fits a family TinyTitan already implements is largely a conversion job;
a new architecture needs kernels and a numerical parity pass.

## Why is 8-bit slower?

It stores and reads more expert data per generated token. Its value is higher
weight fidelity, not throughput. The shipped matrix is 4-bit only; an 8-bit
Ornith width is not shipped.

## How do I enable 512K, 1M or 2M context?

For Ornith 1.5, enable YaRN with `--rope-scaling yarn`. It selects 1M by
default; add `--max-context 524288` for 512K or `--max-context 2097152` for
2M. Native RoPE remains capped at 262,144 tokens, which is also the default
window. At 1M, use `--kv-bits 4` on a memory-constrained Mac. At 2M even 4-bit
does not fit a 24 GB machine: this family costs 12 KB of KV per token at
8-bit, so 2M is 24.6 GB before the model. The rung exists for hosts that can
hold it, and the loader refuses rather than silently clamping. YaRN cannot
currently be combined with MTP.

The Inkling 2 Mini installs carry native 512K/1M windows and stay off the YaRN
path; their implicit context default is capped at 128K. See
[Runtime Controls](Runtime-Controls) for commands and memory estimates.

## The model stopped loading after I moved it. Is it corrupt?

Usually not. The receipt is bound to the original absolute path. Reissue it in
place:

```bash
swift run -c release TinyTitanRepack \
  --verify-install \
  --input-ssdai /new/path/to/model
```

Do not edit the receipt manually.

## Can I run the CLI and the server together?

Do not run multiple model processes. Check with:

```bash
pgrep -fl 'TinyTitanServer|TinyTitanCLI|TinyTitanPackageTests|swiftpm-testing-helper|mlx_lm|mlx-lm'
```

Stop only a process you launched.

## Does TinyTitan execute tool calls?

No. It can generate function-call requests, but the client decides whether to
run them and applies its own permission policy.

## Can I expose the server to another machine?

No. It has no remote authentication or TLS and must remain on `127.0.0.1`.
Do not proxy or tunnel it.

## Is Ornith supported?

Yes, for text generation and function calls in 4-bit. Ornith runs on its own
TPP/1 plugin — its own tokenizer and chat template are installed with the
model. Image, video and PDF input are live through its vision sidecar (TT-148);
audio is not supported on any route. Ornith's native MTP layer was measured on
the M3 and did not improve decode, so MTP is disabled by default, and its ANE
prefill arm was rejected on the quality gate (TT-099): the GPU serves
byte-identical text.

## What does `error: model directory not found: <path>` mean?

`--model` named a path that is not a directory. Check the spelling against
`tools/install_models.sh`, which prints the installed directory names.

## What does `error: installed tokenizer is missing chat_template.jinja` mean?

The directory exists but is not a complete install; reinstall that model.

For installation problems, return to [Getting Started](Getting-Started). For
server setup, use [Local Server](OpenAI-Compatible-Server).

## Getting help

- **Bugs and feature requests:** [GitHub Issues](https://github.com/Pummelchen/TinyTitan/issues).
  The issue templates ask for the exact command, its output and your hardware.
  A model run that fails for any other reason reports the command, hardware, RAM,
  macOS and Swift version alongside the error; include the whole message.
- **Questions and how-to:** the wiki — [Getting Started](Getting-Started), the
  [Cookbook](Cookbook) and this FAQ.
- **Security:** do not open a public issue; see
  [SECURITY.md](https://github.com/Pummelchen/TinyTitan/blob/main/SECURITY.md).
- **Contributing:** [CONTRIBUTING.md](https://github.com/Pummelchen/TinyTitan/blob/main/CONTRIBUTING.md)
  and [AGENTS.md](https://github.com/Pummelchen/TinyTitan/blob/main/AGENTS.md).
