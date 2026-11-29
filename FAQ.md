# ❓ FAQ

## Filtro direto no microfone

**Preciso instalar o VB-CABLE?**
Não. O padrão é o filtro direto no microfone, dentro do áudio do próprio Windows. O VB-CABLE só é necessário se o app mostrar ✖ e você escolher o plano B.

**O que é esse "APO"?**
*Audio Processing Object*: um efeito que o próprio Windows aplica a um dispositivo de áudio, o mesmo mecanismo do Equalizer APO e dos efeitos dos fabricantes (Realtek, Dolby…). O Filtrar ruídos instala o seu e o liga só no microfone que você escolher.

**Por que pede administrador e o som some por alguns segundos?**
Ligar um efeito num microfone muda a configuração do Windows (registro do dispositivo), e o serviço de áudio precisa reiniciar para carregá-lo.

**Ficou vermelho: "O Windows não carregou o filtro".**
Alguns drivers não aceitam efeitos de outros programas. Tente **Tentar de novo**; se continuar, use o plano B (cabo virtual), oferecido no próprio cartão.

**Ficou verde, mas um programa ainda recebe a voz sem filtro.**
Esse programa abre o microfone em modo *bruto* (raw), que pula todos os efeitos do Windows. Nele, use o plano B (cabo virtual).

**E os efeitos que o meu microfone já tinha (ex.: Realtek)?**
Eles continuam antes do filtro. Ao **Desligar do microfone** ou desinstalar, o app devolve exatamente a configuração de antes (fica um backup em `%ProgramData%\FiltrarRuidos`).

**Cancelamento de eco no modo direto?**
Ainda não: dentro do microfone o filtro não ouve os alto-falantes. Use fones, ou o modo cabo virtual.

## Cabo virtual (plano B)

**O Discord/Meet não mostra o "CABLE Output".**
Instale o VB-CABLE como administrador e reinicie o PC. Confira em *Configurações → Sistema → Som*.

**O app diz "Nenhum cabo virtual encontrado".**
Mesma causa. Ou escolha o cabo manualmente em **Dispositivos → O microfone filtrado vai para**.

**Os outros me ouvem com atraso.**
A IA tem cerca de 20 ms de atraso (DFN3), e o cabo soma alguns ms. Use **DFN3-LL** em *Avançado* para atrasar menos.

**A voz fica "robótica" ou corta palavras.**
Baixe a **Intensidade**, mude a **Sensibilidade** para *Sensível* ou desligue a **Detecção de voz**.

**Uso de CPU alto.**
O *Alta qualidade* (DPDFNet) pesa mais. Volte para o *Filtro leve*.

**Eco mesmo com o cancelamento ligado.**
Confira se **Alto-falantes (referência do eco)** é o dispositivo onde o som realmente toca.

**É o app oficial do BigLinux?**
Não. É um porte não oficial que reaproveita o código deles; problemas do Windows vão para as [issues daqui](https://github.com/BrunodosSantosVaz/biglinux-noise-reduction-pipewire-windows/issues).

**É seguro? O antivírus/SmartScreen reclamou.**
O instalador não é assinado (certificado pago). É compilado pelo GitHub Actions a partir deste código, e o `SHA256SUMS.txt` de cada Release permite conferir o arquivo.

**Funciona com Voicemeeter em vez do VB-CABLE?**
Sim: escolha a entrada virtual do Voicemeeter como saída do filtro.
