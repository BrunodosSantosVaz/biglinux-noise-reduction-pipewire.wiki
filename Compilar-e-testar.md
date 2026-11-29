# 🛠️ Compilar e testar

Tudo compila **no Linux** (cross-compile com MinGW), do mesmo jeito que o CI.

## Dependências
| Sistema | Pacotes |
|---|---|
| Arch / Manjaro | `mingw-w64-gcc perl-xml-parser nsis wine` (wine opcional) |
| Debian / Ubuntu | `gcc-mingw-w64-x86-64 g++-mingw-w64-x86-64 libxml-parser-perl nsis libasound2-dev` |

Rust **1.98.1** (fixado em `rust-toolchain.toml`; a 1.98.0 gera vtables erradas no realfft) e o alvo `x86_64-pc-windows-gnu`.

## Passo a passo
```bash
git clone --recursive https://github.com/BrunodosSantosVaz/biglinux-noise-reduction-pipewire-windows.git
cd biglinux-noise-reduction-pipewire-windows/windows
rustup target add x86_64-pc-windows-gnu
./tools/build-windows.sh     # aplica patches/, compila motores e SWH → dist/ladspa, dist/models
./tools/package-windows.sh   # app + instalador → dist/FiltrarRuidos-<versão>-setup.exe
```

| Script | O que faz |
|---|---|
| `tools/apply-patches.sh` | Aplica `patches/<submódulo>/*.patch` (idempotente) |
| `tools/build-windows.sh` | DLLs dos motores (Rust) e dos SWH (C via `makestub.pl` + MinGW), modelo do eco |
| `tools/package-windows.sh` | `filtrar-ruidos.exe` e instalador NSIS |

## Testes
```bash
# Linux (sem as DLLs do Windows)
AEC_GTCRN_GGUF=$PWD/vendor/speech-enhancement-native/gtcrn-aec/model/localvqe-pi-aec-v1-49k-f32.gguf \
  cargo test -p bl-aec -p fftw-shim -p bl-app

# Binários Windows no Wine, com as DLLs de dist/
export CARGO_TARGET_X86_64_PC_WINDOWS_GNU_RUNNER=wine WINEDEBUG=-all
export BL_LADSPA_DIR=$PWD/dist/ladspa AEC_GTCRN_GGUF=$PWD/dist/models/localvqe-pi-aec-v1-49k-f32.gguf
cargo test --release --target x86_64-pc-windows-gnu -p bl-chain -p bl-aec -p fftw-shim -- --test-threads=1
```

| Suíte | Cobre |
|---|---|
| `bl-chain/tests/original_graphs.rs` | Cadeias geradas pelo código original com DFN3, DFN3-LL, DPDFNet, todas as etapas, cadeia de saída e controles ao vivo |
| `bl-aec` | Os 7 testes originais do motor GTCRN |
| `fftw-shim` | FFT halfcomplex contra DFT direta |
| `bl-app` | Leitura do `pt_BR.po` original e reamostragem |

| Variável | Uso |
|---|---|
| `BL_LADSPA_DIR` | Pasta das DLLs/`.so` dos plugins |
| `BL_TESTDATA` | Pasta do `speech.pcm` de teste |
| `AEC_GTCRN_GGUF` | Modelo do eco |
| `BL_LANG` | Força o idioma da janela (ex.: `pt_BR`, `en`) |

## No CI
O workflow **Windows** compila no Ubuntu, envia os `.exe` de teste e roda tudo num `windows-latest`. Por último, instala e desinstala o instalador em modo silencioso.
