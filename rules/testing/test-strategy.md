---
id: test-strategy
title: Test Strategy
domain: testing
description: "Language-agnostic rules for selecting what to test, at which level, and keeping the automated suite deterministic, isolated, fast, and trustworthy."
scope: "All automated tests for services, libraries, CLIs, and batch or background jobs. Test file layout, naming, and structure are governed by test-structure. Performance, load, security, fuzzing, property-based and mutation testing, accessibility, and manual or exploratory testing are out of scope. Generated and third-party code are excluded."
audience: [ai-agents, engineers]
status: draft
version: 0.1.0
updated: 2026-12-02
language: en
tags: [testing, test-strategy, test-levels, determinism, flakiness, isolation, test-data, coverage, ci]
related: [test-structure, code-quality, error-handling, logging, design, migrations, input-validation]
---

# Test Strategy

Applies to every automated test that verifies product code in services, libraries, CLIs, and batch or background jobs, whether run locally or in CI. Test file layout, naming, structure, and parameterization are governed by `test-structure`. Performance, load, security and penetration, accessibility, fuzzing, property-based and mutation testing, chaos engineering, visual and snapshot mechanics, and manual or exploratory testing are out of scope. Generated and third-party code are excluded. New and modified tests MUST comply; existing tests MUST NOT be rewritten solely to satisfy this rule. `MUST` / `MUST NOT` mark invariants of trustworthiness and reproducibility; `SHOULD` permits a deviation that MUST record its reason and compensating control; `MAY` marks an explicit option.

## Definitions

- A test level is defined by the boundary it crosses and the dependencies it uses, not by tooling or naming: a unit test exercises a unit without I/O; an integration test exercises owned adapters against real dependencies; an end-to-end test crosses the full system; a contract test verifies an interface between independently deployed components.
- Observable behavior is a result or effect a consumer can observe through a public contract. Private structure, internal calls, and implementation details are not observable behavior.
- An oracle is the mechanism that decides whether a test passes or fails for the intended behavior. A test without an oracle cannot fail for the right reason.
- A test double is a substitute for a dependency: a fake has working behavior, a stub returns canned responses, and a spy or mock records interactions for verification.
- A test is deterministic when identical inputs produce identical results on any machine, at any time, in any order, and in parallel. A flaky test passes and fails on unchanged code.
- Quarantine removes a test from the blocking suite while it is tracked for repair; it is not deletion and not a fix.
- A regression test reproduces a specific defect and fails until that defect is fixed.
- Changed-code coverage is the fraction of lines or branches modified by a change that tests execute; it is a diagnostic, not a quality score.

## 1. Selection and Value

- Tests MUST target observable behavior of the public contract. A test MUST NOT assert private structure, internal call order, or an implementation detail that a behavior-preserving refactor may change.
- Effort MUST be risk-based: critical paths, money movement, authentication and authorization, data integrity, and failure or recovery paths take precedence over uniform coverage. Equal test effort across a codebase is not a goal.
- Tests MUST cover the boundaries where defects concentrate: empty, single, many, maximum, zero, negative, malformed, duplicate, unauthorized, not-found, timeout, concurrent, and partial-failure cases, as applicable.
- Every defect fix MUST include a regression test that fails before the fix and passes after it. A behavior change MUST add or update the tests that verify it in the same change; when a change is intentionally untested, it MUST record why and what alternative verification was used.
- Every test MUST have a clear oracle and MUST be able to fail for the intended reason. A test that asserts a constant, restates the implementation, or verifies framework or library behavior MUST NOT be added.
- Trivial accessors, generated code, third-party behavior, and guarantees enforced by the type system MUST NOT be tested; they add maintenance cost without protecting behavior.

## 2. Level Selection

- A test SHOULD be written at the lowest-cost level that crosses the boundary where the defect can occur. Cost includes setup, runtime, and maintenance, not only execution time.
- Pure logic and policy SHOULD be tested at unit level; owned adapters, serialization, configuration, migrations, and persistence SHOULD be tested at integration level with the real dependency.
- End-to-end tests MUST be reserved for critical user journeys and wiring that no lower level verifies. They MUST stay few and stable; relying on end-to-end tests for most behavior is a defect of level selection.
- Contract tests SHOULD verify every interface between independently deployed components; a contract verified by only one side is an assumption.
- Every owned adapter MUST have at least one integration test against the real dependency or a high-fidelity substitute. A double verifies assumptions about a dependency, not the dependency's actual behavior.
- The subject under test MUST NOT be mocked or stubbed. Tests MUST exercise it through its public interface.
- The same behavior SHOULD NOT be re-verified at multiple levels unless each test protects a distinct failure mode. No fixed distribution of unit, integration, and end-to-end tests is required.

## 3. Determinism

