APROVADO (coordenador, 11 dez): as três correções da rodada 1 foram aplicadas. A citação "falante/cooperativo" agora é atribuída a Sanchez, o crédito do slide 6 foi encurtado (DoD) e o ISG aparece como liderado pelos EUA, com estoques destruídos após 1991. A legenda foi ajustada.

REPROVADO

# Revisão — 2026-12-13-captura-saddam-hussein-23-anos (rodada 1)

Revisor: agente `revisor`, 11 dez 2026. WebFetch bloqueado; fatos refeitos com WebSearch (extended).

| Item | Resultado |
|---|---|
| 1. Fatos | **problema** (slide 6: citação atribuída à pessoa errada; slide 3: ISG descrito como "equipe americana") |
| 2. Isenção | ok (sem apologia; críticas à invasão e crimes de Dujail com peso proporcional; números atribuídos ao Costs of War) |
| 3. Imagens | ok (8 imagens em domínio público, créditos em todos os slides; nenhuma foto de mortos, da execução ou retrato de Saddam como imagem principal; ressalvas abaixo) |
| 4. Texto | ok (36 a 45 palavras por slide; sem títulos/tags nos slides; sem emoji nem pergunta; primeiro comentário vazio) |
| 5. Visual | **problema** (slide 6: crédito cortado e assinatura quebrada em duas linhas) |
| 6. Legenda | ok (1.632 caracteres com fontes e hashtags) |
| 7. Reel | não se aplica (`reel.gerar: false`) |
| Story | ok (capa centralizada sobre fundo desfocado, sem texto extra) |
| Layout | ok (fotos coloridas; assunto acima do texto; degradê não cobre nada importante) |

## Fatos conferidos
- **Costs of War (Brown):** confirmado. O relatório "Costs of 20 Years of Iraq War" (Crawford) traz 280.771–315.190 mortes por violência direta, mar 2003–mar 2023, todos os lados (inclui combatentes), sem mortes indiretas. Redação do slide 8 está correta.
- **"Ladies and gentlemen, we got him":** confirmado (Bremer, coletiva em Bagdá, 14 dez 2003 — DefenseLINK/AFPS, UPI, C-SPAN, ABC).
- **"cooperative and talkative": ATRIBUIÇÃO ERRADA.** As transcrições da coletiva (NBC, C-SPAN, CNN) e a ABC atribuem a frase ao **general Ricardo Sanchez** ("Saddam Hussein, the captive, has been talkative and is being cooperative"). Só a nota da AFPS/DefenseLINK atribui a Bremer; a transcrição prevalece.
- **Red Dawn:** confirmado — cerca de 600 soldados da 1ª Brigada de Combate da 4ª DI (cel. James Hickey) com a Task Force 121 (forças especiais); alvos Wolverine 1 e 2 vazios; achado num "spider hole" perto de ad-Dawr, ~15 km ao sul de Tikrit, sem resistência (NBC citando Sanchez, army.mil, GlobalSecurity). "600" é número aproximado, e o texto já diz "cerca de".
- **Retirada dos EUA:** confirmado — último comboio entrou no Kuwait em 18 dez 2011 (CNN, VOA, NPR, CBS). "Dez 2011" está correto.
- **Dujail:** confirmado — tentativa de atentado em 8 jul 1982, execução de 148 xiitas; sentença à forca em 5 nov 2006 por crimes contra a humanidade pelo Alto Tribunal Iraquiano; recurso rejeitado em 26 dez; execução em 30 dez 2006 (army.mil, Asser Institute). Assassinato, tortura e deportação estão entre as acusações da condenação.
- **ISG:** o Iraq Survey Group foi multinacional (EUA, Reino Unido e Austrália, segundo os agradecimentos do próprio Relatório Duelfer), liderado pelos EUA (CIA/DIA). O relatório final (30 set 2004) diz que o Iraque destruiu seus estoques e encerrou o programa nuclear após 1991, sem estoques em 2003, embora Saddam pretendesse retomar os programas no futuro.

## Correções exatas

1. **Slide 6 (`slides[4].texto_html`), fato + coerência com a foto.** Trocar por:
   `Em 14 dez 2003, em Bagdá, o administrador civil Paul Bremer abriu a coletiva com <strong>"Senhoras e senhores, nós o pegamos"</strong>. Ao lado dele, o general Ricardo Sanchez descreveu o detido como "falante" e "cooperativo". O ex-presidente passou a responder à Justiça iraquiana.`
   (41 palavras). Com isso a foto de Sanchez (item 7 do pedido) passa a combinar com o texto e fica aceitável; ela também evita o retrato de Saddam no telão, o que é bom.

2. **Slide 6, crédito cortado ("Marinha dos E...") e "DIPLOMACIA DA GUERRA" quebrado em duas linhas.** Encurtar `imagens[img06].credito_custom` para no máximo ~50 caracteres, por exemplo:
   `Foto: gen. Sanchez, Bagdá, 14 dez 2003 · DoD (EUA)`
   (o código "F" no nome do arquivo 031214-F-1093P-005 indica fotógrafo da Força Aérea; "DoD (EUA)" evita o erro de força). Renderizar de novo e conferir que a assinatura fica em uma linha e o crédito aparece inteiro.

3. **Slide 3 (`slides[1].texto_html`), precisão sobre o ISG.** Trocar
   `O Iraq Survey Group, equipe americana da busca, não achou estoques operacionais e concluiu que o país abandonara seus programas.`
   por
   `O Iraq Survey Group, liderado pelos EUA, não achou estoques e concluiu que eles haviam sido destruídos após 1991.`
   (slide fica com 43 palavras). "Isso alimentou as críticas à invasão." pode ficar: é constatação amplamente documentada, não opinião.

## Observações (não bloqueiam)
- Slides 5 (palácio em Tikrit) e 7 (Bagdá, abr 2003) são ilustrativos, mas os créditos dizem exatamente o que a foto mostra, sem sugerir que é ad-Dawr ou o tribunal: aceitável. O palácio é 640×480 e aparece um pouco suave; se houver alternativa em maior resolução, melhor, mas não é obrigatório.
- Licenças: todas as 8 imagens estão em `post.json → imagens` como "Public domain" (obras do governo dos EUA). Não consegui abrir as páginas do Commons nesta rede para reconferir `Tikrit_Palace.jpg` (autor "Looper5920", usuário do Commons); o `imagens.py` filtrou como domínio público, então aceito.
- Capa: foto genérica de 2003 (tempestade de areia), com crédito "Foto de arquivo": ok.
- Depois das correções 1–3, renderizar, regerar o story se a capa mudar (não deve mudar) e devolver para a rodada 2.
