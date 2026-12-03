# APROVADO (coordenador, rodada 2, 3 dez): correções 1–9 aplicadas; slides e cenas relidos.

REPROVADO

# Revisão: Pearl Harbor, 85 anos (seg 7 dez 2026, 06:01; Reel 19:01)
Revisor, 3 dez 2026. Os números estão certos. A reprovação vem de três frases que induzem a erro (capa/Reel "guerra que ficou mundial", slide 7 com dois porta-aviões em vez de três, Indochina sem o "sul" no Reel), de fotos que não combinam com o texto (slides 2, 3 e 7, mais a repetição da capa no 9) e de créditos errados em fotos japonesas. Tudo se resolve em uma rodada.

## Tabela

| Item | Resultado |
|---|---|
| 1. Fatos e números | ok nos números (ver checagem abaixo). Problema: slide 7 e legenda omitem o Lexington |
| 2. "Menos de duas horas" | ok. NPS ("in less than two hours") e NHHC ("just under two hours"); 7h55 até cerca de 9h45 |
| 3. Frases interpretativas | problema: capa (título e gancho), slides 2, 4, 5 e 9 e cena 6 do Reel |
| 4a. Licenças | ok. Todas em domínio público (US Navy/NARA/NPS; as fotos japonesas têm PD-Japan-oldphoto, que também vale nos EUA) |
| 4b. Créditos | problema: img04 e img07 são fotos japonesas, img08 tem autor "USN" e crédito "NARA" |
| 4c. Coerência e repetição | problema: slides 2, 3 e 7, img01 repetida no 9, cena 4 do Reel |
| 5. Reel | problema: cenas 3, 4 e 6 (tempo verbal, precisão, "se torna mundial"). Todas com até 18 palavras e legíveis |
| 6. Tom e regras | ok. Sério, sem glorificar, sem vítima identificável, sem emoji nem pergunta, primeiro comentário vazio, 6 hashtags + base, CTA ok, P&B justificado (efeméride de 1941) |
| Texto (≤ 45 palavras) | ok. Máximo hoje: 39 (slide 2); as correções ficam em até 39. Sem título nem tag nos slides de conteúdo |
| Visual (slides 01–10) | ok, com uma ressalva: nada cortado, numeração 2/10…10/10 certa, crédito em todos. No slide 3 o assunto (porto e fumaça) fica sob o degradê e aparece só céu com pontos |
| Legenda | ok no tamanho: 1.511 caracteres com fontes e hashtags (limite 2.200). Precisa de 3 ajustes de texto (abaixo) |
| Story | ok. Capa sobre o fundo desfocado, sem texto extra (vai mudar com a capa nova; basta rodar `story.py` de novo) |

## Checagem independente (WebSearch; os hosts britannica.com e history.navy.mil não abrem no WebFetch desta sessão)
- 353 aviões de 6 porta-aviões em 2 ondas, 7h55: NHHC (history.navy.mil/pearlharbor) e Britannica. Ok.
- 2.403 mortos (2.008 Marinha, 218 Exército, 109 Fuzileiros, 68 civis) e 1.178 feridos: National WWII Museum (fact sheet) e NHHC. Ok. Obs.: o NPS usa outra base (2.390). Manter 2.403 com essas fontes.
- Arizona 1.177: NPS (uss-arizona.htm) e NHHC ("1,177 of the 1,512 men on board"). Ok.
- Oito encouraçados atingidos: National WWII Museum e NHHC (o NHHC fala em 5 afundados e 3 danificados, então NÃO cravar "quatro afundaram"). Ok como está.
- Porta-aviões: os **três** porta-aviões da Frota do Pacífico estavam fora. Saratoga entrava em San Diego (NHHC, página do USS Saratoga CV-3); Lexington saíra em 5 dez rumo a Midway e Enterprise voltava de Wake (Marinha dos EUA, usnhistory.navylive.dodlive.mil "On the edge of infamy"; NHHC H-Gram 002). O texto atual ("Os dois escaparam") dá a entender que só havia dois.
- Congelamento: a Ordem Executiva 8832 é datada de **26 jul 1941** (FRUS, history.state.gov frus1931-41v02/d185; American Presidency Project). O anúncio da Casa Branca saiu em 25 jul (FRUS d184). Usar 26 jul. O desembarque japonês no sul da Indochina foi em 28 jul, então "quando o Japão avançou" em 26 jul é impreciso. Usar "em resposta ao avanço". O petróleo não estava na ordem: a trava veio na prática (licenças e fundos). "Na prática" resolve.
- "Infâmia" e voto único de Jeannette Rankin: National Archives e History, Art & Archives da Câmara (placar 388-1 na Câmara e 82-0 no Senado, confirmado também por History.com e Smithsonian; não é preciso citar). Ok.
- 11 dez: Alemanha e Itália declaram guerra e o Congresso aprova as duas resoluções no mesmo dia; Roosevelt assina às 15h05 e 15h06 (FRUS frus1941v01/d587; Avalon/Yale; Senate.gov). Ok.

