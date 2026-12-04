# APROVADO (coordenador, rodada 2, 4 dez): correções 1–7 aplicadas; slides relidos. Reconferir resposta de Pequim sobre o Shiyan-33 em 7 dez.

REPROVADO

Revisão: 4 dez 2026 (noite). Post: terça 8 dez 06:01. Rodada 1.

Motivo principal: em 4 dez a Reuters publicou um segundo furo (três fontes anônimas): o disparo partiu do satélite **Shiyan-33** (lançado em março, de Jiuquan) contra um **míssil lançado da Terra**, e não se sabe se acertou. Isso contradiz o slide 3 ("capaz de atingir um satélite"; "a Reuters não identificou a arma nem o alvo"). Além disso, as datas estão erradas: a Reuters, o Pentágono e Trump falaram todos em **1º dez** (terça), não "1º e 2 dez", e "nesta semana" estará errado em 8 dez.

## Checagem

| Item | Situação |
|---|---|
| 1. Reuters 1º dez (4 fontes anônimas, fim de out, órbita baixa, "algumas centenas de km", lançada meses antes, cinética [1 fonte], sem detritos [2 fontes]) | ok no conteúdo; **problema** na data ("1º e 2 dez" → 1º dez) e no verbo afirmativo "testou" do slide 2 |
| Furo da Reuters de 4 dez (Shiyan-33 x míssil) | **problema**: falta no post e o slide 3 ficou desatualizado/errado |
| 2. Pentágono "ciente" / "domínio de combate" | ok (funcionário anônimo do Pentágono, via Reuters, 1º dez); **problema**: "Nesta semana" |
| 3. Embaixada chinesa | ok ("advocates peaceful use... opposes weaponization of and arms race in outer space"); só trocar "em órbita" por "no espaço" |
| 4. Trump | **problema**: disse "We test weapons in space. We're leading in space right now, because of Space Force" (1º dez, Casa Branca). "À frente da China" é acréscimo |
| 5. Meink 14 set | ok (conferência da Air & Space Forces Association; "on-orbit space control weapons"; primeira admissão pública; sem tipo nem número) |
| 6. Guo Jiakun | ok na frase; a resposta veio logo após Meink (15 set, segundo uma fonte; só uma confirma, por isso use "dias depois") |
| 7. Fengyun-1C | ok na data (11 jan 2007); **problema** de precisão: 2.347 é o nº de objetos *identificados* em 11 jul 2007 (NTRS); o catálogo oficial em jan 2008 tinha 2.317. Use "identificados" |
| 8. Isenção / capa | **problema**: o gancho "Os dois lados têm armas no espaço" afirma como fato o que, do lado chinês, é relato de fontes anônimas. Título com "teria testado" ok, mas "a sua" não concorda com "armas" |
| 9. Fotos / licenças | licenças ok (PD NASA/USAF/USSF; CC BY 4.0 creditados); créditos sem "..."; **problema**: X-37B repetido (slides 4 e 7), Tianwen-1 repetido (slides 5 e 8); diagrama do Fengyun-1C (663×452) pixelado; capa sem "NASA" no crédito |
| 10. Texto / regras | **problema**: slide 3 com 47 palavras (máx. 45). Sem títulos, factbox, emojis ou perguntas: ok. CTA ok |
| Visual | nada cortado, numeração 2/10…10/10 ok, texto legível, fotos coloridas |
| Legenda | 1.459 caracteres (ok ≤ 2.200); precisa de datas e do furo de 4 dez |
| Story | igual à capa: ok. **Regerar** depois de mudar a capa |
| Reel | não há (`gerar: false`): ok |

## Correções exatas (post.json)

**Capa**
- `titulo_html`: `Os EUA admitiram em setembro ter armas em órbita. A China <span class="hl">teria testado</span> uma em outubro`
- `gancho`: `Os EUA não dizem quais são as suas. A China diz não ter conhecimento do teste.`
- `credito`: `Foto de arquivo: Terra vista da órbita · NASA`

**Slide 2** (42 palavras)
`Em 1º dez, a Reuters relatou, com base em quatro fontes anônimas, que a China testou uma arma em órbita baixa, a algumas centenas de quilômetros da Terra, no fim de outubro. Segundo as fontes, a arma havia sido lançada meses antes.`

**Slide 3** (39 palavras; substitui o texto atual)
`Em 4 dez, a Reuters acrescentou, citando três fontes, que o disparo partiu do satélite Shiyan-33 contra um míssil lançado da Terra. Não se sabe se acertou. A mídia estatal chinesa diz que a missão do satélite é científica.`

**Slide 4** (34 palavras)
`Em 1º dez, um funcionário do Pentágono, sem se identificar, disse que o órgão <strong>"está ciente"</strong> do teste e que o espaço é tratado como <strong>domínio de combate</strong>. Ele não disse o que é a arma nem como funciona.`

