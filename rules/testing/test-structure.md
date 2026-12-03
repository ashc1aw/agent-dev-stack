---
id: test-structure
title: Test Structure
domain: testing
description: "Language-agnostic rules for where tests live, how files and suites are organized, how tests are named and arranged, and how test data, fixtures, parameterized cases, and helpers are structured."
scope: "All automated test code and its shared support code for services, libraries, CLIs, and batch or background jobs: test files, suites, builders and factories, fixtures, parameterized cases, fakes, and assertion helpers. What to test, test level, determinism, isolation invariants, doubles policy, coverage, and flakiness are governed by test-strategy. Framework configuration, snapshot/golden mechanics, performance, fuzzing, property-based and mutation testing, and accessibility testing are out of scope. Generated and third-party test code are excluded."
audience: [ai-agents, engineers]
status: draft
version: 0.1.0
updated: 2026-12-02
language: en
tags: [testing, test-layout, test-naming, test-structure, test-data, builders, fixtures, parameterized-tests, test-helpers]
related: [test-strategy, code-quality, code-style, naming]
---

# Test Structure

Applies to all automated test code and its shared support code in services, libraries, CLIs, and batch or background jobs. What to test, test level, determinism, isolation invariants, doubles policy, coverage, and flakiness are governed by `test-strategy`; change discipline and general naming by `code-quality` and `naming`; formatting by `code-style`. Framework configuration, snapshot and golden-file mechanics, performance, fuzzing, property-based and mutation testing, and accessibility testing are out of scope. Generated and third-party test code are excluded. New and modified tests and support code MUST comply; existing tests MUST NOT be restructured solely to satisfy this rule. `MUST` / `MUST NOT` mark structural invariants; `SHOULD` permits a deviation that MUST record its reason; `MAY` marks an explicit option.

## Definitions

- The subject under test is the unit, module, service, or interface a test file verifies.
- A test file is the unit of discovery and ownership: it contains tests for one subject and the local support code they use.
- A suite or group is a named collection of tests inside a file; a test body is the code of one test case.
- A builder or factory constructs test data with valid defaults; a fixture establishes and tears down a resource or state.
- Test support code is any non-test code that exists only to serve tests: builders, fixtures, fakes, stubs, and assertion helpers.
- A case is one row or invocation of a parameterized test.

## 1. Layout and Discovery

- A project MUST choose one test layout — colocated with the subject or in a tree that mirrors the production tree — and MUST apply it consistently; a test file MUST be discoverable from its subject by path or an equally reliable naming convention.
- A test file MUST cover one subject. When a file outgrows its subject, it MUST be split by behavior area rather than kept as a general-purpose test file.
- The test kind — unit, integration, end-to-end, or contract — MUST be discoverable from path or declared metadata, and fast and slow subsets MUST be independently selectable.
- Test support code MUST NOT be collected or executed as tests.
- Test assets such as fixture files and sample payloads MUST live in a dedicated location, be named for the scenario they serve, and remain immutable during a run.
- Production code MUST NOT live in test directories, and test-only code MUST NOT be added to production modules for test convenience.

## 2. File and Suite Structure

- A file SHOULD declare a top-level group for its subject; a group MUST add meaning, such as a condition or scenario, and MUST NOT repeat the file or subject name.
- Group nesting SHOULD stay shallow; the concatenated group path and test name MUST read as one statement without repeated words.
- Setup MUST be declared at the narrowest scope that needs it; a shared setup MUST NOT establish state unrelated to the tests in that scope.
- Implicit or inherited setup that hides a test's dependencies SHOULD be avoided; the state a test requires MUST be visible in its file or in a setup the test invokes explicitly.
- A test MUST NOT depend on declaration order or file execution order, and shared per-file values MUST be immutable or stateless.
- A test MUST NOT branch on environment, platform, or CI to change its expected behavior; such divergence MUST be a separate test or a declared skip with a reason.

## 3. Test Names

- A test name MUST be unique within its file and MUST complete the group path into one readable statement; `test-strategy` governs the behavior, condition, and outcome the name states.
- A name MUST NOT repeat the group or subject name, restate the implementation, or rely on a number to distinguish it from another test of the same behavior.
- Sequence markers and vague labels such as `test1`, `case2`, `works`, or `happy path` MUST NOT be the only identifier.
- Execution order MUST NOT be encoded in a name.
- When several tests cover the same behavior, each name MUST disambiguate by condition; numbering MUST NOT be the disambiguator.

## 4. Arrange, Act, Assert

- Arrange MUST contain only the inputs and state relevant to the behavior; incidental fields MUST come from builder defaults.
- A test SHOULD contain one act. Multiple operations MAY form the act only when the sequence itself is the behavior under test, and the sequence MUST be visibly grouped.
- The act MUST invoke the subject directly; an arrange helper MUST NOT perform the act or assert on its result.
- Assertions MUST follow the act, MUST be specific, and MUST NOT contain branching, loops, or computed expectations.
- Expected values MUST be literals or independently derived; production logic MUST NOT be reused to compute them.
- Assertion count MUST NOT be a goal: one assertion per test is not required, and assertions that verify unrelated behaviors MUST be split rather than merged to satisfy a count.

