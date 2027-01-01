---
title: Segurança & Perfis
category: Guias
description: Autenticação multiusuário, perfis de acesso, proteção CSRF, rate limiting, validação de Compose e log de auditoria.
permalink: /docs/seguranca/
---

O Peer adota controles de segurança nativos em Python (sem dependências externas pesadas) para manter o painel seguro em redes locais e homelabs.

## Autenticação & Sessão

- **Cookie assinado**: a sessão é mantida via `SessionMiddleware` (`ItsDangerous`) com `SameSite=strict` e validade configurável por `SESSION_MAX_AGE_SECONDS` (padrão `28800`s / 8 horas).
- **HTTPS**: ao publicar atrás de um proxy reverso HTTPS, defina `SESSION_HTTPS_ONLY=true` para marcar o cookie de sessão como `Secure`.
- **Senhas**: armazenadas com hash **PBKDF2-HMAC-SHA256** (200.000 iterações) e salt aleatório por usuário (`app/auth.py`).

## Perfis de Usuário

Os usuários são persistidos em SQLite e gerenciados na página `/users` (acesso exclusivo para `admin`):

| Perfil | Papel |
|---|---|
| `admin` | Acesso completo ao painel, configurações e gerenciamento de usuários (`/users`) |
| `operator` | Operação diária do painel (containers, imagens, stacks e tarefas) |
| `viewer` | Perfil de visualização |

> No roadmap (`Planos Futuros`), está prevista a evolução para permissões granulares por rota/UI e troca de senha pelo próprio usuário.

## Proteções de Aplicação

- **CSRF**: token único por sessão validado em métodos HTTP inseguros, combinado com checagem de `Origin` e `Referer`.
- **Rate Limiting no Login**: bloqueio temporário por IP após excesso de falhas, controlado por `LOGIN_MAX_ATTEMPTS` (padrão `5`) e `LOGIN_WINDOW_SECONDS` (padrão `60`).
- **Headers de Segurança**: respostas incluem `Content-Security-Policy` (CSP), `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy` e `Permissions-Policy`.

## Validação de Docker Compose

Antes de salvar ou implantar uma stack pelo editor do painel, o `ComposeService` valida:

1. Sintaxe YAML válida.
2. Caminhos restritos ao diretório configurado em `STACKS_DIR`.
3. Bloqueio por padrão de diretivas de alto risco: `privileged: true`, namespaces do host (`network_mode: host`, `pid: host`, `ipc: host`), capabilities perigosas e mounts sensíveis.

Caso seu homelab exija explicitamente esses recursos, é possível liberá-los com `ALLOW_PRIVILEGED_COMPOSE=true` no `.env`.

## Log de Auditoria

A página `/audit` registra acessos, ações em containers/stacks, alterações de usuários e eventos de segurança no SQLite, com suporte a filtros por categoria e busca textual.
