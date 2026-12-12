APROVADO (coordenador, 12 dez): todas as correções obrigatórias e as recomendações da rodada 1 foram aplicadas e conferidas visualmente (commit 1aa7170). A foto da troca de 2023 ficou com o aviso de arquivo.

REPROVADO

# Revisão — 2026-12-14-tregua-natal-ano-novo-ucrania (rodada 1, 12 dez 2026, noite)

## Tabela

| Item | Resultado |
|---|---|
| Fatos: datas 31 dez-2 jan e 6-8 jan (slide 2) | ok (ABC, CNN/KRDO, Al Jazeera 12 dez, The Hill) |
| Fatos: 24-26 dez fora do relato do Kremlin e "em consideração" (slide 3) | ok no conteúdo. Problema de atribuição (P4) |
| Fatos: Ushakov, Putin propôs e Trump "apoiou imediatamente" (slide 5) | ok (thejournal.ie, GB News, IBTimes, CNN) |
| Fatos: Zelensky apoia e cita as 3 janelas (slide 4) | ok (France 24, thejournal.ie, GB News) |
| Fatos: Natal 25 dez (Ucrânia, desde 2023) e 7 jan (Rússia) | ok |
| Fatos: 3.404 presos, 1.702 de cada lado; Witkoff disse "a maior da guerra" | ok (Kyiv Independent, TASS). Problema de redação (P3) |
| Fatos: "segundo Trump, acordo fechado semanas antes" (slide 6) | problema (P3) |
| Fatos: 16 balísticos contra Kiev e Dnipro em < 1 h, cortes de água (slide 7) | ok (post de Zelensky no X, Al Jazeera 11 dez, Kyiv Independent) |
| Fatos: Páscoa 2025, 30 h, acusações na casa dos milhares (slide 8) | ok (Al Jazeera: Zelensky 2.935; TASS: Shoigu 4.900). Observação O1 |
| Capa: subtítulo | problema (P1): erro factual |
| Isenção: atribuição a cada lado | ok |
| Isenção: retrato isolado de líder | ok: nenhum |
| Isenção: peso visual | problema (P5): 6 fotos de Kiev, 2 de Moscou e foto de presos só do lado ucraniano |
| Imagens: licenças (conferidas na API do Commons) | ok: img01 CC BY 2.0, img02 CC0, img03 CC BY-SA 2.0, img04 CC BY 2.0, img06 CC BY 4.0, img07 PD, img08 PD |
| Imagens: créditos no slide e na legenda | ok |
| Imagens: foto do slide 6 (presos, abr 2023) | problema (P2): precisa da marca "arquivo" |
| Imagens: repetição | problema (P5): Maidan nos slides 4 e 8 |
| Texto: máx. 45 palavras por slide | problema (P6): slide 4 tem 50 (38 + 12 do factbox) |
| Texto: títulos e factbox | ok (1 título, "Quem propôs?", e 1 factbox) |
| Texto: emoji e pergunta ao leitor | ok: nenhum. Primeiro comentário vazio |
| Visual: slides 01-10, nada cortado, numeração 2/10…10/10 | ok. Observação O3 (palavra sozinha na linha do slide 9) |
| Visual: foto colorida, assunto acima do texto | ok |
| Legenda: tamanho | ok (1.124 caracteres) |
| Fontes listadas | problema (P3): Washington Times não localizado |
| Story | ok (capa sobre fundo desfocado, sem texto extra) |
| Reel: cenas ≤ 18 palavras, crédito presente, fiéis ao carrossel | ok (17/17/16/12/15). Observações O4 e O5 |
| Reel: legenda | ok (769 caracteres, tipo REEL conforme estrategia.json) |

## Problemas e correção exata

**P1. Erro factual no subtítulo da capa (obrigatório).** O texto diz "Kiev e Moscou divergem sobre datas e sobre quem propôs". A disputa sobre quem propôs é entre o Kremlin (Ushakov) e Trump, não entre Kiev e Moscou. E Kiev não contestou a autoria. Troque `capa.gancho` por:
`Zelensky disse apoiar a pausa. A janela do Natal ucraniano segue em aberto, e Kremlin e Trump divergem sobre quem propôs.`

**P2. Foto do slide 6 e da cena 04 (obrigatório).** O problema não é a dignidade. Os retratados são soldados já libertados, posando de forma voluntária com bandeiras, numa foto oficial do Serviço de Guarda de Fronteira (CC BY 4.0). Não há humilhação nem exposição em cativeiro, então o uso é aceitável. O problema é outro: a foto é de outra troca, de 10 abr 2023 (100 ucranianos e 106 russos), e sem aviso o leitor pode achar que mostra os 3.404. Ela também mostra só um lado de uma troca que é recíproca. Correção mínima: acrescentar ao fim do texto do slide 6 `<em>(Foto de arquivo: troca de abr 2023.)</em>`, ou pôr "Arquivo, abr 2023" no crédito. Faça o mesmo na cena 04 do Reel. Melhor ainda: trocar por uma foto neutra da troca (ônibus ou ponto de troca, sem bandeiras em destaque).

