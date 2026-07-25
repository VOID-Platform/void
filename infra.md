# VOID Infrastructure

> Detailed infrastructure documentation for the VOID platform.

---

## Overview

VOID uses Docker Compose to orchestrate all platform services. The infrastructure repository contains no application source code — only orchestration configuration.

---

## Directory Structure

```
void/
├── docker-compose.yml              # Main orchestration file
├── .env.sample                     # Environment configuration template
├── README.md                       # Quick start guide
├── infra.md                        # This file
│
└── signoz/                         # SigNoz configuration
    ├── ingester/
    │   ├── ingester.yaml           # OpenTelemetry collector config
    │   └── opamp.yaml              # OpAMP server config
    ├── telemetrystore/
    │   └── clickhouse/
    │       ├── config-0-0.yaml     # ClickHouse server config
    │       └── functions.yaml      # ClickHouse user functions
    └── telemetrykeeper/
        └── clickhousekeeper/
            └── keeper-0.yaml       # ClickHouse Keeper config
```

---

## Docker Images

All application images are published to GitHub Container Registry:

| Image | Source Repository |
|-------|-------------------|
| `ghcr.io/void-hq/void-server:latest` | [void-server](https://github.com/void-hq/void-server) |
| `ghcr.io/void-hq/void-demo:latest` | [void-demo](https://github.com/void-hq/void-demo) |
| `ghcr.io/void-hq/void-docs:latest` | [void-docs](https://github.com/void-hq/void-docs) |

Infrastructure images are pulled from Docker Hub:

| Image | Purpose |
|-------|---------|
| `postgres:16-alpine` | Primary database |
| `redis:7-alpine` | Queue backend |
| `clickhouse/clickhouse-server:25.12.5` | Telemetry storage |
| `clickhouse/clickhouse-keeper:25.12.5` | ClickHouse coordination |
| `signoz/signoz:latest` | Observability dashboard |
| `signoz/signoz-otel-collector:latest` | OTLP receiver |

---

## Service Details

### void-server-api

The main REST API service.

- **Port:** 3001
- **Health:** `GET /health`
- **Environment Variables:**
  - `SERVICE=api`
  - `DATABASE_URL`
  - `REDIS_URL`
  - `NODE_API_PORT`

### void-server-worker

Processes incidents from the BullMQ queue:

1. Runs AI evaluator (Python/Gemini)
2. Determines if incident should be promoted
3. Runs issue agent for engineering reports
4. Generates GitHub issues

- **No exposed ports** (internal worker)
- **Environment Variables:**
  - `SERVICE=worker`
  - `DATABASE_URL`
  - `REDIS_URL`
  - `GOOGLE_API_KEY`

### void-server-sampling

Processes sampled healthy executions:

1. Runs evaluator on sampled data
2. Promotes suspicious samples to incident pipeline
3. Enables detection of rare failure modes

- **No exposed ports** (internal worker)
- **Environment Variables:**
  - `SERVICE=sampling-consumer`
  - `DATABASE_URL`
  - `REDIS_URL`
  - `GOOGLE_API_KEY`

### void-demo

Next.js interactive demo application.

- **Port:** 3000
- **Features:** Keynote presentation, live incident reconstruction

### void-docs

Static documentation site served by nginx.

- **Port:** 80
- **SPA routing:** Client-side routing with nginx fallback

### PostgreSQL

Primary database for incidents and reports.

- **Port:** 5432
- **Database:** `void_db`
- **Volume:** `postgres-data`

### Redis

Queue backend for BullMQ workers.

- **Port:** 6379
- **Volume:** `redis-data`

### SigNoz

Full observability stack:

- **Dashboard:** http://localhost:8080
- **OTLP gRPC:** http://localhost:4317
- **OTLP HTTP:** http://localhost:4318

#### SigNoz Components

| Component | Purpose |
|-----------|---------|
| `signoz` | Main dashboard application |
| `signoz-otel-collector` | Receives and processes telemetry |
| `signoz-clickhouse` | Stores traces, logs, metrics |
| `signoz-clickhouse-keeper` | ClickHouse coordination |
| `signoz-metastore` | SigNoz metadata storage |
| `signoz-migrator` | Database migrations |
| `signoz-clickhouse-user-scripts` | Downloads histogram functions |

---

## Volumes

| Volume | Mount Point | Purpose |
|--------|-------------|---------|
| `postgres-data` | `/var/lib/postgresql/data` | PostgreSQL data |
| `redis-data` | `/data` | Redis persistence |
| `signoz-metastore-data` | `/var/lib/postgresql/data` | SigNoz metadata |
| `signoz-clickhouse-data` | `/var/lib/clickhouse` | ClickHouse data |
| `signoz-clickhouse-keeper-data` | `/var/lib/clickhouse-keeper` | ClickHouse keeper |
| `signoz-clickhouse-user-scripts` | `/var/lib/clickhouse/user_scripts` | ClickHouse functions |
| `void-storage` | `/app/storage` | Server artifacts |

---

## Networking

All services communicate via the default Docker Compose network.

Service names resolve automatically:

```
postgres          → void-postgres:5432
redis             → void-redis:6379
signoz-clickhouse → void-signoz-clickhouse:9000
```

---

## Environment Variables

See `.env.sample` for all available configuration.

### Required

| Variable | Description |
|----------|-------------|
| `GOOGLE_API_KEY` | Google Gemini API key for AI evaluation |

### Optional (with defaults)

| Variable | Default | Description |
|----------|---------|-------------|
| `POSTGRES_USER` | `void` | PostgreSQL username |
| `POSTGRES_PASSWORD` | `voidpass` | PostgreSQL password |
| `POSTGRES_DB` | `void_db` | PostgreSQL database name |
| `POSTGRES_PORT` | `5432` | PostgreSQL exposed port |
| `REDIS_PORT` | `6379` | Redis exposed port |
| `VOID_SERVER_PORT` | `3001` | API exposed port |
| `VOID_DEMO_PORT` | `3000` | Demo exposed port |
| `VOID_DOCS_PORT` | `80` | Docs exposed port |
| `SIGNOZ_PORT` | `8080` | SigNoz dashboard port |

---

## Troubleshooting

### Container won't start

Check logs:

```bash
docker compose logs <service-name>
```

### Database connection refused

Ensure PostgreSQL is healthy:

```bash
docker compose ps postgres
```

### SigNoz not receiving telemetry

1. Verify OTLP collector is running
2. For SDKs on the host machine, use `http://localhost:4318/v1/traces`
3. For SDKs running inside Compose services, use `http://signoz-otel-collector:4318/v1/traces`
4. Ensure no firewall blocking ports 4317/4318

### Memory issues

SigNoz requires significant memory. If containers are OOM-killed:

```bash
# Increase Docker memory limit to 8GB+
# Or reduce SigNoz resource usage
```

---

## Backup & Restore

### PostgreSQL

```bash
# Backup
docker compose exec -T postgres sh -c 'pg_dump -U "$POSTGRES_USER" "$POSTGRES_DB"' > backup.sql

# Restore
docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" "$POSTGRES_DB"' < backup.sql
```

### Redis

```bash
# Backup
docker compose exec redis redis-cli BGSAVE
while docker compose exec redis redis-cli LASTSAVE | xargs -I{} sh -c 'test "$(date +%s)" -lt "{}"'; do sleep 1; done
docker cp void-redis:/data/dump.rdb ./redis-backup.rdb

# Restore
docker compose stop redis
docker cp ./redis-backup.rdb void-redis:/data/dump.rdb
docker compose start redis
```

---

## Upgrading

```bash
# Pull latest images
docker compose pull

# Recreate containers with new images
docker compose up -d

# Clean old images
docker image prune -f
```

---

## Security Notes

- Change default passwords in production
- Never commit `.env` with real secrets
- Redis and PostgreSQL are exposed on all host interfaces by default — bind to 127.0.0.1 in port mappings or enforce authentication alongside an external firewall
- PostgreSQL uses default credentials (`void`/`voidpass`) — change before production use
- SigNoz dashboard has no authentication by default — add reverse proxy with auth for production
