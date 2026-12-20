# Exposure Service — Architecture

## 1. Architectural Objective

Implement the official Exposure Track specification across Stages 1–4 while maintaining correctness, performance, reproducibility, and backward compatibility.

The official challenge specification is authoritative. Architectural choices must not change externally observable behavior.

## 2. Core Design

Use a modular service architecture with clearly separated responsibilities:

1. HTTP API and request validation.
2. Authentication and authorization.
3. Domain state and event history.
4. Package and version semantics.
5. Exposure calculation.
6. Dependency graph analysis.
7. Upgrade planning.
8. Historical query reconstruction.
9. Persistence, import/export, and idempotency.
10. Dashboard presentation.

## 3. Domain Model

The implementation must represent:

- Teams and bearer tokens.
- Deployments, maintenance windows, and criticality.
- Ecosystem-qualified packages.
- Releases and package requirements.
- Advisories, ranges, severity, exploitation, amendments, and withdrawals.
- Deployment scans and installed package versions.
- Exposures and their historical changes.
- Plans, upgrade slots, yanks, and freezes.
- Accepted risks and their validity intervals.
- Idempotency records and event ordering.

## 4. Event History and Temporal State

Stage 4 requires accurate reconstruction of what happened and what the service knew.

Preserve state-changing events with:
- Event day.
- Accepted sequence/order.
- Event type.
- Relevant identifiers.
- Original validated data.

Do not assume the latest received event is always the latest event by effective day.

Late scans must be inserted into the correct historical position and trigger accurate reconstruction of affected exposure history.

Support both:
- `as_of`: state reconstructed using information currently available for the requested day.
- `known`: state as it was known at the end of the specified knowledge day.

Historical behavior must follow the exact official specification.

## 5. Package and Version Semantics

Represent package identity as ecosystem plus package name.

Implement separate, thoroughly tested version comparison logic for:
- `plain`
- `wren`
- `heron`
- `crane`

Preserve original version strings while comparing semantic ordering and equality correctly.

Never use ordinary string comparison as a substitute for ecosystem-specific version ordering.

## 6. Dependency Graph

Represent release requirements as package-to-package constraints.

Calculate:
- Whether requirements hold.
- Top-level packages.
- Exposure reachability through `via`.
- Whether combined upgrades preserve all dependencies.

Planning must validate the final combined deployment state, not merely each upgrade in isolation.

## 7. Exposure and Risk Engine

Exposure state must reflect:
- Deployment scan history.
- Advisory publication and amendments.
- Advisory withdrawal.
- Version-range coverage.
- Exploitation information.
- Severity-dependent fix-by dates.
- Accepted-risk intervals.
- Overdue status.

Calculate risk using the official stage-specific rules.

Keep calculation logic centralized and reusable by API responses, summaries, history queries, and planning.

## 8. Upgrade Planner

The planner must:
- Respect deployment maintenance windows.
- Respect freezes.
- Exclude yanked releases.
- Choose newer released versions.
- Respect package requirements.
- Account for shared upgrade slots.
- Avoid duplicate deployment/package upgrades.
- Ignore accepted exposures where required.
- Account for upgrades that teams may fail to carry out.

Planning recommendations must not directly mutate installed deployment packages. Only scanner reports establish installed state.

Prioritize exact starting-policy behavior before optimization.

## 9. API and Reliability

Implement exact:
- HTTP methods and routes.
- Authentication and authorization.
- Validation and error semantics.
- Idempotency behavior.
- Stale-time handling.
- Import/export behavior.
- Pagination and filtering.
- Dashboard selectors and visibility.

Keep request processing within the official performance limits.

## 10. Persistence

Persist all state needed to survive restart, including:
- Domain records.
- Event history.
- Idempotency responses.
- Historical reconstruction data.

Validate imported documents before accepting them.

## 11. Testing Strategy

Use layered verification:

1. Unit tests for validation, version ordering, and domain calculations.
2. API tests for authentication, errors, and state transitions.
3. Stage-specific regression tests.
4. Dependency and planning tests.
5. Historical and late-event tests.
6. Restart and import/export tests.
7. Dashboard browser tests.
8. Official simulator audits and held-quarter evaluation.

## 12. Implementation Constraints

- Do not implement future-stage behavior prematurely if it compromises stage compatibility.
- Do not weaken validation to satisfy tests.
- Avoid unnecessary dependencies.
- Keep modules independently testable.
- Record architectural decisions and evidence.
- Treat the official specifications and tests as authoritative.
