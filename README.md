# yue2.cpp — Windows builds

Unofficial Windows builds of [yue2.cpp](https://github.com/ServeurpersoCom/yue2.cpp),
the local YuE2 song-generation server: style tags + lyrics in, a 48 kHz stereo
song out, plus the ABC score the model composed on the way.

**This repository ships no source code and no model weights.** It exists so the
binaries can be downloaded and updated without building them by hand. Every
build is compiled from upstream at the commit named in its release notes.

## What's in a release

| Asset | Backend | Size | Notes |
|---|---|---|---|
| `yue2-server-vulkan-cpu-win64.zip` | Vulkan + CPU | ~14 MB | Runs on any GPU vendor (and CPU); no NVIDIA runtime needed |
| `yue2-server-cuda13-win64.zip` | CUDA 13 + CPU | ~500 MB | Fastest on NVIDIA; needs an R580+ driver. Most of the size is `cublasLt64_13.dll` (476 MB) |

Each zip unpacks flat into one folder:

```
yue-server.exe
ggml.dll  ggml-base.dll  ggml-cpu.dll  ggml-vulkan.dll   (or ggml-cuda.dll + cublas/cudart)
msvcp140.dll  msvcp140_1.dll  vcruntime140.dll  vcruntime140_1.dll  vcomp140.dll
runtime.json
```

The MSVC runtime DLLs are bundled so the engine runs on a machine without the
Visual C++ redistributable. `runtime.json` records the upstream commit, the
ggml commit and the backend this build was compiled with.

`SHA256SUMS` covers every asset — check it before running anything:

```powershell
Get-FileHash .\yue2-server-vulkan-cpu-win64.zip -Algorithm SHA256
```

## How to use it

The server needs two model files that are **not** here (7.7 GB):

- `YuE2-3B-Q8_0.gguf` (or Q6_K / BF16) — the backbone
- `YuE2-Vae-F32.gguf` — the decoder

Grab them from [Serveurperso/YuE2-GGUF](https://huggingface.co/Serveurperso/YuE2-GGUF)
(CC BY-NC 4.0), or from the ModelScope mirror
[`catterda/YuE2-3B-GGUF`](https://modelscope.cn/models/catterda/YuE2-3B-GGUF).
Optional, only for transcription and audio-conditioned generation:
`MERT-v2-FullSong-F32.gguf`, `SheetSage2-F32.gguf`,
`yue2-mothersuperior-realaudio-tokenizer-v4-F32.gguf` (keep them beside each other).

```powershell
.\yue-server.exe --model YuE2-3B-Q8_0.gguf --vae YuE2-Vae-F32.gguf --port 8087
```

Then open <http://localhost:8087>.

Useful flags: `--device CUDA0|Vulkan0|CPU`, `--max-seq 8192` (less VRAM),
`--transcriber SheetSage2-F32.gguf`, `--tokenizer ...`, `--adapters <dir>`,
`--keep-loaded`. Full list: `yue-server.exe --help`.

## How these builds are made

```powershell
git clone https://github.com/ServeurpersoCom/yue2.cpp.git
cd yue2.cpp

# Vulkan + CPU
cmake -B build -G "Ninja Multi-Config" -DGGML_VULKAN=ON -DGGML_CUDA=OFF
cmake --build build --config Release --target yue-server

# CUDA + CPU (CUDA 13)
cmake -B build-cuda -G "Ninja Multi-Config" -DGGML_CUDA=ON -DGGML_VULKAN=OFF `
  -DCMAKE_CUDA_COMPILER="<cuda>/bin/nvcc.exe" -DCMAKE_CUDA_ARCHITECTURES=86;89;120
cmake --build build-cuda --config Release --target yue-server
```

MSVC (Visual Studio Build Tools 2022) + CMake + Ninja. The DLLs beside the
executable are copied from the compiler's redistributable folder and the CUDA
toolkit's `bin\x64`.

## Licence

yue2.cpp is MIT-licensed (© the yue2.cpp authors) — see [LICENSE](LICENSE).
The build includes ggml (MIT) and, in the CUDA package, NVIDIA CUDA runtime
libraries, which NVIDIA permits redistributing as part of an application.

The model weights are **CC BY-NC 4.0** (M·A·P): non-commercial. They are not
included here.

This is not an official release of yue2.cpp and is not endorsed by its authors.
If a build is broken or a licence holder objects, open an issue — it will be
pulled.
