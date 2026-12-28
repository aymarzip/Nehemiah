# Product Concepts

Nehemiah optimizes the likelihood of shipping the intended product before the deadline rather than maximizing raw code output.

## Four Separate Dimensions of Progress

- **Implementation:** code or another deliverable exists.
- **Verification:** the deliverable passed its required evidence checks.
- **Integration:** the deliverable is wired into the rest of the system and verified across boundaries.
- **Release readiness:** required scope, checks, builds, packaging, blockers, and release-critical risks allow shipping.

High implementation with low integration is a risk signal, not progress.

## Sources of Truth

PostgreSQL is the durable source of project state; Discord and GitHub act as adapters. Incoming GitHub payloads are always treated as `untrusted_external`. An LLM can propose, explain, and interpret natural language, but it cannot approve scope, transition task lifecycles, or mutate the dependency graph without deterministic validation.

## Vision and Decisions

An approved vision defines the problem, target outcome, core workflow, must/should/nice/excluded scope, constraints, and success criteria. Either a human or an LLM can draft a proposed revision; an owner or producer must approve it. Material changes are recorded as Decisions and can explicitly supersede earlier decisions.

## Capacity

AI tools are modeled as a tool profile rather than extra headcount. Capacity estimates account for implementation throughput, review/integration bandwidth, observed rework, context-switch cost, reliability, and low initial confidence.

## Mission Control

Mission Control is a single persistent Discord message updated in place with the deadline/phase, four progress dimensions, critical path, milestones, top blockers, deterministic risks, GitHub findings, scope drift, next checkpoint, and release gates.
