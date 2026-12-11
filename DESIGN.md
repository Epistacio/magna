# Design · Magna

Direção visual "Carta Magna": o app se apresenta como um caderno jurídico editorial, não como um app de estudo genérico.

## Tipografia
- **Títulos e números de destaque:** Newsreader (serifada, `--serif`), peso 500, entreletra levemente negativa. Usar em h1, h2, títulos de etapa, números grandes (tempo, chance, nota) e capas de matéria.
- **Interface e texto corrido:** Geist (`--font`).
- **Datas, rótulos e contagens:** Geist (`--font`), 12,5–13 px, **caixa normal**, sem entreletra, números tabulares. Exemplos: "Sex, 11 de dez", "31 dias até a prova", "Unidade 2 · 4 de 10". O dono vetou caixa alta + mono: atrapalha a leitura. Única exceção: o texto circular do selo do dossiê.
- As três fontes ficam em `fonts/`, com subconjunto Latin-1, sem Google Fonts.

## Cor
- Azul-noite (`--atlas-paper`) nos cartões principais, nos dois temas.
- Dourado (`--atlas-gold` / `--gold`) só em destaque: o assunto da etapa, os 3 primeiros do ranking, o progresso da altitude, os contadores de revisão.
- Capas de matéria: a cor da matéria escurecida (cerca de 60% sobre azul-noite), com a foto quase apagada.
- Azul só em link de texto. Seleção (alternativa marcada, abas, meta escolhida) usa azul-noite `--blueBtn`; o azul elétrico `#0a84ff` saiu do app.
- Rótulo de matéria (`.ic`): sigla em serifa com contorno fino na cor da matéria, sem quadradinho preenchido.

## Composição
- Listas numeradas no estilo índice ("01 Revisar"), separadas por linhas finas, no lugar de grades de ícones.
- Números grandes em serifa, com rótulo mono pequeno acima (padrão `hj-facts`).
- Botão principal: o mesmo do Dossiê ("Voltar à trilha"), pedido do dono: retângulo de 14 px, creme `--act` (#f1ead9) com texto azul-noite, filete interno e sombra suave. Vale para lição, quiz, folhas e montanha. Secundário: contorno fino, sem sombra inferior.
- Uma só linha de índice (`idxRow`, classe `.pmode`) para Praticar, Consulta rápida, Simulados e Discursivas.
- Um só seletor de meta (`goalOpts`): primeiro acesso, "Como funciona", folha do topo e Progresso. Mostra etapas, tempo e quando chega ao cume; metas abaixo do ritmo dizem quanto o Magna vai pedir.
- Tempo de etapa vem de `nodeMin` (10 min por lição ou revisão): o mesmo número em todo lugar.
- A trilha aparece como altitude: Base → Cume, com marcas para as seis paisagens.
- O momento marcante do app é a subida (`ascend`): ao voltar de uma etapa feita, o placar da tela final vira a bolinha da etapa na trilha (View Transition `climb`), a corda sobe com uma faísca dourada e a próxima etapa acende quando a corda chega. Não criar outro efeito do mesmo porte em outra tela; sem suporte ou com movimento reduzido, a troca é direta.
- Fundo do app (.bgfx): luz ambiente em camadas. Luz principal no alto na cor da paisagem da montanha (--land), anil que deriva à direita (.au2), brasa dourada baixa à esquerda (.au3), micropontos finos (18 px) só onde a luz bate e grão de filme por cima. Deriva lenta só com transform; parada com reduced-motion. No claro, os mesmos tons em pastel.
- Painéis (.study-panel, .card): borda de luz fina no alto, brilho suave descendo e sombra com profundidade. Cartões-herói (Hoje, Previsão de nota) usam a luz difusa com grão dos cartões do Explorar.
- Folhas (.sheet): a página atrás escurece de baixo para cima e desfoca de leve (5 px); a folha tem a luz da paisagem no alto à esquerda, anil à direita, borda de luz e grão. Barras de cima e de baixo levam borda de luz, brilho suave e grão. Na folha de Unidades, a unidade atual fica em dourado.
- Lição e quiz (.focus): a mesma luz do app, mais contida, com grão leve (--grain2) para não atrapalhar a leitura. Cor da matéria (--g1) só no ícone de abertura e no cartão do essencial. Alternativas com borda de luz; escolhida, certa e errada ganham um brilho da cor do estado (com deslocamento, não halo). Rodapé de acerto/erro acende pela esquerda. Tela final: luz da paisagem atrás do anel.
- Cartões escuros: sem borda; a linha de luz (fio no alto + contorno de 1 px) fica numa camada ::after por cima da foto, para ser um fio único e nítido. A foto (.ph::before) acompanha o arredondado. Sombra no escuro em preto-azulado; no claro em azul-marinho mais leve. O carrossel (.track) tem 36 px embaixo para a sombra não ser cortada (compensado com margem negativa).
- Top 10 (Explorar): número da posição "01"–"10" em Newsreader 118–136 px, sangrando pela borda direita e se dissolvendo para baixo (ouro de 1 a 3, prata de 4 a 10).
- Cartões escuros (Matérias, Top 10, Mais temas, Provas anteriores, Dossiês e faixas de unidade da trilha) usam um só fundo, "luz difusa com grão": azul-noite, a cor da matéria acendendo embaixo à esquerda (--aura), uma segunda luz em cima à direita (--aura2: azul; ouro em Provas e Dossiês), brilho dourado no pódio do Top 10 (--aura3) e grão de filme (--grain). A foto do cartão (.ph) continua por cima, apagada em cinza. Só o Top 10 fica sem foto. Cartão novo desse tipo entra na mesma regra.
- Etapa atual na trilha: aro fino e redondo na cor da matéria, com uma luz dourada que dá a volta nele a cada 4,8 s (`.halo`, só rotação). Nada de animar contorno ou distância (`outline-offset`): anda aos pulos.

## Não fazer
- Grades 2×2 de ícones com seta, cartões no estilo streaming com numerais gigantes e fotos de banco de imagens em primeiro plano.
- Brilho azul e efeito mola como enfeite.
- Siglas sem tradução: o resumo da lição expande na primeira vez (`GLOSS`); sigla nova no conteúdo entra no mapa.
