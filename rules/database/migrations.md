---
id: migrations
title: Database Migrations
domain: database
description: "Language-agnostic, high-frequency rules for safe schema and data change: one versioned path, append-only ledger, N-1 and rollback-window compatibility, engine-aware lock safety, concurrent-safe backfills, atomic ledger updates, and recovery."
scope: "Every change to database structure, indexes, constraints, reference data, or migrated data, in any environment where data outlives a deploy. Runtime query construction and access are governed by `queries`; failure classification and retries by `error-handling`; naming by `naming`; change discipline and boundaries by `code-quality`; deployment and contract compatibility by `design`; logging by `logging`; test strategy by `test-strategy`."
audience: [ai-agents, engineers]
status: draft
version: 0.1.0
updated: 2026-12-02
language: en
tags: [database, migrations, schema, ddl, zero-downtime, expand-contract, backfill, locking, rollback]
related: [queries, design, error-handling, naming, code-quality, logging, test-strategy]
---

# Database Migrations

Applies to every change to database structure, indexes, constraints, reference data, or migrated data, in any environment where data outlives a deploy. Runtime query construction and access, failure classification and retries, naming, change discipline, deployment contracts, logging, and test strategy are governed by related rules and are referenced, not restated. New and modified migrations MUST comply; an existing applied migration MUST NOT be rewritten solely to satisfy this rule. `MUST` / `MUST NOT` mark invariants required for availability, correctness, or recoverability; `SHOULD` permits a deviation that MUST record evidence, such as engine behavior, row counts, or measured lock time.

## Definitions

- A migration is an immutable, ordered, versioned unit of schema or data change applied by one migration runner and recorded in the ledger.
- The ledger is the authoritative record of applied versions, checksums, and application times.
- N-1 compatibility means the current schema and data remain usable by the previous application release. The rollback window is the period after a migration during which that release may still run, or be restored, without another migration.
- Expand/contract is a change split into a backward-compatible expansion, a backfill and switch, and a later contraction.
- Online-safe means execution does not block concurrent reads or writes beyond a brief, bounded lock.
- A backfill is a data migration that populates or corrects existing rows.
- Destructive means a change removes or rewrites structure or data that live code or data still depends on.

## 1. Authority and History

- Every schema, index, constraint, reference-data, and data change MUST be a versioned migration applied by the migration runner; ad-hoc or manual DDL in a shared environment MUST NOT be used.
- The application runtime identity MUST NOT hold DDL rights; migrations MUST run under a dedicated, least-privilege identity.
- An applied migration MUST NOT be edited, renamed, reordered, or deleted; a correction MUST be a new migration, because the history is append-only.
- Versions MUST be unique, sortable, and strictly ordered; parallel branches MUST be linearized before merge, and CI MUST reject duplicate or out-of-order versions.
- The ledger MUST record version, checksum, and application time; a changed checksum, an unrecorded change, or an unexplained schema state MUST be treated as drift and MUST fail the run.
- Every environment MUST be advanced by the same runner and mechanism; environments MUST NOT diverge through manual steps or ad-hoc scripts.
- Reference, lookup, and seed data required by code MUST be versioned in migrations; environment-specific data and secrets MUST NOT be.

## 2. Change Discipline

- One migration MUST contain one logical change; unrelated changes, and schema DDL combined with a large data operation, MUST be separate migrations.
- A migration MUST be deterministic and self-contained. It MUST NOT depend on application code or models that evolve after it is applied, ambient configuration, current time, locale, randomness, or environment state.
- A migration MUST be small enough to review; generated or bulk migrations MUST be reviewed as code and MUST use one sortable naming scheme.
- The schema definition used by code and the migration history MUST have one source of truth or a CI drift check.

## 3. Compatibility and Rollout

