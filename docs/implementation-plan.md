# Exposure Track — Implementation Plan

## Mission

Implement the official Exposure service through Stages 1–4, preserving all earlier-stage requirements and optimizing the planning policy only after correctness is established.

## Stage 1 — Core Exposure Service

### Scope
- HTTP service and health endpoint.
- Authentication and role-based authorization.
- Teams, deployments, tokens, and deployment changes.
- Package releases and advisories.
- Scanner reports and installed package state.
- Exposure opening, closing, and reopening.
- Fix-by and risk calculations.
- Daily plans and upgrade selection.
- Idempotency and stale-time handling.
- Export/import and restart persistence.

### Acceptance criteria
- All Stage 1 specification requirements implemented.
- Correct validation, authorization, and error responses.
- Installed packages change only through scanner reports.
- Exposure and summary calculations match the simulator.
- Idempotency survives token rotation and restart.
- Official Stage 1 tests and audit pass.

## Stage 2 — Ecosystems and Dashboard

### Scope
- Ecosystem-qualified package identity.
- Plain, Wren, Heron, and Crane version comparison.
- Semantic version equality.
- Shared upgrade slots.
- Release yanks and deployment freezes.
- Exposure ecosystem filtering.
- Browser dashboard and exact required test selectors.

### Acceptance criteria
- Every Stage 1 test remains passing.
- All four version comparators match the specification.
- Shared slot accounting is correct.
- Yanked releases and frozen deployments are excluded from plans.
- Dashboard behavior and selectors match the specification.
- Official Stage 2 tests and audit pass.

## Stage 3 — Dependencies and Historical Queries

### Scope
- Release package requirements.
- Dependency validity and top-level packages.
- Exposure `via` calculation.
- Dependency-safe combined upgrade planning.
- Historical `as_of` queries for exposures, summaries, and deployments.
- Stage 1–2 import compatibility.

### Acceptance criteria
- All earlier-stage tests remain passing.
- Dependency constraints are respected after combined upgrades.
- Exposure reachability is correct.
- Historical views reconstruct the correct state.
- Official Stage 3 tests and audit pass.

## Stage 4 — Temporal Events and Accepted Risk

### Scope
- Advisory amendments and withdrawals.
- Exploitation reports with historical `since`.
- Late deployment scans and historical reconstruction.
- `as_of` and `known` query semantics.
- Accepted-risk intervals.
- Failed upgrade behavior.
- Interrupted-team planning scenarios.
- Stage 1–3 import compatibility.

### Acceptance criteria
- All earlier-stage tests remain passing.
- Advisory histories are accurate.
- Late scans reconstruct exposure history correctly.
- Historical knowledge views exclude later information.
- Acceptance affects risk and planning correctly.
- Failed upgrades do not mutate installed state.
- Official Stage 4 tests and audit pass.

## Verification Gate for Every Stage

A stage cannot be declared complete until:

1. The implementation is committed.
2. The exact commit SHA is recorded.
3. Relevant official tests are executed.
4. Simulator audits are executed.
5. Regressions in earlier stages are checked.
6. Independent Reviewer verification is completed.
7. Evidence is saved in the repository.

## Performance and Quality

After correctness is established:
- Profile API response time.
- Test large fleets and high-volume event histories.
- Optimize exposure recalculation and historical queries.
- Improve planner loss against the official starting policy.
- Preserve deterministic behavior.

## Final Completion

The final implementation must:
- Satisfy Stages 1–4.
- Pass available official verification.
- Preserve earlier-stage behavior.
- Include reproducible evidence.
- Be committed to the public judged repository.
- Include the required BAND room export and usage evidence.
- Include the final presentation and factory demonstration.
