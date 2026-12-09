APROVADO (coordenador, 9 dez, após rodada 2): correções 1–10 aplicadas. Reconferir na noite de 11 dez (tropas em Gaza, posição do Hamas, número de mortos).

REPROVADO

# Revisão: 2026-12-12-gaza-forca-estabilizacao-rafah (commit c38772c)

Revisado em 9 dez 2026, à noite. WebFetch indisponível: checagem feita com WebSearch (extended), duas fontes por fato.

| Item | Resultado |
|---|---|
| 1. Jeffers, 3 dez: até 500 soldados, até 60 dias, Rafah, Kerem Shalom, foco inicial | ok (ToI, Al Jazeera, The National, Stripes, i24) |
| 1b. "Já começou a construção" da base de Rafah | problema: versões divergem |
| 1c. Centro de apoio na Jordânia | problema: achei só uma fonte |
| 2. Piloto aprovado em 29 nov, Ben Gvir como único voto contrário | ok (Al Jazeera 30 nov, CBS, ToI, Ynet) |
| 3. Acordos de Marrocos, Kosovo e Albânia; assessores do Egito e da Jordânia; sede em Kiryat Gat | ok (The National 30 nov e 4 dez, Al Jazeera 3 dez) |
| 4. Res. 2803 de 17 nov 2025, "todas as medidas necessárias", desmilitarização | ok (texto da ONU, Just Security, Chatham House) |
| 5. Al Jazeera: desarmamento como tarefa do piloto | ok (Al Jazeera cita o Ministério das Relações Exteriores de Israel: "única missão") |
| 6a. Israel: nenhuma reconstrução antes do desarmamento | ok (ONU, SC/16520; gabinete do premiê) |
| 6b. Hamas "não vai se desarmar de forma voluntária" | **problema: impreciso e desatualizado** |
| 7. "Mais de 1.700" mortos desde a trégua (MS de Gaza); cessar-fogo out 2025 | ok (1.747 em 9 dez; Anadolu 1.727 em 1 dez; trégua em 10 out 2025) |
| 8. Frase "É esse impasse..." | ok: não aparece entre aspas no post.json nem no slide 08.jpg; pode ficar como fecho editorial |
| 9a. Foto da cúpula de Sharm el-Sheikh (slide 5) | **problema** |
| 9b. Caminhões de ajuda em Kerem Shalom (slide 3) | problema (leve) |
| 9c. African Lion (slide 4) | **problema** |
| 9d. Licenças e créditos | ok (CC BY-SA 3.0 igo, CC BY-SA 4.0, CC BY 4.0 e domínio público; créditos no slide e na legenda) |
| 9e. Repetição de fotos | problema (leve): img08 nos slides 2 e 9; img01 na capa e no slide 8 |
| 10. Ortografia e concordância | ok |
| 10b. Limite de 45 palavras por slide de conteúdo (CLAUDE.md, layout moderno) | **problema**: slide 2 tem 46, slide 5 tem 48, slide 6 tem 47 |
| Cara de IA (títulos, tags, factbox, emoji, perguntas) | ok: nenhum título ou tag, sem emoji, sem pergunta, primeiro comentário vazio |
| Legenda (payload) | ok: 1.574 caracteres; ver ajuste do Hamas e do MS |
| Visual (nada cortado, numeração 2/10 a 10/10, legibilidade) | ok |
| Isenção | ok no texto, com a ressalva do Hamas (6b) e da foto de Sharm (9a) |

## Correções exatas