**P3. Slide 6: atribuição de "acordo fechado semanas antes" e fonte (obrigatório).** A informação de que o acordo foi "agreed to several weeks ago but hadn't been implemented" aparece no texto da AP (PBS NewsHour, Korea Times) como contexto da agência, não como declaração de Trump. O que Trump disse é que ele e Putin "finalizaram" a troca. Também não localizei o artigo do Washington Times listado nas fontes. Substitua o texto do slide 6 por:
`Trump anunciou a troca de <strong>3.404 prisioneiros, 1.702 de cada lado</strong>, que o enviado especial americano Steve Witkoff chamou de a maior da guerra. Segundo a agência AP, a troca tinha sido acertada semanas antes, mas não havia sido executada.`
(41 palavras.) Em `fontes`, troque "Washington Times" por `{"nome": "PBS NewsHour (AP)", "url": "https://pbs.org/newshour/world/putin-says-trump-informed-him-of-the-decision-to-free-russian-journalist-arrested-in-the-u-s-earlier-this-month"}` e acrescente `{"nome": "Al Jazeera", "url": "https://www.aljazeera.com/news/2026/12/12/russia-ukraine-agree-holiday-ceasefire-will-it-hold"}`.

**P4. Slide 3: atribuir "em consideração" (obrigatório, pequeno).** Quem disse que a janela está em consideração foi Trump. Até 12 dez à noite, nem Moscou nem Kiev confirmaram o 24-26. Kiev apoia as três janelas, e o Kremlin não comentou. Troque "e continua em consideração" por `e, segundo Trump, continua em consideração`.

**P5. Fotos repetidas e peso visual (obrigatório).** O slide 8 repete o mesmo enquadramento da Maidan do slide 4. O post tem 6 fotos de Kiev e só 2 de Moscou. Troque a foto do slide 8 (Páscoa de 2025, trégua anunciada por Putin) por uma de Moscou, por exemplo a catedral de São Basílio ou uma igreja ortodoxa de Moscou: `python3 scripts/imagens.py posts/<slug> --so img09` com `"query": "incategory:\"Saint Basil's Cathedral\""` ou um `File:` exato achado via WebSearch em commons.wikimedia.org. A Maidan continua no slide 4. A repetição da capa no slide 9 é tolerável como fecho, mas o ideal é trocá-la também (por exemplo, a Catedral de Santa Sofia de dia ou outra foto neutra) para não repetir.

**P6. Slide 4 com 50 palavras (obrigatório).** Corte a frase "As datas importam porque os dois países celebram o Natal em dias diferentes.", que o factbox já cobre. O slide fica com 38 palavras.

## Observações (recomendadas, não bloqueiam)

- O1. Existe um precedente mais recente: a trégua da Páscoa ortodoxa de abr 2026 (32 h) também terminou com acusações mútuas (US News/Reuters 12 abr 2026; Al Jazeera 12 dez 2026). Para não parecer que a de 2025 foi a última, comece o slide 8 com "Em abr 2025, na trégua de Páscoa de 30 horas, …" ou cite as duas.
- O2. Slide 2: "depois de telefonar para Vladimir Putin" pressupõe quem ligou. Use "depois de conversar por telefone com Vladimir Putin".
- O3. Slide 9: "dez." ficou sozinho na última linha. Use `31&nbsp;dez`.
- O4. Capa do Reel: o gancho "O que foi combinado e o que ficou de fora" repete o "ficou de fora" do título logo acima. Sugestão de `reel.gancho`: `Datas, troca de presos e o precedente de 2025`.
- O5. Cena 03 do Reel: "Ficou em aberto o 24 a 26 dez" soa truncado. Use `Ficou em aberto a pausa de <em>24 a 26 dez</em>, que cobre o Natal ucraniano.` (14 palavras).
- O6. Crédito do slide 2: a foto é CC0 de Perituss. "Domínio público" é aceitável, mas o mais preciso é "Perituss · CC0".
- O7. Reconfirmar no dia 13 ou 14 cedo se Kremlin ou Kiev se manifestaram sobre o 24-26 dez e se a troca (prevista para 15-16 dez, segundo Ushakov) foi adiantada. Se algo mudar, os slides 3 e 9 precisam ser atualizados.

## Fontes conferidas pelo revisor (WebSearch, modo extended)
- ABC News, Axios, Al Jazeera (12 dez 2026), CNN via KRDO, The Hill: datas e anúncio.
- thejournal.ie, France 24, GB News, IBTimes UK: Zelensky, as três janelas e a citação de Ushakov.
- Kyiv Independent, TASS: troca de 3.404 e "maior da guerra" (Witkoff, no X).
- PBS NewsHour/AP, Korea Times (AP): "agreed to several weeks ago" como contexto da AP.
- Al Jazeera (11 dez 2026), post de Zelensky no X, EA WorldView: 16 balísticos e cortes de água.
- Al Jazeera (abr 2025), TASS: Páscoa de 2025, 2.935 e 4.900.
- API do Commons (extmetadata): licenças das 7 imagens.