- A test MUST be deterministic: identical inputs produce identical results on any machine, at any time, in any time zone or locale, in any order, and in parallel. Dependence on live network, shared external services, or ambient state MUST be confined to tests explicitly marked as integration.
- Sources of nondeterminism MUST be controlled: clock and time zone, randomness, generated identifiers, locale, environment variables, filesystem state, network, and scheduling.
- A clock, time source, and identifier generator MUST be injected rather than read from ambient state. Randomness MUST be seeded, and the seed MUST be recorded so a failure can be reproduced.
- Fixed sleeps and wall-clock races MUST NOT be used to synchronize. Tests MUST wait on a condition or signal with a bounded timeout and MUST report what was awaited when the timeout expires.
- Comparisons of time, floating-point values, and other legitimately variable values MUST use an explicit tolerance rather than exact equality.
- A suite SHOULD pass both with a fixed seed and with randomized order; a failure that appears only under randomization is a determinism defect, not a test-runner problem.

## 4. Isolation and Test Data

- Each test MUST create or obtain the state it needs and MUST leave no state that affects another test. It MUST pass when run alone, in any order, in parallel, and after any other test.
- Tests MUST NOT depend on execution order or on side effects of another test. A suite that fails only in a particular order or when parallelized has an isolation defect, not a scheduling problem.
- Shared mutable fixtures, module-level state, and process-wide caches MUST NOT leak between tests. Test data MUST be scoped to the test or worker that owns it.
- Identifiers and namespaces MUST be unique per test or worker, such as tenant, user, key, and filename, so parallel execution cannot collide.
- Fixtures MUST be minimal and explicit about the state they establish. A large shared fixture that hides a test's dependencies SHOULD be replaced with per-test builders or factories; their mechanics are governed by `test-structure`.
- Cleanup MUST run whether the test passes or fails. Leaked containers, files, rows, and connections MUST NOT accumulate across runs.
- Tests MUST NOT use production data or production services. When realistic data is necessary, it MUST be synthetic or anonymized and MUST NOT contain secrets; `input-validation` and `secrets` govern handling.

## 5. Test Doubles and Boundaries

- Doubles MUST be placed at boundaries the codebase owns, such as ports, adapters, and interfaces. A third-party type MUST be wrapped behind an owned interface before it is doubled; mocking vendor internals couples tests to an external implementation.
- Stateful dependencies SHOULD use a fake with working behavior; stubs SHOULD be limited to rare responses and error paths. Interaction verification MUST be used only when the call itself is the contract.
- A test MUST NOT assert on internal calls, call counts, call order, or arguments that the public contract does not promise. Over-specified doubles make valid refactors fail while the product still works.
- A test that requires many doubles to isolate a unit SHOULD be moved to a higher level or accompanied by a boundary redesign; heavy mocking SHOULD trigger a review of the unit's boundary.
- Dependency failure paths MUST be testable: error, timeout, retry, rate limit, and partial failure. Tests MUST assert the specified outcome, including retry and fail-closed behavior governed by `error-handling`.
- A double MUST NOT be used where the test's purpose is the dependency's real behavior, such as query semantics, schema, migrations, or serialization. Environment rules in Section 9 govern this case.

## 6. Failure Diagnosis and Test Intent

- A failing test MUST identify the behavior that broke and the observed versus expected result without requiring the reader to inspect the implementation.
- Test names MUST state the behavior, the condition, and the expected outcome. Assertions MUST be specific and MUST include the actual and expected values or the relevant identifier in the failure output.
- A test SHOULD verify one logical behavior. Unrelated acts or assertions that can mask each other SHOULD be split so a failure localizes the cause.
- Parameterized or table-driven cases MUST report which case failed; one failure MUST NOT collapse multiple cases into an unidentifiable result.
- Control flow in tests MUST NOT silently skip cases or swallow failures. Conditionals, loops, and broad exception handling that hide which case ran are prohibited; their structural form is governed by `test-structure`.
- A skipped, disabled, or permanently failing test MUST carry an owner, a reason, and a repair or removal condition. An unowned skipped test MUST NOT remain.

## 7. Coverage and Suite Composition

- Coverage MUST be treated as a diagnostic for locating untested paths, not as a target or a quality score. A coverage percentage MUST NOT be presented as evidence that behavior is correct.
- Changed-code and branch coverage SHOULD guide review. Uncovered risk paths MUST be examined or explicitly accepted; line coverage alone MUST NOT be used to claim that risk is covered.
- Coverage depth SHOULD follow risk. High-risk modules justify more scenarios; trivial code, generated code, and declarative wiring need not be covered.
- A test that protects no behavior, duplicates another level's coverage, or targets removed behavior MUST be deleted rather than retained to raise a number.
- The suite MUST provide a fast feedback path that runs locally on every change. Slow, integration, and end-to-end subsets MUST be separable, but MUST still run in CI on every change or on a declared schedule.
- Suite duration MUST be tracked. A runtime budget SHOULD be declared, and regressions SHOULD be attributed to specific tests rather than accepted as growth.

