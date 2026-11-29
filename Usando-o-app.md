# 🖥️ Usando o app

A janela segue a do BigLinux, de cima para baixo, com duas partes só do Windows no topo:

- **Como a voz limpa chega aos apps:** *Direto no microfone (recomendado)* ou *Cabo virtual (VB-CABLE)*.
- **ℹ Sobre** (canto superior direito): versão, desenvolvedor ([Bruno dos Santos Vaz](https://github.com/BrunodosSantosVaz)), links do projeto e do original, e as **informações do sistema** (Windows, processador, memória, modo, microfone, componentes) com o botão **📋 Copiar**, para colar ao relatar um problema.

### O cartão do filtro (modo direto no microfone)

| Cor | Mensagem | O que fazer |
|---|---|---|
| 🔵 Azul | O filtro ainda não está ligado neste microfone | **🛡 Ligar no microfone** (pede administrador) |
| 🟡 Amarelo | Verificando se o Windows carregou o filtro… | Fale no microfone ou aguarde alguns segundos |
| 🟢 Verde | ✔ Funcionando: o filtro está ligado direto no microfone | Nada: nos outros apps, use o microfone de sempre. Mostra taxa, canais e modelo |
| 🔴 Vermelho | ✖ O Windows não carregou o filtro neste microfone | **Tentar de novo**, ou o plano B: **Usar o cabo virtual** (se o VB-CABLE já estiver instalado) ou **⬇ Baixar o VB-CABLE** |
| 🔴 Vermelho | ✖ As melhorias de áudio estão desativadas neste microfone | **Ligar de novo** (o app reativa as melhorias) |

**Desligar do microfone** devolve ao microfone exatamente os efeitos que ele tinha antes.

### Depois, como no BigLinux

1. **Estado e medidores:** no modo direto, **Seu microfone** já mostra o som filtrado; no modo cabo virtual, **Entrada** (microfone real) e **Saída** (o que vai para o cabo). A frase abaixo diz se o volume está bom.
2. **Ouvir de volta:** toca a sua voz filtrada 2 segundos depois, para você ouvir como os outros ouvem. Use fones para não dar microfonia.
3. **Redução de ruído:** Desligado, *Filtro leve* ou *Alta qualidade*.
4. **Intensidade:** quanto ruído remover.
5. **Detecção de voz:** corta o que sobra nas pausas.
6. **Cancelamento de eco** (só no modo cabo virtual; no modo direto, use fones).
7. **Som da voz:** Natural, Podcast ou Personalizado (equalizador).
8. **Dispositivos.**
9. **Avançado** e **Áudio do sistema.**

Cada mudança vale na hora, sem cortar o áudio, e é salva sozinha.

## Dicas
- Comece no **Filtro leve** com intensidade 100%. Passe para **Alta qualidade** se ainda sobrar ruído e o PC aguentar.
- A voz soando "robótica" ou cortando: baixe a intensidade ou a sensibilidade da detecção de voz.
- Com alto-falantes, deixe o eco em **Automático**. Com fones, o automático já desliga o eco.
- Não empilhe filtros: desligue a supressão de ruído do Discord, Zoom ou Teams.