- N-1 compatibility MUST cover the entire rollback window, not only the deployment. After a migration is applied, the previous release MUST still read and write the schema, and application rollback MUST NOT require a database rollback.
- Data semantics MUST be backward compatible for the same window. Values, formats, and meanings written by the new release MUST remain correct and safe for the previous release; new values MUST be additive or gated, and existing data MUST NOT silently change meaning.
- A change that cannot satisfy backward-compatible data semantics MUST be declared a one-way door, approved, and MUST close the rollback window before it is applied. Contraction MUST NOT run while the window is open.
- Changes MUST expand before they contract: add new structure, deploy code that tolerates both versions, backfill and switch, then remove the old structure in a later migration.
- Rename, type change, and drop MUST use expand/contract; an in-place rename or a destructive change that breaks live code MUST NOT be used.
- Deploy order MUST be explicit: an expansion before code that depends on it, and a contraction only after all code stops using the old structure.
- A required column MUST be added nullable, backfilled, and only then constrained; code MUST NOT require it before the constraint exists.
- Destructive and irreversible changes MUST have explicit approval and a recovery plan. Recovery MUST be restore-from-snapshot or forward-fix; a down migration MUST NOT be assumed.

## 4. Locks and Online Safety

- Every migration MUST be classified before merge as online-safe, briefly locking, rewrite or long-lock, or destructive; the class determines review and rollout.
- A migration on a large or hot table MUST NOT take an exclusive lock or rewrite the table while serving traffic; it MUST use a staged or out-of-band pattern.
- Lock waits and statement duration MUST be bounded by migration-level timeouts; a migration MUST fail fast rather than queue behind or block application traffic.
- Where the engine supports it, index and constraint creation MUST be online or concurrent and validation MUST be separate; otherwise the maintenance window MUST be documented.
- Long-running or lock-risky work MUST run as a separate operational job with progress, throttling, and an abort path.
- Engine behavior is version-specific. The table below names common families and typical behavior; before merge, the actual behavior MUST be verified on the target engine and version, and "metadata-only" MUST be proven, not assumed.

| Change | Base risk | Engine variance (verify against the target engine and version) | Safe pattern |
|---|---|---|---|
| Add nullable column | brief metadata lock | Metadata-only on PostgreSQL, MySQL 8, and SQL Server; limited on SQLite | Add without a default; avoid per-row evaluation |
| Add column with default | possible rewrite | Constant default is metadata-only on PostgreSQL 11+ and MySQL 8.0.12+; volatile defaults rewrite; adding `NOT NULL` with a default may rebuild outside Enterprise | Use a constant default only when proven metadata-only; otherwise nullable, backfill, then set the default |
| Set `NOT NULL` | scan and strong lock | PostgreSQL 12+ can skip the scan with a validated `CHECK`; MySQL and SQL Server may rebuild; SQLite rebuilds | Add a validated `CHECK`, then `SET NOT NULL`; or use a new column |
| Create index | blocks writes | PostgreSQL `CONCURRENTLY` cannot run in a transaction; MySQL `INPLACE` or `LOCK=NONE`; SQL Server `ONLINE=ON` is Enterprise-only; SQLite locks the database | Build online where supported, handle an invalid leftover index, or use a maintenance window |
| Add FK, `CHECK`, or `UNIQUE` | lock and full validation | PostgreSQL supports `NOT VALID`; MySQL validates under lock; SQL Server supports `WITH NOCHECK` | Add unvalidated, then validate separately |
| Change type or rename | rewrite or breaks code | PostgreSQL makes some changes metadata-only; MySQL often copies; SQL Server rewrites; a rename breaks live code on every engine | New structure, dual-write and backfill, switch, then drop |
| Drop column or table | destructive and irreversible | Metadata-only on most engines; SQLite may rebuild; all break live code | Stop using it, contract in a later migration, keep a snapshot |
| Backfill | load and long transaction | Load and transaction semantics are engine-independent; commit and lock behavior differ | Bounded, throttled, resumable batches |

## 5. Data Backfill

