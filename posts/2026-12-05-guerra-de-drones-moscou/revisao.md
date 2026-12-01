# APROVADO (coordenador, rodada 2, 1 dez): correções 1–6 aplicadas; créditos encurtados; slides relidos.

REPROVADO

# Revisão — 2026-12-05-guerra-de-drones-moscou (revisor, 1 dez 2026, noite)

Motivos: uma imprecisão factual (Pulkovo "cerca de quatro horas"), fotos de drones FPV de linha de frente (alcance de poucos km) ilustrando ataques de longo alcance contra Moscou, slide 8 sem dado e slide 9 sugerindo sequência contínua de noites. Todas as correções são pontuais; o resto do post está sólido.

| Item | Resultado |
|---|---|
| 1. Fatos MD russo (1.246 / 1.017 / 408) e datas | ok |
| 2. Sobianin (400+/123 em 28 nov; 542/105 em 29 nov) | ok |
| 3. Leningrado 51 / Pulkovo ~4 h | **problema** (51 ok; duração errada) |
| 4. Reuters/Rosaviatsiya (280, julho, -3,6%, ressalva, Aeroflot) | ok |
| 5. Slide 8 (isenção) | **problema** (sem número; há dado verificável) |
| 6. Slide 9 ("centenas de drones por noite") | **problema** (sugere sequência contínua) |
| 7. Imagens/licenças/créditos | **problema** (FPV nos slides 2 e 4; Moscow-City baixa resolução repetida) |
| 8. Texto (≤45 palavras, sem título/tag, sem emoji/pergunta) | ok (máx. 45 palavras, slide 7) |
| 9. Visual (corte, legibilidade, numeração 2/10…10/10, story) | ok |
| 10. Legenda (1.555 caracteres com fontes/créditos/hashtags ≤ 2.200) | ok, mas corrigir Pulkovo |
| 11. Reel | não se aplica (`reel.gerar: false`) |

## Checagem independente (refeita pelo revisor via WebSearch; WebFetch bloqueado no ambiente)
- 1.246 em 28 nov (noite de 27 para 28): Reuters via RTÉ, U.S. News, ThePrint. Sobianin: mais de 400 rumo a Moscou, 123 abatidos perto da cidade (Kyiv Post post/91468; TASS citou 462). Não é recorde: o mesmo ministério alegou 1.441 em 17 nov (TechTimes). O post não diz "recorde", correto.
- 1.017 sobre 19 regiões e Crimeia (noite de 28 para 29 nov): AP/Washington Times, Time News, mlq.ai. Sobianin 542 (17h de 28 nov a 07h de 29 nov), 105 destruídos na aproximação: Ukrainska Pravda 8065174, RBC-Ukraine, Kiprinform.
- 408 "de asa fixa" (noite de 30 nov para 1º dez), em 12 regiões: Kyiv Post 91709. Leningrado 51 (Drozdenko, contagem final; antes 23 e 37): LB.ua, Kiprinform. Pulkovo: restrição a partir de 03:40, suspensa às 07:12 (Interfax, via Ukrainska Pravda/h.ua); outra fonte dá 07:34. Ou seja, 3 h 32 a 3 h 54, não "cerca de quatro horas".
- Reuters 1 dez: quase 280 restrições, mais frequentes após julho; -3,6% em 11 meses (agosto -6%); ministério não citou ataques: TVP World, Yahoo Canada, avi-go.
- Ucrânia, noite para 29 nov: Força Aérea ucraniana diz que a Rússia lançou 140 drones, 101 abatidos ou neutralizados (Ukrainska Pravda 8065177, Censor.net 4036107, UAWire). O 162/141 da pauta (fato 8) **não foi confirmado** (a busca só acha 162 em 24 nov 2025 e 25 set 2026): não usar.

## Correções exatas

### Slide 5 (img05) — duração em Pulkovo
Trocar "parou voos por cerca de quatro horas" por "parou voos por mais de três horas". Texto completo (41 palavras):
> Na madrugada de 1º dez, o ministério russo alegou <strong>408 drones de asa fixa</strong> derrubados. O governador de Leningrado disse que 51 foram abatidos na região, e o aeroporto de Pulkovo, em São Petersburgo, parou voos por mais de três horas.

### Legenda — mesma correção
Trocar "parado por cerca de quatro horas" por "parado por mais de três horas".
Opcional (recomendado, isenção): trocar "A Rússia também lança drones contra a Ucrânia." por
"Na noite para 29 nov, segundo a Força Aérea ucraniana, a Rússia lançou 140 drones contra a Ucrânia."

