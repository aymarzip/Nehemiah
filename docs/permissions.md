# Permissions

## Roles

- `OWNER` / `PROJECT_OWNER`: workspace/project ownership, integrations, settings, and approvals.
- `PRODUCER`: planning, decisions, assignments, scope, and checkpoint management.
- `MEMBER` / domain roles (`DEVELOPER`, `QA`, `RELEASE`): read access, own task updates, blockers, preferences, `what-now` / `why`.
- `VIEWER` / `INTEGRATION`: read-only or integration-only principals where exposed.

The workspace creator receives `OWNER` and `PRODUCER`. `/team join` strips privileged role names so self-registration cannot escalate privileges.

Sensitive routes require an external actor identity and enforce workspace membership and role checks in the application layer. This covers task graph mutations, AI decomposition, assignment approval, vision/decision approval, project settings, GitHub linking, and memory writes. Task status updates are restricted to the task's current owner.

`INTERNAL_API_TOKEN` authenticates requests between the Discord adapter and the API and is required in production. It is a service credential; the Discord user ID is still authorized against workspace membership. Discord `ManageGuild` is checked as a UX guard for setup/demo commands, never as the sole security boundary.

A GitHub repository can only be linked after verified webhook discovery of an active installation, exact match of the configured full repository name, and tenant/workspace authorization. Installation tokens are never persisted.
