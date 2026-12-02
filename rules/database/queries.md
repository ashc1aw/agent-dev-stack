---
id: queries
title: Database Queries
domain: database
description: "Language-agnostic, high-frequency rules for application database access: parameterized construction, bounded and set-based reads, N+1 prevention, index and plan evidence, transaction and retry safety, tenant isolation, connections, and timeouts."
scope: "All application code that reads or writes a relational database through SQL, a query builder, or an ORM. Schema, DDL, index creation, and migrations are governed by `migrations`; API pagination contracts by `design`; input validation by `input-validation`; failure classification, retry semantics, and timeouts by `error-handling`; logging by `logging`; schema naming by `naming`."
audience: [ai-agents, engineers]
status: draft
version: 0.1.0
updated: 2026-12-02
language: en
tags: [database, sql, orm, n+1, pagination, indexing, transactions, retries, tenant-isolation]
related: [migrations, design, error-handling, logging, naming, input-validation, code-quality]
---

# Database Queries

Applies to all application code that reads or writes a relational database through SQL, a query builder, or an ORM. Schema and migrations, API pagination contracts, input validation, failure classification, retry mechanics, logging, and schema naming are governed by related rules and are referenced, not restated. New and modified code MUST comply; do not refactor unrelated data access solely to satisfy this rule.

`MUST` / `MUST NOT` mark invariants required for security, correctness, or resource safety; normal application code has no legitimate exception. `SHOULD` marks a practice that depends on data volume, workload, or architecture; a deviation MUST record evidence at the definition, such as a query plan or measured data size. `MAY` marks an explicit option, not a requirement.

## Definitions

- A hot path is a query whose latency or load matters on a request path or at production frequency; a large table is one whose scan cost is material to that path's latency budget.
- N+1 is one query for a collection plus one per item, so query count scales with the number of rows.
- A tenant-owned table is one whose rows belong to a tenant and must not be visible across tenants.

## 1. Construction and Binding

- Every value MUST be a bound parameter in SQL, query builders, ORMs, and raw escape hatches; values MUST NOT be concatenated or interpolated into query text.
- Table and column identifiers, sort keys, filter operators, and directions MUST come from a fixed allowlist; user input MUST NOT select SQL structure.
- Queries MUST be defined in the data-access layer; call sites MUST NOT assemble SQL.
- Reads SHOULD select only required columns, and a persistence entity or unbounded graph MUST NOT cross the data-access boundary; use an explicit projection or DTO.

## 2. Bounded Work

- A multi-row read MUST have an explicit limit or use bounded streaming or chunking; an unbounded result set MUST NOT be loaded into memory.
- Large or volatile collections MUST use keyset or cursor predicates with a unique tie-breaker. `OFFSET` paging MUST NOT be used for a user-facing or unbounded list beyond a small, stable set; cursor shape and page size are governed by `design`.
- `COUNT` SHOULD be issued only when the contract needs it; an unbounded count MUST NOT run on a hot path; displayed totals SHOULD be capped or marked approximate, following `design`.
- Batch and `IN` operations MUST be bounded and chunked; bulk reads and writes MUST NOT use per-row round trips or per-row commits.

## 3. Set-Based Access and N+1

- Code MUST NOT execute a query per loop item or as a series of one-row queries; use a join, prefetch, or one bounded batch query.
- ORM lazy loading MUST NOT be triggered from serialization, templates, accessors, or domain code; the loading strategy MUST be explicit at the data-access boundary.
- A read MUST NOT trigger a hidden write, such as an implicit flush or save, or a hidden query outside the data-access boundary; the unit of work MUST be explicit.
- Implicit lazy loading SHOULD be disabled where the ORM supports it.

## 4. Indexes and Plans

- Filters, joins, and sorts on a hot path SHOULD have supporting indexes; foreign keys used by joins or parent deletes and updates SHOULD be indexed. A small or low-traffic table MAY rely on a scan with evidence.
- Predicates on a large or hot table SHOULD be sargable. A function or cast on an indexed column, or a leading-wildcard match, MUST be treated as an unindexed access path unless an expression index and plan evidence support it.
- A new or changed query on a large or hot table MUST be checked with `EXPLAIN` before merge; a sequential scan or sort with material impact MUST be fixed, indexed, or explicitly justified.
- Index changes MUST be delivered through `migrations`; application code MUST NOT issue DDL at runtime.

## 5. Transactions, Retries, and Side Effects