### Slide 8 (img04) — isenção com dado verificável (2+ fontes)
Substituir o texto por (44 palavras):
> A Ucrânia também é alvo. Na mesma noite em que Moscou alegou 1.017 interceptações, a Força Aérea ucraniana disse que a Rússia lançou <strong>140 drones</strong> contra o país, com 101 abatidos ou neutralizados. Kiev não confirmou a contagem russa; nenhum balanço tem verificação independente.

Acrescentar em `fontes`:
- `{"nome": "Ukrainska Pravda (Força Aérea, 29 nov)", "url": "https://www.pravda.com.ua/eng/news/2026/11/29/8065177/"}`
- `{"nome": "Censor.net (Força Aérea, 29 nov)", "url": "https://censor.net/en/news/4036107/101-out-of-140-enemy-drones-shot-down-air-force"}`

### Slide 9 (img01) — tirar a ideia de sequência contínua
Substituir o texto por (44 palavras):
> O que se sabe: nas três noites citadas, Moscou alegou de 408 a 1.246 drones derrubados, e os aeroportos da capital tiveram quase 280 restrições no ano. Não se sabe quantos foram lançados, o que atingiram nem quanto da queda no tráfego vem dos ataques.

### Imagens
- **Slides 2 e 4 (img02, img08): trocar.** São drones FPV táticos (um de fibra óptica), de alcance de poucos quilômetros na linha de frente; ao lado de "1.246 drones" e "542 rumo a Moscou" sugerem que foram esses aparelhos que voaram até a Rússia, o que é falso. O slide 2 ainda mostra o rosto de um militar identificável sem relação com o fato. Substituir por drone ucraniano de longo alcance (asa fixa):
  - img02 → `"query": "File:Ukrainian Liutyi long-range strike drone at MSPO 2026 in Kielce.jpg"` (7008×4672; licença a confirmar pelo `imagens.py`), crédito custom "Arquivo: drone Liutyi em feira de defesa · <autor> · <licença>".
  - img08 → `"query": "File:Antonov An-196 Liutyi in Kouvola.jpg"` (destroços na Finlândia, autor Polícia da Finlândia; confirmar licença) ou, se a licença não passar, outra foto de `incategory:"An-196 Ljutyi"` / `incategory:"Unmanned aerial military vehicles of Ukraine"` que seja de asa fixa. Se nada de asa fixa passar, usar uma foto de defesa antiaérea russa (ex.: Pantsir-S1, Commons) com crédito "Foto de arquivo".
- **Slide 7 (img03 repetida, 1000×647, visivelmente mole e de ~2008, com guindastes):** trocar por foto de um dos aeroportos citados no texto, ex. `"query": "File:Domodedovo International Airport 2021-08 762.jpg"` (4608×3072; confirmar licença) ou `incategory:"Domodedovo International Airport"`. Crie um novo id (ex.: img07) para não mexer no slide 3. No slide 3 a Moscow-City pode ficar, mas uma foto de Moscou em resolução melhor seria preferível.
- Kremlin (CC BY-SA 1.0), Pulkovo (CC0), Sheremetyevo (CC BY-SA 4.0), Shahed (CC BY 4.0): licenças livres, créditos visíveis, sem vítimas, sem gesto ou símbolo problemático, fotos coloridas e assunto acima do texto. A repetição do Kremlin na capa e no slide 9 é aceitável.
- Avisos de arquivo: presentes em todos os créditos e na legenda ("Fotos de arquivo, anteriores aos fatos"). ok.

### Fontes (ajuste menor)
Trocar "DroneXL (Sobianin, 28 nov)" por `{"nome": "Kyiv Post (Sobianin, 28 nov)", "url": "https://www.kyivpost.com/post/91468"}` (fonte mais sólida para 400+/123).

## Observações sem necessidade de correção
- Datas de cada noite estão certas: 1.246 → noite de 27 para 28 nov ("Em 28 nov … durante a noite"); 1.017 → "noite seguinte" (28 para 29); 408 → "madrugada de 1º dez".
- Isenção: todos os números atribuídos ("disse", "alegou", "segundo a Reuters"); a ressalva de correlação da Reuters está no slide 7 e na legenda.
- Sem título/tag nos slides de conteúdo, sem factbox, sem emoji, sem perguntas, `primeiro_comentario` vazio, 6 hashtags específicas: ok.
- Story: capa centralizada sobre fundo desfocado, sem texto extra: ok (refazer após trocar imagens? a capa não muda, então não precisa).

Depois das correções: renderizar de novo e reenviar ao revisor (2ª rodada).