1. **Posição do Hamas (slide 8 e legenda).** O briefing da ONU de 30 nov (SC/16520) fala do "acordo do Hamas para desarmar". Em ago, Mladenov disse que o Hamas aceitou entregar as armas pela primeira vez, mas o grupo condiciona a entrega à retirada israelense e a avanços rumo a um Estado palestino (House of Commons Library; Al Jazeera, explicativo de 30 nov). A fonte da pauta, Just Security, é de nov 2025. A frase atual distorce a posição do Hamas.
   - Slide 8: troque "O Hamas indicou que não vai se desarmar de forma voluntária." por **"O Hamas diz aceitar o desarmamento, mas só depois da retirada israelense e de avanços rumo a um Estado palestino."**
   - Legenda: troque "o Hamas indicou que não vai se desarmar de forma voluntária" por **"o Hamas diz que só entrega as armas depois da retirada israelense"**.
   - Em fontes: adicione o UN Press SC/16520 (https://press.un.org/en/2026/sc16520.doc.htm) e o Al Jazeera "What happens next" (https://www.aljazeera.com/news/2026/11/30/israel-clears-stabilisation-force-to-enter-gaza-what-happens-next).
2. **Base de Rafah (slide 3).** O ToI e o i24 dizem que a construção "está começando". Outros veículos dizem que ela está planejada. Troque "onde já começou a construção de uma base temporária" por **"onde, segundo ele, começa a ser erguida uma base temporária"**. Retire o "Segundo Jeffers," do início ou o "diz ele" para não repetir a atribuição.
3. **Jordânia (slide 3).** Achei só uma fonte para o centro de apoio na Jordânia, um veículo israelense que cita Jeffers. Corte ", e há um centro de apoio na Jordânia". O slide fica assim: "...A base logística perto de Kerem Shalom, diz ele, já está pronta." Se o roteirista tiver uma segunda fonte lida, o trecho pode ficar.
4. **Slide 5: foto de Sharm el-Sheikh.** A foto mostra Trump, Sisi, Erdogan, Abbas e outros líderes em uma cúpula sem Israel. O texto do slide trata do gabinete israelense e de Ben Gvir. Quem vê pode achar que aqueles líderes votaram, e o slide destaca chefes de Estado que o texto não cita. Troque a foto por uma imagem do Civil-Military Coordination Center de Kiryat Gat, de domínio público (CENTCOM/DVIDS). Use `"query": "incategory:\"Civil-Military Coordination Center\""`. Evite fotos centradas em uma autoridade de um só lado, como Zamir ou Danon. Se não houver uma boa, use a img02 (prédio destruído) ou a img03.
5. **Slide 4: African Lion.** A foto mostra soldados dos EUA em primeiro plano, de fuzil apontado, num exercício no Marrocos. Ela sugere que tropas americanas vão entrar em Gaza (Washington diz que não), não mostra Kosovo nem Albânia e não é a ISF. Troque por uma foto da categoria `incategory:"International Gaza Support Center"` (militares do 401st AFSB preparando equipamento para o CMCC, domínio público). Outra saída é usar uma foto sem arma apontada, por exemplo militares marroquinos em formação. Se mantiver o African Lion, ponha no crédito "Arquivo: exercício African Lion, Marrocos".
6. **Slide 3: caminhões de ajuda.** O local está certo, mas a carga é ajuda humanitária do Crescente Vermelho dos Emirados, não a base militar. Troque pela foto do International Gaza Support Center (item 5) ou, se ficar com esta, ponha no crédito "Arquivo: passagem de Kerem Shalom". Não confunda ajuda humanitária com logística militar. (A figura desfocada já vem assim no original do DVIDS. Ok.)
7. **Limite de palavras.** Deixe cada slide com no máximo 45 palavras. No slide 2, corte "dentro do território" e use "Nenhum relato confirma tropas em Gaza até agora." No slide 5, corte "em caráter de piloto," e use "aprovou uma entrada limitada, como piloto,". No slide 6, troque "Resolução 2803 do Conselho de Segurança da ONU" por "Resolução 2803 da ONU".
8. **Legenda: mortos.** Alinhe com o slide 9: **"O Ministério da Saúde de Gaza, ligado ao Hamas, diz que mais de 1.700 palestinos morreram desde a trégua."**
9. **Fotos repetidas.** Os slides 2 e 9 usam a mesma img08 (mesquita). Troque a do slide 9 por outra foto de Rafah ou pela img02. A capa e o slide 8 usarem a img01 é aceitável.
10. **Fontes.** Nas minhas buscas não apareceram as URLs da pauta de Defense News, Cyprus Mail, Anadolu (4146798) e JPost 916994, então não consegui confirmar que existem. Troque-as pelas que confirmei:
    - ToI, 3 dez: https://www.timesofisrael.com/chief-of-international-gaza-force-says-500-troops-to-deploy-to-rafah-within-60-days/
    - Al Jazeera, 3 dez: https://www.aljazeera.com/news/2026/12/3/five-hundred-international-troops-to-deploy-to-gaza-within-two-months
    - The National, 30 nov: https://www.thenationalnews.com/news/2026/11/30/gaza-isf-morocco-albania-kosovo/
    - The National, 4 dez: https://www.thenationalnews.com/news/mena/2026/12/04/about-500-international-stabilisation-force-troops-could-be-sent-to-gaza-by-february-says-commander/
    - CBS: https://www.cbsnews.com/news/israel-gaza-trump-peace-deal-initial-pilot-international-peacekeeping-force/

## Sobre a frase do slide 8
"É esse impasse que a força encontra ao chegar." Ela não está entre aspas no post.json nem no 08.jpg, então nada precisa ser removido. É uma conclusão editorial que se apoia nos dois fatos atribuídos antes dela, e **pode ficar sem aspas**. Nunca coloque essa frase entre aspas, porque ninguém a disse. Depois da correção 1, ela continua coerente.

## Antes de publicar (11 dez à noite)
Confirme que ainda não há tropas em Gaza, porque o slide 2 diz "nenhum relato confirma". Atualize também o número de mortos (1.747 em 9 dez).
