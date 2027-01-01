---
title: Planos Futuros (Roadmap)
category: Projeto
description: Roadmap candidato de evoluções do Peer para curto, médio e longo prazo.
permalink: /docs/planos-futuros/
---

> **Status:** Candidato / não comprometido. Os itens abaixo estão sujeitos a priorização e feedback da comunidade.

## Curto Prazo (próximas iterações)

### 1. Listagem de stacks Compose
- Página dedicada listando todas as stacks em `STACKS_DIR` (`/opt/stacks`), com status (`running`/`stopped`), containers associados e ações rápidas (`up`/`down`/`restart`).
- Complementa a edição de compose por container com uma visão agregada estilo Dockge.

### 2. Modo escuro (dark mode) no painel
- Toggle claro/escuro persistido em cookie/`localStorage`, alinhado ao padrão visual do painel.

### 3. Alertas de métricas
- Limiares configuráveis (CPU > X%, RAM > Y%, disco > Z%) com notificação via toast ou log, reaproveitando o `TaskService`.

### 4. Backup e restauração de arquivos Compose
- Exportar e importar `compose.yaml` + `.env` de cada stack para facilitar migração entre hosts.

---

## Médio Prazo

### 5. API REST documentada
- Expor endpoints REST (OpenAPI/Swagger via FastAPI) com autenticação por token para automação (Ansible, scripts, CI).

### 6. Reintegração opcional do Traefik
- Suporte opcional (não padrão) a rotas Traefik para usuários que já utilizam o proxy no homelab.

### 7. Notificações push externas
- Envio de notificações de conclusão/falha de tarefas para serviços externos (`ntfy.sh`, webhooks, e-mail).

---

## Longo Prazo / Exploratório

### 8. Gestão multi-servidor (SSH / agentes)
- Suporte a hosts Docker remotos via SSH ou agente leve.
- **Trade-off:** Quebra o anti-goal atual de *single-node*, exigindo repensar autenticação, cache e métricas.

### 9. Evolução de RBAC e multi-usuário
- **Já entregue:** usuários em SQLite, perfis `admin`/`operator`/`viewer`, gerenciamento de usuários (admin), hash PBKDF2 e log de auditoria.
- **Pendente:** permissões granulares por rota/UI para `operator` e `viewer`, troca de senha pelo próprio usuário e retenção/exportação do log de auditoria.

### 10. Empacotamento e distribuição
- Pacotes oficiais (imagem no Docker Hub, binário PyInstaller, `.deb`/`.rpm`) e guia de upgrade/migração entre versões.