**Slide 5**: trocar só o fim: `...e que se opõe a uma corrida armamentista no espaço.`

**Slide 6** (38 palavras)
`Perguntado na Casa Branca no mesmo dia, Trump disse que o governo analisa o caso, que os EUA também testam armas no espaço e que lideram nessa área graças à Força Espacial. Ele não detalhou quais sistemas.`

**Slide 7**: texto ok. Trocar a imagem (X-37B repetido): `"query": "File:Troy Meink official portrait.jpg"` (USAF, domínio público; se não existir, use `incategory:"Troy Meink"`) ou o lançamento do X-37B OTV-7 (`incategory:"X-37B Orbital Test Vehicle 7"`, uma foto diferente da do slide 6).

**Slide 8** (35 palavras)
`Dias depois, o porta-voz da chancelaria chinesa, Guo Jiakun, pediu que os EUA parem de <strong>"expandir capacidades militares e se preparar para a guerra no espaço"</strong>. A fala é anterior ao teste relatado pela Reuters.`
Trocar a imagem (Tianwen-1 repetido): uma foto colorida do Centro de Lançamento de Satélites de Jiuquan, de onde o Shiyan-33 saiu (WebSearch com `allowed_domains: ["commons.wikimedia.org"]`, "Jiuquan Satellite Launch Center"), com licença livre.

**Slide 9** (43 palavras)
`Em 11 jan 2007, a China destruiu o próprio satélite meteorológico Fengyun-1C com um míssil lançado do solo. Seis meses depois, segundo a NASA, <strong>2.347</strong> fragmentos haviam sido identificados em órbita. Para as fontes da Reuters, o teste de outubro não deixou detritos.`
Imagem: o diagrama 663×452 fica pixelado em 1080 px. Procure uma versão maior do mesmo diagrama da NASA ou um gráfico de detritos em alta resolução (ex.: `File:Objects and debris in LEO by height black.png`, se a licença for livre). Se nada servir, mantenha e avise o João.

**Legenda** (substituir inteira)
```
Os EUA admitiram em setembro ter armas em órbita. A China teria testado uma em outubro, segundo a Reuters, que cita fontes anônimas. Nenhum dos dois governos diz o que esses sistemas são.

Em 1º dez, a Reuters relatou que o teste ocorreu em órbita baixa, no fim de outubro. Em 4 dez, acrescentou que o disparo partiu do satélite Shiyan-33 contra um míssil lançado da Terra, sem saber se acertou. Um funcionário do Pentágono disse que o órgão está ciente e que o espaço é tratado como domínio de combate. A embaixada chinesa em Washington disse não ter conhecimento do teste e que a China se opõe a uma corrida armamentista no espaço. Trump afirmou que os EUA também testam armas no espaço. Em 14 set, o secretário da Força Aérea, Troy Meink, já havia admitido armas de controle espacial americanas em órbita. Em 2007, um teste antissatélite chinês espalhou milhares de fragmentos.

Fotos de arquivo, anteriores aos fatos.

Arraste para o lado.
```

**Fontes** (acrescentar; conferir o URL da RTE, que a busca mostra em `/news/world/`, e não `/news/asia/`)
- Reuters via Korea Times (4 dez, Shiyan-33): https://www.koreatimes.co.kr/world/20261205/china-fired-satellite-weapon-at-missile-in-unprecedented-space-test-sources-say
- Reuters via Yahoo News (4 dez): https://www.yahoo.com/news/us/articles/exclusive-china-fired-satellite-weapon-165517602.html
- US News/Reuters (1º dez): https://www.usnews.com/news/world/articles/2026-12-01/exclusive-china-tested-new-space-weapon-in-orbit-in-october-sources-say
- Times of Israel (Trump, 1º dez): https://www.timesofisrael.com/pentagon-says-china-recently-tested-space-weapon-trump-says-us-does-it-too/
- Breaking Defense (Meink): https://breakingdefense.com/2026/09/space-force-has-space-control-weapons-on-orbit-air-force-secretary-says/
- NASA ODQN v12i1 (Fengyun-1C, 1 ano depois): https://www.orbitaldebris.jsc.nasa.gov/newsletter/pdfs/ODQNv12i1.pdf

Também: `titulo_interno`/`alt_text` com "teria testado"; acrescentar `#shiyan33` só se quiser (6 hashtags hoje, ok).

Depois: renderizar de novo, regerar `story/story.jpg` (a capa muda), conferir palavras (≤ 45) e mandar para a 2ª revisão. Antes de pedir aprovação, o coordenador deve buscar fatos novos de 5 a 7 dez (por exemplo, uma resposta oficial da chancelaria chinesa sobre o Shiyan-33).
