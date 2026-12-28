# GitHub App (v1.0)

Nehemiah ingests repository state through GitHub App webhooks rather than personal access tokens. Core project state remains available even if GitHub is unreachable.

## Minimal Setup

Point your GitHub App webhook URL to `https://your-host/integrations/webhooks/github` and configure a random `GITHUB_WEBHOOK_SECRET` in both the GitHub App and `apps/api`. Subscribe only to needed events: `push`, `pull_request`, `pull_request_review`, `issues`, `check_run`, `check_suite`, `workflow_run`, `installation`, and `installation_repositories`.

No repository contents write permissions are needed; grant metadata read access and the selected webhook events only. v1.0 does not request installation tokens or issue outbound GitHub API calls.

## Delivery and Processing

`apps/api` captures the raw UTF-8 body in an isolated Fastify scope, verifies `X-Hub-Signature-256` with constant-time HMAC-SHA256, and parses JSON only after verification succeeds. `X-GitHub-Delivery` serves as the idempotency key. Verified deliveries are persisted atomically to the PostgreSQL webhook inbox and acknowledged quickly with 2xx; `apps/worker` processes them asynchronously.

The worker claims rows with `FOR UPDATE SKIP LOCKED`, tracks attempt counts and exponential backoff, and validates claim tokens so a stalled worker cannot acknowledge a reclaimed lease. Events exceeding `max_attempts` transition to terminal failure without corrupting project state.

All GitHub payloads remain tagged `untrusted_external` and are never injected as trusted LLM instructions.

## Installation and Repository Linking

Signed `installation` events record active/inactive installations and numeric repository IDs. Knowing an `owner/repo` string is not sufficient to link a repository. Linking through the authenticated API verifies that:

- the installation is active and was discovered via a signed webhook
- the numeric repository belongs to that installation and is active
- the repository full name matches the configured project repository
- neither the installation nor the repository belongs to another tenant/workspace

Installation tokens are never stored or logged.

## Activity, Task Links, and Evidence

Normalized signals include branch/ref, PR metadata, reviews, issues, check/workflow results, changed-file counts, and timestamps. Activity links to a task via explicit branch/PR/issue bindings, a task UUID, or structured metadata; ambiguous events stay project-level.

Linked events append idempotent evidence (PR, review, check run, workflow, commit). Merges and checks never auto-advance a task's lifecycle; transitions still pass through core state-machine guards. Raw commit counts are never used to score productivity.

GitHub Intelligence deterministically flags contract changes with dependants, overlapping parallel work, stale blocking PRs, missing expected evidence, and broad late changes. Per-commit spam is suppressed; failing linked checks raise a deduplicated high-priority event.

## Limits

GitHub `pull_request` webhooks report changed-file counts without the full file list; without outbound API backfill, path-based analysis can be partial. Installation OAuth callbacks, dead-letter replay UI, and outbound GitHub mutations are outside v1.0.0.
