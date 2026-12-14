# DESIGN.md — portfólio gabrielhdsc.github.io

## 1. Verdade do produto
- Quem usa: recrutadores e gestores técnicos de dados, em geral no desktop, decidindo em poucos segundos se chamam para entrevista.
- O que a página faz: mostra que Gabriel é engenheiro de dados (Databricks, Azure, dbt, Airflow) e deixa o trabalho falar.
- Sucesso é: em 3 segundos dá pra saber quem é e com o que trabalha; em 1 minuto dá pra abrir um repositório ou o LinkedIn.
- Material real: o próprio fluxo de trabalho do Gabriel (fontes, ingestão, Bronze, Silver, Gold, Power BI) com as ferramentas reais de cada etapa. Prints de projeto foram testados e recusados pelo dono do site.
- Restrições: tom sóbrio (seriedade média); Contato só com LinkedIn; sem botão do GitHub na navegação; sem cards de números; métricas do trabalho atual só em porcentagem (página pública).

## 2. Leitura e intenção
Lendo isto como: portfólio pessoal de engenheiro de dados para recrutadores e gestores técnicos, uma página de mostrar com linguagem documental e técnica, em HTML/CSS estático no GitHub Pages.

| Página | Intenção | Variação | Movimento | Densidade |
|---|---|---|---|---|
| index.html | mostrar | média | médio | baixa |

## 3. Direção visual e proibições
- Assinatura: diagrama do caminho do dado (SVG), com pontos correndo pelas linhas e legenda que muda ao passar o mouse, focar ou tocar em cada etapa. Versão vertical no mobile.
- Projetos em lista que abre ao clicar (`<details>`): pouco texto à vista, detalhe sob demanda.
- Alinhamento à esquerda, divisões assimétricas (7/5 no hero, 4/8 no Sobre).
- Sem imagens (o dono do site preferiu assim).
- Proibido: listra colorida em card, pílulas, rótulo em caixa alta acima de título, chip com bolinha, gradiente, animação de entrada, número decorativo de seção.

## 4. Cor
```design-tokens
fonts: Archivo (wdth 125, só no nome), Bricolage Grotesque, IBM Plex Sans
colors: #F2F4F1, #15211B, #46564E, #C9D2CC, #1F5C4A, #C2932A, #8A959D, #9A5A2D
radii: 4px
```
- `--cor-fundo #F2F4F1`: papel cinza-esverdeado.
- `--cor-texto #15211B`: tinta verde-escura.
- `--cor-suave #46564E`: texto secundário (contraste AA sobre o fundo).
- `--cor-borda #C9D2CC`: fios entre seções e itens.
- `--cor-acento #1F5C4A`: links, botão principal, pontos de dado e destaque da etapa ativa.
- `--gold #C2932A`, `--silver #8A959D`, `--bronze #9A5A2D`: só nas etapas do diagrama e na marca de camada dos projetos (ligam um ao outro).

## 5. Tipografia
- Nome: Archivo expandida (wdth 125), 800, clamp(44px, 6.2vw, 80px).
- Títulos: Bricolage Grotesque 700 (h2 30–39px, h3 21–31px).
- Texto: IBM Plex Sans 400/600, 17px (16px no mobile), entrelinha 1.6, medida 64ch.

## 6. Espaço e grade
- Largura 1120px, padding lateral 32px (20px no mobile).
- Seções separadas por fio de 1px; espaçamentos da escala de 4px (48, 56, 64, 72, 96).

## 7. Componentes
- Um botão principal por tela, retângulo com raio 4px. Ações secundárias são links de texto.
- Ferramentas e stacks como texto simples, nunca etiquetas.

## 8. Movimento
- Uma entrada orquestrada no carregamento: topo em ordem de leitura (fade + 14px), linhas do diagrama se desenhando, etapas surgindo em sequência.
- Pontos de dado em loop pelas rotas do diagrama (SMIL `animateMotion`, 6,6s): é o único movimento contínuo da página.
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
