# Magna — contexto para o Claude Code

App de estudo para a **1ª fase da OAB** (48º Exame, prova em 10/01/2027). Dono: Epistacio. Público: quem estuda pelo celular, no dia a dia. Converse com o dono **em português**, direto e sem jargão; ele julga pelo que vê no iPhone (manda prints) e quer acabamento de produto real, não "cara de app genérico".

Publicado em **https://epistacio.github.io/magna/** (GitHub Pages a partir da `main`). O dono usa o GitHub só para o Pages e pediu que mudanças vão direto para a `main` quando prontas ("só lance no github"). A branch `redesign-v3` acompanha a `main`.

## Arquitetura
- **Sem build.** Tudo em `index.html` (~400 KB: CSS + JS num arquivo só, sem `<html>`/doctype — não adicionar doctype, o layout conta com isso).
- Dados: `questoes.json` (1.022 questões reais FGV, Exames XXXIII–XLVII; campos `d` matéria, `tp` tema, `ex`, `a[]`, `c` certa, `w{letra:comentário}`, `why`, `law`), `conteudo.json`, `casos.json` (Dossiês).
- Fontes locais em `fonts/` (Newsreader = títulos e números grandes; Geist = interface; Geist Mono = rótulos/datas). Sem Google Fonts.
- `models/` e `img/`: montanha 3D (three.js) e imagens.
- Estado em `localStorage['oab48']` (objeto `S`: `ans`, `srs`, `xp`, `done{nodeId:{a,d}}`, `day`, `goal`, `seen`, `tv`, `cases`…). Sincroniza com a conta quando `Sync.ref` existe.
- Navegação por hash: `#hoje #trilha #explorar #praticar #progresso`, `#m-<materia>`, `#praticar/...`, `#trilha/caso/<id>`. `?mtdebug` expõe `window.__app` (S, PATH, UNITS, save…).
- Cliques: um despachante global (`document.addEventListener('click'...)`) trata `data-tab`, `data-node`, `data-goal`, `data-jump` (**reservado ao quiz**: não use `data-jump` em outro lugar), etc., e depois `ACT[data-act]`.
- `render()` = re-render da página atual **preservando** rolagem, `<details>` abertos, carrosséis e a posição do botão tocado (`renderPage()` faz o desenho de fato). Troca de página (`pageKey`) começa do topo; abas lembram a rolagem.
- Trilha: `PATH` (135 etapas), `UNITS` (20 matérias). **Celular (`isPhone()`, inclusive deitado) = só lista**, a montanha nem carrega (pesada). **Computador abre na montanha** (`S.tv` vazio = montanha; a Lista fica lembrada). No computador a montanha ocupa exatamente a altura que sobra (`mtFit`, `--mth`): a página não rola. Fallback para a lista se o 3D falhar.
- Dossiê na trilha: botão na barra fixa da lista (`stickCaseHTML`, troca junto com a unidade) e sempre no canto da montanha (mesmo "Em breve").
- Saltos de tela: fechar algo perto do fim da página encolhe a página e o navegador puxa o conteúdo. `tailHold`/`tailFit` põem um espaço (`.tailpad`) no fim que some conforme a pessoa rola para cima. Use isso em qualquer coisa nova que recolha conteúdo.
- Dossiês (20 casos reais; só `etica-01` publicado, demais "Em breve"): para publicar, copiar o caso para `casos.json.cases`, conferir na fonte, preencher `reviewedAt` e marcar `published:true`. Texto do piloto ainda aguarda revisão do dono.

## Decisões de design (aprovadas)
- Direção v3 em `DESIGN.md`/`PRODUCT.md`: cartões navy, serifa editorial, dourado só como destaque, mono para rótulos. Celular primeiro; fatos com fonte.
- Top 10 temas e Provas anteriores: **manter a estrutura em carrossel** (o dono pediu explicitamente), só melhorar o visual. Top 10 (pedido do dono, 11/12): posição como "01" em serifa grande, sangrando pela borda direita do cartão e se dissolvendo para baixo (ouro no pódio, prata nos demais), sobre fundo de luz difusa com grão. Esse fundo vale para todos os cartões escuros (Matérias, Provas, Dossiês, faixas da trilha), também a pedido do dono, e **as fotos dos cartões ficam** (o dono pediu para não tirar), **exceto no Top 10, que fica sem foto**.
- Nível de acabamento (pedido do dono, 11/12): luz difusa, grão fino e borda de luz como nos cartões do Explorar; o fundo do app é luz ambiente em camadas (referência: telas de apps de IA), na cor da paisagem da montanha. Levar esse nível a toda tela nova.
- Botão principal = o creme do Dossiê ("Voltar à trilha") em todo o app; azul só em link (pedido do dono em 11/12).
- Discursivas ficam, explicadas como treino para a 2ª fase; a carreira dos dossiês também fica, com uma linha de explicação.
- Metas: Leve 2 · Regular 4 · Firme 6 · Intenso 8 etapas/dia (constante `GOALS`, usada no primeiro acesso e no Progresso).
- Computador ≥1100px: menu lateral + painel à direita (Hoje, Trilha, Praticar).
- Fluidez: folhas saem deslizando e fecham puxando; seções `<details>` animam; quiz sobe/desce; páginas internas entram pela direita e voltam pela esquerda (também arrastando da borda). Sempre respeitar `prefers-reduced-motion`.

## iPhone instalado (PWA) — histórico importante
- Problema: vão vazio sob a pílula de abas e sob o botão Verificar. Causa: app instalado com `apple-mobile-web-app-status-bar-style=black-translucent` — nesse modo o iOS calcula a viewport uma barra de status mais curta (WebKit bug 237961). Tentativas de esticar com 100vh/absolute cortaram o rodapé e foram removidas.
- Estado atual: meta `status-bar-style` = `black` (sólida) + `viewport-fit=cover`; pílula com margem `max(8px, calc(env(safe-area-inset-bottom) - 14px))`; rodapé do quiz `padding-bottom: max(12px, calc(env(safe-area-inset-bottom) - 10px))`; alturas de tela cheia em `100dvh`.
- **A mudança da meta só vale numa instalação nova.** O ícone atual do dono não tem "−" na edição da tela (provável atalho instalado por perfil de configuração); orientação dada: ver Ajustes → Geral → VPN e Gerenciamento de Dispositivo, ou instalar uma cópia nova pelo Safari. Ainda não confirmado no aparelho.

## Como testar
- Servir: `python3 -m http.server 8000` e abrir `http://localhost:8000` (o `?mtdebug` ajuda a montar estado).
- Usar Playwright/Chrome em 320, 375/390, 768 e 1440 px, claro e escuro, sem erros de JS. Para iPhone, emular áreas seguras via CDP `Emulation.setSafeAreaInsetsOverride` (top 59, bottom 34).
- Checar: nada vaza na horizontal, nenhum título cortado, tocar não faz a página pular (medir layout-shift e scrollTop antes/depois), folhas/quiz animam e fecham.

## Pendências conhecidas
- Confirmar no iPhone o rodapé após reinstalar.
- Revisar o texto do dossiê de Ética; publicar os outros 19 aos poucos. A Pista 2 ("A prova nos autos") adianta o veredito: há uma proposta de texto aguardando o dono.
- Não feitos: Progresso com variação e 7/30 dias; "Ver todos" com filtros no Explorar; arrastar a câmera do 3D.
- "Algo errado nesta questão?" abre uma issue já preenchida no GitHub do Magna (`reportLink`). Trocar o canal se o dono preferir outro.
- Crítica de 11/12/2026 (48 achados) aplicada; o relatório fica em `.impeccable/critique/`.
