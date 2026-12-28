# Local Development

## Requirements

- Node.js `>=24 <25`
- pnpm `>=11 <12` (pinned `11.21.0`)
- Docker with Compose plugin (for PostgreSQL 18)
- Git

No LLM API key is required for local development or testing.

## Setup

```bash
corepack enable
corepack prepare pnpm@11.21.0 --activate
pnpm install --frozen-lockfile
```

Use pnpm only and keep the root `pnpm-lock.yaml` as the single lockfile.

## Environment Configuration

Dev, start, Discord deploy, and database scripts load the optional root `.env` via `--env-file-if-exists=../../.env`. Copy `.env.example` to `.env` for persistent local settings or export variables directly in your shell. Explicit environment variables override `.env`. Never commit `.env`.

### Common Variables

| Variable                  | Default       | Purpose                                         |
| ------------------------- | ------------- | ----------------------------------------------- |
| `NODE_ENV`                | `development` | `development`, `test`, or `production`          |
| `LOG_LEVEL`               | `info`        | Pino log level (including `silent`)             |
| `HOST`                    | `127.0.0.1`   | API bind host; set explicitly for containers    |
| `PORT`                    | `3000`        | API port                                        |
| `STORAGE_DRIVER`          | `memory`      | `memory` or `postgres`                          |
| `DATABASE_URL`            | -             | Required when `STORAGE_DRIVER=postgres`         |
| `DATABASE_POOL_SIZE`      | `10`          | 1-100 connections                               |
| `INTERNAL_API_TOKEN`      | -             | API <-> Discord shared secret; required in prod |
| `WORKER_POLL_INTERVAL_MS` | `1000`        | 100-60000 ms                                    |
| `WORKER_BATCH_SIZE`       | `20`          | 1-500 events per batch                          |

See [ai-providers.md](ai-providers.md) for provider environment variables.

## Zero-Key Demo

```bash
pnpm dev:api
```

Development defaults to in-memory storage and `FakeProvider`:

```bash
curl http://localhost:3000/health
```

To run strictly without any AI provider:

```bash
AI_PROVIDER=none pnpm dev:api
```

PowerShell:

```powershell
$env:AI_PROVIDER = "none"
pnpm dev:api
```

All deterministic endpoints (`/health`, setup, team, tasks, status, graph, risk, memory) remain operational; `/v1/producer/ask` returns HTTP 503 with `PROVIDER_NOT_CONFIGURED`. `/health` reports liveness and config state; `/ready` verifies storage reachability.

## PostgreSQL

```bash
docker compose up -d postgres
```

Set `POSTGRES_PASSWORD` in `.env` first, then run migrations and seed data:

```bash
export STORAGE_DRIVER=postgres
export DATABASE_URL=postgresql://nehemiah:replace-with-a-long-random-database-password@localhost:5432/nehemiah
pnpm db:migrate
pnpm db:seed
```

### Migrations

- SQL files in `packages/database/migrations/NNN_name.sql` apply in lexicographical order.
- Applied files are tracked in `nehemiah_migrations`.
- An advisory lock prevents concurrent migration races, and each file runs in its own transaction.
- Re-running `pnpm db:migrate` is idempotent and prints `Database is already up to date.`
- Always add a new numbered migration rather than editing an applied one.

## Running Processes

Start each process with matching storage settings:

```bash
pnpm dev:api
pnpm dev:worker
pnpm dev:discord
```

Or run `pnpm dev` if Discord credentials are configured (`apps/discord` exits early without `DISCORD_TOKEN` and `DISCORD_APPLICATION_ID`).

Production-style run after compiling:

```bash
pnpm build
pnpm start:api
pnpm start:worker
pnpm start:discord
```

Use PostgreSQL when running `apps/worker` alongside `apps/api`; in memory mode each process has an isolated inbox.

## HTTP Endpoints

| Method & path                               | Purpose                               |
| ------------------------------------------- | ------------------------------------- |
| `GET /health`                               | Liveness, version, storage, AI status |
| `GET /ready`                                | Storage readiness                     |
| `POST /v1/projects/setup`                   | Create workspace, project, and owner  |
| `GET /v1/projects/by-guild/:guildId/status` | Health, phase, risk, critical path    |
| `POST /v1/team/join`                        | Register team member profile          |
| `GET /v1/tasks/mine`                        | List assigned tasks                   |
| `POST /v1/projects/:projectId/tasks`        | Create task                           |
| `POST /v1/tasks/:taskId/dependencies`       | Add dependency edge                   |
| `PATCH /v1/tasks/:taskId/status`            | Guarded lifecycle transition          |
| `POST /v1/producer/ask`                     | Optional LLM-assisted query           |
| `POST/GET /v1/projects/:projectId/memory`   | Structured project memory             |
| `POST /integrations/webhooks/github`        | Signed GitHub webhook ingestion       |

When `INTERNAL_API_TOKEN` is set, `/v1/*` routes require `x-nehemiah-internal-token`. In local development without a token, keep `HOST=127.0.0.1` and never expose the port externally.

## Verification

```bash
pnpm format:check
pnpm lint
pnpm typecheck
pnpm test
pnpm build
pnpm validate
```

Additional test commands:

```bash
pnpm test:unit
pnpm test:integration
pnpm test:coverage
pnpm format
```

Tests run against in-memory/`pg-mem` stores, injected HTTP transports, and `FakeProvider` with no external network calls.

## Common Errors

- `DATABASE_URL is required`: `STORAGE_DRIVER=postgres` is set without `DATABASE_URL`.
- `INTERNAL_API_TOKEN is required in production`: configure a random service token.
- `No AI provider is configured`: expected under `AI_PROVIDER=none`.
- Discord `401`: `INTERNAL_API_TOKEN` mismatch between `apps/api` and `apps/discord`.
- GitHub `INVALID_SIGNATURE`: reverse proxy modified the raw body or `GITHUB_WEBHOOK_SECRET` does not match.

## CI Parity

CI runs Node 24, pnpm 11.21.0, `--frozen-lockfile`, PostgreSQL 18, and all `pnpm validate` checks plus double-applying migrations against a fresh database.
