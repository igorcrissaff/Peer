---
title: Decisões Técnicas & Trade-offs
category: Referência
description: Registro das principais decisões arquiteturais do Peer, o contexto em que foram tomadas e os trade-offs assumidos.
permalink: /docs/decisoes-tecnicas/
---

## 1. Python 3.14+ como runtime único

**Decisão:** Todo o backend roda em Python 3.14+, sem qualquer outro runtime de servidor.

**Por quê:** Simplicidade operacional — um único ecossistema para instalar, manter e auditar. Ideal para homelab e Raspberry Pi onde recursos são limitados.

**Trade-off:** Python não é a linguagem mais rápida para I/O massivo, mas o perfil de uso (painel local, poucos usuários) torna isso irrelevante.

## 2. FastAPI + Jinja2 + HTMX — sem build de frontend

**Decisão:** Interface renderizada no servidor (Jinja2) com interatividade via HTMX + Alpine.js. **Zero Node.js/npm no runtime ou build.**

**Por quê:**
- Elimina toolchain de frontend (`npm`, `vite`, `webpack`) — um ponto a menos para quebrar e atualizar.
- Consumo de memória drasticamente menor (sem bundle JS pesado, sem SSR de framework).
- Curva de manutenção baixa: quem sabe Python consegue dar manutenção no projeto inteiro.

**Trade-off:** A interatividade é mais limitada que uma SPA React/Vue. Para o escopo do Peer (CRUD de containers, métricas, tarefas), HTMX + Alpine cobrem 100% dos casos.

## 3. SQLite para cache, histórico e estado

**Decisão:** Buscas/tags do Docker Hub, usuários, auditoria, tarefas e histórico de métricas persistidos em arquivos SQLite locais (`stackpilot.db`, `metrics.db`).

**Por quê:** Zero-config, sem servidor de banco separado, arquivo único fácil de fazer backup e suficiente para o volume de dados single-node.

**Trade-off:** SQLite não escala para multi-escrita concorrente intensa, mas o Peer é single-node e de baixo tráfego.

## 4. Autenticação multiusuário via cookie assinado

**Decisão:** Sessão mantida por cookie assinado (`SessionMiddleware`, `SameSite=strict`), com usuários em SQLite, perfis `admin`/`operator`/`viewer` e senhas com hash PBKDF2-HMAC-SHA256. No primeiro start, `STACKPILOT_USER`/`STACKPILOT_PASSWORD` criam o admin inicial; depois, usuários são gerenciados em `/users` (exclusivo de admin).

**Por quê:** Permite separar administração do uso diário sem dependência de provedor externo de identidade, mantendo sessão stateless.

**Trade-off:** Perfis `operator`/`viewer` ainda não possuem permissões granulares por rota/UI — item previsto no roadmap.

## 5. Tarefas em segundo plano com polling

**Decisão:** Operações longas (pull de imagem, deploy de compose, ações de container) são enfileiradas no `TaskService` e o frontend acompanha via polling a cada ~2500 ms, com toasts Alpine e auto-refresh das listas.

**Por quê:** Evita travar a navegação durante downloads/deploys e entrega feedback visual imediato sem a complexidade de WebSockets/SSE.

**Trade-off:** Latência de até ~2,5s para refletir o estado final.

## 6. Status do Docker via polling HTMX

**Decisão:** O status do daemon (online/offline) é exposto por `GET /docker/status` e atualizado no painel via polling HTMX a cada 5s, com `HX-Trigger` notificando a UI.

**Por quê:** Detecção reativa sem refresh manual. Em Windows/Docker Desktop, a conexão usa `npipe://` (não `tcp://localhost:2375`).

## 7. Foco em Docker local (anti-goals)

**Decisão:** O Peer gerencia **apenas o Docker local** (socket do host). Não há orquestração multi-servidor, SSH remoto ou integração Traefik no escopo atual.

**Por quê:** Escopo enxuto e focado em resolver bem o caso homelab.

**Trade-off:** Não atende cenários de cluster ou reverse proxy gerenciado.

## 8. Deploy via Docker Compose ou WSL2 nativo

**Decisão:** Duas formas oficiais de rodar: container Docker (recomendado) ou processo nativo WSL2 com `systemd`.

**Por quê:** Flexibilidade para quem prefere não containerizar o painel, mantendo acesso direto ao Docker Engine.

## 9. Hardening de segurança sem dependências extras

**Decisão:** CSRF por token de sessão + verificação de Origin/Referer, rate limiting de login por IP em memória, headers de segurança/CSP, validação de IDs/refs com regex, restrição de arquivos Compose a `STACKS_DIR` e bloqueio por padrão de diretivas perigosas (`privileged`, namespaces host, capabilities como `ALL`/`SYS_ADMIN`, bind mounts sensíveis). Comportamentos permissivos são opt-in por env (`ALLOW_PRIVILEGED_COMPOSE`, `ALLOW_CUSTOM_DOCKER_START_COMMAND`).

**Por quê:** Superfície de ataque de um painel com acesso ao Docker socket é alta; mitigar por padrão sem adicionar bibliotecas mantém o runtime enxuto.

## 10. Links de acesso a portas publicadas

**Decisão:** Na lista e no inspect de containers, portas TCP publicadas de containers em execução viram links `http(s)://host:porta` (esquema `https` para 443/8443).

**Por quê:** Facilita abrir serviços do homelab com um clique, sem precisar decorar portas.

**Trade-off:** A URL é uma heurística; portas UDP e containers parados permanecem como texto.
