# Troubleshooting

## API runs, but AI endpoints return 503

This is expected when `AI_PROVIDER=none`: the dependency graph, status, deadlines, risk engine, Mission Control, and GitHub ingestion all continue working. For local deterministic decomposition without an API key, set `AI_PROVIDER=fake`.

## `/ready` returns 503

Check `DATABASE_URL`, PostgreSQL network/TLS connectivity, and confirm migrations have been applied. `/health` checks process liveness; `/ready` checks storage readiness.

## Discord commands are stale

Re-run `pnpm discord:deploy`. During development, set `DISCORD_DEV_GUILD_ID` so guild commands refresh immediately instead of waiting for global propagation. Do not deploy commands on every `ready` event.

## Mission Control does not post

Verify `Send Messages`, `Embed Links`, bot access to the target channel, and the user's server-side role. The command edits its stored message ID in place and recreates the message if it was deleted.

## GitHub webhook rejected

Verify the exact raw request body, `X-Hub-Signature-256`, `X-GitHub-Event`, `X-GitHub-Delivery`, and `GITHUB_WEBHOOK_SECRET`. JSON parsing runs only after HMAC verification. Duplicate deliveries return 2xx without repeating side effects.

## GitHub activity is not linked to a task

Use the authenticated task GitHub link endpoint for branch, PR, or issue bindings. Automatic matching only checks explicit task UUIDs or structured metadata fields; ambiguous events remain project-level and do not fabricate task evidence.

## Worker retries an event repeatedly

Inspect `last_error`, attempt count, and lease timestamps. Transient failures back off exponentially until `max_attempts`, after which the event becomes terminal. Claim tokens prevent stale workers from acknowledging an event they no longer hold.

## Model returned malformed JSON

Nehemiah returns `INVALID_MODEL_OUTPUT` and leaves the task graph untouched. Verify that the chosen model/endpoint supports the requested structured output mode. `FakeProvider` returns schema-valid fixtures for tests and demo mode.
