# Risk Model v2

Risk scoring is deterministic and explainable. It is not an LLM-generated score and does not claim statistical probability.

Active signals include: critical task without owner, overdue critical-path task, blocked critical task, failing required checks, unreviewed high-impact change, shrinking deadline buffer, stale integrated build, growing unfinished scope, and unresolved integration dependency.

Each signal carries a configurable weight, evidence payload, and affected task IDs. One signal code produces one stable risk identity to prevent duplicates. Snapshots store score, severity, active signals, and deltas so checkpoints can explain exactly why risk increased or decreased.

GitHub Intelligence emits separate findings from repository metadata: contract changes, overlapping parallel work, stale blocking PRs, unverified completion, and broad late changes. Raw commit counts are never used.

Deadline forecasts report `LOW | MEDIUM | HIGH` confidence derived from estimate and ownership completeness. This represents planning confidence, not a percentage probability.

Release readiness is evaluated independently of risk score via explicit gates covering required scope, high/critical blockers, required checks, build, packaging, and critical risks.
