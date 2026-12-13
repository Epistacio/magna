# Design · Magna

Direção visual "Carta Magna": o app se apresenta como um caderno jurídico editorial, não como um app de estudo genérico. **Só tema escuro** (decisão do dono, 12/12): não existe mais versão clara.

## Tipografia
- **Títulos e números de destaque:** Newsreader (serifada, `--serif`), peso 500, entreletra levemente negativa. Usar em h1, h2, títulos de etapa, números grandes (tempo, chance, nota) e capas de matéria.
- **Interface e texto corrido:** Geist (`--font`).
- **Datas, rótulos e contagens:** Geist (`--font`), 12,5–13 px, **caixa normal**, sem entreletra, números tabulares. Exemplos: "Sex, 11 de dez", "31 dias até a prova", "Unidade 2 · 4 de 10". O dono vetou caixa alta + mono: atrapalha a leitura. Única exceção: o texto circular do selo do dossiê.
- As três fontes ficam em `fonts/`, com subconjunto Latin-1, sem Google Fonts.

## Cor
- Azul-noite (`--atlas-paper`) nos cartões principais.
- Dourado (`--atlas-gold` / `--gold`) destaca conquistas e relevância: o assunto da etapa, os 3 primeiros do ranking, o progresso da altitude, os contadores de revisão e **"chance de cair", sempre em dourado** (Hoje, trilha, lição). "Reforçar" usa o dourado escuro (`--orange`, #d39b55). Verde só para acerto; o quadro de Constância também é dourado.
- Capas de matéria: a cor da matéria escurecida (cerca de 60% sobre azul-noite), com a foto quase apagada.
- Azul (`--blue-lens`) assinala a aba ativa e os ajustes de meta e de treino. Nos seletores, use também texto, contorno ou marca de seleção. A ação principal permanece em creme.
- Rótulo de matéria (`.ic`): sigla **em maiúsculas** (ÉT, CI, PC…, campo `ab` em conteudo.json) em serifa, contorno fino e letra na cor da matéria (`--g1`), sem quadradinho preenchido. As cores das matérias não mudam (decisão do dono, 12/12).
- Textos dos cartões escuros: títulos em creme (#f1ead9) e um só cinza-azulado nos rótulos (`--onNight2`, #c3ccdc).

## Composição
- Listas numeradas no estilo índice ("01 Revisar"), separadas por linhas finas, no lugar de grades de ícones.
- Números grandes em serifa, com rótulo pequeno acima e a unidade em texto menor ("10 min"). Um só bloco de números: colunas com divisória (`hj-facts`, `.dstats` da tela final, `.hud-facts` da folha de sequência).
- Botão principal: o mesmo do Dossiê ("Voltar à trilha"), pedido do dono: retângulo de 14 px, creme `--act` (#f1ead9) com texto azul-noite, filete interno e sombra suave. Vale para lição, quiz, folhas e montanha. No celular, dentro de folhas e cartões, o principal ocupa a largura toda; os secundários ficam lado a lado ou embaixo, da mesma largura. Ícone só a seta "›", e só quando o botão leva a outra tela. **Um só secundário:** contorno fino (`--edge`) e fundo transparente; sobre cartão escuro ou foto, o vidro (`.btn.glass`). Nada de bloco cinza preenchido.
- Uma só linha de índice (`idxRow`, classe `.pmode`) para Praticar, Consulta rápida, Simulados e Discursivas.
- Um só seletor de meta (`goalOpts`): primeiro acesso, "Como funciona", folha do topo e Progresso. São 4 blocos em 2×2 (pedido do dono, 12/12), no fundo dos cartões escuros (luz difusa com grão). Cada bloco tem o nome, o número de etapas em serifa grande, o tempo do dia e quando chega ao cume (em dourado se for antes da prova; "Abaixo do ritmo" se não der). A luz dourada da direita esquenta de Leve a Intenso. No primeiro acesso, a meta indicada ganha o selo "Indicada". A meta escolhida ganha um anel azul-claro por dentro e um contorno azul-claro com respiro por fora. Em espaço apertado (`@container`, até 260 px), o bloco fica mais enxuto.
- Tempo de etapa vem de `nodeMin` (10 min por lição ou revisão): o mesmo número em todo lugar.
- A trilha aparece como altitude: Base → Cume, com marcas para as seis paisagens.
- O momento marcante do app é a subida (`ascend`): ao voltar de uma etapa feita, o placar da tela final vira a bolinha da etapa na trilha (View Transition `climb`), a corda sobe com uma faísca dourada e a próxima etapa acende quando a corda chega. Não criar outro efeito do mesmo porte em outra tela; sem suporte ou com movimento reduzido, a troca é direta.
- Fundo do app (`.bgfx`). O azul da noite recebe luz da paisagem no alto, com um reflexo anil à direita e granulação discreta. A luz se desloca lentamente e fica parada com movimento reduzido.
- Hoje usa a ilustração de alvorada na passagem para a trilha. No computador o plano do dia aparece uma única vez, na lateral.
- Praticar abre com a balança e o treino rápido de todas as matérias. A pílula ajusta a quantidade entre 5, 10 e 20 questões. O valor inicial é 5 e a escolha dura até recarregar a página. Os filtros completos continuam em Questões.
- Progresso mostra uma bússola e uma barra de 20 segmentos enquanto a previsão ainda não está disponível. O placar assume o mesmo espaço ao atingir 20 respostas.
- Painéis (.study-panel, .card): borda de luz fina no alto, brilho suave descendo e sombra com profundidade. Hoje e Previsão de nota usam fundos mais lisos para preservar a leitura dos números.
- Folhas (.sheet): a página atrás escurece de baixo para cima e desfoca de leve (5 px); a folha tem a luz da paisagem no alto à esquerda, anil à direita, borda de luz e grão. Barras de cima e de baixo levam borda de luz, brilho suave e grão. Na folha de Unidades, a unidade atual fica em dourado.
- Lição e quiz (.focus): a mesma luz do app, mais contida, com grão leve (--grain2) para não atrapalhar a leitura. Cor da matéria (--g1) só no ícone de abertura e no cartão do essencial. Alternativas com borda de luz; escolhida, certa e errada ganham um brilho da cor do estado (com deslocamento, não halo). Rodapé de acerto/erro acende pela esquerda. Tela final: luz da paisagem atrás do anel.
- Cartões escuros: sem borda; a linha de luz (fio no alto + contorno de 1 px) fica numa camada ::after por cima da foto, para ser um fio único e nítido. A foto (.ph::before) acompanha o arredondado. Sombra em preto-azulado. O carrossel (.track) tem 36 px embaixo para a sombra não ser cortada (compensado com margem negativa).
- Resposta do quiz: o acerto é um momento curto (menos de 0,7 s) e nunca segura a pessoa. No acerto, luz dourada percorre a borda da certa e ela floresce em verde-dourado a partir da letra. No erro, a certa só fica marcada em verde, sem brilho, e a errada pulsa em vermelho. Rodapé com mola. A sequência de acertos vira luz ambiente dourada no topo da tela; o selo "N seguidas" é dourado e, no celular, fica embaixo do elogio para o botão Continuar não ser espremido. A letra da alternativa certa ou errada fica em azul-noite (`--onState`) sobre o verde ou o vermelho. O enunciado vem em parágrafos, com respiro entre eles. Matéria e tema ficam numa linha no computador e em duas no celular, sem ponto solto no fim da linha.
- Explicação da questão: texto cortado na fonte termina na última frase inteira (`whole`, aplicado ao carregar as questões em `tidyQ`); a lei vem num bloco com fio e fundo leve, com o rótulo "Base legal"; sem lei, uma linha diz "Base legal desta questão em revisão", **a não ser que a explicação já cite artigo, lei, súmula ou código** (`CITES_LAW`). Alternativa marcada sem comentário próprio diz isso, em vez de ficar muda. Depois de Verificar, o foco vai para Continuar, que aponta para o veredito (`aria-describedby`); ao avançar, o foco vai para o enunciado.
- Revisão em blocos de 15 questões e 15 cartões (`REV_EACH`). O Hoje mostra "Itens 15 de 44"; depois da revisão do dia, uma linha discreta oferece "Revisar mais 15", e a tela final da revisão também.
- Boas-vindas numa folha só: a meta do dia (`goalOpts`), com "Agora não". Não há escolha entre começar do zero e pular (decisão do dono, 12/12): a trilha começa em Ética, e quem quer uma matéria específica vai a Matérias, no Explorar. Fechar a folha de qualquer jeito conta como visto: ela não volta a cada abertura.
- Dossiê por dentro: fundo com grão; pista fechada = envelope lacrado (aba em V e lacre dourado com o ícone de pasta); pista aberta e "Decisão real" em creme com textura de papel. A pista revelada se torna um artigo com link para a fonte. A escolha marcada ganha fundo azul.
- Simulados: cartões escuros como os de Provas anteriores, com o número de questões em serifa grande e a última tentativa no selo. Resultado: placar grande em serifa, a frase diz quanto falta para a meta (ou que ela foi atingida) e uma barra com a marca da meta. Grade de questões com números centrados, alvos de 40 px ou mais e legenda.
- Superfícies do navegador: seleção de texto em dourado translúcido, cursor de digitação dourado, barras de rolagem finas no tom da tinta (só com mouse).
- Números de painel: no Hoje o valor fica alinhado embaixo mesmo quando o rótulo quebra; metas usam a mesma palavra em todo lugar ("meta"). Meta passada lê "13 etapas · meta de 8".
- Previsão de nota: abre com a nota mais provável em destaque ("40 de 80 · mais provável"). A faixa vem logo abaixo, em texto ("Faixa provável: de 25 a 57 acertos"), com a confiança: baixa até 150 respostas, média até 500, boa depois, dizendo quantas respostas faltam para a faixa estreitar.
- Progresso (o painel): ao chegar na aba, ele acorda uma vez, em cerca de 1 s. A faixa da previsão se abre a partir da nota mais provável, que é o ponto mais claro da faixa, e os números contam até o valor. Se algo mudou desde a última visita (guardada no aparelho), tudo parte do valor antigo, e um selo em mono diz "+2 desde a última visita" (em dourado se subiu, apagado se desceu). Não anima de novo quando a mesma página é redesenhada; com movimento reduzido, tudo já aparece pronto.
- Plenário da prova: o mapa da prova virou um plenário em semicírculo, com 80 cadeiras em 5 fileiras e a linha dos 40 ao centro, logo abaixo da previsão. As cadeiras que já tendem a ser suas (pior cenário, matérias com 3 ou mais respostas) acendem em dourado, uma a uma, a partir da esquerda. Ao cruzar o centro, você passa. Tocar, passar o mouse ou usar as setas mostra a matéria de cada cadeira. O cartão é escuro, com uma luz de palco que esquenta conforme as cadeiras acendem. No computador, a previsão e o plenário ficam lado a lado, e o ritmo e a carreira, embaixo.
- Top 10 (Explorar): número da posição "01"–"10" em Newsreader 118–136 px, sangrando pela borda direita e se dissolvendo para baixo (ouro de 1 a 3, prata de 4 a 10).
- Cartões escuros (Matérias, Top 10, Mais temas, Provas anteriores, Dossiês, faixas de unidade da trilha e a capa da página de cada matéria) usam um só fundo, "luz difusa com grão": azul-noite, a cor da matéria acendendo embaixo à esquerda (--aura), uma segunda luz em cima à direita (--aura2: azul; ouro em Provas e Dossiês), brilho dourado no pódio do Top 10 (--aura3) e grão de filme (--grain). A foto do cartão (.ph) continua por cima, apagada em cinza. Só o Top 10 fica sem foto. Cartão novo desse tipo entra na mesma regra.
- Etapa atual na trilha: aro fino e redondo na cor da matéria, com uma luz dourada que dá a volta nele a cada 4,8 s (`.halo`, só rotação). Nada de animar contorno ou distância (`outline-offset`): anda aos pulos.

## Regras únicas (consistência visual, 12/12)
- **Cantos:** 14 px em botões, campos e selos; 20 px em cartões e painéis; 28 px em folhas.
- **Títulos, sempre em Newsreader 500:** página (h1) 36 px no celular; seção 26 px (`.lanehead h2`); painel 21 px (folhas, painéis do Progresso, "Meta de hoje", Material de apoio, explicação do quiz). Na página Hoje o título vem antes da data.
- **Rótulo pequeno:** um só, 12,5 px, peso 500, `--ink3` (`.label`, `.eyebrow`), sempre **antes** do que ele nomeia.
- **Trilha:** bolinha fosca azul-noite; feita e atual com aro fino na cor da matéria; selo dourado de feita; selo claro com ícone azul-noite para reforçar; linha da matéria a 60%. A etiqueta "Começar" é creme. A montanha 3D segue a mesma regra (pontos feitos em dourado, reforçar em dourado escuro).
- **Dossiê:** um selo só (`caseChip`): pasta dourada + "Dossiê" + estado + três pistas, fundo azul-noite com contorno fino, canto 14, 44 px de altura. Usado na faixa da unidade, na página da matéria, na montanha e na folha da unidade bloqueada (ali sem toque). Na barra da trilha mostra só pasta + "Dossiê" (até 360 px, só a pasta). Desfoque só quando está sobre imagem. Os cartões do Arquivo de dossiês (Explorar) continuam cartões.
- **Formulário (tela Questões):** escolha de uma lista abre uma folha igual à de Unidades, a partir de uma linha com o rótulo e o valor em serifa; liga/desliga é interruptor numa linha (vale na hora: a contagem muda junto); quantidade no segmento 10 · 20 · 50. Botão desligado sempre com o motivo e a saída logo abaixo (`aria-describedby`).
- **Listas:** matérias sempre com a sigla (`.study-list`: Flashcards, Discursivas, Progresso); material de estudo numerado em serifa (Consulta rápida, Material de apoio da matéria, Unidades). O mesmo material tem o mesmo nome em todo lugar ("Prazos e números").
- **Páginas internas** (Questões, Simulados, Flashcards, Discursivas, matéria, "Ver todos"): "‹ origem" + título da página, sem a busca do Explorar.
- **Estados:** carregando = linhas no formato do texto que vai chegar (`.skel`); o giro (`.spin`) só dentro de botão. Erro = o que houve + "Tentar de novo" (o app instalado no iPhone não tem botão de recarregar).
- **Foco do teclado e do leitor de tela:** redesenhar a página mantém o foco no controle usado; a folha, ao fechar, devolve o foco ao botão que a abriu. Botão desligado diz por quê logo abaixo.
- **Painéis no celular:** o fim do Hoje ("Meta de hoje", revisão) fica num painel (`.today-panel`); "Meta e armazenamento" no Progresso não tem cartão dentro de cartão.
- Macetes, Pegadinhas e Prazos: cartões escuros com título em serifa, como os outros carrosséis.

## Acabamento (polimento, 12/12)
- **Números:** de 1.000 para cima, com ponto de milhar (`milhar`). Faixas de números (Progresso, fim de sessão, Hoje) mantêm os valores na mesma linha mesmo quando um rótulo quebra; notas como "meta 50%" ficam embaixo.
- **Número sempre com nome:** coluna de porcentagens ganha cabeçalho (folha da unidade bloqueada: "Temas · Chance de cair"); selo de resultado diz o que é ("Última: 12/50" no simulado; nas provas anteriores, o rótulo do cartão vira "Sua melhor nota" ao lado do selo), sem depender de dica ao passar o mouse.
- **Palavra longa não passa da borda:** no celular, o cartão de Matérias tem a largura do Top 10 (172 px) e título em 22 px ("Administrativo" cabe inteiro); o numeral de cada prova se ajusta à largura do cartão (`romanW`; os curtos seguem em 56 px); a 320 px, o título da discursiva e o da abertura da lição descem para 30 px.
- **Botões lado a lado no celular** cabem com folga; quando o texto não cabe, empilham (página da matéria: colunas de no mínimo 140 px, secundários em 15 px).
- **Anterior / Próxima** é o rodapé do cartão, separado da ação principal por uma linha; sozinho, ocupa a largura no celular.
- **Confirmação de saída** diz de onde se sai (lição, revisão, treino, cartões, teste, simulado). Vermelho só quando algo se perde: simulado sem entregar e teste para pular.
- **Cabeçalho da questão no celular:** matéria, tema e, numa linha própria, exame e número.
- **Computador:** a revisão do dia ("N itens ainda esperam · Revisar mais 15") fica dentro de "Meta de hoje", no painel do dia.
- **Texto que depende do conteúdo diz o que existe:** a abertura da lição monta a frase com os passos daquela lição (leitura, macete ou pegadinha, questões, cartões); a carreira não promete um degrau que os dossiês publicados ainda não alcançam.
- **Folhas** têm nome para o leitor de tela: o próprio título (`aria-labelledby`).
- **Novidade do dossiê** (ponto dourado na aba Trilha) só acende depois da primeira etapa feita.

## Não fazer
- Grades 2×2 de ícones com seta (a meta diária em 4 blocos é outra coisa: número grande, sem ícone, pedido do dono), cartões no estilo streaming com numerais gigantes e fotos de banco de imagens em primeiro plano.
- Brilho azul e efeito mola como enfeite.
- Cartão dentro de cartão; barra colorida num lado só de uma caixa; glifo (▶, ✓) no lugar de ícone desenhado.
- Peças cruas do navegador (lista suspensa, caixinha de marcar) sem o acabamento do app.
- Siglas sem tradução: o resumo da lição, as explicações, os cartões e as anotações expandem a sigla na primeira vez (`GLOSS`, função `gloss`); sigla nova no conteúdo entra no mapa.
