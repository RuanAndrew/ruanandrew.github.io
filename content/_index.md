---
title: ''
summary: 'Portfólio de Ruan Andrew: projetos de Ciência de Dados, Machine Learning, Inteligência Artificial e Desenvolvimento Backend.'
date: 2026-10-22
type: landing

sections:
  - block: dev-hero
    id: hero
    content:
      username: me
      greeting: 'Olá, eu sou'
      show_status: true
      show_scroll_indicator: false
      typewriter:
        enable: true
        prefix: 'Desenvolvo projetos com'
        strings:
          - 'Python e Ciência de Dados'
          - 'Machine Learning e IA'
          - 'Java e Spring Boot'
        type_speed: 60
        delete_speed: 35
        pause_time: 2200
      cta_buttons:
        - text: 'Conheça meus projetos'
          url: '#projects'
          icon: arrow-down
        - text: 'Entre em contato'
          url: '#contact'
          icon: envelope
    design:
      style: centered
      # avatar_shape: circle
      animations: true
      background:
        color:
          light: '#fafafa'
          dark: '#0a0a0f'
      spacing:
        padding: ['6rem', '0', '4rem', '0']

  - block: portfolio
    id: projects
    content:
      title: 'Projetos em destaque'
      subtitle: 'Ciência de Dados, Machine Learning, IA Generativa, Backend, Business Intelligence e Qualidade de Software'
      count: 0
      sort_by: Weight
      sort_ascending: true
      filters:
        folders:
          - projects
      buttons:
        - name: 'Todos'
          tag: '*'
        - name: 'Ciência de Dados'
          tag: 'Ciência de Dados'
        - name: 'Machine Learning'
          tag: 'Machine Learning'
        - name: 'IA Generativa'
          tag: 'IA Generativa'
        - name: 'Backend'
          tag: 'Backend'
        - name: 'Business Intelligence'
          tag: 'Business Intelligence'
        - name: 'Qualidade de Software'
          tag: 'Qualidade de Software'
        - name: 'Pesquisa'
          tag: 'Pesquisa'
      default_button_index: 0
    design:
      columns: 3
      fallback_icon: code-bracket
      background:
        color:
          light: '#ffffff'
          dark: '#0d0d12'
      spacing:
        padding: ['4rem', '0', '4rem', '0']

  - block: tech-stack
    id: skills
    content:
      title: 'Tecnologias e ferramentas'
      subtitle: 'Tecnologias e conceitos aplicados em projetos de Ciência de Dados, IA, desenvolvimento Backend, BI e testes'
      categories:
        - name: 'Linguagens'
          items:
            - name: 'Java'
              icon: devicon/java
            - name: 'Python'
              icon: devicon/python
            - name: 'SQL'
              icon: devicon/postgresql

        - name: 'Modelagem e Ciência de Dados'
          items:
            - name: 'Pandas'
              icon: devicon/pandas
            - name: 'NumPy'
              icon: devicon/numpy
            - name: 'Scikit-learn'
              icon: devicon/scikitlearn
            - name: 'PyTorch'
              icon: devicon/pytorch
            - name: 'Optuna'
            - name: 'Matplotlib'
              icon: devicon/matplotlib
            - name: 'Plotly'
              icon: devicon/plotly
            - name: 'Joblib'
            - name: 'Streamlit'
              icon: devicon/streamlit
            - name: 'Jupyter Notebook'
              icon: devicon/jupyter

        - name: 'IA Generativa e Recuperação'
          items:
            - name: 'RAG'
            - name: 'Embeddings'
            - name: 'Sentence Transformers'
            - name: 'ChromaDB'
            - name: 'BM25'
            - name: 'Reciprocal Rank Fusion'
            - name: 'Ollama'
            - name: 'PyMuPDF'

        - name: 'Business Intelligence'
          items:
            - name: 'Power BI'
            - name: 'DAX'
            - name: 'Power Query'
            - name: 'Modelagem Estrela'

        - name: 'Backend e APIs'
          items:
            - name: 'Spring Boot'
              icon: devicon/spring
            - name: 'Spring Data JPA'
            - name: 'Spring Security'
            - name: 'FastAPI'
              icon: devicon/fastapi
            - name: 'APIs REST'
            - name: 'JWT'
            - name: 'MapStruct'
            - name: 'Lombok'

        - name: 'Frontend e Interfaces'
          items:
            - name: 'React'
              icon: devicon/react
            - name: 'JavaScript'
              icon: devicon/javascript
            - name: 'Tailwind CSS'
              icon: devicon/tailwindcss

        - name: 'Banco de Dados e Persistência'
          items:
            - name: 'PostgreSQL'
              icon: devicon/postgresql
            - name: 'MySQL'
              icon: devicon/mysql
            - name: 'SQLAlchemy'
              icon: devicon/sqlalchemy
            - name: 'Psycopg'
            - name: 'Flyway'

        - name: 'Testes e Qualidade'
          items:
            - name: 'JUnit 5'
              icon: devicon/junit
            - name: 'Pytest'
              icon: devicon/pytest
            - name: 'pytest-cov'
            - name: 'Testcontainers'
            - name: 'Testes de Integração'
            - name: 'TDD'

        - name: 'DevOps, Cloud e Ferramentas'
          items:
            - name: 'Docker'
              icon: devicon/docker
            - name: 'Docker Compose'
              icon: devicon/docker
            - name: 'Git'
              icon: devicon/git
            - name: 'GitHub Actions'
              icon: devicon/githubactions
            - name: 'AWS'
              icon: devicon/amazonwebservices
            - name: 'Maven'
              icon: devicon/maven
    design:
      style: grid
      show_levels: false
      background:
        color:
          light: '#f5f5f5'
          dark: '#08080c'
      spacing:
        padding: ['4rem', '0', '4rem', '0']

  - block: resume-experience
    id: experience
    content:
      username: me
    design:
      date_format: 'Jan 2006'
      is_education_first: false
      background:
        color:
          light: '#ffffff'
          dark: '#0d0d12'
      spacing:
        padding: ['4rem', '0', '4rem', '0']

  - block: collection
    id: courses
    content:
      title: 'Cursos concluídos'
      text: 'Formação complementar em computação em nuvem e redes de computadores.'
      sort_by: Weight
      sort_ascending: true
      filters:
        folders:
          - courses
    design:
      view: article-grid
      fill_image: false
      columns: 2
      show_date: false
      show_read_time: false
      show_read_more: false
      background:
        color:
          light: '#f5f5f5'
          dark: '#08080c'
      spacing:
        padding: ['4rem', '0', '4rem', '0']

  - block: contact-info
    id: contact
    content:
      title: 'Vamos conversar?'
      subtitle: 'Oportunidades, colaboração e projetos de tecnologia'
      text: |
        Busco oportunidades de estágio nas áreas de Ciência de Dados,
        Machine Learning e Desenvolvimento Backend.

        Tenho experiência prática em pesquisa aplicada com aprendizado
        por reforço, desenvolvimento de APIs REST, pipelines de dados
        e projetos de aprendizado de máquina.

        Estou aberto a oportunidades, colaboração e projetos de tecnologia.
      email: 'ruanandrew06@gmail.com'
      autolink: true
    design:
      columns: '1'
      background:
        color:
          light: '#ffffff'
          dark: '#0d0d12'
      spacing:
        padding: ['4rem', '0', '4rem', '0']

  - block: cta-card
    content:
      title: 'Aberto a oportunidades'
      text: |
        Confira meus repositórios para conhecer os projetos e acompanhar a evolução do meu trabalho.
      button:
        text: 'Acessar meu GitHub'
        url: 'https://github.com/RuanAndrew'
        new_tab: true
    design:
      card:
        css_class: 'bg-gradient-to-br from-primary-200 via-primary-100 to-secondary-200 dark:from-primary-600 dark:via-primary-700 dark:to-secondary-700'
      text_color: dark
      background:
        color:
          light: '#f5f5f5'
          dark: '#08080c'
      spacing:
        padding: ['4rem', '0', '6rem', '0']
---