- A write use case MUST own an explicit, short transaction; user interaction, network calls, and slow external I/O MUST NOT occur inside it, and a transaction MUST NOT sit idle while work is pending.
- When correctness depends on isolation or locking, the isolation level and lock behavior MUST be explicit; multi-row writes and locking reads MUST acquire locks in a consistent order.
- Read-modify-write MUST be atomic through a conditional update, row lock, or optimistic version. Counters, balances, inventory, state transitions, and uniqueness checks MUST NOT use check-then-act. A partial update MUST write only the intended columns; a whole-row save MUST NOT overwrite concurrent fields unless a version check protects it.
- A write MUST check affected rows; a required change that matched zero rows MUST NOT be reported as success.
- At the transaction layer, only deadlock and serialization failures MAY be retried, and a retry MUST restart the whole transaction, use a replay-safe body, and be bounded with backoff and a shared deadline; constraint, validation, and syntax failures MUST NOT be retried. Retry mechanics are governed by `error-handling`.
- An external side effect MUST occur after commit or through a transactional outbox; a side effect that can repeat MUST be idempotent. A commit with an unknown outcome MUST NOT be retried without a deduplication or idempotency key.

## 6. Tenant, Soft Delete, and Consistency

- Reads and writes of tenant-owned tables MUST enforce tenant scope in the data layer, through row-level security or a mandatory repository scope, and MUST NOT rely on the caller. Global and reference tables are exempt; explicitly authorized cross-tenant administrative operations are exempt and MUST be audited.
- A read whose contract requires observing its own write MUST use the primary or a defined read-after-write mechanism; a read that may be eventually consistent MAY use a replica with documented lag.
- Soft-deleted rows MUST be excluded by one documented convention applied in a shared scope; unique constraints and indexes MUST account for the delete marker where they apply.
- A unique constraint MUST be used only for an invariant the domain requires to be unique, and MUST be scoped to the correct tenant or namespace; an application pre-check MUST NOT be the only protection. A constraint over nullable or soft-deleted rows MUST use a form that actually enforces the invariant.

## 7. Connections, Timeouts, and Resources

- Connections MUST come from a bounded pool and be released on every path; code MUST NOT open a connection per query or hold one across an external wait or client streaming, and a failed or aborted connection MUST be discarded rather than reused.
- The pool MUST be bounded and sized within the database's connection limit, accounting for the deployment's instance count; pool exhaustion MUST be observable.
- Queries, transactions, and lock waits MUST have timeouts; a timeout MUST cancel the underlying work and propagate. Timeout semantics are governed by `error-handling`.
- Cursors, streams, and iterators MUST be closed after full or partial consumption.

## 8. Values and Predicates

- Instants MUST be stored and compared in UTC; range filters MUST use half-open bounds, `>= start AND < end`; timezone and DST conversion MUST happen at the boundary.
- `NULL` MUST be handled explicitly: use `IS NULL` or `IS NOT NULL`, do not apply `NOT IN` to a nullable subquery, and define the difference between an empty set and `NULL` in aggregates.
- Values MUST use the column's exact type and precision; money MUST use decimal or integer minor units and MUST NOT use binary floating point. Wire-format rules are governed by `design`.

## Enforcement

- Automated checks SHOULD cover only mechanically decidable patterns: raw or string-built SQL at call sites, runtime DDL, and queries inside loops where the data-access API makes them detectable. Static rules MUST NOT claim to detect boundedness, N+1, tenant or soft-delete completeness, or index support.
- Integration tests MUST assert page-size caps, cross-tenant denial, soft-delete exclusion, and query counts on hot paths; timeout and cancellation behavior SHOULD be tested.
- A large or hot query MUST carry `EXPLAIN` or plan evidence into review; index changes MUST be reviewed in their migration.
- Review MUST assess transaction scope, external side effects, retry safety, lock order, and projection boundaries; every `SHOULD` deviation MUST record its evidence.
- The Checklist MUST match the body's strength; a `SHOULD` MUST NOT be upgraded to `MUST`, and a `MUST` MUST NOT be weakened.

## Checklist

- [ ] Values are bound; identifiers, sorting, and filters are allowlisted; SQL lives in the data-access layer; projections are bounded
- [ ] Multi-row reads are bounded; large or volatile sets use keyset; no `OFFSET` beyond small stable sets; batches are bounded and chunked
- [ ] No per-loop queries; serialization and accessors trigger no lazy or hidden query; the unit of work is explicit
- [ ] Hot-path filters, joins, and sorts have index or scan evidence; predicate exceptions have expression-index or plan evidence; `EXPLAIN` evidence exists; DDL goes through migrations
- [ ] Transactions are short and explicitly owned; no external I/O inside; read-modify-write is atomic; affected rows are checked; lock order is consistent
- [ ] Retries restart the transaction, are replay-safe and bounded; constraint and validation failures are not retried; side effects are after commit or in an outbox and are idempotent
- [ ] Tenant scope is enforced in the data layer; read-after-write uses the primary when required; soft delete and uniqueness are scoped and enforced
- [ ] Pooled connections are released on every path; statement, lock, and transaction timeouts are set; cursors are closed; failed connections are discarded
- [ ] UTC and half-open ranges; `NULL` semantics are explicit; types and precision are exact; money is not floating point
