---
title: Tecnologias & Versões
category: Referência
description: Stack completa do backend em Python, controles de segurança, frontend sem Node.js e infraestrutura de deploy.
permalink: /docs/tecnologias/
---

## Backend (Python)

| Tecnologia | Versão | Papel |
|---|---|---|
| **Python** | 3.14+ | Runtime principal |
| **FastAPI** | ≥ 0.115.0 | Framework web assíncrono, rotas e injeção de dependências |
| **Uvicorn** | ≥ 0.30.0 | Servidor ASGI (produção e desenvolvimento) |
| **Jinja2** | ≥ 3.1.4 | Templates server-side (HTML + partials HTMX) |
| **Pydantic Settings** | ≥ 2.5.0 | Configuração via variáveis de ambiente tipadas |
| **ItsDangerous** | ≥ 2.2.0 | Sessão em cookie assinado |
| **python-multipart** | ≥ 0.0.9 | Parsing de formulários multipart |
| **docker-py** | ≥ 7.1.0 | Cliente Python do Docker Engine (socket / compose) |
| **psutil** | ≥ 5.9.0 | Métricas do host (CPU, RAM, swap, disco) |
| **httpx** | ≥ 0.27.0 | Cliente HTTP assíncrono (Docker Hub API) |
| **PyYAML** | ≥ 6.0.2 | Parse e validação de `compose.yaml` e `.env` |
| **hashlib / hmac** (stdlib) | — | Hash de senhas PBKDF2-HMAC-SHA256 (200k iterações) |
| **sqlite3** (stdlib) | — | Cache Docker Hub, histórico de métricas, usuários, auditoria e tarefas |

## Segurança

| Controle | Implementação |
|---|---|
| **Autenticação** | Sessão em cookie assinado (`SessionMiddleware`, `SameSite=strict`) |
| **Perfis** | `admin`, `operator`, `viewer` (gerenciamento de usuários restrito a admin) |
| **Senhas** | PBKDF2-HMAC-SHA256 com salt aleatório (`app/auth.py`) |
| **CSRF** | Token por sessão validado em métodos inseguros + checagem de Origin/Referer |
| **Rate limiting** | Bloqueio temporário de login por IP (`LOGIN_MAX_ATTEMPTS` / `LOGIN_WINDOW_SECONDS`) |
| **Headers** | CSP, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy` |
| **Compose** | Validação de YAML, caminhos restritos a `STACKS_DIR`, bloqueio de `privileged`/namespaces host/capabilities perigosas/mounts sensíveis |
| **Auditoria** | Log SQLite de acessos, atividades e eventos de segurança com filtros por categoria/busca |

## Frontend (servido estaticamente, sem build Node.js)

| Tecnologia | Versão | Papel |
|---|---|---|
| **HTMX** | 2.x (bundled) | Interatividade declarativa (partials, polling, triggers) |
| **Alpine.js** | 3.x (bundled) | Estado reativo leve (toasts, toggles, modais) |
| **Tailwind CSS** | 3.x (via `tailwind.js` local) | Utility-first CSS sem build step |
| **Chart.js** | 4.x (bundled) | Gráficos de métricas (linha/área) no dashboard |
| **Plus Jakarta Sans / Sora / JetBrains Mono** | Google Fonts | Tipografia da landing e do painel |

## Infra & Deploy

| Item | Detalhe |
|---|---|
| **Docker Engine** | Socket local `/var/run/docker.sock` (Linux/WSL) ou `npipe://` (Windows/Docker Desktop) |
| **Docker Compose** | `docker compose up -d` para deploy de stacks criadas no painel |
| **Dockerfile** | Imagem slim Python 3.14 (`python:3.14-slim`) |
| **docker-compose.yml** | Orquestra Peer + volumes (`/opt/stacks`, `/opt/stackpilot`, socket) |
| **WSL2 nativo** | Guia em [Deploy em WSL2]({{ '/docs/deploy-wsl/' | relative_url }}) |
| **GitHub Actions** | CI (`pytest`) em `.github/workflows/ci.yml` e GitHub Pages em `.github/workflows/pages.yml` |

## Dependências de Desenvolvimento

| Pacote | Versão | Uso |
|---|---|---|
| **pytest** | ≥ 8.3.0 | Testes unitários e de integração (routers, services) |
| **httpx** | ≥ 0.27.0 | `TestClient` do FastAPI |
