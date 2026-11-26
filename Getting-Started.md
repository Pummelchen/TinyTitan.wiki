<img src="assets/wordmark.svg" alt="TinyTitan" height="34">

# Getting Started

*Last verified: 2026-11-14 on macOS 27.2 / Swift 6.4 / arm64 (Apple M3, 24 GB) —
a fresh `git clone` built with `swift build -c release` (940 targets, ~141 s) and
`.build/release/TinyTitanCLI --help` exited 0 in that clone; `swift run -c release
TinyTitanRepack --verify-install --input-ssdai models/qwen3.8-flash-next_125B_A6B_4Bit`
printed "Verified 57 files (175775421554 bytes)" with the receipt intact;
`tools/install_models.sh --help` printed the key list;
`tools/server_launcher.sh --dry-run --model qwen38 --bits 4` printed the server
command and started nothing. The model downloads were not run in this pass: they
fetch 19.5–164 GB each and are an operator decision. Earlier verification:
2026-10-01 — the renamed flag re-run (`--verify-install` on the then-present
Qwen 3.5 4-bit install, "Verified 7 files") and, 2026-09-28, the three-command
loop on [Home](Home), `tools/install_tinytitan.sh --help`,
`tools/server_launcher.sh --client server --model qwen35-4b --bits 4 --port 8084`,
`TinyTitanServer --help`, `tools/dsh_route.sh` (print form), `memory_pressure -Q`,
the `pgrep` process check, and the server workflow in [Cookbook](Cookbook).*

*Current as of 2026-11-26 (`v7.4.1`): the one-command installer (`install_tinytitan.sh`) was verified end-to-end against `v7.4` with Inkling 2 Mini Q4; interactive context (`16K`–`2M`) and KV-precision (`8`/`4`/`16`) launcher prompts are active.*

Use Ornith 1.5 8-bit first. It completed every 8-bit coding/tooling
qualification cell in the current matrix, and the fastest correct
configuration used standard responses with Thinking off. Choose 4-bit when
its lower storage use and higher raw decode speed matter more than that result.

> [!NOTE]
> **7.x (`v7.4.1`) ships standalone TPP/1.1 engine plugins** for **Inkling 2
> Mini** (`inkling-q4-k-xl-unsloth` and `inkling2mini` as `.ssdai` with
> `--kv-bits 4|8|16`), **Ornith 1.5 35B-A3B 4-bit** (`Ornith35B4BitPlugin`),
> and all six **dense Qwen 3.5 2B/4B/9B** pairs (`DenseQwen35Plugin`, GPU or
> `--engine cpu`). Other families keep their retained 6.x path. See the
> [Changelog](Changelog).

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
> staged under `~/.tinytitan/src/.build/` — the converted snapshot is what a
> second width reuses, so it is kept until that width is installed. Put the
> staging on another volume with `TINYTITAN_WORK_DIR=/Volumes/scratch/tt`
> (one fetch, so a resumed conversion continues where it stopped). Everything
> the install creates is under `~/.tinytitan` and `~/.local/bin`.
>
> **It checks disk space first.** A download is refused before it starts when
> the staging volume or the models volume cannot hold it, naming both numbers
> and both ways out (free space, or `TINYTITAN_WORK_DIR` on another volume);
> `TINYTITAN_SKIP_DISK_CHECK=1` overrides. Staging is then cleaned
> automatically as widths complete, and anything left — a snapshot waiting for
> a width you have not installed yet — is reported by `tools/install_models.sh`
> and reclaimable with `tools/install_models.sh clean`.

## 1. Check the Mac