## 5. Test Data and Builders

- A builder or factory MUST produce a valid object by default; a test MUST override only the fields relevant to its behavior.
- Overrides MUST be named and explicit; positional or boolean flags that select variants MUST NOT be used.
- Test data MUST be created per test or per case; a mutable object MUST NOT be shared and mutated across tests or cases.
- Values that the assertion depends on MUST be local literals; incidental values MUST come from builder defaults. Shared constants SHOULD be limited to values with the same meaning across the tests that use them.
- A builder that generates identifiers MUST produce unique values per test or worker without requiring the caller to remember.
- A builder MUST construct valid input only; it MUST NOT encode business rules or compute expected outcomes.

## 6. Fixtures and Lifecycle

- Fixture scope MUST be explicit and MUST be the narrowest that amortizes real cost; a fixture shared across tests MUST be immutable or reset per test.
- Setup and cleanup MUST be paired, and cleanup MUST run whether the test passes, fails, or errors.
- Setup MUST fail loudly with the resource and operation identified; it MUST NOT swallow an error or return a partially initialized fixture.
- A fixture MUST NOT assert on the act under test; when it validates its own setup, it MUST fail with the resource and operation identified.
- A suite-scoped external resource MUST be isolated per test — by namespace, schema, or instance — or reset; the fixture MUST expose readiness rather than assuming the resource is ready.
- Cleanup MUST be registered when the resource is created, not in a global tail step; a fixture MUST NOT carry state between tests through a cached singleton.

## 7. Parameterization and Tables

- A parameterized test or table MUST define one behavior with variations; unrelated behaviors MUST be separate tests.
- Every case MUST have a readable identity that is reported on failure; an anonymous index-only case MUST NOT be used.
- Cases MUST be independent and MUST NOT share mutable state or rely on execution order.
- A case body MUST NOT branch on its inputs to change assertions; divergent assertions MUST become separate tests.
- Each case MUST declare its expected outcome in the table; the expected value MUST NOT be omitted or derived from the input by production logic.

## 8. Helpers, Custom Assertions, and Doubles

- Test support modules MUST be grouped by concern — domain builders, fixtures, doubles, and assertions — and named for what they provide; a generic `utils` or `common` module MUST NOT become a dumping ground.
- A helper MUST NOT hide assertions, I/O, retries, or waits; a helper that asserts MUST be named as an assertion and MUST report actual versus expected with context.
- A helper MUST have one purpose and explicit inputs; behavior-selecting flags MUST be replaced by separate helpers.
- Fakes and stubs MUST be named by role and configured per test; shared mutable double state MUST NOT leak between tests.
- A helper MUST use the public interface and MUST NOT duplicate production logic or reach into private internals.
- A helper used by one test SHOULD stay local to that file; promotion to shared support SHOULD wait for a second consumer.

## Enforcement

- Review MUST check layout and discovery, one subject per file, name composition, Arrange–Act–Assert, builder defaults, fixture lifecycle, case identity, and helper boundaries.
- CI SHOULD verify that support code is not collected as tests, every test file is discovered, and fast and slow subsets are selectable.
- Test code and shared support code MUST pass the same mechanical lint, format, and type checks as production code.
- Every `SHOULD` deviation MUST be documented at the test, file, or support module.
- Changes to shared support code MUST be reviewed as test code.

## Checklist

- [ ] Layout is consistent and discoverable; one subject per file; test kind and fast/slow subsets are identifiable; support code is not collected as tests; assets are dedicated and immutable; production and test trees are separate
- [ ] Groups add meaning and stay shallow; setup is scoped and visible; no reliance on declaration or file order; no environment-branched expectations
- [ ] Names are unique, complete the group path, identify the condition, avoid sequence markers and vague labels, and do not encode order
- [ ] Arrange is minimal; one grouped act; the act invokes the subject directly; assertions follow without logic; expected values are independent; assertion count is not a goal
- [ ] Builders default to valid data; overrides are named; data is per test; assertion values are local; generated identifiers are unique; builders do not compute expectations
- [ ] Fixture scope is narrow and explicit; cleanup runs on every outcome; setup fails loudly; fixtures do not assert on the act; resources are isolated and expose readiness; no cached cross-test state
- [ ] Each table covers one behavior; cases have identities, are independent, contain no conditional assertions, and declare expected outcomes
- [ ] Support modules are concern-grouped; helpers do not hide behavior; each has one purpose; doubles are named and per-test; no duplicated production logic; promotion is local-first
- [ ] Review covers the above; CI checks discovery and subset selection; test code passes production checks; `SHOULD` deviations are documented
