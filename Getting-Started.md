<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# Getting Started

*Last verified: 2026-12-11 on macOS 27.2 / Swift 6.4 / arm64 (Apple M3, 24 GB)
— `main` at 7.6.4: `tools/lint.sh` 19/19, `PDFMediaTests` 14/14 and
`benchmark/test_media_client_matrix.py` 10/10. The full serial suite and the
golden baselines were not re-run for this pass, and the model downloads are not
run in a verification pass: they fetch tens of GB each and are an operator
decision. Earlier verification records are in the git history and the
[Changelog](Changelog).*

Use **Ornith 1.5 35B-A3B 4-bit** first: it is the default installer, launcher,
benchmark and golden baseline, and the only Ornith width shipped. Choose an
Inkling 2 Mini install when a smaller footprint matters.

> [!NOTE]
> **7.x ships standalone TPP/1.2 engine plugins** for the four shipped installs:
> **Ornith 1.5 35B-A3B 4-bit** (`Ornith35B4BitPlugin`), **Qwen 4 35B-A3B
> 4E-16R** (`Qwen4Flash35BPlugin`), the **Inkling 2 Mini Unsloth GGUF build**
> (`inkling-q4-k-xl-unsloth`, `.ssdai`, `--kv-bits 4|8|16`), and the **Inkling 2
> Mini Original NVFP4 build** (`inkling2mini`, `.ssdai`, `--kv-bits 4|8|16`). An
> install no shipped plugin claims is refused by name — the 6.x engine path and
> the other families left the tree (TT-142, 2026-11-28). See [Model
> Support](Model-Support) and the [Changelog](Changelog).

