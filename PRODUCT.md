# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Pessoas que estudam para a 1ª fase do Exame da OAB, sem uma única rotina fixa:
- Bacharéis e formandos que estudam por conta própria.
- Quem faz cursinho e usa o Magna como complemento.
- Quem reprovou antes e volta a estudar com foco.
- Leigos que entram por curiosidade.

O uso principal é no celular, em sessões curtas, muitas vezes pelo atalho na tela inicial do iPhone.

## Product Purpose

Levar o aluno da primeira matéria até a prova por uma trilha guiada: lições, revisões, simulados e flashcards ordenados pelo peso de cada matéria e pela chance de cair. Sucesso é o aluno estudar todo dia, chegar ao fim da trilha (o cume da Carta Magna) antes do exame e acertar mais questões.

## Positioning

- **Trilha guiada:** a ordem de estudo vem pronta, pelo peso da matéria e pela chance de cair, desenhada como a subida de uma montanha até a Carta Magna.
- **Casos reais (Dossiês, em planejamento):** 20 decisões reais de tribunais, abertas em cenas ao longo da trilha, como prêmio pelo estudo.

## Operating Context

- Exame da OAB, 1ª fase, banca FGV. Próximo exame na mira: 48º, em 10/01/2027; o público também olha para 2027.
- Banco com 1.022 questões de 13 exames (XXXIII a XLVII), com gabarito, explicação e base legal.
- Publicado no GitHub Pages (epistacio.github.io/magna), sem conta e sem servidor; o progresso fica no aparelho.

## Capabilities and Constraints

- App estático num único index.html, sem build; dados em questoes.json e conteudo.json.
- Abas: Hoje, Trilha, Explorar, Praticar, Progresso. Trilha com 20 unidades e 135 etapas, com ou sem cenário 3D (three.js via CDN).
- XP, chama de dias seguidos, meta diária e sons opcionais.
- Sem service worker: não funciona offline hoje.
- Em aberto: lançamento dos Dossiês (plano aprovado, em espera).

## Brand Commitments

- Nome: Magna. Imagem da montanha e da Carta Magna no cume.
- Assets existentes: img/relevo-magna.webp, capas por matéria em img/, ícones em icons/, modelo 3D em models/.

## Evidence on Hand

- Questões reais da FGV com gabarito oficial; parte das explicações escrita com IA e revisada por amostragem.
- Roteiros dos 20 casos reais com fontes oficiais (passagem/casos-magna.json).
- Não há depoimentos, números de usuários ou aprovações para citar. Não inventar.

## Product Principles

1. Celular primeiro: tudo precisa funcionar bem numa tela de iPhone, com uma mão.
2. Fatos com fonte: nada de direito inventado; toda explicação aponta a base legal ou a decisão.
3. O estudo vem primeiro: recompensas e jogos puxam para a trilha, nunca competem com ela.
4. Linguagem clara o bastante para quem nunca estudou direito.

## Accessibility & Inclusion

Respeitar "Reduzir movimento" e o som desligado; alvos de toque de 44 px; contraste AA. Sem padrão formal definido além disso.
