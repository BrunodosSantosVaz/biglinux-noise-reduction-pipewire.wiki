# 🎙️ Filtrar ruídos para Windows

A redução de ruído do microfone do **BigLinux** (DeepFilterNet3, DPDFNet e cancelamento de eco), rodando no Windows com **a mesma cadeia de áudio, os mesmos parâmetros e as mesmas traduções** do original.

| Para quem | Comece por |
|---|---|
| 🙋 Quero usar | [[Instalação]] → [[Usando o app|Usando-o-app]] |
| 🎚️ O que faz cada opção | [[Parâmetros]] |
| 🧩 Como foi portado | [[Arquitetura]] |
| 🛠️ Quero compilar ou contribuir | [[Compilar e testar|Compilar-e-testar]] → [[Processo]] |
| ❓ Deu problema | [[FAQ]] |

## Em uma frase
Como o PipeWire no BigLinux, o filtro roda **direto no seu microfone**, dentro do próprio áudio do Windows (um *APO*): Discord, Meet, OBS e qualquer outro programa recebem a voz limpa **no microfone de sempre**, sem instalar nada de terceiros. Se o driver do microfone não aceitar o filtro, o app avisa e oferece o plano B, um **cabo virtual (VB-CABLE)**.

## Links
- ⬇️ [Última versão (instalador)](https://github.com/BrunodosSantosVaz/biglinux-noise-reduction-pipewire-windows/releases/latest)
- 🗂️ [Quadro do Projeto (gitflow 100% IA)](https://github.com/users/BrunodosSantosVaz/projects/35)
- 🐞 [Reportar problema](https://github.com/BrunodosSantosVaz/biglinux-noise-reduction-pipewire-windows/issues/new)
- 🐧 [Original no BigLinux](https://github.com/biglinux/biglinux-noise-reduction-pipewire)
