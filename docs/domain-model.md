# Domain Model (v1.0)

Core aggregates: `ProjectVision` + `VisionRevision`, `Decision`, `Task` + `TaskDependency` + `TaskEvidence`, `Blocker`, `AssignmentRecord`, `RiskSnapshot`, `ProjectSettings`, `GitHubActivity`, and `Milestone`. Approved vision and scope change only through explicit approval and a `Decision` record; LLM proposals have no mutation authority.

`packages/core` is a pure TypeScript/ESM domain package with zero dependencies on Discord, GitHub, PostgreSQL, or LLM SDKs. Domain objects validate invariants on construction and keep deterministic calculations out of the model layer.

## Core Aggregates and Value Objects

| Concept                     | Responsibility                                                                |
| --------------------------- | ----------------------------------------------------------------------------- |
| `Workspace`                 | Organization boundary, owner, and member roster                               |
| `Project` / `ProjectVision` | Goal, premise, success criteria, non-goals, constraints, mode, deadline       |
| `Milestone`                 | Due date, completion criteria, and linked tasks                               |
| `TeamMember`                | Member profile and project membership                                         |
| `Role` / `Skill`            | Permissions and skill level (1-5)                                             |
| `Availability`              | Timezone, weekly capacity, and working windows                                |
| `CommunicationPreferences`  | Style, language, DM/mention settings, and quiet hours                         |
| `AIToolProfile`             | Member coding tools (not runtime LLM provider configuration)                  |
| `Task`                      | Work item with impact, weight, effort, owner, due date, and evidence          |
| `TaskDependency`            | Directed edge and required prerequisite status                                |
| `TaskEvidence`              | Commit, PR, review, check, test, build, artifact, deployment, or manual proof |
| `Decision`                  | Context, outcome, rationale, and supersession link                            |
| `Risk`                      | Signal, weight, contribution, severity, and human-readable evidence           |
| `ProjectCheckpoint`         | Milestone, freeze, or release gate with criteria                              |
| `Integration`               | GitHub, Discord, CI, issue tracker, or custom connection metadata             |
| `ProjectEvent`              | Typed event with actor, source, and correlation ID                            |
| `ProjectMemory`             | Structured facts, decisions, constraints, and lessons                         |

## Task Lifecycle

```mermaid
stateDiagram-v2
  [*] --> PLANNED
  PLANNED --> READY
  PLANNED --> CANCELLED
  READY --> IN_PROGRESS
  READY --> BLOCKED
  READY --> CANCELLED
  IN_PROGRESS --> BLOCKED
  IN_PROGRESS --> IMPLEMENTED
  IN_PROGRESS --> CANCELLED
  BLOCKED --> READY
  BLOCKED --> IN_PROGRESS
  BLOCKED --> CANCELLED
  IMPLEMENTED --> IN_PROGRESS: rework
  IMPLEMENTED --> VERIFIED
  IMPLEMENTED --> BLOCKED
  IMPLEMENTED --> CANCELLED
  VERIFIED --> IN_PROGRESS: rework
  VERIFIED --> INTEGRATED
  VERIFIED --> BLOCKED
  VERIFIED --> CANCELLED
  INTEGRATED --> IN_PROGRESS: regression/rework
  INTEGRATED --> BLOCKED
  INTEGRATED --> SHIPPED
  SHIPPED --> [*]
  CANCELLED --> [*]
```

`IMPLEMENTED` means an artifact or code change exists; it does not imply `VERIFIED`, `INTEGRATED`, or `SHIPPED`.

### Transition Guards

- Moving to `READY` or `IN_PROGRESS` requires a `TaskGraph` with satisfied dependencies.
- `IN_PROGRESS` requires an assigned owner.
- `BLOCKED` requires a non-empty reason.
- Transition timestamps cannot precede `task.updatedAt`.
- `IMPLEMENTED` requires `COMMIT`, `PULL_REQUEST`, `BUILD`, or `ARTIFACT` evidence.
- `VERIFIED` requires `REVIEW`, `CHECK_RUN`, `TEST_RESULT`, or `MANUAL_VERIFICATION`.
- `INTEGRATED` requires `BUILD`, `CHECK_RUN`, or `DEPLOYMENT`.
- `SHIPPED` requires `DEPLOYMENT` or `ARTIFACT`.
- Evidence belongs to a single task with unique IDs.
- `SHIPPED` and `CANCELLED` are terminal states.

