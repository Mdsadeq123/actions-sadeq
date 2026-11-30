# Todo App

A task manager with a React + TypeScript frontend, a Spring Boot REST API and PostgreSQL. You can create, edit, complete, search, filter and delete tasks.

## Live application

- Frontend: https://todo-frontend-sadeq.vercel.app
- Backend: https://todo-backend-sadeq.vercel.app
- Health check: https://todo-backend-sadeq.vercel.app/actuator/health

## Repository structure

```text
.github/workflows/
  frontend-cicd.yaml     Frontend pipeline
  backend-cicd.yaml      Backend pipeline
frontend/                React, TypeScript, Vite, Dockerfile, vercel.json
backend/                 Spring Boot, Maven, Flyway, Dockerfile, Dockerfile.vercel, vercel.json
compose.yaml             Local full-stack setup
.env.example             Example local settings
```

## Run locally with Docker

Requires Docker Desktop.

1. Copy `.env.example` to `.env` and set `DB_PASSWORD`.
2. Start the application:

```bash
docker compose up --build
```

3. Open http://localhost:5173 (API: http://localhost:8080).

```bash
docker compose down      # stop, keep data
docker compose down -v   # stop and delete database data
```

Database data is stored in a Docker volume.

## API

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/todos` | List tasks |
| GET | `/api/todos/{id}` | Get one task |
| POST | `/api/todos` | Create a task |
| PUT | `/api/todos/{id}` | Update a task |
| PATCH | `/api/todos/{id}/completion` | Change completion |
| DELETE | `/api/todos/{id}` | Delete a task |

## CI/CD architecture

```text
Pull request to main   -> test and build -> Docker image check
Push or merge to main  -> test and build -> Docker image check -> deploy to Vercel
```

| Pipeline | Steps |
|---|---|
| Frontend | Node 22, `npm ci`, lint, tests if present, build, Docker check, deploy |
| Backend | Java 21, Maven dependencies, `verify` with PostgreSQL 17, Docker health check, deploy |

### Triggers

- Pull requests to `main`: validation only, no deployment.
- Pushes to `main` (including merges): validation, then deployment.
- Manual: `workflow_dispatch` (deploys only from `main`).
- Path filters: each pipeline runs only for its own folder or workflow file.

### Deployment

- Vercel Git auto-deployment is disabled in each `vercel.json`.
- Deployment uses the Vercel CLI and runs only if the test job succeeds.
- The frontend is deployed as a Vite project, the backend with Vercel's Container runtime.
- During deployment, the workflows replace the local development addresses with the live URLs. Source files are not changed.
- npm and Maven dependencies are cached.
- The deployed backend uses an external PostgreSQL database on Neon, so data persists across redeployments.

## Configuration

### GitHub Actions secrets

`VERCEL_TOKEN`, `VERCEL_ORG_ID`, `VERCEL_BACKEND_PROJECT_ID`, `VERCEL_FRONTEND_PROJECT_ID`

### GitHub Actions variables

`BACKEND_URL`, `FRONTEND_URL`

### Vercel backend environment variables

`SPRING_DATASOURCE_URL`, `DB_USERNAME`, `DB_PASSWORD`, `PORT`, `SERVER_PORT`, `SERVER_ADDRESS`

### Local environment

`DB_PASSWORD` in `.env` (never commit this file).