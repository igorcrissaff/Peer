---
title: Instalação & Uso
category: Início
description: Requisitos, inicialização com Docker Compose, ambiente de desenvolvimento local e referência completa de variáveis de ambiente.
permalink: /docs/instalacao/
---

## Requisitos

- **Python 3.14+** (para execução nativa/desenvolvimento)
- **Docker** e **Docker Compose** (ou Docker Desktop)

## Rodando com Docker (Recomendado)

Clone o repositório, prepare o `.env` e suba o painel:

```bash
git clone https://github.com/igorcrissaff/Peer.git
cd Peer
cp .env.example .env
docker compose up -d
```

Acesse `http://localhost:8000` e faça login com as credenciais definidas em `.env`.

> No primeiro início, `STACKPILOT_USER` e `STACKPILOT_PASSWORD` criam o usuário administrador inicial. Depois disso, os usuários passam a ser gerenciados diretamente na página `/users`.

O banco `./data/stackpilot.db` (montado em `/opt/stackpilot` no container) armazena cache do Docker Hub, imagens usadas, usuários, auditoria e tarefas. O histórico de métricas fica em `./data/metrics.db`.

## Desenvolvimento Local

Para rodar localmente com reload e executar a suíte de testes:

```bash
python -m venv .venv
source .venv/Scripts/activate   # Windows (Git Bash) ou .venv/bin/activate no Linux
pip install -e ".[dev]"
pytest
```

## Variáveis de Ambiente

Todas as configurações são carregadas via `.env` utilizando `pydantic-settings`:

| Variável | Padrão | Descrição |
|---|---|---|
| `STACKPILOT_USER` | `admin` | Usuário administrador inicial (usado apenas quando a tabela de usuários está vazia) |
| `STACKPILOT_PASSWORD` | `admin` | Senha do administrador inicial |
| `SECRET_KEY` | `change-me-in-production` | Chave secreta para assinatura da sessão |
| `STACKS_DIR` | `/opt/stacks` | Diretório base onde as stacks Compose são salvas |
| `HUB_DB_PATH` | `/opt/stackpilot/stackpilot.db` | Caminho do SQLite principal (fallback `./data/stackpilot.db`) |
| `METRICS_DB_PATH` | `/opt/stackpilot/metrics.db` | Caminho do SQLite de métricas (fallback `./data/metrics.db`) |
| `HUB_CACHE_TTL_SECONDS` | `86400` | Validade do cache de buscas e tags do Docker Hub |
| `HUB_API_BASE` | `https://hub.docker.com` | URL base da API do Docker Hub |
| `HUB_REQUEST_TIMEOUT_SECONDS` | `10.0` | Timeout das chamadas ao Docker Hub |
| `COMPOSE_UP_TIMEOUT_SECONDS` | `600` | Timeout do `docker compose up -d` ao implantar uma stack |
| `STACKPILOT_NETWORK` | `stackpilot_net` | Rede externa anexada ao compose inicial |
| `DOCKER_HOST` | *(vazio)* | URI do Docker Engine (vazio = detecção automática; aceita `npipe://` no Windows) |
| `DOCKER_START_COMMAND` | *(vazio)* | Comando executado pelo botão "Iniciar Docker" nas configurações |
| `ALLOW_CUSTOM_DOCKER_START_COMMAND` | `false` | Permite comando arbitrário em `DOCKER_START_COMMAND` |
| `ALLOW_PRIVILEGED_COMPOSE` | `false` | Libera `privileged`, namespaces de host e capabilities sensíveis em compose |
| `SESSION_HTTPS_ONLY` | `false` | Marca o cookie de sessão como `Secure` (habilite atrás de HTTPS) |
| `SESSION_MAX_AGE_SECONDS` | `28800` | Validade da sessão em segundos (8 horas) |
| `LOGIN_MAX_ATTEMPTS` | `5` | Tentativas de login com falha antes do bloqueio por IP |
| `LOGIN_WINDOW_SECONDS` | `60` | Janela deslizante (segundos) do rate limiting de login |

> **Atenção em produção:** defina uma `SECRET_KEY` forte e altere `STACKPILOT_PASSWORD` antes de expor o painel na rede. O aplicativo registra avisos no log caso os valores padrão permaneçam em uso.