- A backfill MUST run in bounded batches keyed by a stable order; an unbounded `UPDATE` on a large table MUST NOT be used, and `OFFSET` paging MUST NOT be used.
- A backfill MUST protect against concurrent overwrite: it MUST write only target rows that are absent or unchanged, using a guard such as `target IS NULL`, a version, or compare-and-set. A value written by new code MUST NOT be overwritten by a stale backfill.
- Writer precedence MUST be defined: either the application dual-writes both representations during the backfill, or the backfill is the sole writer until cutover. Unordered competing writers MUST NOT be introduced.
- Each batch MUST commit in its own transaction, and the checkpoint MUST advance only after the batch commits. A crash MUST replay at most one batch, and the replay MUST be idempotent.
- Triggers, audit records, `updated_at`, and downstream consumers MUST be suppressed or made intentional parts of the migration.
- A backfill MUST be throttled, observable, and pausable; it MUST NOT saturate the database.
- Completion and correctness MUST be verified by counts, checksums, or invariants before contraction, and rows inserted or updated during the backfill MUST be covered by the write ordering or a final sweep.

## 6. Recovery, Execution, and Enforcement

- Where the engine supports transactional DDL, a migration's DDL and its ledger row MUST commit or roll back together in one transaction; the ledger MUST NOT be written in a separate transaction before or after.
- Where DDL auto-commits or cannot roll back, the migration MUST be idempotent or state-detectable so an applied-but-unrecorded migration is safe to re-run; the runner MUST write the ledger immediately after and MUST reconcile a mismatch.
- A migration MUST NEVER be recorded as applied before its DDL commits, and a failed DDL MUST NOT leave a ledger row.
- A multi-statement migration on a non-transactional engine MUST be split or made resumable per step; a transaction spanning statements MUST NOT be assumed.
- Migration execution MUST be serialized by a single runner or a database-level lock; application instances MUST NOT race to migrate at startup.
- Migration execution MUST be observable: duration, progress, lock waits, errors, and replica lag MUST be logged and alerted where they matter.
- Post-migration verification MUST be automated and MUST assert expected objects, constraints, counts, and invariants; a migration MUST NOT be reported successful without it.
- Recovery for an irreversible change MUST be exercised; an untested rollback plan MUST NOT be relied on.

## Enforcement

- CI SHOULD cover only mechanically decidable faults: duplicate or out-of-order versions, modified applied migrations, checksum drift, DDL outside the migration path, and flagged destructive statements.
- Tests MUST apply the full history from the baseline and upgrade from the previous release on an ephemeral database; a risky migration SHOULD run on production-like volume with timing evidence.
- Post-apply tests MUST assert schema objects, constraints, counts, and data invariants; partial-failure recovery SHOULD be tested.
- Review MUST assess N-1 compatibility, the rollback window, data semantics, lock risk, backfill concurrency, and recovery; a large-table change MUST carry row counts and lock evidence.
- During rollout, lock waits, replica lag, error rate, and migration progress MUST be monitored; a risky migration MUST have a documented abort path.
- The Checklist MUST match the body's strength; a `SHOULD` MUST NOT be upgraded to `MUST`, and a `MUST` MUST NOT be weakened.

## Checklist

- [ ] Every change is a migration; history is append-only and checksummed; versions are unique and ordered; one runner and a dedicated DDL identity; no manual DDL
- [ ] One logical change per migration; deterministic and self-contained; schema and bulk data separated; schema drift is checked
- [ ] N-1 holds across the whole rollback window; data semantics are backward compatible; one-way doors are declared; expand precedes contract; deploy order is explicit
- [ ] Lock risk is classified; timeouts are bounded; engine behavior is verified; online builds are used where supported; risky work is out-of-band with an abort path
- [ ] Backfills are bounded, idempotent, resumable, throttled, and side-effect aware; overwrite guard and writer precedence are defined; the checkpoint follows commit; correctness is verified
- [ ] DDL and ledger commit together where supported; non-transactional engines are reconciled; nothing is recorded before commit; execution is serialized; post-verification is automated
- [ ] Destructive changes are approved and recoverable; recovery is snapshot or forward-fix, not an assumed down migration
- [ ] CI, tests, and review cover compatibility, rollback window, data semantics, lock risk, concurrency, and drift
