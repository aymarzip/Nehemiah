# Game Jam Mode

`GAME_JAM` schedules phases by fraction of remaining time, so the same policy works for 24h, 48h, 72h, or longer jams.

| Stage          | Behavior                                                                |
| -------------- | ----------------------------------------------------------------------- |
| EXPLORATION    | Validate core experience and high-risk assumptions.                     |
| PRODUCTION     | Execute approved core scope.                                            |
| SCOPE_LOCK     | New systems strongly discouraged; additions generate drift evidence.    |
| FEATURE_FREEZE | Prioritize integration, tests, fixes, and required content.             |
| SHIP_MODE      | Build, packaging, submission, screenshots/assets, credits, QA, backups. |

In later stages, `what-now` suppresses nice-to-have, refactor, and polish tasks in favor of shipping work. Recommendations can be overridden by an owner by recording an `OVERRIDE` or `RISK_ACCEPTANCE` decision.

Scope Guillotine only proposes cut candidates: effort savings and removable dependency edges are computed from the task graph, product impact is explicitly labeled as an estimate, and scope is never altered without an approved `SCOPE_CHANGE`.

Checkpoint cadence and notification policy are configured per project (demo defaults to 2 hours; production defaults to 24 hours).
