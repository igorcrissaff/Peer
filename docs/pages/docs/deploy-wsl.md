---
title: Deploy Nativo em WSL2
category: Guias
description: Como rodar o Peer como serviço systemd nativo em uma distro WSL2 com acesso direto ao Docker Engine.
permalink: /docs/deploy-wsl/
---

Este guia explica como executar o Peer como processo Python nativo em uma distribuição WSL2, com acesso direto ao Docker Engine da mesma distro.

> Instalação limpa: stacks antigas não são migradas automaticamente.

## Pré-requisitos

- **Windows 11 + WSL2**
- Uma distro **Ubuntu ou Debian** (não utilize a distro `docker-desktop`, pois ela não possui shell completo)
- Acesso `sudo` na distro e repositório clonado (ex.: `/opt/stackpilot`)

## 0. Garantir uma distro Ubuntu/Debian

Se `wsl -l -v` listar apenas `docker-desktop`, instale uma distro Ubuntu:

```powershell
wsl --install -d Ubuntu
```

Em seguida, abra a distro e clone o projeto:

```bash
sudo mkdir -p /opt/stackpilot
sudo chown "$USER:$USER" /opt/stackpilot
git clone https://github.com/igorcrissaff/Peer.git /opt/stackpilot
cd /opt/stackpilot
```

## 1. Provisionar o host

```bash
sudo ./deploy/provision-wsl.sh
```

Na primeira execução, o script habilita `systemd` em `/etc/wsl.conf` e encerra. No Windows, reinicie o WSL:

```powershell
wsl --shutdown
```

Reabra a distro e execute o script novamente. Ele instala `docker-ce` + plugin `docker compose`, adiciona seu usuário ao grupo `docker`, instala `uv` + Python 3.14 (fallback 3.13 com `PY_VERSION=3.13`), cria os diretórios de dados e a rede `stackpilot_net`.

> Saia e entre novamente na distro após a conclusão do script para que a associação ao grupo `docker` passe a valer.

## 2. Instalar o Peer

```bash
./deploy/install-stackpilot.sh
```

Esse script cria o `.venv` com Python 3.14, instala as dependências, gera `.env` a partir de `.env.wsl.example` e registra e ativa o serviço `systemd`. Para usar o fallback de Python:

```bash
PY_VERSION=3.13 ./deploy/install-stackpilot.sh
```

## 3. Acessar o painel

Acesse `http://localhost:8000` com o login configurado no `.env`. No primeiro start, `STACKPILOT_USER` e `STACKPILOT_PASSWORD` criam o administrador inicial; depois, gerencie usuários em `/users`.

> Antes de expor o painel na LAN, edite o `.env` definindo `STACKPILOT_PASSWORD` e uma `SECRET_KEY` forte, e reinicie o serviço com `systemctl restart stackpilot`.

## 4. Expor na rede local (LAN)

Por padrão, o WSL2 opera atrás de NAT. No Windows 11, crie ou edite `%USERPROFILE%\.wslconfig`:

```ini
[wsl2]
networkingMode=mirrored
```

Execute `wsl --shutdown` e reabra a distro. Como alternativa sem mirrored networking, utilize `netsh interface portproxy` encaminhando a porta `8000`.

## 5. Iniciar no boot/login do Windows

Crie uma Tarefa Agendada no logon do Windows executando:

```powershell
wsl.exe -d <distro> -u root -e systemctl start stackpilot.service
```

## 6. Operação do serviço

```bash
systemctl status stackpilot
journalctl -u stackpilot -f
```

## Alternativa em Docker

O deploy via `docker compose up -d` continua válido em outra máquina ou daemon, mas **não deve ser usado na mesma distro provisionada**: ambos disputam a porta `8000` e a rede `stackpilot_net`, sendo mutuamente exclusivos no mesmo host.
