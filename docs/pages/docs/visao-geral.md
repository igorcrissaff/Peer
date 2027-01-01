---
title: Visão Geral
category: Início
description: Painel de controle leve para servidores domésticos (homelab) em Python, com foco em gerenciar containers, stacks e imagens Docker.
permalink: /docs/visao-geral/
---

O **Peer** foi projetado para entusiastas de homelab e ambientes de TI que precisam de um painel rápido, auditável e com baixo consumo de recursos — ideal para **Raspberry Pi**, **mini PCs** ou **WSL2**.

Todo o stack roda em **Python**, sem Node.js ou pipelines de build de frontend: os assets (HTMX, Alpine.js, Tailwind CSS e Chart.js) são servidos localmente para operar em rede local mesmo sem acesso à internet.

## Principais Recursos

### Gerenciamento de Containers
- Controle local via socket (`/var/run/docker.sock` ou `npipe://` no Windows): listar, iniciar, parar, reiniciar, pausar/retomar e remover containers (individualmente ou em lote).
- Visualização de **logs** com filtro de linhas e timestamps.
- **Inspect** de detalhes e acompanhamento de estatísticas em tempo real.
- Abertura rápida de portas publicadas como links clicáveis.

### Imagens Docker & Docker Hub
- Listagem de imagens locais e página dedicada `/docker` (estilo Docker Desktop) com abas **Images** e **Containers**.
- Busca de imagens no Docker Hub e escolha de tags com **cache local em SQLite** para reduzir chamadas externas.
- Pull, atualização de tags e remoção de imagens com confirmação.

### Editor Docker Compose (estilo Dockge)
- Criação e edição de stacks nos modos **Simples** (formulário com imagem, portas, volumes, variáveis de ambiente e restart) e **Avançado** (`compose.yaml` + `.env`).
- Geração automática de Compose a partir de containers existentes, preservando chaves avançadas.
- Validação de sintaxe YAML e regras de segurança antes do deploy (`docker compose up -d`).

### Métricas do Host & Histórico
- Monitoramento em tempo real de **CPU**, **memória RAM**, **swap**, **disco** e **load**.
- Gráficos históricos persistidos em SQLite, com retenção configurável e exportação em **CSV**.

### Tarefas em Segundo Plano
- Operações longas (download de imagens, deploy de stacks, ações em lote) rodam em background sem travar a navegação.
- Página `/tasks` com polling automático e opção de reexecução para tarefas falhas.

### Segurança & Multiusuário
- Perfis `admin`, `operator` e `viewer`, gerenciamento de usuários (`/users`), log de auditoria (`/audit`), hash PBKDF2-SHA256, proteção CSRF, rate limiting de login e headers de segurança/CSP.

## Arquitetura do Projeto

```text
app/
├── auth.py                   # Sessão, credenciais, CSRF, rate limit, PBKDF2 e guardas de perfil
├── config.py                 # Configuração via variáveis de ambiente (pydantic-settings)
├── dependencies.py           # Injeção de dependências (services e templates)
├── main.py                   # FastAPI app, middleware de segurança, login/logout e dashboard
├── routers/
│   ├── containers.py         # Ações em lote/individuais, inspect, stats, logs e compose
│   ├── docker.py             # Página /docker, status do daemon, Hub, tags e criação de stacks
│   ├── metrics.py            # Métricas do host, gráficos, histórico e exportação CSV
│   ├── security.py           # Gerenciamento de usuários e log de auditoria
│   ├── settings.py           # Configurações do painel e inicialização do Docker
│   └── tasks.py              # Tarefas em segundo plano (listagem, retry e JSON)
├── services/
│   ├── audit_service.py      # Registro e consulta de logs de auditoria (SQLite)
│   ├── compose_form.py       # Formulário Compose não-destrutivo e transição Simples/Avançado
│   ├── compose_service.py    # Gerenciamento, validação de segurança e deploy de stacks
│   ├── docker_service.py     # Wrapper do docker-py (containers, imagens, inspect, stats, logs)
│   ├── dockerhub_service.py  # Cliente da API do Docker Hub (busca e tags)
│   ├── hub_cache.py          # Cache SQLite de buscas/tags e imagens já usadas
│   ├── metrics_collector.py  # Coleta periódica e séries agregadas para gráficos
│   ├── metrics_history.py    # Persistência e consulta de histórico de métricas (SQLite)
│   ├── metrics_service.py    # Coleta de métricas do host (psutil)
│   ├── metrics_settings.py   # Configurações de métricas (intervalo de atualização)
│   ├── task_service.py       # Tarefas assíncronas em background, persistência e retry
│   └── user_service.py       # Usuários, perfis e autenticação (SQLite)
├── static/                   # CSS, JS (HTMX, Alpine, Tailwind, Chart.js) e imagens locais
└── templates/                # Páginas Jinja2 e partials HTMX
```
