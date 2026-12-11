# Design · Magna

Direção visual "Carta Magna": o app se apresenta como um caderno jurídico editorial, não como um app de estudo genérico.

## Tipografia
- **Títulos e números de destaque:** Newsreader (serifada, `--serif`), peso 500, entreletra levemente negativa. Usar em h1, h2, títulos de etapa, números grandes (tempo, chance, nota) e capas de matéria.
- **Interface e texto corrido:** Geist (`--font`).
- **Datas, rótulos e contagens:** Geist Mono (`--mono`), 10,5–12 px, caixa alta, entreletra 0,06–0,1 em. Exemplos: "SEX, 11 DE DEZ", "31 DIAS PARA A PROVA", "VOL. 01".
- As três fontes ficam em `fonts/`, com subconjunto Latin-1, sem Google Fonts.

## Cor
- Azul-noite (`--atlas-paper`) nos cartões principais, nos dois temas.
- Dourado (`--atlas-gold` / `--gold`) só em destaque: o assunto da etapa, os 3 primeiros do ranking, o progresso da altitude, os contadores de revisão.
- Capas de matéria: a cor da matéria escurecida (cerca de 60% sobre azul-noite), com a foto quase apagada.

## Composição
- Listas numeradas no estilo índice ("01 Revisar"), separadas por linhas finas, no lugar de grades de ícones.
- Números grandes em serifa, com rótulo mono pequeno acima (padrão `hj-facts`).
- Botão principal: retângulo de 14 px de raio, sem a "borda inferior" de botão de brinquedo.
- A trilha aparece como altitude: Base → Cume, com marcas para as seis paisagens.

## Não fazer
- Grades 2×2 de ícones com seta, cartões no estilo streaming com numerais gigantes e fotos de banco de imagens em primeiro plano.
- Brilho azul e efeito mola como enfeite.
