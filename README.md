# Desafio 2 — Análise de Vendas de Smartphones (Programa Trilhas)

Análise exploratória e teste de hipótese com a base `dados/Vendas Finais.xlsx` (vendas de smartphones em 2020).

## Integrantes
- Raedson dos Santos Nascimento
- *(adicionar os demais, se houver)*

## Base
Planilha com 3 abas: **Vendas** (3.000 linhas), **Vendedores** (125) e **Produtos** (120). Está na pasta `dados/`, sem alterações. No notebook, juntamos as três abas e criamos `Valor_Total = Quantidade × Preço` e `Mes`.

## Perguntas
1. O faturamento muda de mês para mês?
2. Quais estados mais faturam?
3. O valor de uma venda de iOS é diferente do de uma venda Android? *(teste de hipótese)*

## Principais conclusões
- **P1:** o faturamento mensal fica em torno de R$ 4,4 milhões, sem padrão claro no ano.
- **P2:** SP concentra cerca de 31% do faturamento (R$ 16,6 milhões).
- **P3 (Mann-Whitney U):** H0 = não há diferença no valor por venda entre Android e iOS. Com U = 896.185 e **valor-p ≈ 0,000014** (< 0,05), rejeitamos H0: as vendas de iOS têm valor maior (mediana R$ 11.903 × R$ 9.520). A diferença vem do preço dos aparelhos, e não da quantidade comprada.

## Limitações
Só um ano de dados, sem custo/lucro, e iOS na base é só Apple (Android reúne Samsung, Lenovo e ASUS).

## Divisão do trabalho
*(Preencham aqui quem fez cada parte: limpeza dos dados, gráficos, teste de hipótese, README.)*

## Como rodar
Abra `Desafio_2_Vendas.ipynb` (VS Code ou Google Colab, enviando a pasta `dados/`) e use "Reiniciar e executar tudo". Bibliotecas: pandas, matplotlib, seaborn, scipy, openpyxl.
