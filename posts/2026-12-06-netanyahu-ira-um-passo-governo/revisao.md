# APROVADO (coordenador, rodada 2, 2 dez): correções aplicadas; slides relidos. Reconferir prazo de Eisenkot na noite de 5 dez.

REPROVADO

Revisão de 2 dez 2026 (noite). Post de dom 6 dez, 06:01. Rodada 1.
WebFetch bloqueado (ksat.com, axios.com não resolvem nesta sessão); conferi por WebSearch (modo extended), com reproduções da AP em PBS, CP24, Local10, Arab News e Times of Israel, e direto na API do Wikimedia Commons para as licenças.

## Tabela

| Item | Resultado |
|---|---|
| 1. AP 30 nov (pedido de aval, recuo, "a um passo", agiria sozinho e pediu defesa contra retaliação, fontes de dois países, negação "fake news") | ok, confirmado. A AP diz que autoridades de dois países do Oriente Médio falaram "na segunda" (30 nov); um "regional security official" disse "a step away"; o gabinete chamou o relato de "fake news" (à CBS, "total fake news"). |
| 2. Trump ao Axios, citação e tradução | problema leve: Trump falou ao Axios no domingo à noite (29 nov); o Axios publicou em 30 nov. Tradução fiel, mas "partir para um ataque" pode ficar mais direto. |
| 3. CENTCOM pronto / "96 horas" CNN | ok. Axios: CENTCOM orientado a ficar pronto para retomar "major combat operations", sem nova ordem de ataque. CNN 26 out: "within 96 hours" de uma ordem, segundo dois funcionários dos EUA (ynet, Tribune, NV repetem). Pode manter. |
| 4. Guerra "no nono mês" | problema: a guerra começou em 28 fev 2026 (CSMonitor, Al Jazeera, FDD). Em 6 dez ela já completou nove meses (está no décimo). A CBS diz "9-month war". "Chega ao nono mês" está errado. |
| 4b. Trump 1 dez "não precisa de acordo"; bloqueio naval | ok (CBS: "We don't think we need an agreement any longer", ter 1 dez; bloqueio "as long as we need"). |
| 5. Eleição 53 x 48, 120, mínimo 61; prazo 6 dez +14 dias | ok (Times of Israel, ynet, JPost: 53 / 48 / partidos árabes 19). Prazo 6 dez, Herzog pode prorrogar até 20 dez (The National, JTA). Novidade de 1–2 dez: Eisenkot fechou acordos com Bennett e Lapid e monta ministérios; o cenário é governo de minoria (JTA, The National 2 dez). |
| 6. Brent | problema: em 1 dez o Brent foi a ~US$ 95,08; em 2 dez passou de US$ 96 (Oilprice, FinScans, FinanceFeeds). "Perto de US$ 95 em 1 e 2 dez" subestima. "Ataques a navios": a fonte é a Guarda Revolucionária iraniana, que relatou petroleiros atingidos por minas; precisa de atribuição. |
| 6b. Frase da AP (desestabilizou, energia, impopular) | problema: o original diz que um ataque "would also likely trigger significant Iranian retaliation and reignite a war...". O slide 8 afirma "reacenderia", sem o "provavelmente" e sem a retaliação. |
| 7. Isenção (Israel, Irã, EUA) | problema: o Irã não tem voz em nenhum slide (só "retaliação iraniana"). O slide 9 atribui à AP algo que ela não disse (ver abaixo). Adjetivos: ok. |
| 7b. Slide 9 "se Israel decidiu atacar. A AP diz que sim" | **erro factual**: a AP não diz que Israel decidiu atacar. Diz que esteve "a um passo", pediu aval e recuou. |
| 8a. Licença "Attribution" (Knesset Hall.JPG) | ok. Wikitexto do Commons: `Permission = {{Attribution}}`, autor he:User:בית השלום, fonte "צילמתי" (foto própria). É licença livre aceita no Commons (qualquer uso, com crédito). Crédito aparece no slide. |
| 8b. "Modelo de F-35I" (img05) no slide 3 | problema: é uma miniatura de exposição numa sala, com cara de amadora e sem relação com "ajuda contra retaliação". Trocar. |
| 8c. Repetições | problema: 5 fotos para 9 slides com foto; 4 repetidas (img02 em 2 e 6, img03 em 5 e 8, img04 em 4 e 7, img01 em 1 e 9). Slide 6 (bloqueio naval) com caças não combina. |
| 8d. Créditos na legenda | problema leve: aparecem "he:משתמש:בית השלום" e "Dr. Avishai  Teicher" (espaço duplo). |
| 9. Regras CLAUDE.md (≤45 palavras, sem título/tag, sem emoji/pergunta) | ok: 37–44 palavras por slide, nenhum título, nenhum emoji, sem perguntas, primeiro comentário vazio. |
| 9b. Hashtags | **problema**: "#oriente medio" tem espaço e quebra em "#oriente" + "medio". |
| 10. Visual (slides 01–10, story) | ok: numeração 2/10 a 10/10 certa, nada cortado, texto legível, sem P&B. A capa e o story estão ok. |
| 11. Legenda ≤ 2.200 | ok (1.488 caracteres no payload). |
| 12. Reel | não se aplica (`reel.gerar: false`, domingo). |

## Correções exatas

**C1. Slide 2 (`slides[0].texto_html`)**, ordem do adjetivo:
> Em 30 nov, a AP relatou, citando autoridades não identificadas de dois países do Oriente Médio, que Netanyahu pediu aval dos EUA para atacar o Irã e recuou após ser desencorajado. O gabinete dele negou e chamou o relato de <strong>"fake news"</strong>.

