# PostgreSQL on WSL: Docker vs Podman

Run PostgreSQL inside a container on **Windows Subsystem for Linux (Ubuntu)** using either **Docker** or **Podman** — two popular container runtimes with nearly identical CLI syntax, presented side-by-side for easy comparison.

---

## Prerequisites

- Windows 10/11 with WSL2 enabled
- Ubuntu distribution installed in WSL (e.g., Ubuntu 22.04 or 24.04)
- Internet access to pull container images

---

## Table of Contents

- [Step 1 — Install](#step-1--install)
- [Step 2 — Pull PostgreSQL Image](#step-2--pull-postgresql-image)
- [Step 3 — Create and Start the Container](#step-3--create-and-start-the-container)
- [Step 4 — Check Logs](#step-4--check-logs)
- [Step 5 — Install PostgreSQL Client](#step-5--install-postgresql-client)
- [Step 6 — Connect via psql](#step-6--connect-via-psql)
- [Step 7 — Connect via pgAdmin (Windows)](#step-7--connect-via-pgadmin-windows)
- [Step 8 — Verify Connectivity](#step-8--verify-connectivity)
- [Common Commands Reference](#common-commands-reference)
- [Cleanup](#cleanup)
- [Docker vs Podman: Key Differences](#docker-vs-podman-key-differences)
- [Troubleshooting](#troubleshooting)

---

## Step 1 — Install

| | **Docker** | **Podman** |
|---|---|---|
| **Update packages** | `sudo apt update` | `sudo apt update` |
| **Install** | `sudo apt install -y docker.io` | `sudo apt install -y podman` |
| **Start service** | `sudo systemctl start docker` | *(no daemon needed)* |
| **Enable on boot** | `sudo systemctl enable docker` | *(not required)* |
| **Verify** | `docker --version` | `podman --version` |

> **Docker note:** On WSL2, if `systemctl` is unavailable, use `sudo service docker start` instead.  
> **Podman note:** Podman is daemonless and rootless by default — no background service required.

---

## Step 2 — Pull PostgreSQL Image

| | **Docker** | **Podman** |
|---|---|---|
| **PostgreSQL 19 Beta 1** | `docker pull postgres:19beta1` | `podman pull docker.io/library/postgres:19beta1` |
| **PostgreSQL 18** | `docker pull postgres:18` | `podman pull docker.io/library/postgres:18` |
| **PostgreSQL 17** | `docker pull postgres:17` | `podman pull docker.io/library/postgres:17` |
| **PostgreSQL 16** | `docker pull postgres:16` | `podman pull docker.io/library/postgres:16` |
| **List images** | `docker images` | `podman images` |

> **Podman note:** Always specify the full registry path (`docker.io/library/`) to avoid short-name resolution prompts.

---

## Step 3 — Create and Start the Container

Both runtimes use the same `run` flags:

| | **Docker** | **Podman** |
|---|---|---|
| **Run container** | `docker run -d \` | `podman run -d \` |
| **Container name** | `--name pg19 \` | `--name pg19 \` |
| **Set user** | `-e POSTGRES_USER=postgres \` | `-e POSTGRES_USER=postgres \` |
| **Set password** | `-e POSTGRES_PASSWORD=postgres \` | `-e POSTGRES_PASSWORD=postgres \` |
| **Set database** | `-e POSTGRES_DB=testdb \` | `-e POSTGRES_DB=testdb \` |
| **Port mapping** | `-p 5432:5432 \` | `-p 5432:5432 \` |
| **Image** | `postgres:19beta1` | `postgres:19beta1` |
| **Verify running** | `docker ps` | `podman ps` |

**Full command — Docker:**
```bash
docker run -d \
  --name pg19 \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=testdb \
  -p 5432:5432 \
  postgres:19beta1
```

**Full command — Podman:**
```bash
podman run -d \
  --name pg19 \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=testdb \
  -p 5432:5432 \
  postgres:19beta1
```

---

## Step 4 — Check Logs

| | **Docker** | **Podman** |
|---|---|---|
| **View logs** | `docker logs pg19` | `podman logs pg19` |

---

## Step 5 — Install PostgreSQL Client

| | **Docker** | **Podman** |
|---|---|---|
| **Install client** | `sudo apt install -y postgresql-client` | `sudo apt install -y postgresql-client` |
| **Verify** | `psql --version` | `psql --version` |

*(The `psql` client is the same regardless of which container runtime you use.)*

---

## Step 6 — Connect via psql

| | **Docker** | **Podman** |
|---|---|---|
| **Connect** | `psql -h localhost -U postgres -d testdb` | `psql -h localhost -U postgres -d testdb` |
| **Password** | `postgres` | `postgres` |

---

## Step 7 — Connect via pgAdmin (Windows)

Use these settings in pgAdmin on Windows:

| Parameter  | Value       |
|------------|-------------|
| Host       | `localhost` |
| Port       | `5432`      |
| Database   | `testdb`    |
| Username   | `postgres`  |
| Password   | `postgres`  |

> **Tip:** If `localhost` doesn't work, get your WSL IP with `hostname -I` and use that as the Host instead.

---

## Step 8 — Verify Connectivity

| | **Docker** | **Podman** |
|---|---|---|
| **Run query** | `psql -h localhost -U postgres -d testdb -c "SELECT version();"` | `psql -h localhost -U postgres -d testdb -c "SELECT version();"` |

---

## Common Commands Reference

| Action                  | **Docker**              | **Podman**              |
|-------------------------|-------------------------|-------------------------|
| View running containers | `docker ps`             | `podman ps`             |
| View all containers     | `docker ps -a`          | `podman ps -a`          |
| View logs               | `docker logs pg19`      | `podman logs pg19`      |
| Stop container          | `docker stop pg19`      | `podman stop pg19`      |
| Start container         | `docker start pg19`     | `podman start pg19`     |
| Restart container       | `docker restart pg19`   | `podman restart pg19`   |
| Remove container        | `docker rm -f pg19`     | `podman rm -f pg19`     |
| List images             | `docker images`         | `podman images`         |

---

## Cleanup

| Action                      | **Docker**                      | **Podman**                      |
|-----------------------------|---------------------------------|---------------------------------|
| Remove container            | `docker rm -f pg19`             | `podman rm -f pg19`             |
| Remove image                | `docker rmi postgres:19beta1`   | `podman rmi postgres:19beta1`   |

---

## Docker vs Podman: Key Differences

| Feature                 | **Docker**                          | **Podman**                            |
|-------------------------|-------------------------------------|---------------------------------------|
| **Architecture**        | Client-server (daemon required)     | Daemonless                            |
| **Root requirement**    | Requires root / `sudo`              | Rootless by default                   |
| **CLI compatibility**   | Docker CLI                          | Drop-in Docker replacement            |
| **Systemd integration** | Via Docker daemon                   | Native (`podman generate systemd`)    |
| **Compose support**     | `docker compose` (built-in)         | `podman-compose` (separate install)   |
| **Security**            | Daemon runs as root                 | No daemon; better security posture    |
| **WSL2 support**        | Excellent (Docker Desktop or CLI)   | Good (manual setup)                   |
| **Image registry**      | Docker Hub default                  | Configurable (quay.io, docker.io)     |
| **Maturity**            | Very mature, large ecosystem        | Growing rapidly                       |

> **Recommendation:** Use **Docker** if you need Docker Desktop integration or `docker compose`. Use **Podman** for a more secure, daemonless environment.

---

## Troubleshooting

| Problem | Solution |
|---|---|
| Docker daemon not running on WSL | `sudo service docker start` |
| Port 5432 already in use | Check with `sudo lsof -i :5432`; remap with `-p 5433:5432` |
| pgAdmin can't connect via `localhost` | Run `hostname -I` and use that IP as the Host |
| Podman: image short-name prompt | Use full path: `docker.io/library/postgres:19beta1` |
| Container exits immediately | Inspect with `docker logs pg19` or `podman logs pg19` |

---

