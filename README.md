# Lançamentos de Metal

Página estática com os lançamentos recentes de metal — vídeos embarcados,
separados por mais recentes (esta semana / este mês) e por gênero
(thrash, death, black, doom/sludge, heavy/power, prog, metalcore e outros),
com tema visual thrash metal.

É a cópia pública da página **Lançamentos de Metal** do Muse, que coleta os
lançamentos diariamente em veículos de metal. Esta versão é um **snapshot
datado**: a data da coleta aparece no topo da página e em `releases.json`
(`collected_at`). Para atualizar, basta substituir o `releases.json` por uma
coleta nova (mesmo formato) — o `index.html` não muda.

## Arquivos

- `index.html` — página completa e autossuficiente (CSS e JS inline, sem
  backend; só usa fontes do Google Fonts, capas e players embarcados).
- `releases.json` — os lançamentos coletados: banda, título, gênero, tipo,
  data de lançamento, ID do vídeo, fonte e resumo.
- `README.md` — este arquivo.

## Publicação

Funciona em dois lugares, sem ajuste:

1. **Repositório próprio** no GitHub Pages (raiz do domínio do projeto).
2. **Subpasta de outro site** no GitHub Pages — por exemplo
   `lancamentos-de-metal/` dentro do repositório do Metal Odyssey
   (`playlist-surpresa-metal`), sem substituir a página inicial dele.

Todos os caminhos internos são relativos (`./releases.json`), então a página
não depende da raiz do domínio. Para publicar: copie `index.html` e
`releases.json` para o destino, faça commit e push; no GitHub Pages a página
fica no ar no endereço correspondente.

## Coleta atual

- Data: 22 de dezembro de 2026
- Lançamentos: 29 (15 na semana, 29 no mês)
- Gêneros: doom/sludge 6, thrash 5, prog 4, outros 4, black 3, death 3,
  heavy/power 2, metalcore 2

## Revisão dos vídeos

Todos os vídeos desta coleta foram testados um a um executando embarcados
na página (22 de dezembro de 2026): 29 testados, 29 executando, nenhum
substituído ou removido. O player usa
`referrerpolicy="strict-origin-when-cross-origin"` — sem isso o player
mostrava o Erro 153. A coleta diária da página viva só aceita vídeo cuja
execução embarcada seja verificável, e remove vídeo que passar a bloquear
a incorporação.