**C2. Slide 3 (`slides[1]`)**: o texto está ok. Troque a imagem img05 (modelo de F-35I) por
`File:Iron Dome Battery Deployed Near Ashkelon.jpg` (IDF, CC BY 2.0, 2832×4256, vertical; combina com "ajuda contra retaliação").
Alternativa: `File:230315-F-WM701-1003 - F-35I Adir at Red Flag.jpg` (USAF, domínio público, 6048×4024).

**C3. Slide 4 (`slides[2].texto_html`)**:
> Em entrevista publicada pelo Axios em 30 nov, Trump disse que não deu sinal verde e que Israel não deve atacar sem governo definido: <strong>"É preciso descobrir quem é o governo antes de lançar um ataque contra o Irã"</strong>.

**C4. Slide 5 (`slides[3].texto_html`)**, para deixar claro que não há ordem de ataque (43 palavras):
> Segundo o Axios, os EUA não aprovam o ataque israelense, mas mandaram o Comando Central (CENTCOM) ficar pronto para retomar operações de grande escala contra o Irã. Não há nova ordem de ataque. Em outubro, a CNN citou capacidade de agir em 96 horas.

**C5. Slide 6 (`slides[4].texto_html`)**: corrige "nono mês" e dá voz ao Irã (44 palavras):
> Iniciada em 28 fev por ataques dos EUA e de Israel, a guerra com o Irã completou nove meses sem acordo. Em 1º dez, Trump disse que os EUA já não precisam de um. O bloqueio naval americano continua; Teerã diz que vai rompê-lo.

Imagem: trocar img02 (caças, repetida) por uma foto naval, por exemplo
`File:The Eisenhower Carrier Strike Group Transits the Strait of Hormuz (8170044).jpg` (US Navy, sugerida na pauta; o imagens.py precisa confirmar domínio público).

**C6. Slide 7 (`slides[5].texto_html`)**: completa o placar (os 19 dos partidos árabes decidem o governo de minoria) e põe o prazo prorrogável (44 palavras):
> Na eleição de 27 out, o bloco de Netanyahu fez 53 das 120 cadeiras; o de Gadi Eisenkot, 48; partidos árabes, 19. A maioria é 61. Eisenkot tem até <strong>6 dez</strong> para avisar o presidente Herzog se formou governo, prazo prorrogável por 14 dias.

Imagem: de preferência não repetir img04. Opção: `File:Knesset in Jerusalem Israel.jpg` (Leifern, CC BY-SA 3.0, 4235×2613). Se não der, mantenha img04 e troque as outras repetições.

**C7. Slide 8 (`slides[6].texto_html`)**: fidelidade à AP, Brent e atribuição (43 palavras):
> Para a AP, um novo ataque provavelmente traria retaliação iraniana e reacenderia uma guerra que desestabilizou a região, elevou os preços de energia e é impopular nos EUA. O Brent passou de <strong>US$ 95</strong> em 1 e 2 dez, após o Irã relatar petroleiros atingidos por minas em Ormuz.

Imagem: se possível um petroleiro em Ormuz (`incategory:"Strait of Hormuz" tanker` no imagens.py). Se não achar, mantenha img03, desde que o slide 6 use outra foto naval.

**C8. Slide 9 (`slides[7].texto_html`)**: corrige o erro sobre a AP (44 palavras):
> Confirmada em público está a posição de Trump: ele não apoia um ataque antes de Israel ter governo definido. Quão perto Israel chegou, não se sabe. A AP, com fontes anônimas, diz que esteve "a um passo" e recuou; o gabinete de Netanyahu nega.

(Repetir img01 da capa no fechamento está ok.)

**C9. Legenda**, segundo parágrafo, substituir por:
> Em 30 nov, a AP relatou que Netanyahu pediu aval dos EUA e recuou após ser desencorajado. No mesmo dia, o Axios publicou entrevista em que Trump diz que Israel não deve atacar antes de ter um governo definido; o site também informou que o CENTCOM segue pronto para retomar operações de grande escala. O pano de fundo é político: Netanyahu perdeu a maioria na eleição de 27 out, e Gadi Eisenkot tem até 6 dez para avisar o presidente se formou governo, prazo prorrogável por duas semanas. A guerra com o Irã, iniciada em 28 fev, completou nove meses sem acordo, e o Brent passou de US$ 95 em 1 e 2 dez.

**C10. Hashtags**: `"#oriente medio"` → `"#orientemedio"`.

**C11. Créditos**: em `imagens[img04].autor` use `"Beit HaShalom (Wikipédia em hebraico)"`; em `imagens[img05]` (se a foto ficar) tire o espaço duplo: `"Dr. Avishai Teicher"`. Atualize `imagens`, `busca_imagens` e `alt_text` com as fotos novas (o alt_text cita "caça F-35I"; ajuste para as fotos finais).

**C12. Fontes**: troque "Jewish Feed" por fonte mais forte para a negação, a AP via PBS:
`https://www.pbs.org/newshour/world/ap-report-netanyahu-backed-off-from-striking-iran-after-failing-to-get-u-s-support-officials-say`.
Acrescente, para o início da guerra, Al Jazeera 28 fev:
`https://www.aljazeera.com/news/2026/2/28/us-israel-bomb-iran-a-timeline-of-talks-and-threats-leading-up-to-attacks`;
e, para as cadeiras, Times of Israel:
`https://www.timesofisrael.com/with-all-votes-counted-netanyahus-bloc-at-53-seats-eisenkots-48-arab-parties-19/`.

## Antes do agendamento (coordenador)
- Na noite de 5 dez, confira se Eisenkot já avisou Herzog ou se o prazo foi prorrogado. Se mudou, ajuste os slides 7 e 9 e a legenda. "Governo que ainda não existe" continua valendo até a posse no Knesset.
- Se houver ataque ou ordem de ataque até lá, o post vira notícia (pauta).
