---
title: 'Ames Housing — Pipeline de Dados, SQL e Machine Learning'
summary: 'Projeto ponta a ponta de engenharia de dados, análise SQL, Machine Learning e Business Intelligence aplicado à predição de preços de imóveis.'
tags:
  - 'Ciência de Dados'
  - 'Machine Learning'
  - 'Backend'
  - 'Business Intelligence'

tech_stack:
  - 'Python'
  - 'Pandas'
  - 'NumPy'
  - 'Scikit-learn'
  - 'Optuna'
  - 'PostgreSQL'
  - 'SQLAlchemy'
  - 'Streamlit'
  - 'Plotly'
  - 'Power BI'
  - 'DAX'
  - 'Pytest'
  - 'GitHub Actions'

links:
  - type: github
    url: 'https://github.com/RuanAndrew/ames-housing-ml-pipeline'
    label: 'Código no GitHub'

status: 'Concluído'
featured: true
weight: 10
---

## Visão geral

Projeto de Ciência de Dados desenvolvido com o Ames Housing Dataset, integrando engenharia de dados, modelagem relacional, análise SQL, Machine Learning e Business Intelligence.

A solução contempla ingestão e processamento de dados, armazenamento em PostgreSQL, consultas analíticas, experimentação com modelos de regressão e uma aplicação interativa para exploração dos resultados.

## Dados utilizados

- 2.930 registros válidos.
- 2.344 registros para treinamento.
- 586 registros para teste (*holdout*).
- 81 atributos utilizados pelo modelo: 38 numéricos e 43 categóricos.
- Variável-alvo: `SalePrice`.

## Engenharia de dados e SQL

- Implementação de CLI de ETL em Python, com suporte a KaggleHub e CSV local.
- Inserção em lotes de 1.000 registros e controle transacional com SQLAlchemy e Psycopg.
- Modelagem relacional normalizada em cinco tabelas PostgreSQL.
- Criação de cinco índices estratégicos e sete Views analíticas.
- Implementação de consultas com `JOIN`, CTEs, subconsultas, agregações e funções de janela.
- Análise de planos de execução com `EXPLAIN (ANALYZE, BUFFERS)`.
- Verificação de integridade referencial em 2.930 registros e 28 bairros, sem referências órfãs nas relações verificadas.
- Criação de camada analítica em modelo estrela para integração com Power BI.

## Machine Learning

- Análise exploratória e preparação dos dados.
- Tratamento de valores ausentes e engenharia de atributos.
- Construção de pipelines com Scikit-learn e `ColumnTransformer`.
- Prevenção de *data leakage* por meio do isolamento das transformações nos pipelines.
- Comparação entre Dummy Regressor, KNN, Random Forest e Gradient Boosting.
- Otimização de hiperparâmetros com Optuna, utilizando 50 tentativas por modelo e validação cruzada de cinco folds.
- Avaliação independente com RMSE, MAE e R².
- Análise de interpretabilidade com Permutation Importance.

## Resultados experimentais

**Modelo selecionado:** Gradient Boosting otimizado.

Configuração:
- `learning_rate=0.05`
- `n_estimators=356`
- `max_depth=4`
- `subsample=0.80`

Resultados no conjunto de teste:

| Métrica | Gradient Boosting | Dummy Regressor |
|---|---:|---:|
| RMSE | 23.847,96 | 94.322,62 |
| MAE | 13.944,59 | 63.838,10 |
| R² | 0,9291 | -0,1097 |

- Redução de 74,7% no RMSE em relação ao baseline.
- Redução de 78,2% no MAE em relação ao baseline.
- RMSE médio de 23.847,31 na validação cruzada de cinco folds (superando Random Forest otimizado com 25.565,39 e KNN otimizado com 31.000,63).

## Aplicação e Business Intelligence

Desenvolvimento de dashboard multipáginas em Streamlit para exploração do mercado imobiliário, simulação de preços e auditoria do desempenho dos modelos.

A camada de Business Intelligence utiliza PostgreSQL, Views analíticas, modelo estrela, Power BI, DAX e Power Query.

Visualizações interativas implementadas com Plotly e recursos analíticos com Matplotlib.

## Testes e reprodutibilidade

- Testes automatizados com Pytest.
- Integração contínua com GitHub Actions.
- Serialização de pipelines e artefatos experimentais com Joblib.
- Organização de métricas, metadados, previsões e resultados para reprodução dos experimentos.

**Repositório:** [github.com/RuanAndrew/ames-housing-ml-pipeline](https://github.com/RuanAndrew/ames-housing-ml-pipeline)