## TaskGraph

Edges point from prerequisite to dependant. By default a dependant becomes ready once its prerequisite reaches `VERIFIED`; individual edges can require `IMPLEMENTED`, `INTEGRATED`, or `SHIPPED`.

`TaskGraph` supports:

- direct dependencies and dependants
- rejection of self-dependencies and cross-project edges
- cycle detection with rollback of cyclic edge insertions
- deterministic topological sort
- ready-task detection and direct/transitive blocked diagnostics
- raw and impact-weighted effort totals
- longest-path critical path (raw or weighted)
- remaining-work projections excluding cancelled/completed tasks

Weighted effort:

`estimatedEffortHours * task.weight * impactWeight`

Impact weights: `LOW=0.75`, `MEDIUM=1`, `HIGH=1.75`, `CRITICAL=2.5`.

## Risk Engine

The risk engine evaluates all nine signals on every run (inactive signals contribute `0`) and produces explainable `Risk` entries for active signals:

| Signal                            | Default weight |
| --------------------------------- | -------------: |
| Critical task without owner       |             15 |
| Overdue critical-path task        |             18 |
| Blocked critical task             |             16 |
| Failing required checks           |             12 |
| Unreviewed high-impact change     |             10 |
| Shrinking deadline buffer         |             12 |
| No integrated build for too long  |              7 |
| Increasing unfinished scope       |              5 |
| Unresolved integration dependency |              5 |

Total score is clamped to `0-100`. Severity bands: `LOW` (<20), `MODERATE` (20-39), `HIGH` (40-69), `CRITICAL` (70+). Weights can be overridden at construction time; negative or invalid weights are rejected. An LLM may summarize the findings, never alter the score.

## Project Health

Completed tasks are weighted by impact rather than counted flatly. Overall health combines four independent dimensions:

| Dimension         | Weight |
| ----------------- | -----: |
| Implementation    |    35% |
| Verification      |    25% |
| Integration       |    25% |
| Release readiness |    15% |

For example, `IMPLEMENTED` credits 100% implementation, 15% verification, 5% integration, and 0% release readiness. `INTEGRATED` credits 50% release readiness; only `SHIPPED` reaches 100%. Cancelled tasks are excluded, and tasks with `releaseRequired=false` are excluded from the release denominator.

## Deadline and Project Phase

Buffer is `availableCapacityHours - requiredEffortHours` (`SAFE`, `TIGHT`, `EXHAUSTED`).

For `STANDARD` projects:

- > 30 days remaining: `PRODUCTION`
- 14-30 days: `SCOPE_LOCK`
- 3-14 days: `FEATURE_FREEZE`
- <=3 days: `SHIP_MODE`

For `GAME_JAM` projects, thresholds scale to 50%, 25%, and 10% of total duration. Past the deadline, the phase becomes `DEADLINE_PASSED`.

## Permissions

Core distinguishes project/team management, task mutation/assignment, decisions, checkpoints, integrations, risk views, and producer access. Workspace owners hold full access; other principals derive permissions from roles. `TASK_UPDATE_OWN` restricts updates to the current task owner within project membership.

## Structured Project Memory

Supported memory concepts: `FACT`, `DECISION`, `CONSTRAINT`, `ARCHITECTURE`, `REQUIREMENT`, `TEAM_INFORMATION`, `RISK`, `LESSON`.

Entries store subject, content, tags, source, confidence, author, timestamp, metadata, and optional supersession links. Decision entries must reference a `Decision` ID. Superseded entries are hidden from default queries. The HTTP/persistence layer maps `TEAM_INFORMATION` to the short name `TEAM`.
