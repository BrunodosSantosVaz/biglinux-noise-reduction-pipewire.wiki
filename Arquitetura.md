# 🧩 Arquitetura

## A regra
> **Mantenha o código original de tudo que não precisa ser migrado; reescreva em Rust só o que precisa mudar para rodar no Windows.**

No Linux, o app do BigLinux monta uma *filter-chain* do PipeWire (um texto que descreve nós e ligações) e o PipeWire a executa. No Windows não existe PipeWire, então o porte:

1. **gera a mesma filter-chain** chamando o código original (`build_mic_conf` / `build_output_conf`), incluído sem cópia via `#[path]`;
2. **executa** essa cadeia com um runtime em Rust (`bl-chain`) que carrega os mesmos plugins LADSPA, compilados para Windows.

```mermaid
flowchart TB
    subgraph Original BigLinux sem mudança
      C["src/config — settings.json, regras"] --> P["src/pipeline — monta a filter-chain"]
      SEN["speech-enhancement-native<br/>DFN3 · DFN3-LL · DPDFNet · limitador · GTCRN"]
      SWH["SWH plugins (C)<br/>gate · compressor · amp · pitch"]
    end
    subgraph Novo em Rust para o Windows
      APP["bl-app — WASAPI, janela egui, traduções .po"]
      CH["bl-chain — executor da filter-chain + builtins do PipeWire"]
      AEC["bl-aec — eco GTCRN (engine.rs original)"]
      FF["fftw-shim — FFT do pitch sem FFTW"]
    end
    APP --> C
    APP --> P --> CH
    CH -->|LoadLibrary| SEN
    CH -->|LoadLibrary| SWH
    SWH -.-> FF
    APP --> AEC
```

## O que é de onde

| Peça | Onde | Mudança para Windows |
|---|---|---|
| Configurações e regras | `src/config*`, `src/gain_policy.rs` | 2 trechos `cfg(windows)`: gravação atômica e abrir arquivo privado (no Linux usam gio/`O_NOFOLLOW`) |
| Montagem da cadeia | `src/pipeline/*` | nenhuma |
| Motores de IA | submódulo `speech-enhancement-native` (BigLinux) | patch `0001-windows.patch`: `mlock`→`VirtualLock`, afinidade de CPU via `SetThreadAffinityMask` |
| Plugins SWH | submódulo `swh/ladspa` v0.4.17 | nenhuma no código; compilado com `-DWIN32` (caminho que o original já tem) |
| FFTW (pitch) | `windows/crates/fftw-shim` | substitui só as 3 funções usadas, com `realfft` (SNR 61–72 dB em relação ao FFTW real) |
| Builtins do PipeWire (`bq_*`, `param_eq`, `linear`, `clamp`, `copy`, `mixer`) | `windows/crates/bl-chain/src/builtin.rs` | portados das fontes do PipeWire 1.6 (mesmas fórmulas) |
| Regras do grafo (padrões LADSPA, escala por taxa, *clamp* de controles) | `bl-chain/src/graph.rs` | copiadas de `filter-graph.c` |
| Áudio | `bl-app/src/engine.rs` | WASAPI via cpal; reamostragem para 48 kHz (rubato); loopback dos alto-falantes como referência do eco |
| Regra do eco automático | `bl-app/src/devices.rs` | o original consulta o PipeWire; aqui, o nome do dispositivo (headphone/headset) |

## Caminho do áudio
1. **Captura** do microfone (WASAPI, taxa do dispositivo).
2. **Reamostragem** para 48 kHz em blocos de 10 ms (480 amostras, o *hop* do DFN3).
3. **Eco:** GTCRN com a referência do loopback dos alto-falantes.
4. **Cadeia original:** passa-altas → IA → *headroom* → limite → EQ/gate/compressor/pitch conforme as opções → estéreo.
5. **Saída** no `CABLE Input`.

Mudança de opção: se a **topologia** da cadeia não muda, só os controles são atualizados ao vivo (como o *live update* do original); senão a cadeia é reconstruída.

## Validação
- Mesmo áudio de teste do `speech-enhancement-native`: ruído de −35 dB vai a −99 dB (DFN3), −98,6 dB (DFN3-LL) e −82,5 dB (DPDFNet), voz preservada em ≈ −21,6 dB. **Iguais** no Linux nativo, no Wine e no Windows do CI.
- DLLs geradas dependem só de DLLs do Windows (UCRT, KERNEL32…).
