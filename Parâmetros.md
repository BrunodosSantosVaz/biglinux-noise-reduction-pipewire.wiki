# 🎚️ Parâmetros

Os mesmos do BigLinux, gravados no mesmo `settings.json` (`%APPDATA%\biglinux-microphone\settings.json`), com os mesmos padrões e as mesmas regras do original (`biglinux-microphone-cli set`).

## Principais

| Opção | Valores | Padrão | O que faz |
|---|---|---|---|
| Redução de ruído | Desligado · Filtro leve (DFN3) · Alta qualidade (DPDFNet) | Filtro leve | Escolhe o modelo. Vale para o microfone e para o áudio do sistema |
| Intensidade | 0–100 % | 100 % | Atenuação máxima do modelo (até 24 dB no 100 %). Valores menores preservam mais o som original |
| Detecção de voz | liga/desliga | ligada | Silencia o resto de ruído quando você não fala. Cada modelo guarda a sua escolha |
| Sensibilidade | Muito sensível · Sensível · Normal · Rígida · Muito rígida | Normal | Quão fácil algo conta como voz |
| Ruído que ainda passa | 0–100 % | original | Quanto do fundo sobra nas pausas (curva de silêncio) |
| Cancelamento de eco | Automático · Sempre · Desligado | Automático | Remove o som dos alto-falantes que volta pelo microfone (GTCRN-AEC). No automático, desliga com fones ou headset |
| Som da voz | Natural · Podcast · Personalizado | Natural | Predefinições do equalizador; Natural desliga o EQ |
| Equalizador | 10 bandas: 31, 63, 125, 250, 500, 1k, 2k, 4k, 8k, 16k Hz · −40 a +40 dB | 0 dB | Só no Personalizado |

## Avançado

| Opção | Faixa | O que faz |
|---|---|---|
| Modelo | DFN3 · DFN3-LL (baixa latência) · DPDFNet | DFN3-LL tem menos atraso e um pouco menos de qualidade |
| Remover ronco grave | 20–300 Hz | Filtro passa-altas antes da IA |
| Gate de ruído | 0–100 % | Gate SWH (`gate_1410`) |
| Compressor | 0–100 % | Compressor SWH (`sc4m_1916`), deixa o volume mais constante |
| Profundidade do portão de voz | dB | Quanto a detecção de voz abaixa nas pausas |
| Pós-filtro | 0–1 | Pós-filtro do DeepFilterNet |
| Silêncio ao iniciar | 0–1000 ms | Corta o estalo do começo enquanto o modelo aquece |
| Mudar a voz | Mais grave ↔ Mais aguda | Pitch shift SWH (`pitch_scale_1193`) |

## Áudio do sistema
Filtra vozes **no que você ouve** (útil em chamadas com quem não tem filtro). Precisa de um **segundo cabo virtual**, definido como saída padrão do Windows:

| Campo | Exemplo |
|---|---|
| Capturar de | `CABLE-A Input` (a saída padrão do Windows) |
| Tocar em | Seus alto-falantes ou fones reais |

## Arquivos
| Arquivo | Conteúdo |
|---|---|
| `settings.json` | Configurações, no formato do BigLinux |
| `windows-devices.json` | Dispositivos escolhidos (só no Windows) |
