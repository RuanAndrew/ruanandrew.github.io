---
title: 'BirdCLEF 2024 — Classificação de Espécies de Aves por Áudio'
summary: 'Pipeline de processamento de áudio e experimentação com modelos de Machine Learning para classificação de espécies de aves.'
tags:
  - 'Ciência de Dados'
  - 'Machine Learning'
  - 'Processamento de Áudio'

tech_stack:
  - 'Python'
  - 'NumPy'
  - 'Pandas'
  - 'Matplotlib'
  - 'Scikit-learn'
  - 'PyTorch'
  - 'Jupyter Notebook'
  - 'SVM'
  - 'CNN'

links:
  - type: github
    url: 'https://github.com/RuanAndrew/birdCLEF'
    label: 'Código no GitHub'

status: 'Concluído'
featured: true
weight: 30
---

## Visão geral

Projeto de Ciência de Dados e Machine Learning para classificação automatizada de espécies de aves a partir de gravações de áudio.

O trabalho envolve processamento digital de sinais, preparação de dados acústicos, extração de atributos e experimentação com diferentes abordagens de classificação.

## Processamento dos dados

- Exploração e preparação das gravações de áudio.
- Filtragem de gravações com base em critérios de qualidade.
- Padronização da taxa de amostragem para 32 kHz.
- Segmentação dos áudios em chunks de cinco segundos, com padding para segmentos menores.
- Extração e normalização de Mel Spectrograms.
- Armazenamento de atributos em matrizes NumPy e arquivos particionados (*shards*).

## Modelagem e experimentação

- Implementação de extração de atributos acústicos para classificação com Linear SVM.
- Experimentação com redes neurais convolucionais (CNN).
- Desenvolvimento de pipeline de treinamento com PyTorch.
- Aplicação de técnicas de regularização, balanceamento de classes e aumento de dados.
- Organização dos experimentos e preparação dos dados para avaliação.

## Análise dos experimentos

Construção de visualizações analíticas com Matplotlib, incluindo:

- Distribuição dos ratings das gravações.
- Quantidade de gravações por espécie.
- Curvas de loss de treinamento e validação.
- Métricas de F1 por espécie.
- Matrizes de confusão.

**Repositório:** [github.com/RuanAndrew/birdCLEF](https://github.com/RuanAndrew/birdCLEF)