## 8. Flakiness and Suite Health

- A flaky test is a defect. It MUST be fixed, or quarantined with a named owner, a reason, a tracking link, and an expiry. Retrying until green MUST NOT be treated as remediation.
- Flakiness MUST be fixed at its cause: time, order, shared state, unsynchronized concurrency, network, randomness, or resource contention. Raising a timeout or adding a retry without a cause is a symptom fix and MUST be temporary and owned.
- The suite SHOULD detect flakiness through repeated execution of changed tests and randomized order or parallel execution. Flake rate SHOULD be tracked, and a repeatedly flaky test MUST NOT be silently tolerated.
- The main branch MUST remain green. A new failure blocks merge and MUST NOT be excused by an unrelated known failure; when the suite cannot be trusted, restoring trust takes priority over feature work.
- Test code is production code: it MUST be reviewed, kept readable, and maintained under `code-quality`. Tests that no longer match the product MUST be updated or deleted in the change that changes the behavior.

## 9. Environment Fidelity

- Integration tests MUST use the same engine, major version, and configuration class as production where behavior can differ: database engine and version, runtime version, locale, extensions, and platform features.
- A substitute implementation MUST NOT stand in for a dependency whose semantics the test depends on. An in-memory database or emulator MAY be used only where its behavior is known to match the production dependency for the scenario under test, and that assumption MUST be verified by at least one test against the real dependency.
- Test configuration MUST pass through the same parsing and validation as production. A test-only bypass of authentication, authorization, or validation MUST NOT be used except in a fake that is itself tested.
- The CI environment MUST be pinned and reproducible, and local and CI versions MUST match. "Passes locally" and "passes in CI" MUST NOT be separated by unpinned infrastructure.
- Tests MUST NOT depend on live production systems or production data. External services MUST be faked, recorded, or contract-tested, and credentials MUST be supplied as governed by `secrets`.
- Schema changes and migrations MUST be exercised against the real engine; `migrations` governs their compatibility and safety.

## Enforcement

- CI MUST run the fast suite on every change and the full suite before merge. A failure blocks merge unless the test is quarantined under Section 8 with an owner and an expiry.
- Order randomization and parallel execution SHOULD be enabled where the platform supports them, and changed tests SHOULD be repeated to expose flakiness. A quarantined test MUST remain visible and MUST NOT be silently skipped.
- Coverage MUST be reported as changed-code and branch coverage where available. A threshold MAY gate a merge, but it MUST NOT be the only quality signal and MUST NOT be satisfied by tests that assert nothing.
- Suite duration and the slowest tests SHOULD be reported, and a declared runtime budget SHOULD be enforced as a review signal.
- Review MUST check risk selection, level choice, determinism, isolation, doubling, failure diagnosis, the presence of a regression test, and environment fidelity.
- Test code MUST pass the same mechanical lint, format, and type checks as production code. Every `SHOULD` deviation MUST be documented at the test or in the change.

## Checklist

- [ ] Tests assert observable behavior and public contracts; effort follows risk; boundary and failure cases are covered; each defect fix has a regression test; each behavior change has tests; every test has an oracle and can fail
- [ ] Level is the lowest that crosses the defect boundary; owned adapters have a real integration test; the subject is not mocked; no mandated level ratio; end-to-end is limited to critical paths
- [ ] Tests are deterministic across machines, time zones, order, and parallelism; time, randomness, identifiers, and I/O are controlled; no fixed sleeps; tolerances are explicit
- [ ] Tests own their state and pass alone, in any order, and in parallel; no shared mutable fixtures or cross-test leakage; identifiers are unique; cleanup runs on failure; no production data
- [ ] Doubles sit at owned boundaries; fakes carry real behavior; no assertions on internal calls; dependency error, timeout, retry, rate-limit, and partial-failure paths are tested
- [ ] Failures identify behavior and actual versus expected results; names state behavior and outcome; one logical behavior per test; no silently skipped cases; skipped tests have an owner
- [ ] Coverage is diagnostic, changed-code and branch focused; high-risk modules weighted; obsolete tests deleted; a fast local suite exists; slow subsets run in CI; duration is tracked
- [ ] Flaky tests are fixed or quarantined with owner, reason, link, and expiry; no retry-to-green; the main branch stays green; test code is reviewed and maintained
- [ ] Integration tests match the production engine, version, and configuration where semantics differ; substitutes are verified; test config uses production paths; CI is pinned; no live production dependencies
- [ ] Enforcement covers CI gating, order and parallel execution, changed-code coverage reporting, runtime budget, review, and documented `SHOULD` deviations