## Correções exatas (post.json)

### Capa
- `capa.titulo_html` → `Pearl Harbor, 85 anos: <span class="hl">353 aviões</span>, menos de duas horas e os EUA na Segunda Guerra`
  (Motivo: a guerra já era mundial desde 1939, e "uma guerra que ficou mundial" sugere que começou ali. Pode dar comentário corrigindo a página.)
- `capa.gancho` → `Do ataque, em 7 dez 1941, à guerra contra Alemanha e Itália, em 11 dez, foram quatro dias.`
  (Hoje diz "às declarações de guerra", mas a do Japão foi no dia seguinte.)
- `titulo_interno`: alinhar com o novo título (não aparece ao público).

### Slide 2 (imagem nova)
- `texto_html` → `Em 26 jul 1941, em resposta ao avanço do Japão sobre o sul da Indochina, os EUA congelaram os bens japoneses no país. Na prática, a medida travou a compra de petróleo americano por Tóquio, meses antes do ataque.` (39 palavras)
- `imagem`: trocar img02 (avião decolando em 7 dez, que não combina com julho) por uma imagem nova, `File:Japanese troops entering Saigon in 1941.jpg` (Commons, PD-Japan-oldphoto, 2709×1932), com `"pb": true` e crédito `Arquivo: tropas japonesas em Saigon, 1941 · Exército japonês`. Se não baixar, procure outra em `Category:Japanese invasion of French Indochina` com licença PD. Não volte para foto do dia do ataque.

### Slide 3
- `imagem`: trocar img03 por **img02** (avião decolando do Shokaku, que combina com "lançaram 353 aviões"). Na img03 o porto e a fumaça ficam sob o degradê e só aparece céu com pontos. Ajuste o `foco` para o avião aparecer acima do texto (comece em `"45% 55%"` e confira o JPEG).
- Crédito da img02: `Arquivo: avião japonês decola do Shokaku · NARA`.
- Texto: manter.

### Slide 4
- `texto_html` → `Os oito encouraçados da Frota do Pacífico que estavam na base foram atingidos. O ataque aéreo durou menos de duas horas.` (21 palavras; troca o "Tudo isso", que é muleta.)
- `imagem`: trocar img04 por **img07** (foto aérea japonesa: bomba atingindo o Arizona, West Virginia e Oklahoma adernando, o que combina com "atingidos").
- Crédito da img07 → `Arquivo: foto aérea japonesa do ataque · Marinha dos EUA` (fonte NH 50472; foi tirada durante o bombardeio, então não é "reconhecimento").

### Slide 5
- `texto_html` → `Um único navio, o encouraçado USS Arizona, perdeu <strong>1.177 tripulantes</strong>. Os destroços continuam no fundo do porto, sob o memorial que leva o nome do navio.` (26 palavras; troca "É um número que os EUA lembram até hoje", que é vago, por um fato do NPS e do NHHC.)

### Slide 7 (imagem nova, colorida)
- `texto_html` → `Nenhum dos três porta-aviões da Frota do Pacífico estava em Pearl Harbor. O Saratoga chegava a San Diego, e o Lexington e o Enterprise estavam no mar. Os três escaparam do ataque.` (32 palavras)
- `imagem`: trocar img07 (Battleship Row, que contradiz o texto sobre porta-aviões) por `File:USS Enterprise (CV-6) underway in the Pacific Ocean, in June 1941 (80-G-K-14254).jpg` (Commons, US Navy, domínio público, foto **colorida**, 5005×3960, sem `pb`). Crédito: `Arquivo: USS Enterprise, jun 1941 · Marinha dos EUA`.
- `fontes`: acrescentar `{"nome": "NHHC, USS Saratoga (CV-3)", "url": "https://history.navy.mil/browse-by-topic/ships/aircraft-carriers/uss-saratoga.html"}` e `{"nome": "Marinha dos EUA, On the edge of infamy", "url": "https://usnhistory.navylive.dodlive.mil/Recent/Article/2686531/on-the-edge-of-infamy-misinformation-worked-in-us-favor"}`.

