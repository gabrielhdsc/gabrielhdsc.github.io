# DESIGN.md — portfólio gabrielhdsc.github.io

## 1. Verdade do produto
- Quem usa: recrutadores e gestores técnicos de dados, em geral no desktop, decidindo em poucos segundos se chamam para entrevista.
- O que a página faz: mostra que Gabriel é engenheiro de dados (Databricks, Azure, dbt, Airflow) e deixa o trabalho falar.
- Sucesso é: em 3 segundos dá pra saber quem é e com o que trabalha; em 1 minuto dá pra abrir um repositório ou o LinkedIn.
- Material: a ideia do trabalho dele em forma de fluxo (dados entrando num sistema grande e saindo para um painel), sem nomes de ferramentas. Prints de projeto foram testados e recusados pelo dono do site.
- Restrições: tom sóbrio (seriedade média); Contato só com LinkedIn; sem botão do GitHub na navegação; sem cards de números; métricas do trabalho atual só em porcentagem (página pública).

## 2. Leitura e intenção
Lendo isto como: portfólio pessoal de engenheiro de dados para recrutadores e gestores técnicos, uma página de mostrar com linguagem documental e técnica, em HTML/CSS estático no GitHub Pages.

| Página | Intenção | Variação | Movimento | Densidade |
|---|---|---|---|---|
| index.html | mostrar | média | médio | baixa |

## 3. Direção visual e proibições
- Assinatura: fluxo em SVG abaixo do nome. Pontos de várias cores (dado bruto e diverso) entram por linhas curvas num bloco escuro com uma grade de nós que acendem em sequência (o sistema processando) e saem verdes (dado limpo) para um painel com barras e linha de tendência que se atualizam. Sem rótulos. A arquitetura Medallion aparece só nos projetos.
- Projetos em lista que abre ao clicar (`<details>`): pouco texto à vista, detalhe sob demanda.
- Alinhamento à esquerda, divisões assimétricas (7/5 no hero, 4/8 no Sobre).
- Sem imagens (o dono do site preferiu assim).
- Proibido: listra colorida em card, pílulas, rótulo em caixa alta acima de título, chip com bolinha, gradiente, animação de entrada, número decorativo de seção.

## 4. Cor
```design-tokens
fonts: Bricolage Grotesque (nome e títulos), IBM Plex Sans
colors: #F2F4F1, #15211B, #46564E, #C9D2CC, #1F5C4A, #C2932A, #8A959D, #9A5A2D
radii: 4px
```
- `--cor-fundo #F2F4F1`: papel cinza-esverdeado.
- `--cor-texto #15211B`: tinta verde-escura.
- `--cor-suave #46564E`: texto secundário (contraste AA sobre o fundo).
- `--cor-borda #C9D2CC`: fios entre seções e itens.
- `--cor-acento #1F5C4A`: links, botão principal, pontos de dado e destaque da etapa ativa.
- `--gold #C2932A`, `--silver #8A959D`, `--bronze #9A5A2D`: pontos de dado bruto no fluxo, linha de tendência do painel e marca de camada dos projetos.

## 5. Tipografia
- Nome: Bricolage Grotesque 800 (mesma família dos títulos), opsz 96, clamp(54px, 8.2vw, 108px), entrelinha 0.92, tracking -0.035em. Sem o nome no topo da página: ele aparece só no hero.
- Títulos: Bricolage Grotesque 700 (h2 30–39px, h3 21–31px).
- Texto: IBM Plex Sans 400/600, 17px (16px no mobile), entrelinha 1.6, medida 64ch.

## 6. Espaço e grade
- Largura 1120px, padding lateral 32px (20px no mobile).
- Seções separadas por fio de 1px; espaçamentos da escala de 4px (48, 56, 64, 72, 96).

## 7. Componentes
- Um botão principal por tela, retângulo com raio 4px. Ações secundárias são links de texto.
- Ferramentas e stacks como texto simples, nunca etiquetas.

## 8. Movimento
- Uma entrada orquestrada no carregamento: topo em ordem de leitura (fade + 14px), linhas se desenhando, sistema e painel surgindo em sequência.
- Movimento contínuo só no fluxo do topo (SMIL): pontos entrando (3,2 a 4,6s) e saindo (1,8s), nós acendendo, barras e linha do painel mudando (6s).
- Abrir um projeto: o detalhe entra com fade e 6px.
- `prefers-reduced-motion`: sem entradas, sem pontos, diagrama parado.

## 9. Imagem e conteúdo
- Sem imagens. Se um dia entrarem, só material real de projeto, com legenda.
- Copy direta, em primeira pessoa, sem números inventados.

## 11. Registro de decisões
### 2026-12-14 — Redesign com a skill ui-humanizer
- Contexto: a versão anterior não tinha imagem, usava cards com listra colorida e pílulas.
- Decisão: imagens reais do projeto Adventure Works no hero e na galeria; stacks em texto; um raio só (4px).
- Porquê: falta de imagem e listra lateral são sinais fortes de página gerada por IA.
- Não faça: voltar a usar o diagrama abstrato de camadas Medallion no hero.

### 2026-12-14 — Sem imagens, página mais viva
- Contexto: o dono do site não gostou dos prints de projeto e achou a página textual demais.
- Decisão: tirar as imagens; o diagrama animado do caminho do dado vira a assinatura; projetos em lista que abre ao clicar; Sobre em duas frases.
- Porquê: dá vida com um único movimento que explica o trabalho dele, em vez de animação genérica em toda seção.
- Não faça: animar entrada de cada seção ao rolar; voltar com os prints sem ele pedir.

### 2026-12-14 — Fluxo abstrato no lugar do diagrama de etapas
- Contexto: o dono do site gostou da animação, mas a arquitetura Medallion já aparece nos projetos.
- Decisão: fluxo sem nomes (dados entram num sistema grande e saem para um painel); nome em Big Shoulders Display; nome removido do topo.
- Não faça: voltar a pôr rótulos de ferramentas ou etapas no fluxo.

### 2026-12-14 — Nome na mesma família da página
- Contexto: Archivo larga e Big Shoulders condensada destoavam do resto do texto, na opinião do dono do site.
- Decisão: o nome usa Bricolage Grotesque 800, a mesma família dos títulos.
- Não faça: trocar o nome para uma fonte de outra família sem ele pedir.
