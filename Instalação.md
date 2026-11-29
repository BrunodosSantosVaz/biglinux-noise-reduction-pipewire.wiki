# ⬇️ Instalação

## Requisitos
- Windows 10 ou 11, 64 bits
- CPU x86-64 (a IA roda na CPU; não precisa de placa de vídeo)
- Nada de terceiros: o VB-CABLE só entra como **plano B** (veja abaixo)

## 1. Instale o Filtrar ruídos
1. Baixe `FiltrarRuidos-x.y.z-setup.exe` da [última versão](https://github.com/BrunodosSantosVaz/biglinux-noise-reduction-pipewire-windows/releases/latest).
2. Confira o hash (opcional): `Get-FileHash .\FiltrarRuidos-*-setup.exe` deve bater com o `SHA256SUMS.txt` da Release.
3. Rode o instalador. O Windows SmartScreen pode avisar que o app não é assinado: **Mais informações → Executar assim mesmo**.

Instalação silenciosa (para TI): `FiltrarRuidos-x.y.z-setup.exe /S`.

## 2. Ligue o filtro no microfone (caminho padrão)
1. Abra **Filtrar ruídos** no menu Iniciar.
2. Em **Como a voz limpa chega aos apps**, deixe **Direto no microfone (recomendado)**.
3. Em **Dispositivos → Microfone real**, escolha o seu microfone.
4. Clique em **🛡 Ligar no microfone**. O Windows pede permissão de administrador, e o som do PC para por alguns segundos enquanto o serviço de áudio reinicia.
5. Fale no microfone. O cartão fica **verde, ✔ Funcionando**.

Pronto: o Windows passa a entregar a voz limpa a **todos** os programas. No Discord, Meet, OBS etc., **continue escolhendo o seu microfone de sempre**.

| Programa | Dica |
|---|---|
| Discord | Desligue a *Supressão de ruído* do próprio Discord (Krisp), para não filtrar duas vezes |
| Google Meet / Teams | Nada a mudar: o microfone de sempre |
| OBS | Captura de entrada de áudio → o seu microfone |
| Zoom | Supressão de ruído em *Baixa* |

## 3. Plano B: cabo virtual (se aparecer ✖)
Se o cartão ficar **vermelho, ✖ O Windows não carregou o filtro neste microfone**, o driver desse microfone não aceita efeitos de outros programas. O app mostra o caminho alternativo:

1. Baixe o **VB-CABLE Driver Pack** em <https://vb-audio.com/Cable/> (o link também está no app) e extraia o zip.
2. Clique com o botão direito em `VBCABLE_Setup_x64.exe` → **Executar como administrador** → **Install Driver**, e reinicie o PC.
3. No app, escolha **Cabo virtual (VB-CABLE)**. Em **Dispositivos**:
   - **O microfone filtrado vai para:** `CABLE Input`;
   - **Alto-falantes (referência do eco):** onde você ouve o som.
4. Nos seus programas, escolha **`CABLE Output`** como microfone.

No modo cabo virtual também funciona o **cancelamento de eco** (no modo direto no microfone ele ainda não existe).

## Desinstalar
Configurações do Windows → Aplicativos → **Filtrar ruídos** → Desinstalar. O desinstalador **devolve a todos os microfones os efeitos originais** e remove o filtro do Windows. As configurações do app ficam em `%APPDATA%\biglinux-microphone`; apague a pasta para zerar.