> [!TIP]
> **Prefer one command?** `tools/install_tinytitan.sh` does steps 1–3 for you: it
> checks the Mac, downloads the published `arm64` executables and verifies their
> published checksum, offers to download a model, and installs a `tinytitan`
> command that starts the server — then offers to start it, so you finish with
> the base URL a client points at. It needs no Xcode, Homebrew, git, Node or
> Python. With
> `--web` it also sets up the browser chat window (see
> [step 5](#5-choose-an-interface)). From a clone:
>
> ```bash
> tools/install_tinytitan.sh
> ```
>
> or without a clone already on disk:
>
> ```bash
> bash -c "$(curl -fsSL https://raw.githubusercontent.com/Pummelchen/TinyTitan/main/tools/install_tinytitan.sh)"
> ```
>
> Use that form rather than `curl … | bash`: a pipe makes the script's stdin the
> pipe, so it cannot ask anything and takes the default at every step — including
> the model download. It will **not** set up the browser window, because that
> prompt needs a terminal; pass `--web` if you want it without one.
>
> It is safe to re-run, and it never deletes a model. The rest of this page is
> the same installation by hand, one step at a time, for when you want to see or
> control each part.
>
> **Where it writes.** The finished model goes to `~/.tinytitan/models/<name>`
> with its install receipt beside it, and the download plus its conversion are
> staged under `~/.tinytitan/src/.build/`. Put the staging on another volume
> with `TINYTITAN_WORK_DIR=/Volumes/scratch/tt`. Everything the install creates
> is under `~/.tinytitan` and `~/.local/bin`.
>
> **It checks disk space first.** A download is refused before it starts when
> the staging volume or the models volume cannot hold it, naming both numbers
> and both ways out (free space, or `TINYTITAN_WORK_DIR` on another volume);
> `TINYTITAN_SKIP_DISK_CHECK=1` overrides. Staging is cleaned automatically,
> and anything left is reported by `tools/install_models.sh`
> and reclaimable with `tools/install_models.sh clean`.

## 1. Check the Mac

You need Apple Silicon, macOS 26+, and enough free internal SSD space. The
one-command install needs nothing else; building from source
([step 2](#2-build-from-source)) also needs **Xcode 27 with Swift 6.4**, which is
the only supported toolchain.

| Model | Installed size | Status |
| --- | ---: | --- |
| Ornith 1.5 35B-A3B 4-bit | about 19.5 GB | Default; the golden baseline. Image, video and PDF with the vision sidecar |
| Qwen 4 35B-A3B 4E-16R | about 65 GB | Shipped (`Qwen4Flash35BPlugin`, 1M native window, image, video and PDF with the vision sidecar) |
| Inkling 2 Mini UD-Q4_K_XL (Unsloth) | about 17.6 GB | Shipped (`.ssdai` plugin, `--kv-bits 4\|8\|16`, default 8-bit KV / 128K context) |
| Inkling 2 Mini Original (NVFP4/MXFP8) | about 19.5 GB | Shipped (`.ssdai` plugin, `--kv-bits 4\|8\|16`) |

No additional models are planned. New models are accepted only through a fully
working pull request using the
[LLM plugin specification](https://github.com/Pummelchen/TinyTitan/blob/main/docs/plugin-api-v1.md).
Sizes are approximate. `tools/install_models.sh --help` prints each
model's source and exact disk size, and [Installation and
Configuration](Installation-and-Configuration) covers staging, disk checks and
how to move a download to another volume.

Before loading a model, confirm that memory pressure is acceptable and no
other local-model process is running:

```bash
memory_pressure -Q
pgrep -fl 'TinyTitanServer|TinyTitanCLI|TinyTitanPackageTests|swiftpm-testing-helper|mlx_lm|mlx-lm'
```

Continue only when the process check prints nothing. Do not terminate a process
you did not start.

## 2. Build from source

Skip this step if you used the one-command install above: it downloads the
released binaries instead. Building by hand is the contributor path and needs
**Xcode 27 with Swift 6.4** — the only supported toolchain; a build from another
Swift may work but is not tested here.

```bash
git clone https://github.com/Pummelchen/TinyTitan.git
cd TinyTitan
swift build -c release
```

## 3. Install a model

The installer streams verified ranges directly into the final `.ssdai`
directory; it does not stage a second full checkpoint. Every shipped row is
4-bit; the retired families' keys were removed with their converters.

```bash
# Recommended default model
swift run -c release TinyTitanRepack \
  --model ornith15 \
  --output models/ornith-1.5_35B_A3B_4Bit

# Smaller Inkling 2 Mini installs (published quantizations, repacked)
tools/install_models.sh inkling-q4-k-xl-unsloth
tools/install_models.sh inkling2mini
```

If the download is interrupted, repeat the same command with `--resume`.
Use `HF_TOKEN` only when Hugging Face explicitly requests authentication.

### The catalog installer

`tools/install_models.sh` wraps these installs; running it with no argument
shows what is installed and what is missing, and `--help` lists the sources:

```bash
tools/install_models.sh                  # what is installed
tools/install_models.sh ornith15         # Ornith 1.5 35B-A3B 4-bit
```

**An interrupted install resumes when you re-run it.** There is no flag to add:
the installer adopts the output shards a previous run finished and keeps the
checkpoint shards still in its work directory, so a completed shard is not
downloaded again and a partial one continues from its last byte.

A download and its conversion each report a percentage while they run — one
line, rewritten in place on a terminal, and one line per 10% in a log or a
pipe (`TINYTITAN_NO_PROGRESS=1` turns it off):

```
converting  38.7/91.6 GB  42%  4/13 shards  eta 12m
installing  12.3/38.1 GB  32%  eta 4m10s
```

**The launcher fetches a model you ask for, or that you pick.** Run it with no
arguments and the menu lists the models you have, then the shipped ones you do
not, marked `not installed` — picking one of those downloads and converts it and
then starts normally, so nothing about the choice differs from an installed
model. `tools/server_launcher.sh --model inkling2mini` does the same for a
model named outright; `--install` answers the download question ahead of time. A
piped or `--dry-run` invocation never downloads: it prints the
`tools/install_models.sh <key>` command instead.

To discard an incomplete installation:

```bash
swift run -c release TinyTitanRepack \
  --discard-partial \
  --output models/ornith-1.5_35B_A3B_4Bit
```

### Optional Ornith MTP sidecar

MTP measured no decode benefit on the M3 and is **out of the shipped paths**;
the preparation tool stays for a measured experiment. The official MLX text
releases omit the draft layer, so prepare it from Ornith's pinned original
shard. This downloads about 4.1 GiB and creates a roughly 454 MiB 4-bit
sidecar:

```bash
python3 -m venv .build/ornith-mtp-venv
.build/ornith-mtp-venv/bin/pip install numpy safetensors ml_dtypes huggingface_hub

HF_HOME="$PWD/.build/hf-cache" \
  .build/ornith-mtp-venv/bin/hf download \
  ornith-ai/Ornith-1.5-35B-A3B \
  config.json model.safetensors.index.json model-00016-of-00016.safetensors \
  --revision e4dfb35a93d4b6822a811a7676f3488514abe7e2 \
  --local-dir .build/ornith-mtp-source

.build/ornith-mtp-venv/bin/python tools/prepare_ornith_mtp.py \
  --source-shard .build/ornith-mtp-source/model-00016-of-00016.safetensors \
  --source-config .build/ornith-mtp-source/config.json \
  --source-index .build/ornith-mtp-source/model.safetensors.index.json \
  --output .build/ornith-mtp-affine-4bit

swift run -c release TinyTitanRepack \
  --input-snapshot .build/ornith-mtp-affine-4bit \
  --model-id ornith-1.5-35b-a3b-mtp-4bit \
  --output models/ornith-1.5_35B_A3B_MTP_4Bit
```

The preparation tool verifies the pinned index, architecture, all 785 MTP
tensors, shapes, and dtypes before converting. The local import uses the same
hashed manifest, trusted receipt, and SSD expert layout as a normal install.
Enable it only for a measured experiment:

```bash
.build/release/TinyTitanServer \
  --model models/ornith-1.5_35B_A3B_4Bit \
  --mtp-model models/ornith-1.5_35B_A3B_MTP_4Bit \
  --prompt-cache-mode off \
  --port 8081
```

MTP requires greedy decoding and native RoPE; it cannot be combined with YaRN
or prompt-cache reuse. See [Benchmarks](Benchmarks) before enabling it.

## 4. Verify and run

Verify without loading the model:

```bash
swift run -c release TinyTitanRepack \
  --verify-install \
  --input-ssdai models/ornith-1.5_35B_A3B_4Bit
```

Run a deterministic smoke test:

```bash
.build/release/TinyTitanCLI \
  --model models/ornith-1.5_35B_A3B_4Bit \
  --prompt "The capital of France is" \
  --max-new 32 \
  --temperature 0
```

Text is written to standard output; timing and token counts are written to
standard error. The live KV cache defaults to 8-bit regardless of the
installed weights' precision. See [Runtime Controls](Runtime-Controls)
for 16-/8-/4-bit KV selection and Ornith's optional YaRN context.

## 5. Choose an interface

- CLI and scripts: `.build/release/TinyTitanCLI --help`
- API and coding CLIs: `tools/server_launcher.sh`, which starts the server on
  its own or opens Codex, Claude Code, Qwen Code, OpenCode or Zed against it —
  see [Local Server](OpenAI-Compatible-Server)

```bash
tools/server_launcher.sh                                   # asks everything
tools/server_launcher.sh --client server --model ornith     # API only
tools/server_launcher.sh --client codex  --model ornith     # API + client
tools/server_launcher.sh --model inkling2mini --install     # fetch it, then start
```

DeepSeek Harness support was retired on 2026-11-26; the bundled harness setup
and its `--web` prompt box were removed. Use any OpenAI- or Anthropic-compatible
client (Codex, Claude Code, Qwen Code, OpenCode, Zed) against the local server
instead.

Pick the model with `--model`: the keys are `ornith` (also `ornith15`),
`inkling-q4-k-xl-unsloth` and `inkling2mini`, and a served id from `/v1/models`
names its own width. The launcher serves OpenAI-compatible on
`http://127.0.0.1:8080/v1` and Anthropic Messages at `http://127.0.0.1:8080`,
and accepts any API key because it never authenticates.

## If the model directory moves

The verified receipt is bound to the absolute installation path. Moving or
renaming the directory causes `trusted receipt invalid: model directory
mismatch`; it does not mean the model is corrupt. Reissue the receipt in place:

```bash
swift run -c release TinyTitanRepack \
  --verify-install \
  --input-ssdai /new/path/to/model
```

Never hand-edit `verified-install.json`.
