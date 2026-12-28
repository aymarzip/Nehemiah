# Architecture (v1.0.0)

Nehemiah is a modular TypeScript monolith with three process entry points (`apps/api`, `apps/worker`, `apps/discord`). Deterministic project state and validation live in `packages/core`, separate from transport adapters, persistence, and optional LLM providers.

## Context

```mermaid
flowchart LR
  Human["Team Member"] --> Discord["Discord App"]
  Discord -->|"internal HTTP"| API["Nehemiah API"]
  GitHub["GitHub App"] -->|"signed webhook"| API
  API --> Core["Deterministic Core"]
  API --> Store[("PostgreSQL / memory")]
  API --> LLM["Optional LLM Provider"]
  API --> Inbox[("Webhook inbox")]
  Worker["Background Worker"] --> Inbox
  Worker --> Store
```

Discord is an interface adapter; GitHub and LLM providers are external integrations. None of them belongs to the domain model.

## Modules

| Module                   | Responsibility                                                               | Allowed dependencies                    |
| ------------------------ | ---------------------------------------------------------------------------- | --------------------------------------- |
| `packages/core`          | Entities, `TaskGraph`, lifecycle, risk, health, deadline, permissions, ports | standard library                        |
| `packages/database`      | In-memory and PostgreSQL stores, migrations, webhook inbox                   | github, `pg`                            |
| `packages/github`        | Signature verification, event mapping, bounded retry processor               | standard library                        |
| `packages/llm`           | Provider-neutral contract, registry, `FakeProvider`, vendor adapters         | `fetch`, provider-neutral DTOs          |
| `packages/discord-kit`   | Slash commands, modals, interaction handler, HTTP client                     | `discord.js`                            |
| `packages/config`        | Zod-validated runtime configuration                                          | `zod`                                   |
| `packages/observability` | Structured logs and secret redaction                                         | `pino`                                  |
| `packages/shared`        | Clock, IDs, `Result`, and shared error primitives                            | standard library                        |
| `apps/api`               | HTTP composition root and application services                               | internal packages                       |
| `apps/discord`           | Discord gateway process                                                      | config, discord-kit, observability      |
| `apps/worker`            | Durable GitHub inbox worker                                                  | config, database, github, observability |

Dependencies point inward: `packages/core` never imports adapters or vendor SDKs.

## Request Flow

```mermaid
sequenceDiagram
  actor U as Discord user
  participant D as Discord adapter
  participant A as API
  participant C as Core services
  participant P as ProjectStore
  participant L as LLM registry

  U->>D: /project status
  D->>A: GET /v1/projects/by-guild/:id/status
  A->>P: project + tasks + evidence
  P-->>A: persisted records
  A->>C: ProjectDirector.analyze(...)
  C-->>A: graph + health + deadline + risk
  A-->>D: deterministic status view
  D-->>U: Discord embed

  U->>D: /producer ask
  D->>A: question
  A->>C: deterministic status first
  A->>L: trusted context + untrusted question
  alt provider configured
    L-->>A: normalized response
    A-->>D: answer + provider id
  else no provider
    L-->>A: provider_not_configured
    A-->>D: HTTP 503, deterministic features remain available
  end
```

The API always computes project status deterministically before invoking an LLM.

## GitHub Webhook Pipeline

```mermaid
flowchart TD
  Raw["Raw HTTP body + headers"] --> HMAC{"Valid HMAC-SHA256?"}
  HMAC -->|no| Reject["401 INVALID_SIGNATURE"]
  HMAC -->|yes| Header["Validate event + delivery id"]
  Header --> Inbox["Insert by X-GitHub-Delivery"]
  Inbox -->|duplicate| Duplicate["202 duplicate"]
  Inbox -->|new| Queue["PENDING"]
  Queue --> Claim["Worker claim: SKIP LOCKED"]
  Claim --> Map["Map to typed GitHubSignal"]
  Map --> Handler["Retry-safe handler transaction"]
  Handler --> Event[("project_events: untrusted_external")]
  Handler -->|error| Retry["Exponential retry, max 5 attempts"]
```

In memory mode, the API processes webhooks inline. A standalone memory worker has its own isolated inbox and is intended only for local smoke tests. In PostgreSQL mode, the API persists events into the shared inbox table and the worker claims and processes them safely.

## Trust Boundaries

### Discord -> API

- All Discord interactions are treated as untrusted user input.
- The Discord adapter requests only `GatewayIntentBits.Guilds` and application commands.
- API DTOs are validated independently of the Discord client.
- In production, every `/v1/*` route requires `x-nehemiah-internal-token` checked in constant time.
- Setup checks `ManageGuild` plus server-side workspace checks; task updates enforce task ownership.

### GitHub -> API

- `X-Hub-Signature-256` is verified against the raw request body before `JSON.parse`.
- Unsupported event types are ignored rather than routed to a catch-all handler.
- Payloads are tagged `untrusted_external`; normalized signals are persisted to `project_events` and never treated as trusted prompts.
- `X-GitHub-Delivery` deduplicates redeliveries.

### API -> LLM

- `packages/core` has no knowledge of providers, models, API keys, or SDK types.
- An empty registry is valid; AI routes fail cleanly with `provider_not_configured`.
- Provider capabilities are checked prior to transport calls.
- Structured project state goes in the system context; user questions remain isolated in an untrusted user message.

### Runtime -> PostgreSQL

- All queries are parameterized.
- Migrations run atomically under an advisory lock and are tracked in `nehemiah_migrations`.
- Inbox claims use `FOR UPDATE SKIP LOCKED` and recover expired leases.

## Data Model and Runtime Topology

The PostgreSQL schema stores workspaces, projects, vision revisions, team members, milestones, tasks, dependencies, evidence, decisions, blockers, assignments, risk snapshots, checkpoints, integrations, project events, structured memory, GitHub installations/repositories, and the webhook inbox.

Minimal local demo: a single `apps/api` process with in-memory storage and `FakeProvider` or `AI_PROVIDER=none`.

Durable production topology:

- `apps/api`: HTTP API and webhook ingestion
- `apps/worker`: asynchronous webhook processing
- `apps/discord`: Discord gateway
- PostgreSQL 18: shared durable store

Redis is intentionally omitted in v1.0: PostgreSQL handles locking and queue semantics via the inbox table.

## Operational Defaults

- Node.js 24, strict TypeScript, ESM, pnpm workspaces
- Fastify 1 MiB body limit and `trustProxy: false` by default
- Structured Pino logging with secret redaction
- Graceful `SIGINT`/`SIGTERM` shutdown across all processes
- Deterministic test suite with zero network calls or live credentials

See [roadmap.md](roadmap.md) for current limits and [SECURITY.md](../SECURITY.md) for security assumptions.
