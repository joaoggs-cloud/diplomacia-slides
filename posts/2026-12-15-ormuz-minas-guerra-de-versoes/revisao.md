APROVADO (coordenador, 13 dez): correções 1 a 7 da rodada 1 aplicadas e conferidas visualmente. O fato da UKMTO (11 dez) foi confirmado pelo coordenador em Gulf News, News of Bahrain e Arab Times. No slide 8, "nenhum navio foi nomeado" virou "nenhum dos navios citados pela IRGC", porque a imprensa indiana nomeou o navio do caso UKMTO.

REPROVADO

# Revisão: 2026-12-15-ormuz-minas-guerra-de-versoes (rodada 1, 13 dez 2026, noite)

Checagem feita com WebSearch (modo extended); WebFetch bloqueado.

| Item | Resultado |
|---|---|
| 1. Fatos: 3, depois 5 petroleiros; leste + 2 perto de Ghannam/Musandam | ok (Reuters/U.S. News, Yahoo, Arab News, Business Recorder; CNBC fala em 3 e "north of Ghannam Island") |
| 1b. Divergência CNBC 3 x Reuters/Mehr 5 | ok (a própria Reuters publicou primeiro 3 e depois 5) |
| 2. Escolta e cobertura aérea dos EUA; rotas "não autorizadas" | ok, atribuído à IRGC (Reuters: "despite US military aircraft escorting some of them") |
| 3. Citação do CENTCOM no X | ok: é a fala de 13 dez (Iran International, Israel National News, Gulf News). A citação traz a ressalva das rotas reconhecidas, o que está certo |
| 4. Brad Cooper, "continua livre de minas marítimas" | PROBLEMA: data |
| 5. "Em ago", CENTCOM diz ter limpado as minas | ok (The Hill, Stripes, Janes, Washington Times, 27/28 ago 2026) |
| 6. "Sem confirmação independente" / nenhum navio nomeado | ok para as minas (a Reuters diz que não conseguiu verificar; nenhum navio, operador, bandeira ou seguradora apareceu). PROBLEMA: falta um fato independente relevante (UKMTO, 11 dez) |
| Isenção | PROBLEMA na capa (o desmentido aparece mais amplo do que foi) e por causa da omissão do item 6 |
| Imagens: licenças | ok: NASA (ISS) e U.S. Navy em domínio público; o mapa "Strait of hormuz full.jpg" está como domínio público, autor desconhecido (estilo dos mapas do governo dos EUA, aceitável). Créditos "Arquivo (ilustrativa)" presentes em todos os slides com foto |
| Imagens: navio de guerra parecendo o atingido | PROBLEMA no slide 4 |
| Imagens: repetição | PROBLEMA: a ISS aparece 3 vezes com o mesmo enquadramento (slides 1, 3 e 7 iguais) |
| Texto: máx. 45 palavras | PROBLEMA no slide 3 (47 com o factbox) |
| Texto: títulos/factbox | ok (1 título, 1 factbox) |
| Emojis / perguntas | ok (nenhum) |
| Visual: cortes, legibilidade, numeração 2/9 a 9/9 | ok. Ressalva: no slide 5 o casco do caça-minas fica sob o degradê e só se vê o mastro (aceitável) |
| Legenda ≤ 2.200 | ok (1.124 caracteres). PROBLEMA: "Fontes:" duplicado |
| Story | ok (capa sobre o fundo desfocado, sem texto extra). Refazer depois de corrigir a capa |
| Reel | não se aplica (`reel.gerar: false`) |

## Problemas e correções exatas

