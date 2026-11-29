# ❓ FAQ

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
