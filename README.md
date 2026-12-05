# Desafio 2 — Análise de Vendas (Programa Trilhas)

Análise exploratória de dados e teste de hipótese sobre a base consolidada de vendas (`dados/Vendas Finais.xlsx`), reunindo as abas **Vendas**, **Vendedores** e **Produtos** numa única tabela para análise no Google Colab.

## Integrantes
- Raedson dos Santos Nascimento

## Estrutura do Repositório
- `dados/Vendas Finais.xlsx`: Base original com 3.000 registos e três abas (`Vendas`, `Vendedores` e `Produtos`).
- `Desafio_2_Vendas.ipynb`: Notebook com carregamento e junção das abas, inspeção dos dados, perguntas de negócio, estatística descritiva, gráficos exploratórios e teste de hipótese.
- `README.md`: Documentação do projeto e resumo dos resultados.

## Principais Resultados
- **Preparação e inspeção:** Junção das três abas, criação das colunas `Valor_Total` e `Mes` e verificação de linhas, colunas, tipos de dados, valores nulos e duplicados.
- **Perguntas de negócio:** Levantamento de faturamento por mês e por estado, desempenho por marca (`Empresa`) e armazenamento ($\ge 128\text{ GB}$), além da comparação entre **Android** e **iOS**.
- **Estatística descritiva e gráficos:** Cálculo de tendência central e dispersão (`mean`, `50%`, `std`, `min`, `max`), tabelas de frequência e gráficos de frequência por sistema, frequência por empresa e faturamento mensal.
- **Teste de hipótese (Mann-Whitney U):** Comparação de `Valor_Total` entre **Android** (`2.014` vendas; média `R$ 17.227,03`; mediana `R$ 9.519,57`) e **iOS** (`986` vendas; média `R$ 18.839,96`; mediana `R$ 11.902,74`), com `U = 896185.00` e `valor-p = 0.000014` ($< 0,05$), rejeitando $H_0$ e indicando diferença estatisticamente significativa entre os grupos.

## Reflexão: Python vs. Planilhas
As planilhas são práticas para consultas rápidas e visuais simples, mas o Python facilita repetir análises com segurança, cruzar tabelas, padronizar gráficos e aplicar testes estatísticos formais de forma documentada.
