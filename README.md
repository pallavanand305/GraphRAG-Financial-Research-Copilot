# GraphRAG Financial Research Copilot

A monorepo-style project for a financial research assistant using a GraphRAG-style architecture (API + worker + supporting data stores/services).

## What it does

- Contains two application services in `apps/`:
  - `apps/api` (API service)
  - `apps/worker` (background/processing worker)
- Provides a local development stack via Docker Compose including Postgres, Qdrant, Neo4j, Redis, MinIO, LocalStack (SQS), MLflow, Prometheus, and Grafana.
- Includes Python project configuration (`pyproject.toml`) and tests.

## Tech stack

- Python (configured via `pyproject.toml`)
- Docker / Docker Compose
- Postgres, Qdrant, Neo4j, Redis
- MinIO, LocalStack (SQS)
- MLflow, Prometheus, Grafana

## Project layout

- `apps/api/` – API service
- `apps/worker/` – worker service
- `tests/` – tests
- `docker-compose.yml` – local stack
- `Makefile` – development commands
- `.env.example` – environment variable template

## Setup

### Prerequisites

- Docker and Docker Compose
- Python 3.x (for local development outside containers)

### Configure

```bash
copy .env.example .env
```

## Run

```bash
docker compose up --build
```

The compose file maps the API service to port `8000` by default.

## Usage example

Once running, check the API service docs or health endpoint exposed by the API app:

```bash
curl http://localhost:8000/docs
```

## Tests

```bash
pytest
```
