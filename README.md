# Nehemiah

Self-hosted project coordination engine for small engineering teams working with humans and coding agents.

Nehemiah tracks project vision, architectural decisions, task dependency graphs, GitHub webhook evidence, and release readiness separately from raw task completion. A deterministic core enforces DAG validity, critical path calculation, blocker fan-out, and risk scoring; LLM providers are strictly optional and isolated behind a provider-neutral adapter boundary.

```text
OBSERVE -> UNDERSTAND -> PLAN -> ASSIGN -> VERIFY -> ADAPT
```

## What It Does

- **Durable project state:** stores project vision (premise, outcome, core workflow, must/should/nice/excluded scope), an audited decision log with superseding revisions, and structured project memory with internal citations.
- **Deterministic dependency graph:** task decomposition (manual or LLM-assisted) is validated against a strict schema; cycles and unknown dependencies are rejected by `packages/core`.
- **Guarded task lifecycle:** tracks `IN_PROGRESS -> IMPLEMENTED -> VERIFIED -> INTEGRATED -> SHIPPED` with explicit verification evidence. Release readiness is computed independently of implementation progress.
- **Explainable assignments & risk engine:** scores task assignments by role, skills, availability, active load, blockers, and critical path. Risk scores carry weights, history, and human-readable deltas.
- **GitHub webhook ingestion:** verifies webhook signatures, stores events in a durable PostgreSQL inbox with bounded retries, and extracts PR, review, CI check, workflow, stale-branch, and late-change signals.
- **Discord Mission Control:** maintains a single updated status board in Discord instead of spamming channels, with commands for status, blockers, scope cuts (`/producer what-now`, `/producer why`, `/producer cut-scope`), workload previews, and deadline/Game Jam stages (`exploration`, `production`, `scope lock`, `feature freeze`, `ship mode`).
- **Operational defaults:** PostgreSQL 18 for production (in-memory driver for local dev/tests), `/health`, `/ready`, `/operations/metrics`, request correlation IDs, and redact-safe JSON logs.

## Optional, Provider-Neutral AI Layer

Nehemiah runs without any API key or external LLM dependency:

- Local development and tests default to a deterministic `FakeProvider`.
- `AI_PROVIDER=none` disables all model calls; AI-only operations return `PROVIDER_NOT_CONFIGURED` while the entire deterministic domain, GitHub ingestion, risk engine, and Discord workflows continue working.
- Production defaults to `AI_PROVIDER=none` unless explicitly configured.
- Supported adapters when enabled: OpenAI, Google Gemini, Anthropic Claude, DeepSeek, OpenRouter, Ollama, and generic OpenAI-compatible endpoints.
- All provider SDKs, streaming, tool calling, structured output parsing, and timeouts are isolated inside `packages/llm`; `packages/core` imports no vendor SDKs.

See [docs/ai-providers.md](docs/ai-providers.md).

## Quick Start (No Keys Required)

Requires Node.js 24 and pnpm 11.21.0.

```bash
corepack enable
corepack prepare pnpm@11.21.0 --activate
pnpm install --frozen-lockfile
pnpm dev:api
```

Verify locally:

```bash
curl http://localhost:3000/health
curl http://localhost:3000/ready
curl http://localhost:3000/operations/metrics
```

Development starts with `FakeProvider`. Set `AI_PROVIDER=none` to verify strict zero-provider execution.

## Demo Mode

Demo mode runs without Discord, GitHub, PostgreSQL, or an LLM provider. Set `DEMO_MODE=true`, start the API, and seed a sample workspace:

```bash
curl -X POST http://localhost:3000/v1/demo/bootstrap \
  -H "content-type: application/json" \
  -H "x-nehemiah-internal-token: $INTERNAL_API_TOKEN" \
  -d '{"discordGuildId":"demo","ownerExternalUserId":"owner","ownerDisplayName":"Demo Owner"}'
```

This seeds a team, milestones, dependency graph, simulated GitHub PR activity, an active blocker, decisions, and two risk snapshots so you can exercise `/producer what-now`, Mission Control, scope cuts, and release readiness immediately (or `/project demo` inside Discord).

## Self-Hosting

Copy `.env.example` to `.env` and set production secrets:

```dotenv
STORAGE_DRIVER=postgres
DATABASE_URL=postgresql://nehemiah:replace-with-a-long-random-database-password@localhost:5432/nehemiah
AI_PROVIDER=none
INTERNAL_API_TOKEN=replace-with-a-long-random-secret
POSTGRES_PASSWORD=replace-with-a-long-random-database-password
```

Run the API, migration step, webhook worker, and PostgreSQL via Docker Compose:

```bash
docker compose up --build -d
```

The API binds to `127.0.0.1:3000` by default; expose it only behind a TLS reverse proxy. Include the Discord gateway adapter with:

```bash
docker compose --profile discord up --build -d
```

The API and worker must share the same PostgreSQL instance; the in-memory driver is single-process and ephemeral. Migrations run as a dedicated step rather than on every replica boot. See [docs/self-hosting.md](docs/self-hosting.md) for host-native setup, Discord command registration (`pnpm discord:deploy`), and GitHub App webhook wiring.

## Discord Commands

- `/project setup|status|mission-control|decisions|demo`
- `/team join|preferences`
- `/task mine|update`
- `/producer ask|what-now|why|cut-scope`
- `/blocker add|list|resolve`

Sensitive actions are re-authorized in the application layer; Discord channel visibility and default role settings are never treated as a security boundary.

## Verification

```bash
pnpm format:check
pnpm lint
pnpm typecheck
pnpm test
pnpm build
pnpm validate
```

## Repository Layout

```text
apps/api            HTTP composition root and application services
apps/discord        Discord gateway adapter
apps/worker         Durable GitHub webhook worker
packages/core       Transport- and provider-neutral deterministic domain
packages/database   PostgreSQL migrations, repositories, webhook inbox
packages/github     Webhook signature verification, event normalization, retries
packages/llm        Provider-neutral LLM boundary and adapters
packages/discord-kit Command definitions, interaction handlers, API client
packages/config     Validated runtime configuration
packages/observability Structured logging and operational metrics
packages/shared     Shared primitives
```

## Documentation

- [Architecture](docs/architecture.md)
- [Product concepts](docs/concepts.md)
- [Domain model](docs/domain-model.md)
- [Game Jam mode](docs/game-jam.md)
- [Task lifecycle and evidence](docs/task-lifecycle.md)
- [Risk model](docs/risk-model.md)
- [Permissions](docs/permissions.md)
- [Discord App setup](docs/discord-app.md)
- [GitHub App setup](docs/github-app.md)
- [AI providers](docs/ai-providers.md)
- [Self-hosting](docs/self-hosting.md)
- [Operations and recovery](docs/operations.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Development](docs/development.md)
- [Security](SECURITY.md)
- [v1.0.0 release notes](docs/release-notes-v1.0.0.md)
- [Changelog](CHANGELOG.md)
- [Roadmap](docs/roadmap.md)

## Status & License

`v1.0.0`: initial public API and schema baseline for self-hosted small-team deployments. Not a managed SaaS and not designed for multi-region high-throughput clusters; known limits are documented in [docs/release-notes-v1.0.0.md](docs/release-notes-v1.0.0.md) and [docs/roadmap.md](docs/roadmap.md).

Licensed under GNU AGPLv3. See [LICENSE](LICENSE).