### Slide 9
- `texto_html` → `Em 11 dez, Alemanha e Itália declararam guerra aos EUA, e o Congresso respondeu no mesmo dia. A partir dali, os EUA estavam em guerra com o Eixo no Pacífico e na Europa.` (33 palavras; troca "passavam a ser uma só", que é interpretação.)
- `imagem`: hoje repete a capa (img01). Trocar por `File:Franklin Roosevelt signing declaration of war against Germany.jpg` (Commons; FSA/OWI, Library of Congress cph.3a17434; domínio público; 11 dez 1941; `"pb": true`). Crédito: `Arquivo: Roosevelt assina a declaração contra a Alemanha · Biblioteca do Congresso`. Obs.: tem 923 px de largura, então confira a nitidez no JPEG. Se ficar ruim, use img03 com `foco` que mostre a fumaça, nunca a capa de novo.

### Créditos das fotos que continuam
- img04 (cena 3 do Reel): `Arquivo: foto aérea japonesa do ataque · NARA` (NAID 520600, foto japonesa; hoje diz "Marinha dos EUA" como se a Marinha tivesse tirado).
- img08: autor "USN" e crédito "NARA" não batem (fonte 80-G-182259 via NHHC). Com as trocas abaixo ela sai do post; se ficar, use `Arquivo: aviões japoneses no porta-aviões Soryu · Marinha dos EUA`.

### Legenda
- `Meses antes, em 26 jul, os EUA tinham congelado os bens japoneses, depois do avanço do Japão sobre o sul da Indochina, o que travou a compra de petróleo americano.` → `Meses antes, em 26 jul, os EUA tinham congelado os bens japoneses em resposta ao avanço do Japão sobre o sul da Indochina, o que na prática travou a compra de petróleo americano.`
- `Nenhum porta-aviões americano estava no porto.` → `Nenhum dos três porta-aviões da Frota do Pacífico estava no porto.`
- `Em 11 dez, Alemanha e Itália declararam guerra aos EUA.` → `Em 11 dez, Alemanha e Itália declararam guerra aos EUA, e o Congresso respondeu no mesmo dia.`
- `Fotos históricas em preto e branco, de domínio público.` → `Fotos históricas de domínio público.` (o slide 7 passa a ser colorido)
- `alt_text` → `Carrossel sobre os 85 anos do ataque a Pearl Harbor, com fotos históricas do USS Arizona em chamas, aviões japoneses, tropas japonesas em Saigon, o porta-aviões Enterprise e Roosevelt assinando as declarações de guerra.`

### Reel (`reel.cenas`)
- Cena 3 `texto_html` → `Oito encouraçados são atingidos. Nenhum porta-aviões americano está em Pearl Harbor.` (11 palavras; deixa o tempo verbal igual ao das outras cenas)
- Cena 4 `texto_html` → `Meses antes, os EUA <em>congelaram os bens japoneses</em> após o avanço do Japão sobre o sul da Indochina.` (18 palavras; o norte da Indochina já estava ocupado desde 1940, então "a ocupação da Indochina" é impreciso.) `imagem`: a mesma foto de Saigon do slide 2, no lugar da img08 (aviões em 7 dez, que não combinam com julho).
- Cena 6 `texto_html` → `Em 11 dez, Alemanha e Itália declaram guerra aos EUA. O Congresso responde <em>no mesmo dia</em>.` (16 palavras; "O conflito se torna mundial" é falso, porque já era desde 1939.) `imagem`: a foto de Roosevelt assinando contra a Alemanha, no lugar da img07.
- Cenas 1, 2 e 5: ok. Fiéis ao carrossel, legíveis, crédito presente.
- Depois disso: rodar `render.py`, `reel.py` e `story.py` de novo, depois `payload-reel` (a capa do Reel e o Story herdam o título novo).

## Para a próxima rodada, o revisor vai conferir
Slides 02, 03, 04, 07 e 09 renderizados (assunto da foto acima do degradê, créditos novos), cenas 04 e 06 do Reel, capa e story com o título novo, e a legenda pelo `payload`.