You need Apple Silicon, macOS 26+, and enough free internal SSD space. The
one-command install needs nothing else; building from source
([step 2](#2-build-from-source)) also needs **Xcode 27 with Swift 6.4**, which is
the only supported toolchain.

| Model | Installed size | Status |
| --- | ---: | --- |
| Ornith 1.5 8-bit | about 36.9 GB | Default, text-only |
| Ornith 1.5 4-bit | about 19.5 GB | Supported, smaller and faster decode; the 7.0 shipped variant |
| Qwen 3.6 4-bit | about 19.5 GB | Supported |
| Qwen 3.6 8-bit | about 37.8 GB | Supported, slower |
| Qwen-AgentWorld 4-bit | about 20 GB | Supported: tuned for agentic tool use |
| Qwen-AgentWorld 8-bit | about 41 GB | Supported, slower |
| KAT-Coder-V2.5-Dev 4-bit | about 20 GB | Supported: Kwaipilot's Qwen 3.6 fine-tune for agentic coding; measured on a real install |
| KAT-Coder-V2.5-Dev 8-bit | about 38 GB | Supported; same answers, slower |
| Qwen 3.5 2B / 4B / 9B | about 2.2–11.0 GB | 4-bit and 8-bit; GPU by default, CPU on request |
| Qwen3.8-Flash-Next 4-bit | about 164 GB | Supported: the largest model, and the most disk |
| Qwen3.8-Flash-Next 8-bit | about 220 GB | Supported, slower |
| Inkling 2 Mini UD-Q4_K_XL (Unsloth) | about 17.6 GB | Supported (`.ssdai` plugin, `--kv-bits 4\|8\|16`, default 8-bit KV / 128K context) |
| Inkling 2 Mini Original (NVFP4/MXFP8) | about 19.5 GB | Supported (`.ssdai` plugin, `--kv-bits 4\|8\|16`, opt-in MTP) |

> [!NOTE]
> **The `katcoder` install command was broken in 5.4–5.16** (issue #19). A
> converter guard keyed its duplicate-tensor check on the tensor name instead of
> name + width, so a fresh conversion stopped at the first routed expert with
> `duplicate source tensor model.language_model.layers.N.mlp.experts.0.down_proj.weight`.
> It was fixed in `025dacb` and first shipped in **v5.17**, and the
> conversion now builds both widths from the real checkpoint; a full `both`
> install is being re-verified (tracker **TT-048**). Installs already under
> `models/` are unaffected — the bug was in conversion, not in the runtime.
> **On a 5.4–5.16 build there is no installer workaround**; convert one width at
> a time instead, then repack:
> `python3 tools/prepare_agentworld.py --model katcoder --bits 4 --output .build/katcoder-affine --work .build/katcoder-shards`
> followed by
> `TinyTitanRepack --input-snapshot .build/katcoder-affine --model-id kat-coder-v2.5 --output models/kat-coder-v2.5_35B_A3B_4Bit`.

> [!NOTE]
> The dense Qwen 3.5 **2B** is a light worker, not a small agent: it is the right
> size for chat, summaries and recall, and it can lose track of a two-part
> instruction. Use a 4B or 9B, or a 35B, when the output has to be right.

Sizes are approximate. `tools/install_models.sh --help` prints each model's
source and exact disk size, and [Installation and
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
directory; it does not stage a second full checkpoint.

```bash
# Recommended default 8-bit model; --model ornith15-8bit is optional
swift run -c release TinyTitanRepack \
  --output models/ornith-1.5_35B_A3B_8Bit

# Smaller Ornith 1.5 text model, 4-bit
swift run -c release TinyTitanRepack \
  --model ornith15 \
  --output models/ornith-1.5_35B_A3B_4Bit

# Optional Qwen 3.6 model, 4-bit
swift run -c release TinyTitanRepack \
  --model qwen36 \
  --output models/qwen3.6_35B_A3B_4Bit

# Optional Qwen 3.6 model, 8-bit
swift run -c release TinyTitanRepack \
  --model qwen36-8bit \
  --output models/qwen3.6_35B_A3B_8Bit
```

If the download is interrupted, repeat the same command with `--resume`.
Use `HF_TOKEN` only when Hugging Face explicitly requests authentication.

### The catalog installer

`tools/install_models.sh` wraps these installs and knows the whole catalogue,
including the models that are converted from a checkpoint rather than streamed.
Running it with no argument shows what is installed and what is missing, and
`--help` lists the sources:

```bash
tools/install_models.sh                     # what is installed
tools/install_models.sh katcoder            # KAT-Coder-V2.5-Dev 4-bit
tools/install_models.sh katcoder-8bit       # KAT-Coder-V2.5-Dev 8-bit
tools/install_models.sh katcoder both       # both widths, ONE download
```

**Use `both` when you want two widths of the same model.** The Qwen3.5-MoE
checkpoints -- Ornith 1.5, Qwen 3.6, Qwen-AgentWorld and KAT-Coder -- convert
their 4-bit and 8-bit builds in a single pass from one ~70 GB fetch, so asking
for one width at a time fetches that checkpoint twice. Installing a single
width still converts both and keeps the other snapshot, so adding the second
width later reuses it instead of downloading again. (The Ornith 1.5 122B is
the exception: its two widths are separate fetches by design — no 24 GB Mac
can hold both snapshots staged at once.)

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
arguments and the menu lists the models you have, then the supported ones you do
not, marked `not installed` — picking one of those downloads and converts it and
then starts normally, so nothing about the choice differs from an installed
model. `tools/server_launcher.sh --model katcoder --bits 4` does the same for a
model named outright; `--install` answers the download question ahead of time. A
piped or `--dry-run` invocation never downloads: it prints the
`tools/install_models.sh <key>` command instead.

To discard an incomplete installation:

```bash
swift run -c release TinyTitanRepack \
  --discard-partial \
  --output models/ornith-1.5_35B_A3B_8Bit
```

### Optional Ornith MTP sidecar

MTP is experimental and disabled by default. The official MLX text releases
omit the draft layer, so prepare it from Ornith's pinned original shard. This
downloads about 4.1 GiB and creates a roughly 454 MiB 4-bit sidecar:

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
  --model models/ornith-1.5_35B_A3B_8Bit \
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
  --input-ssdai models/ornith-1.5_35B_A3B_8Bit
```

Run a deterministic smoke test:

```bash
.build/release/TinyTitanCLI \
  --model models/ornith-1.5_35B_A3B_8Bit \
  --prompt "The capital of France is" \
  --max-new 32 \
  --temperature 0
```

Text is written to standard output; timing and token counts are written to
standard error. The live KV cache defaults to 8-bit regardless of whether the
installed weights are 4-bit or 8-bit. See [Runtime Controls](Runtime-Controls)
for 16-/8-/4-bit KV selection and optional 512K/1M YaRN context.

## 5. Choose an interface

- CLI and scripts: `.build/release/TinyTitanCLI --help`
- A prompt box in the browser: `tools/server_launcher.sh --web`, which starts the
  server and opens TinyTitan's own DeepSeek Harness on a local page already
  pointed at the model
- API and coding CLIs: `tools/server_launcher.sh`, which starts the server on
  its own or opens Codex, Claude Code, Qwen Code, OpenCode or Zed against it —
  see [Local Server](OpenAI-Compatible-Server)

```bash
tools/server_launcher.sh                                   # asks everything
tools/server_launcher.sh --client server --model ornith 4   # API only
tools/server_launcher.sh --client codex  --model ornith 4   # API + client
tools/server_launcher.sh --web --model ornith 4             # API + browser chat
tools/server_launcher.sh --model katcoder 4 --install       # fetch it, then start
```

The browser window is optional and set up by `tools/dsh_local.sh`, which installs
a **pinned** DeepSeek Harness into `~/.tinytitan` and keeps it entirely separate
from any DeepSeek Harness you already run: its own home, its own npm prefix, its
own pnpm store, and port 7788 (the next free port if that one is taken) rather
than the stock 3080. The installer offers it as `--web`, or you can run
`tools/dsh_local.sh ensure` afterwards. `tools/dsh_local.sh status` reports what
is installed and where.

Pick the model with `--model` and `--bits`: the keys are `ornith`, `qwen36`,
`agentworld`, `katcoder`, `qwen38`, and `qwen35-2b`/`qwen35-4b`/`qwen35-9b`;
`--bits 4|8` selects the width, and a served id from `/v1/models` names its own.
The launcher serves OpenAI-compatible on `http://127.0.0.1:8080/v1` and Anthropic
Messages at `http://127.0.0.1:8080`, and accepts any API key because it never
authenticates.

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
