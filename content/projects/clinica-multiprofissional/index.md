---
title: 'Sistema de Gestão para Clínica Multiprofissional'
summary: 'Projeto acadêmico em equipe para gestão de uma clínica multiprofissional, com interfaces React e integrações com microsserviços.'
tags:
  - 'Backend'
  - 'Desenvolvimento Web'
  - 'Engenharia de Software'

tech_stack:
  - 'Python'
  - 'FastAPI'
  - 'React'
  - 'JavaScript'
  - 'Tailwind CSS'
  - 'PostgreSQL'
  - 'Docker'
  - 'Docker Compose'
  - 'JWT'
  - 'REST'
  - 'Redis'
  - 'RabbitMQ'

status: 'Em desenvolvimento'
featured: false
weight: 60
---

## Visão geral

Projeto acadêmico desenvolvido em equipe para centralizar a gestão de pacientes, profissionais, agendamentos, prontuários e atividades terapêuticas de uma clínica multiprofissional.

A solução utiliza uma arquitetura de microsserviços orientada a domínios, com frontend em React e serviços backend desenvolvidos com Python e FastAPI.

## Contribuições individuais

Minha implementação esteve concentrada no frontend e nas integrações com os serviços.

### Desenvolvimento frontend

- Desenvolvimento de interfaces utilizando React, JavaScript e Tailwind CSS.
- Implementação de telas de login, agenda, prontuário, exercícios e receitas/documentos.
- Desenvolvimento de layouts para os portais médico e paciente.
- Criação de componentes reutilizáveis.
- Gerenciamento de estado com React Hooks.
- Validação de formulários e integração com APIs HTTP.
- Gerenciamento de autenticação com JWT e atualização de sessão.

### Funcionalidades e integrações implementadas individualmente

- Integração do login com autenticação real.
- Desenvolvimento da interface de agendamento e envio do token JWT nas requisições.
- Implementação inicial de telas e estados para anamnese, evolução clínica, arquivos e rascunhos.
- Desenvolvimento de catálogo e prescrições de exercícios, com comunicação com o serviço integrado.
- Implementação da interface e do cliente HTTP para receitas e documentos.

## Arquitetura da solução

- Arquitetura de microsserviços orientada a domínios.
- API Gateway e serviços independentes.
- Backend com Python e FastAPI.
- Frontend com React e Tailwind CSS.
- Comunicação por APIs REST/HTTP.
- Persistência planejada em PostgreSQL, com bancos separados por serviço.
- Redis e RabbitMQ previstos para necessidades de cache, sessão e mensageria.

## Colaboração

O desenvolvimento foi organizado por microsserviços, com integrantes trabalhando em branches próprias. As alterações foram revisadas e integradas à branch principal por meio de merge.

Funcionalidades posteriores relacionadas a pacientes, prontuários completos e chat receberam contribuições de outros integrantes e não são atribuídas à implementação individual descrita nesta página.

## Status

Projeto em desenvolvimento. A arquitetura e o escopo funcional incluem componentes planejados, implementações individuais e contribuições de outros integrantes da equipe.
