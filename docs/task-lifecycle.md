# Task Lifecycle and Evidence

```text
PLANNED -> READY -> IN_PROGRESS -> IMPLEMENTED -> VERIFIED -> INTEGRATED -> SHIPPED
```

`BLOCKED` and `CANCELLED` are explicit terminal/hold states. The state machine validates allowed transitions, task ownership, dependency prerequisites, and required evidence. In PostgreSQL, transitions re-lock the project/task row and check the expected `status` and `updatedAt` so stale concurrent requests cannot commit an invalid transition.

## State Definitions

- `IMPLEMENTED`: work output exists, but correctness is not yet proven.
- `VERIFIED`: required verification checks passed.
- `INTEGRATED`: verified in the combined system/build.
- `SHIPPED`: release or deployment evidence confirms delivery.

Evidence types include commit, pull request, review, check run, test result, build, artifact, deployment, manual verification, and note. High-impact tasks cannot jump to completion on a bare "done" status. GitHub webhooks can append evidence to explicitly linked tasks; commit counts are never used as a productivity metric.

AI-assisted decomposition populates expected outcome, owner role, effort, impact/risk, dependencies, verification requirements, suggested evidence, component, deadline criticality, and scope tier. Outputs are checked locally against JSON Schema, then `TaskDecompositionValidator` rejects duplicate keys, unknown dependencies, and cycles before the store commits the plan atomically.
