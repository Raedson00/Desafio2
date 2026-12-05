# Desafio 2 — Análise de Vendas de Smartphones (Programa Trilhas)

Análise exploratória e teste de hipótese com a base `dados/Vendas Finais.xlsx` (vendas de smartphones em 2020).

## Integrante
- Raedson dos Santos Nascimento

## Base
Planilha com 3 abas: **Vendas** (3.000 linhas), **Vendedores** (125) e **Produtos** (120). Ela está na pasta `dados/`, sem nenhuma alteração. No notebook, as três abas são juntadas em uma tabela só, e são criadas as colunas `Valor_Total` (Quantidade × Preço) e `Mes`.

## Perguntas
1. O faturamento muda de mês para mês?
2. Quais estados mais faturam?
3. O valor de uma venda de iPhone (iOS) é diferente do valor de uma venda Android? *(teste de hipótese)*

## Principais conclusões
- **P1:** o faturamento mensal fica em torno de R$ 4,4 milhões, sem um padrão claro de crescimento ou queda no ano. Fevereiro e abril foram os mais baixos (cerca de R$ 3,8 milhões) e outubro o mais alto (quase R$ 5 milhões).
- **P2:** São Paulo concentra cerca de 31% do faturamento (R$ 16,6 milhões), bem na frente de MG e RJ (cerca de R$ 5 milhões cada).
- **P3 (teste de Mann-Whitney U):** H0 = o valor total por venda é igual no Android e no iOS. Com U = 896.185 e **valor-p ≈ 0,000014** (< 0,05), rejeitamos H0: as vendas de iOS têm valor maior (mediana de R$ 11.903 contra R$ 9.520 no Android). A diferença vem do preço dos aparelhos (mediana de R$ 2.365 no iOS contra R$ 1.534 no Android), e não da quantidade comprada por venda, que é quase igual nos dois.
- **Resultado inesperado:** o Android vende mais que o dobro de aparelhos (2.014 contra 986 vendas), mas o valor mediano por venda é menor que o do iOS.

## Como o trabalho foi feito
Trabalho individual. Raedson fez a junção e a conferência dos dados, as perguntas, os gráficos, o teste de hipótese e o README.

## Como rodar
Abra o `Desafio_2_Vendas.ipynb` (no VS Code ou no Google Colab, enviando também a pasta `dados/`) e use "Reiniciar e executar tudo". Bibliotecas usadas: pandas, matplotlib, seaborn, scipy e openpyxl.

## Estrutura do repositório
```
├── dados/
│   └── Vendas Finais.xlsx
├── Desafio_2_Vendas.ipynb
└── README.md
```