### 1. Slide 6 (Cooper): data omitida, e o texto sugere que é uma resposta
Cooper é mesmo o comandante do CENTCOM (é almirante, confere). A frase "continua livre de minas marítimas" foi dita num vídeo no X na **quinta, 10 dez, antes** das alegações de 13 dez (CNBC, 13 dez). Do jeito que está, com o verbo no presente e logo depois do desmentido, parece uma reação às alegações de 13 dez.
Troque `texto_html` do slide 6 por:
`Em 10 dez, três dias antes das alegações, o comandante do CENTCOM, almirante <strong>Brad Cooper</strong>, disse em vídeo no X que o estreito “continua livre de minas marítimas”. É a avaliação do próprio comando, que também afirma escoltar os navios nessas rotas.`
Na `pauta.md`, fato 5: confirmar a data com uma 2ª fonte além da CNBC (por exemplo, The Defense Post de 13 dez: https://thedefensepost.com/2026/12/13/irans-guards-say-us-escorted-tankers-struck-sea-mines-in-hormuz).

### 2. Slide 8 ("O que se sabe"): falta o único incidente com registro independente
Em 11 dez, a UKMTO (agência marítima britânica) informou que um projétil não identificado atingiu um navio-tanque a cerca de 15 milhas náuticas a nordeste de Khasab, em Omã. A tripulação está a salvo, o navio não foi nomeado e a origem não foi apontada. Isso não confirma nenhuma mina, mas sem esse dado o slide passa a ideia de que nada aconteceu, o que pende para o lado do desmentido. Fontes: Anadolu (via ua.news: https://ua.news/en/dovkolo-svitu/nevstanovlenii-snariad-vluchiv-u-tanker-v-ormuzkii-prototsi-anadolu-agency) e LB.ua (https://en.lb.ua/news/2026/12/12/54164_oil_tanker_hit_strait_hormuz.html). O coordenador deve registrar o fato na `pauta.md` com as duas fontes.
Troque `texto_html` do slide 8 por (43 palavras com o título):
`A IRGC alega; o CENTCOM desmente. A existência das minas segue <strong>sem confirmação independente</strong>, e nenhum navio foi nomeado. Em 11 dez, a agência marítima britânica UKMTO relatou que um projétil não identificado atingiu um navio-tanque perto de Khasab, no Omã.`
Acrescente as duas URLs em `fontes`.

### 3. Capa: o desmentido aparece mais amplo do que foi
"O CENTCOM diz que isso não aconteceu" generaliza demais. O CENTCOM negou impactos de mina **nas rotas internacionalmente reconhecidas**, e a IRGC diz que os navios estavam fora delas.
`capa.gancho` → `Em 13 dez, a IRGC disse que petroleiros bateram em minas em Ormuz. O CENTCOM chamou a alegação de falsa.`

### 4. Slide 4: navio de guerra com fumaça logo abaixo de "incidentes"
Na foto img05, o caça-minas da direita solta um rastro escuro de fumaça da chaminé. Ao lado do texto sobre petroleiros que "pegaram fogo", ele parece o navio atingido. A foto também está em sépia, quase P&B.
Slide 4: `"imagem": "img06"`, usando o candidato `imagens/candidatos/img04_op3.jpg` (USS Scout, colorido, sem fumaça). Copie os dados do `img04_op3.json` para `imagens` com `id: "img06"`, `arquivo: "imagens/candidatos/img04_op3.jpg"` (ou copie para `imagens/img06.jpg`) e `credito_custom` igual aos outros. O slide 6 pode ficar com img05 em `foco: "left center"`, porque esse recorte não mostra a fumaça.

### 5. Repetição da foto da ISS (slides 1, 3 e 7 idênticos)
Três aparições da mesma foto passam, considerando o pouco material livre disponível, mas não com o mesmo enquadramento. Hoje os slides 3 e 7 são cópias da capa: a foto é horizontal e preenche pela altura, então o `foco` vertical ("center 20%", "center 70%") não muda nada. Use foco horizontal:
- slide 3: `"foco": "15% center"`
- slide 7: `"foco": "85% center"`
O mapa repetido 2 vezes (slides 2 e 8) é aceitável: ele marca a abertura e o fechamento do post.

### 6. Slide 3: 47 palavras (o limite é 45)
`factbox.texto` → `Os dois números vêm da IRGC, no mesmo dia. Nenhum foi confirmado de forma independente.` (fica com 45)

### 7. Legenda: "Fontes:" duplicado
O `metricool.py` já gera a linha "Fontes: …" a partir de `fontes`. Apague da `legenda` o parágrafo final manual e deixe só:
`Fotos de arquivo, ilustrativas.`
Ajuste também a frase da legenda para acompanhar o slide 8:
`Se houve minas, quantas e de quem segue sem confirmação independente nos relatos consultados.` → `A existência das minas segue sem confirmação independente.`

### 8. Depois das correções
Renderize de novo (`render.py`) e refaça o Story (`story.py`), porque a capa muda. Volte ao revisor para a rodada 2.

## Fontes da checagem
- Reuters via U.S. News / Yahoo / Business Recorder / Arab News (13 dez): 5 petroleiros, Ghannam/Musandam, escolta, "could not independently verify"
- CNBC (13 dez): 3 petroleiros, "north of Ghannam Island", vídeo de Cooper na quinta (10 dez)
- Iran International, Israel National News, Gulf News (13 dez): texto do CENTCOM no X
- The Hill, Stripes, Janes, Washington Times (27-28 ago): limpeza das rotas anunciada por Cooper
- Anadolu (via ua.news), LB.ua, Daily Beirut (11-12 dez): projétil contra navio-tanque perto de Khasab, segundo a UKMTO
