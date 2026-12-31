# A visualização na literatura de comunicações de emergência e redes mesh

Figura em D3 feita para a Atividade Formativa 2 (percurso A) do módulo VIS (Tópicos de Visualização de Informação) do Doutoramento em Ciência e Tecnologia Web (UAb/UTAD), 2026.

**Pergunta:** com que frequência aparece a visualização na literatura sobre comunicações de emergência e redes mesh? E para que é usada?

## O que a figura mostra

Cada ponto é um artigo que usa visualização, colocado no ano de publicação e no papel que ela desempenha. Dos 24 artigos que visualizam o estado da rede, só 1 fala de emergência no título ou no resumo. Esse artigo, de 2011, descreve um sistema de satélite e 3G e não uma rede mesh.

## Pedidos ao OpenAlex

Filtro `title_and_abstract.search`, com `publication_year:2005-2025`. Pedidos feitos sem chave a 28 e 30 de dezembro de 2026.

- Emergência: `("emergency communication" OR "emergency communications" OR "disaster communication" OR "disaster communications")`: 4478 artigos, 54 com visualização
- Redes mesh: `("mesh network" OR "mesh networks" OR "mesh networking")`: 19 809 artigos, 140 com visualização
- Com visualização: acrescentar `AND (visualization OR visualisation OR visualizing OR dashboard OR dashboards)`

Repetidos com chave a 31 de dezembro de 2026, os pedidos devolveram 4481 e 54 artigos (emergência) e 19 814 e 140 (redes mesh). A figura usa os totais de 28 de dezembro.

## Classificação

Os 192 artigos distintos foram classificados a partir do título e do resumo, com apoio de IA generativa. Ficaram 136. Os outros 56 só mencionam a palavra, são de outros temas ou não têm resumo que permita classificar.

A coluna `fala_de_emergencia` indica se o título ou o resumo usa termos de emergência, catástrofe ou socorro. Alguns registos são versões do mesmo trabalho e contam em separado.

## Ficheiros

- `index.html`: a figura (D3 v7, carregado do jsDelivr)
- `artigos.csv`: os 192 artigos e a sua classificação
- `figura_forum.png`: imagem da figura para o fórum
- `previsualizacao.png`: imagem da página completa

Dados do OpenAlex com licença CC0. Autor: Armando Correia
