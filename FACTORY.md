# FACTORY.md — Engineering Workflow

## 1. Mission

Build a specification-compliant Exposure service for the Starfield Exposure Track, covering Stages 1–4.

The official challenge specification is authoritative. Correctness, reproducibility, performance, and independent verification take priority over implementation speed.

## 2. Agent Responsibilities

### Planner
- Analyze official requirements and dependencies.
- Produce implementation plans and acceptance criteria.
- Identify architectural risks and test coverage.
- Coordinate stage boundaries.
- Do not implement source code unless explicitly assigned.

### Developer
- Implement only the assigned task.
- Follow specifications and acceptance criteria.
- Add appropriate automated tests.
- Preserve previously verified behavior.
- Report changed files, commit SHA, commands, and actual test results.

### Reviewer
- Independently inspect the assigned commit.
- Verify requirements and test evidence.
- Run relevant tests independently.
- Identify defects, regressions, and security concerns.
- Report reproducible PASS or FAIL findings.
- Do not modify implementation files or repair defects.

## 3. Execution Sequence

For each stage:

1. Planner analyzes the requirements and defines acceptance criteria.
2. Developer implements the assigned stage.
3. Developer commits the implementation and reports evidence.
4. Reviewer independently verifies the exact commit.
5. A stage is complete only after a documented PASS.
6. Any failed review must be handled according to the official judged-run rules before further work.

Stages must be implemented in order: 1, 2, 3, then 4.

## 4. Specification Integrity

- Do not invent endpoint behavior or response fields.
- Do not weaken validation to make tests pass.
- Preserve authentication, authorization, idempotency, and temporal semantics.
- Do not modify the official challenge files.
- Do not assume sample tests represent the complete grading suite.
- Treat hidden held-quarter evaluation as a separate quality requirement.

## 5. Testing and Verification

Record:
- Exact commit SHA.
- Commands executed.
- Exit codes.
- Test counts and results.
- Performance observations.
- Known limitations and unresolved issues.

Never report PASS without actual verification evidence.

## 6. Git Discipline

- Keep commits focused and reviewable.
- Do not rewrite verified history without authorization.
- Never commit credentials, private tokens, or secrets.
- Keep the working tree clean after completed stage handoffs.

## 7. Independence and Auditability

- Planner, Developer, and Reviewer have distinct responsibilities.
- Reviewer conclusions must be based on independent inspection.
- Preserve task history, room exports, usage evidence, and verification reports.
- Do not fabricate or alter judging evidence.

## 8. Final Quality Standard

The final service must satisfy all four official stages, pass available official verification, preserve earlier-stage behavior, and demonstrate measurable improvement over the starting planning policy on held quarters.
