---
title: 'CDC em Linguagem Simples — Assistente RAG'
summary: 'Aplicação experimental de RAG para consulta ao Código de Defesa do Consumidor, com recuperação híbrida, embeddings multilíngues e geração de respostas fundamentadas.'
tags:
  - 'IA Generativa'
  - 'Machine Learning'
  - 'Ciência de Dados'

tech_stack:
  - 'Python'
  - 'Streamlit'
  - 'PyMuPDF'
  - 'Sentence Transformers'
  - 'ChromaDB'
  - 'BM25'
  - 'RRF'
  - 'RAG'
  - 'Ollama'
  - 'Pytest'

links:
  - type: github
    url: 'https://github.com/RuanAndrew/CDC_RAG'
    label: 'Código no GitHub'

status: 'Experimental'
featured: true
weight: 20
---

## Visão geral

Aplicação local experimental de IA generativa desenvolvida para consultar o Código de Defesa do Consumidor (Lei nº 8.078/1990).

O projeto utiliza recuperação de informação para localizar dispositivos da legislação e fornecer explicações em português simples por meio de modelos de linguagem.

## Processamento da legislação

- Extração de documentos PDF pesquisáveis utilizando PyMuPDF.
- Identificação da seção correspondente à Lei nº 8.078 em documentos que também reúnem outras normas.
- Extração da estrutura jurídica: artigos, títulos, capítulos, seções, caput, parágrafos, incisos e alíneas.
- Identificação de dispositivos vetados ou revogados.
- Segmentação orientada à estrutura da legislação, preservando o texto original e os offsets do tokenizador.

## Recuperação de informação

- Geração de embeddings multilíngues com modelos E5.
- Armazenamento persistente no ChromaDB.
- Implementação de recuperação vetorial e BM25.
- Combinação de resultados por Reciprocal Rank Fusion (RRF).
- Busca direta por artigo e reranking opcional.
- Indexação versionada, mantendo o índice ativo caso uma nova indexação falhe antes da validação.

## Integração com modelos de linguagem

Integração configurável com:

- Ollama local.
- Ollama Cloud.
- APIs compatíveis com OpenAI.
- APIs compatíveis com Anthropic.

A troca do modelo gerador pode ser realizada sem reconstrução dos embeddings.

## Avaliação e confiabilidade

A implementação contempla:

- `hit@k`.
- `recall@k`.
- Mean Reciprocal Rank (`MRR`), calculado por artigo único.
- Testes unitários e de integração com Pytest.

A engenharia de prompts busca restringir as respostas aos trechos recuperados, solicitar abstinência quando não existe fundamentação suficiente e apresentar referências de artigos e páginas.

## Limitações

Ferramenta educacional e experimental.

A avaliação implementada mede a qualidade da recuperação, não certifica a correção jurídica das respostas nem a vigência atual da legislação.

A confiabilidade depende da versão da fonte indexada. As respostas devem ser conferidas na legislação oficial e não substituem orientação jurídica profissional.

**Repositório:** [github.com/RuanAndrew/CDC_RAG](https://github.com/RuanAndrew/CDC_RAG)
