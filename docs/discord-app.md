# Discord App (v1.0)

Discord is the primary daily interface for Nehemiah. The adapter requests only `GatewayIntentBits.Guilds`; privileged Message Content and Guild Members intents are not required.

## Setup

1. Create a Discord application and bot in the Developer Portal.
2. Invite the bot with `applications.commands`, View Channels, Send Messages, Embed Links, and Read Message History.
3. Configure `DISCORD_TOKEN`, `DISCORD_APPLICATION_ID`, `NEHEMIAH_API_URL`, and the same `INTERNAL_API_TOKEN` used by `apps/api`.
4. For local development, set `DISCORD_DEV_GUILD_ID` so command updates apply immediately.
5. Run `pnpm discord:deploy`, then `pnpm dev:discord`.

Command deployment is an explicit CLI step rather than running on every `ready` event.

## Commands

- `/project setup`: requires `ManageGuild` plus server-side check; modal collects name, premise, vision, deadline, and timezone.
- `/project status`: summary of the four progress dimensions, risk score, and critical path.
- `/project mission-control`: creates or edits a single persistent status board message with action buttons (`My Task`, `Project`, `Risks`, `Ask Producer`, `Update Status`).
- `/project decisions`: recent proposed, approved, and superseded decisions.
- `/project demo`: loads the credential-free demo fixture when `DEMO_MODE=true`.
- `/team join`, `/team preferences`: member profile, skills, availability, AI tool profile, and explicit communication preferences.
- `/task mine`, `/task update`: owner-only task lifecycle and evidence updates.
- `/producer ask`, `/producer what-now`, `/producer why`, `/producer cut-scope`: deterministic recommendations and optional LLM Q&A.
- `/blocker add`, `/blocker list`, `/blocker resolve`: explicit blocker tracking.

Slow operations defer replies immediately. Personal views are ephemeral; Mission Control posts publicly in the designated channel and updates its stored message ID in place.

## Security

- `interaction.user.id` is injected by the adapter, never accepted from user options.
- Guild membership and roles are re-verified by `apps/api`; Discord channel visibility and default permissions are not treated as a security boundary.
- `/team join` rejects self-assignment of `OWNER`, `PROJECT_OWNER`, `PRODUCER`, or `INTEGRATION`.
- Setup modal custom IDs embed an opaque one-time nonce bound to user and guild with a short TTL.
- User-supplied text is Markdown-escaped, mentions are disabled, and API tokens never appear in payloads.
- Before posting Mission Control, the adapter checks channel accessibility and `SendMessages`.

## Known Limits

Setup drafts live in memory (restarting `apps/discord` before submitting cancels the draft). Each guild maps to one project, and long lists are not paginated. Admin-heavy task graph, vision, and assignment APIs live on the authenticated HTTP API.
