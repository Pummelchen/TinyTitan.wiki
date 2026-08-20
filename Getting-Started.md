# Getting Started

Use the 4-bit model first. It is the smallest and fastest supported option;
choose 8-bit only when its higher weight fidelity is worth the extra storage
and lower decode speed.

## 1. Check the Mac

You need Apple Silicon, macOS 26+, Swift 6.3+, and enough free internal SSD
space.

| Model | Installed size | Status |
| --- | ---: | --- |
| Qwen 3.6 4-bit | about 19.5 GB | Default |
| Ornith 1.5 4-bit | about 19.5 GB | Supported, text-only |
| Qwen 3.6 8-bit | about 37.8 GB | Supported, slower |
| Ornith 1.5 8-bit | about 36.9 GB | Supported, text-only |
| 6-bit | about 29 GB | Legacy; withdrawn in 3.9 |

Before loading a model, confirm that memory pressure is acceptable and no
other local-model process is running:

```bash
memory_pressure -Q
pgrep -fl 'NVMAIServer|NVMAIMac|NVMAIDecodeService|NVMAICLI|NVMAIPackageTests|swiftpm-testing-helper|mlx_lm|mlx-lm'
```

Continue only when the process check prints nothing. Do not terminate a process
you did not start.

## 2. Build

```bash
git clone https://github.com/Pummelchen/NVMAI.git
cd NVMAI
swift build -c release
```

## 3. Install a model

The installer streams verified ranges directly into the final `.gturbo`
directory; it does not stage a second full checkpoint.

```bash
# Recommended 4-bit model
swift run -c release NVMAIRepack \
  --model qwen36 \
  --output models/qwen3.6_35B_A3B_4Bit

# Optional 8-bit model
swift run -c release NVMAIRepack \
  --model qwen36-8bit \
  --output models/qwen3.6_35B_A3B_8Bit

# Ornith 1.5 text model, 4-bit
swift run -c release NVMAIRepack \
  --model ornith15 \
  --output models/ornith-1.5_35B_A3B_4Bit

# Ornith 1.5 text model, 8-bit
swift run -c release NVMAIRepack \
  --model ornith15-8bit \
  --output models/ornith-1.5_35B_A3B_8Bit
```

If the download is interrupted, repeat the same command with `--resume`.
Use `HF_TOKEN` only when Hugging Face explicitly requests authentication.

To discard an incomplete installation:

```bash
swift run -c release NVMAIRepack \
  --discard-partial \
  --output models/qwen3.6_35B_A3B_4Bit
```

## 4. Verify and run

Verify without loading the model:

```bash
swift run -c release NVMAIRepack \
  --verify-install \
  --input-gturbo models/qwen3.6_35B_A3B_4Bit
```

Run a deterministic smoke test:

```bash
.build/release/NVMAICLI \
  --model models/qwen3.6_35B_A3B_4Bit \
  --prompt "The capital of France is" \
  --max-new 32 \
  --temperature 0
```

Text is written to standard output; timing and token counts are written to
standard error. The live KV cache defaults to 8-bit regardless of whether the
installed weights are 4-bit or 8-bit. See [Runtime Controls](Runtime-Controls)
for 16-/8-/4-bit KV selection and optional 512K/1M YaRN context.

## 5. Choose an interface

- Mac app: `.build/release/NVMAIMac`
- CLI and scripts: `.build/release/NVMAICLI --help`
- API and coding CLIs: [Local Server](OpenAI-Compatible-Server)

The Mac app model preference accepts `qwen36`, `qwen36-8bit`, `ornith15`, and
`ornith15-8bit`:

```bash
defaults write NVMAI model ornith15
.build/release/NVMAIMac
```

## If the model directory moves

The verified receipt is bound to the absolute installation path. Moving or
renaming the directory causes `trusted receipt invalid: model directory
mismatch`; it does not mean the model is corrupt. Reissue the receipt in place:

```bash
swift run -c release NVMAIRepack \
  --verify-install \
  --input-gturbo /new/path/to/model
```

Never hand-edit `verified-install.json`.
