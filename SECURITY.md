# Security Policy

## Reporting a Vulnerability

Do not open a public issue for security vulnerabilities, leaked credentials, or exploits. Use GitHub private vulnerability reporting for this repository (or contact the maintainer directly) and include:

- affected version or commit
- scenario and impact
- minimal reproduction steps
- known mitigations
- synthetic credentials and anonymized payloads only

Coordinate public disclosure after a fix is available.

## Supported Versions

Security fixes apply to the current `v1.x` release line. Pre-release `v0.x` snapshots are not supported.

## Threat Model

Primary trust boundaries:

1. Discord interactions and user text.
2. Internal HTTP API between the Discord adapter and `apps/api`.
3. Raw GitHub webhook payloads and headers.
4. External LLM provider responses and errors.
5. PostgreSQL and runtime configuration.

All Discord, GitHub, repository, and LLM data is treated as untrusted until verified and normalized. The domain core never executes commands directly from external payloads.

## Implemented Controls

- Runtime configuration is validated at startup; production requires `INTERNAL_API_TOKEN`.
- `x-nehemiah-internal-token` is verified in constant time.
- GitHub `X-Hub-Signature-256` is verified in constant time over the exact raw request body before JSON parsing.
- `X-GitHub-Delivery` enforces idempotency via the PostgreSQL webhook inbox using transactions and `FOR UPDATE SKIP LOCKED`.
- GitHub payloads are persisted with trust level `untrusted_external` and never become system LLM instructions.
- HTTP bodies are capped at 1 MiB and validated with Zod.
- Discord setup checks `ManageGuild`; task updates enforce task ownership in `apps/api`.
- SQL queries are parameterized; migrations execute transactionally under an advisory lock.
- Logging redacts common token, key, secret, and password fields and avoids dumping raw request headers.
- LLM credentials remain isolated inside adapter configuration, and normalized provider errors apply best-effort secret redaction.
- Producer separates trusted structured project context from untrusted user questions, bounds input length, and rejects prompt-injection attempts to assume privileged instructions.
- AI is optional: running with `AI_PROVIDER=none` leaves all deterministic controls intact.

## Secret Management

- Never commit `.env`, API tokens, PEM keys, webhook secrets, or real database URLs.
- `.env.example` contains placeholders only. Use a secret manager in production with distinct credentials per environment.
- Rotate Discord tokens, webhook secrets, internal API tokens, and LLM provider keys independently.
- Restrict GitHub App permissions to metadata read access and required webhook events (see [docs/github-app.md](docs/github-app.md)).
- Never pass secrets in query strings, Discord replies, LLM prompts, or project memory.

## Production Checklist

- `STORAGE_DRIVER=postgres` (in-memory storage is not durable).
- Long, random `INTERNAL_API_TOKEN` shared only between `apps/api` and `apps/discord`.
- API kept off the public internet (except the webhook endpoint behind a TLS reverse proxy that preserves raw request bodies).
- PostgreSQL accessible only to Nehemiah services with least-privilege credentials.
- Webhook secret rotated and delivery failures monitored.
- Log and backup retention restricted.
- `pnpm validate`, migration smoke test, and restore drill completed.

## Known Limits in v1.0.0

- The internal API uses a shared service token rather than mTLS or workload identity.
- In non-production without `INTERNAL_API_TOKEN`, `/v1/*` routes trust the supplied `externalUserId`; keep the default `127.0.0.1` bind and never expose it externally.
- Project memory entries feed into Producer system context; memory write routes are privileged and must remain behind the authenticated internal API.
- Discord setup drafts live in process memory.
- v1.0.0 ingests GitHub webhooks but does not perform outbound GitHub API mutations.
- Live LLM adapters are covered by injected transport tests and should be verified against your target vendor before production use.
- No built-in WAF/rate limiter or centralized admin audit log ships in v1.0.0.
