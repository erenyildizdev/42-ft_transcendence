# Deployment and observability

[Back to README](../README.md)

The checked-in stack describes a containerized development environment. The frontend runs the Vite development server, the backend exposes a Node inspector, and the proxy mounts a self-signed certificate from the checkout. The topology and instructions are source-derived. Docker startup and browser integration were unavailable during this review.

## Services and network

| Service | Build or image | Listener and routing in the repository |
| --- | --- | --- |
| `nginx` | `nginx:latest` | Host `4043` → container `443`. TLS entry point for browser traffic. |
| `backend` | Node 20 image and Prisma Client generation | Fastify on container `3000`. Node inspector bound to `0.0.0.0:9229` and published on host `9229` by Compose. |
| `frontend` | Node 20 image and Vite dev command | Container `5173`, reached through Nginx. |
| `prometheus` | `prom/prometheus:latest` | Host `9090` → container `9090`. |
| `grafana` | `grafana/grafana:latest` | Host `3000` → container `3000`. |
| `node_exporter` | `prom/node-exporter:latest` | Map declares `9101:9101`. The command does not configure a listener on `9101`. |

```mermaid
flowchart LR
    Browser["Browser"]
    subgraph Network["transcendence_network · bridge"]
        Nginx["nginx · container 443"]
        Backend["backend · Fastify 3000"]
        Frontend["frontend · Vite 5173"]
        Prom["prometheus · 9090"]
        Graf["grafana · 3000"]
        Export["node_exporter · mapping 9101"]
    end
    Browser -->|HTTPS host 4043| Nginx
    Nginx -->|API, uploads and socket upgrade| Backend
    Nginx -->|SPA and HMR| Frontend
    Browser -->|Host 3000| Graf
    Prom -.->|Configured scrape| Export
    Graf -.->|Configured query on 9092| Prom
    Env["Local backend env file"] --> Backend
    GrafSecrets["Grafana credential files"] --> Graf
    DB[("SQLite and avatar bind mount")] --- Backend
    Data[("prometheus-data")] --- Prom
    DashData[("grafana-data")] --- Graf
    Metrics[("db-metrics")] --- Export
```

Nginx sends `/api/` and `/uploads/` to the backend. It forwards upgraded connections on `/api/socket.io` and Vite's `/vite-hmr/` paths. Requests under `/` reach the Vite server. Application URLs therefore share the HTTPS origin at `https://localhost:4043` in the intended local setup.

The two app services bind-mount source and mount separate anonymous `node_modules` volumes. SQLite's file depends on `DATABASE_URL` and is normally relative to the Prisma schema for a relative SQLite URL. Avatar files go under `backend/uploads/avatars`. Prometheus and Grafana use the named `prometheus-data` and `grafana-data` volumes. `db-metrics` is mounted as the exporter textfile directory.

[Compose file](../docker-compose.yml) · [Nginx](../nginx/nginx.conf) · [Backend Dockerfile](../backend/Dockerfile) · [Frontend Dockerfile](../frontend/Dockerfile)

## Local prerequisites and configuration

Use Docker Engine with the Compose plugin and an isolated checkout with its own writable storage. The container builds use Node 20 and install from the manifests. The repository has no npm lockfiles. The certificate helper expects OpenSSL and a Linux-compatible shell environment. Review the checked-in configuration before startup. Keep the inspector and monitoring ports limited to the local machine or disabled in a temporary local override.

| Name or path | Used for |
| --- | --- |
| `secrets/.env` | Backend Compose `env_file`. Also declared as `backend_env` in Compose secrets but only the env file is wired to the backend. |
| `JWT_SECRET` | Signing and verifying application access tokens. Use a fresh local value. |
| `DATABASE_URL` | Prisma SQLite file URL. Use a fresh, disposable database for a first run. |
| `CORS_ORIGINS` | Comma-separated allowlist used by Fastify and Socket.IO. Use the intended browser origin. |
| `secrets/GFuser` and `secrets/GFpass` | Grafana credential files requested by the full Compose stack. |
| `nginx/ssl/self-signed.crt` and `nginx/ssl/self-signed.key` | Certificate and private key mounted by Nginx. Generate an independent local pair in the isolated copy. |

The tracked development certificate expired on October 13, 2026. Its paired key is already visible in the public source history and is unsuitable for use as a secret. The intended deployment scope could not be established. Replace the key wherever it was reused. Removing a file in a later commit leaves the earlier copy accessible. The certificate helper skips generation when the expected certificate already exists.

After provisioning local configuration and fresh TLS files, the source-derived startup sequence for the three app services is below. These commands assume a local override has bound the HTTPS host port to loopback and disabled the published inspector.

```sh
docker compose up --build -d nginx backend frontend
docker compose exec backend npx prisma migrate dev
docker compose logs backend nginx frontend
```

Then open `https://localhost:4043` with the isolated development certificate trusted by the local browser. The migration step requires a disposable database. The checked-in SQL is missing two declarations required by the current Prisma schema. Review the [migration findings](database.md#migration-sequence) before relying on a fresh setup. A normal shutdown is `docker compose down`. The Makefile's `up` and `db` paths clean volumes or reset database and avatar state. `docker-clean` runs a broader Docker cleanup.

[Makefile](../Makefile) · [Certificate helper](../init-ssl.sh) · [Backend initialization](../backend/server.js)

## Observability data flow

```mermaid
flowchart LR
    Text["db-metrics · textfile volume"] --> Exporter["Node Exporter"]
    Exporter -.->|Configured target node_exporter:9101| Prom["Prometheus · 1 s scrape interval"]
    Prom --> Disk[("Prometheus TSDB · 30 days")]
    Prom --> Rule["CPU alert · above 90% for 10 s"]
    Prom -.->|Configured datasource prometheus:9092| Grafana["Grafana"]
    Grafana --> CPU["Node Exporter Full dashboard"]
    Grafana --> Users["User Count · sqlite_user_rows_total"]
```

Prometheus loads `alerts.yml`, sets 30-day storage retention and enables its lifecycle endpoint. The CPU rule uses the five-minute rate of idle CPU time and triggers after 10 seconds over its threshold. Compose specifies no Alertmanager. Grafana provisions the Node Exporter Full and User Count dashboards and disables self-registration.

The checked-in datasource points to `http://prometheus:9092` while Compose maps `9090:9090` and supplies no `9092` listener setting. The exporter scrape target also needs listener verification. The User Count panel queries `sqlite_user_rows_total`, but the tree contains no producer for that metric and no Fastify metrics endpoint. Dashboard JSON parsed locally. Scraping, panel data, and alert delivery remain runtime-unverified.

[Prometheus configuration](../devops/prometheus/) · [Grafana provisioning](../devops/grafana/provisioning/) · [Dashboards](../devops/grafana/dashboards/)
