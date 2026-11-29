# ⬇️ Instalação

## Requisitos
- Windows 10 ou 11, 64 bits
- CPU x86-64 (a IA roda na CPU; não precisa de placa de vídeo)
- [VB-CABLE](https://vb-audio.com/Cable/) (gratuito)

## 1. Instale o cabo virtual
1. Baixe o **VB-CABLE Driver Pack** em <https://vb-audio.com/Cable/> e extraia o zip.
2. Clique com o botão direito em `VBCABLE_Setup_x64.exe` → **Executar como administrador** → **Install Driver**.
3. Reinicie o PC.

Isso cria dois dispositivos: **CABLE Input** (saída onde o app toca a sua voz limpa) e **CABLE Output** (o "microfone" que os outros programas usam).

## 2. Instale o Filtrar ruídos
1. Baixe `FiltrarRuidos-x.y.z-setup.exe` da [última versão](https://github.com/BrunodosSantosVaz/biglinux-noise-reduction-pipewire-windows/releases/latest).
2. Confira o hash (opcional): `Get-FileHash .\FiltrarRuidos-*-setup.exe` deve bater com o `SHA256SUMS.txt` da Release.
3. Rode o instalador. O Windows SmartScreen pode avisar que o app não é assinado: **Mais informações → Executar assim mesmo**.

Instalação silenciosa (para TI): `FiltrarRuidos-x.y.z-setup.exe /S`.

## 3. Primeira configuração
1. Abra **Filtrar ruídos** no menu Iniciar.
2. Em **Dispositivos**:
   - **Microfone real:** o seu microfone;
   - **O microfone filtrado vai para:** `CABLE Input`;
   - **Alto-falantes (referência do eco):** onde você ouve o som.
3. Nos seus programas, escolha **CABLE Output** como microfone:

| Programa | Onde |
|---|---|
| Discord | Configurações → Voz e vídeo → Dispositivo de entrada. Desligue a *Supressão de ruído* do próprio Discord |
| Google Meet / Teams (navegador) | ⚙️ → Áudio → Microfone |
| Teams (app) | Configurações → Dispositivos → Microfone |
| OBS | Fontes → Captura de entrada de áudio → CABLE Output |
| Zoom | Configurações → Áudio → Microfone; Supressão de ruído em *Baixa* |

## Desinstalar
Configurações do Windows → Aplicativos → **Filtrar ruídos** → Desinstalar. As configurações ficam em `%APPDATA%\biglinux-microphone`; apague a pasta para zerar.
