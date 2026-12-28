# Contributing to Nehemiah

Contributions should keep the deterministic core strict and preserve explicit integration boundaries.

## Before You Start

1. Read [docs/architecture.md](docs/architecture.md), [docs/domain-model.md](docs/domain-model.md), and [SECURITY.md](SECURITY.md).
2. For substantial changes, open an issue or short design note covering the problem, invariants, and expected behavior.
3. Avoid adding infrastructure or abstractions without a concrete v1.x use case.

## Environment

- Node.js 24
- pnpm 11.21.0 via Corepack
- Docker Compose for PostgreSQL 18 testing
- No live LLM credentials are required for local development or tests

```bash
corepack enable
corepack prepare pnpm@11.21.0 --activate
pnpm install --frozen-lockfile
pnpm validate
```

Dev, start, Discord deploy, and database scripts load the optional root `.env` via `--env-file-if-exists`. Start from `.env.example` and never commit `.env`.

## Architectural Rules

- `packages/core` must not import Discord, GitHub, database drivers, or vendor LLM SDKs.
- Graph, lifecycle, permission, risk, and deadline logic stays deterministic inside `packages/core`.
- Discord, GitHub, and user inputs are untrusted and must be validated at boundaries.
- Never delegate deterministic domain decisions to an LLM.
- Provider wire formats, credentials, capability checks, streaming, and error mapping stay inside `packages/llm`.
- New LLM adapters must implement `LlmProvider`, declare capabilities explicitly, and return normalized `LlmError` values. Unsupported required capabilities must fail with `unsupported_capability` rather than silently falling back to prompt emulation.
- Treat `providerState` as opaque outside the adapter layer.
- Parameterize all SQL queries. Schema changes require a new numbered migration; never modify an already released migration.
- Keep TypeScript strict and use `.js` extensions for ESM relative imports.

## Testing

Changes should include tests proving behavior and edge cases, not just coverage:

- cycle detection, ready/blocked tasks, and critical path
- lifecycle, evidence, and dependency guards
- risk signals and severity thresholds
- deadline phases and capacity buffers
- permission enforcement
- raw webhook HMAC verification and delivery idempotency
- retry-safe persistence and idempotent migrations
- LLM adapter mapping, structured output validation, streaming, and normalized errors
- end-to-end HTTP and Discord flows

Use `FakeProvider` or injected mock transports so tests never require network access or API keys.

```bash
pnpm test:unit
pnpm test:integration
pnpm test:coverage
```

PostgreSQL migration smoke check:

```bash
docker compose up -d postgres
export DATABASE_URL=postgresql://nehemiah:replace-with-a-long-random-database-password@localhost:5432/nehemiah
pnpm db:migrate
pnpm db:migrate
```

The second run should report that the schema is already up to date.

## Pull Request Checklist

- [ ] Changes respect module boundaries and dependency direction.
- [ ] Meaningful tests cover both success and failure paths.
- [ ] `pnpm format:check`, `pnpm lint`, `pnpm typecheck`, `pnpm test`, and `pnpm build` pass.
- [ ] Migrations are tested on a clean PostgreSQL 18 instance and on repeat execution.
- [ ] Docs and `.env.example` reflect any new configuration variables.
- [ ] No tokens, private keys, webhook secrets, or real payloads in the diff.
- [ ] Untrusted external input is never promoted to trusted LLM instructions.

## Style

Prefer small, focused commits. Do not weaken strictness or leave `TODO` placeholders on critical paths. Error messages should be actionable without leaking secrets or internal payloads.
