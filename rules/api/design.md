---
id: design
title: API Design
domain: api
description: "Language-agnostic, high-frequency rules for service API contracts: protocol-scoped compatibility, request and response shape, pagination, idempotency, concurrency, limits, and async delivery."
scope: "Public, partner, and service-to-service HTTP/REST, RPC, and async APIs crossing a process boundary. Library APIs, error payloads, field naming, validation, auth, retry policy, and logging are governed by related rules."
audience: [ai-agents, engineers]
status: active
version: 1.0.0
updated: 2026-11-26
language: en
tags: [api-design, rest, rpc, async, compatibility, pagination, idempotency, webhooks]
related: [errors, naming, error-handling, logging, code-quality, input-validation]
---

# API Design

Applies to public, partner-facing, and service-to-service HTTP/REST, RPC, and asynchronous APIs that cross a process boundary. Common rules apply to every API; HTTP transport rules apply to any API carried over HTTP, including webhook receivers and RPC-over-HTTP; REST rules apply only to APIs that adopt a REST resource style; RPC rules apply to RPC; Async rules apply to asynchronous delivery. In-process library APIs, failure payloads and public codes, field naming, validation, authentication and authorization, retry mechanics, and logging are governed by related rules and are referenced, not restated. New and modified APIs MUST comply; an existing contract MUST NOT be changed solely to satisfy this rule. `MUST` / `MUST NOT` are required; `SHOULD` permits a documented deviation.

## Protocol Applicability

| Class | Applies to | Typical rules |
|---|---|---|
| Common | Every API | Contract, compatibility, request and response shape, pagination, limits, governance |
| HTTP | Any API carried over HTTP, including webhook receivers and RPC-over-HTTP transport | Method safety and idempotency, transport limits; status-code and cache details are governed by `api/errors` or HTTP semantics |
| REST | HTTP APIs that adopt a REST resource style | Resource modeling, paths and nesting, standard method-to-resource mapping, PATCH and ETag resource semantics |
| RPC | RPC APIs | Operation modeling, package versioning, protocol-supported idempotency and conditional semantics |
| Async | Events, webhook delivery, long-running operations | At-least-once, signing, replay window, terminal failure, retrieval and replay |
| Wire format | JSON and Protobuf | JSON enum strings and money encoding; no reuse of Protobuf enum names, enum numbers, or field numbers |

Rule stacking: Common always applies. HTTP transport rules apply to any HTTP-carried API. REST resource rules apply only to REST-style APIs. RPC-over-HTTP uses RPC plus HTTP transport, not REST. A webhook receiver uses Async plus HTTP and does not use REST unless its receiving API itself adopts a REST style.

## Definitions

An API contract is the set of operations, schemas, semantics, limits, failure modes, and compatibility guarantees observable by a consumer; a breaking change is any change a conforming consumer can observe as a failure or a change in meaning. Operation idempotency means repeating the same request produces no additional expected state change; it does not require identical responses unless the contract guarantees response replay. An Idempotency-Key guarantees that the same key and payload replay the same result within a retention window, which is stronger than operation idempotency. An open enum is one whose consumers and generated clients must tolerate values they do not recognize, including values added after client generation. A top-level collection is an operation's primary collection result; an embedded collection is nested in a representation, and only a top-level collection that can grow without a known bound requires pagination. At-least-once means a message is retried until acknowledged or until the retry window expires, without guaranteeing eventual delivery. An API major version is the consumer-visible compatibility boundary, distinct from the implementation release version. An execution option controls how a declared operation runs, such as a validation mode or dry run; filters and projections select data, not operations.

## 1. Contract and Consistency [Common]

- The contract is the single source of truth and the only surface served; a behavior change MUST update the contract, implementation, documentation, and tests together, and drift is a defect. Experimental surface MUST be behind an explicit, documented mechanism and MUST NOT be reachable by default.
- Structural conventions — addressing, operation naming, pagination, filtering, and versioning — MUST be consistent across the API. Field naming, casing, and units are governed by `naming`.
- Public representations MUST be explicit contract types and MUST NOT expose persistence rows, ORM entities, internal classes, internal identifiers, URLs, stack traces, or implementation names.

## 2. Compatibility and Evolution [Common]

- Every change within a major version MUST be backward compatible; a breaking change MUST enter a new API major version.
- A field's type, format, unit, meaning, and default MUST NOT change for the life of the contract; published Protobuf field numbers MUST NOT be reused. A change MUST add a new field and deprecate the old one.
- Request additions MUST be optional and MUST preserve existing behavior when absent; response additions MUST be ignorable; clients MUST ignore unknown response fields.
- Requiredness MUST NOT be tightened: removing a field, making an optional request field required, or narrowing accepted values is breaking; making a required field optional is compatible only when the absent-case behavior is defined.
- Enums: JSON APIs MUST use stable strings; Protobuf uses numeric encoding and published enum names and numbers MUST NOT be reused. Response enums MUST be open, and the open guarantee MUST be enforced by both the contract and the client generation strategy; request enums MUST reject unsupported values at the business validation layer.
- Unknown request fields MUST follow one declared policy per API — reject, ignore, or preserve according to the protocol — and that policy MUST be consistent across operations.
- The API major version MUST change only for a breaking change; compatible increments MUST follow the contract's release version policy. The version MUST live at one documented boundary — path, media type, package, or header; mixed schemes and per-operation versioning are forbidden.
- Deprecation MUST be marked in the contract, and MUST have a migration path and a removal condition; usage SHOULD be tracked; removal MUST NOT occur before the published window. Removed field or enum names, Protobuf enum numbers, and field numbers MUST NOT be reused; removed Protobuf fields or enum values MUST be marked `reserved`.

| Change | Class |
|---|---|
| Add an optional request field with behavior-preserving absence | Compatible |
| Add a response field or operation | Compatible |
| Relax validation | Compatible |
| Add a response enum value | Compatible only if the enum is open |
| Remove or rename a field, operation, or enum value | Breaking |
| Change a field's type, format, unit, meaning, or default | Breaking |
| Add a required request field, or make an optional request field required | Breaking |
| Narrow accepted values or tighten validation | Breaking |
| Change the failure code or meaning for an existing condition | Breaking |
| Reuse a removed name, Protobuf enum number, or field number | Breaking |

## 3. Operations and Models [Common / HTTP / REST / RPC]

- `[REST]` The API MUST model resources and operations over them; resource names MUST be stable domain nouns.
- `[RPC / Async]` RPC and asynchronous APIs MUST use their own operation, event, or message models and MUST NOT be forced into REST resource paths, nesting, or method semantics; RPC-over-HTTP follows its RPC contract, with HTTP transport rules applied as relevant.
- `[Common]` Identifiers MUST be stable, opaque, safe in the protocol's addressing form, and never reused; clients MUST treat them as opaque.
- `[HTTP]` Safe or read methods MUST NOT change observable state. `[HTTP/REST]` Standard methods MUST follow HTTP semantics, including DELETE idempotency; an action that cannot be expressed as a standard method MUST be an explicit operation or action subresource and MUST NOT be tunneled through update or a catch-all command endpoint.
- `[Common]` A request MUST target one declared operation. A business operation MAY atomically modify multiple resources, such as a transfer; it MUST be declared as a single atomic operation and MUST NOT be modeled as a batch.

## 4. Requests [Common; JSON / Protobuf]

- Each input MUST have one canonical location and an explicit type; the same value MUST NOT appear in multiple locations or aliases, and free-form maps, untyped bags, and opaque blobs MUST NOT be used where the server interprets structure.
- A parameter MUST NOT ambiguously select between different business operations; different operations MUST be separate operations or explicit types. Filtering, projection, validation modes, and explicit execution options MAY be expressed as parameters, but each MUST have documented contract semantics, one representation, and an allowlist where applicable.
- `[JSON]` For a full representation, absent, `null`, and empty MUST be distinct and defined; partial updates follow the format semantics in §6. `[Protobuf]` Field presence MUST be expressed by the schema's optional, oneof, or default semantics.
- `[Common]` Wire formats MUST be canonical and locale-independent: instants as RFC 3339 in UTC or with an offset; date-only and time-only distinct; durations with an explicit unit; identifiers as strings; enums per §2.
- `[JSON]` Money MUST be a decimal string with a currency code and explicit scale, or an integer in the currency's minor unit; integers outside the safe range of ±(2^53−1) MUST be strings; binary floating point MUST NOT be used.
- Limits MUST be explicit and enforced for request body, string length, array length, nesting depth, batch count, and page size; input over a limit MUST be rejected, never silently truncated.
- Generic create and update MUST bind only to an explicit writable allowlist; request bodies MUST NOT bind directly to internal models. Server-controlled fields — identity, tenant, role, price, status, timestamps, and similar — MUST NOT be writable through generic binding; they MAY change only through a dedicated, explicitly authorized operation that validates the state transition, or through generic binding when the contract explicitly declares the field normally writable. Client-supplied identity, tenant, or role MUST NOT be trusted for authorization; authorization MUST be enforced server-side.

## 5. Responses [Common; JSON]

- The same domain entity or operation result MUST share one canonical representation model; field names, types, and meanings MUST be consistent. Field selection or expansion MUST return only a controlled subset or a declared relationship of that model and MUST NOT change field shape, type, or meaning or produce context-dependent variants.
- `[JSON]` A collection MUST be an array and MUST NOT be `null`; a scalar MUST NOT sometimes be an object; optional absence MUST use one convention — omit or `null`.
- `[Common]` A top-level collection that can grow without a known bound MUST be paginated; an embedded collection with an explicit, enforced maximum MAY be unpaginated. Large or volatile top-level collections MUST use cursor pagination; offset pagination is permitted only for small, stable, randomly accessible sets.
- Pagination MUST define a deterministic total order and tie-breaker; MUST return an opaque continuation token or a protocol-defined next link; MUST enforce a maximum page size; MUST label a total count as exact or approximate; and the contract MUST state duplicate or gap behavior under concurrent change.
- Filtering and sorting MUST be allowlisted, MUST reject unknown parameters, and MUST have a documented default order.

## 6. State Changes and Concurrency [Common; HTTP / REST / RPC]

- Operation idempotency and Idempotency-Key replay MUST be distinguished. A retryable unsafe create or action MUST support an Idempotency-Key: scope it to the authenticated actor and operation and document the retention window; the same key and payload MUST replay the same result, and the same key with a different payload MUST be rejected. Concurrent requests with the same key MUST NOT execute the business operation more than once; the server MUST serialize, lock, or otherwise coordinate them, and a later request MUST wait for and replay the first result or return an explicit, retryable in-progress response.
- `[HTTP]` Full replacement MUST replace the whole representation; partial update MUST use one declared format — JSON Merge Patch or JSON Patch. `[RPC]` An update MUST declare whether it is full replacement, a field mask, or another declared partial-update format. Each format's absent, `null`, and empty semantics MUST follow its own specification; a single cross-format `null` rule MUST NOT be imposed.
- An update that can lose concurrent writes MUST use optimistic concurrency, such as ETag and If-Match over HTTP or a version field or protocol equivalent over RPC; a stale write MUST fail as a conflict and MUST NOT overwrite silently.
- Where read-modify-write would race, the API MUST provide an atomic operation for counters, state transitions, uniqueness-sensitive creation, and inventory or balance changes; check-then-act MUST be atomic, and a preflight endpoint MUST NOT be the only protection.
- A batch operation MUST be used only for multiple independent items, MUST be bounded, MUST return per-item results, and MUST declare all-or-nothing or best-effort; partial success MUST NOT be reported as total success. A business operation that atomically modifies multiple resources MUST be a single operation and MUST NOT be disguised as a batch.

## 7. Asynchronous Delivery [Async]

- At-least-once is a retry guarantee, not unconditional eventual delivery; consumers MUST be idempotent by event id; ordering MUST NOT be assumed unless the contract guarantees it per key or partition.
- Every event MUST carry a stable event id, type, version, occurrence time, correlation id, and a versioned payload; consumers MUST tolerate unknown fields and unknown event types; payload changes follow the compatibility rules.
- Webhooks MUST be signed and carry a timestamp or nonce; receivers MUST verify the signature, enforce a replay window, and reject stale or replayed deliveries.
- Delivery MUST use a finite retry window; after the window, an unacknowledged delivery MUST be recorded as an observable terminal failure, such as a dead-letter or equivalent mechanism; one failing consumer MUST NOT block other deliveries.
- A retrieval, replay, or recovery mechanism MUST exist so a consumer can reconcile after missed or out-of-order deliveries.
- A long-running operation MUST return an operation handle with status, terminal result, and retention; cancellation MUST be supported when business semantics allow, and the contract MUST explicitly declare when it is not; the operation MUST NOT block the initiating request.

## 8. Limits and Backpressure [Common; HTTP / RPC]

- Where applicable, request size, page size, batch size, rate limits, and timeouts MUST be documented in the contract and enforced at the boundary.
- `[HTTP / RPC]` Throttling and overload MUST use the protocol's defined signal — HTTP: 429 with Retry-After; RPC: the equivalent signal. They MUST be distinguishable from validation and authorization failures, and MUST reject or shed explicitly; unbounded work MUST NOT be accepted and then fail silently. Payloads and codes follow `api/errors`.
- Rate limits MUST state their scope and unit, such as actor, tenant, operation, or cost.
- The API MUST define whether a client deadline is accepted and how it propagates; timeout and cancellation mechanics are governed by `error-handling`.

## 9. Documentation [Common]

- Every operation MUST document its purpose, semantics, inputs, outputs, units, limits, idempotency, concurrency behavior, failure modes, and deprecation status; examples MUST be consistent with the contract and generated or tested; documentation MUST NOT describe undeclared behavior.
- Generated clients MUST be generated from the contract and MUST NOT be hand-edited; they MUST tolerate unknown response fields and open enums; generation MUST NOT exempt a client from compatibility requirements; hand-written clients MUST be contract-tested.

## Enforcement

- The contract MUST be linted in CI, and breaking changes MUST be checked against the last released contract.
- The implementation MUST be verified by contract tests; behavior not covered by the contract MUST NOT be treated as supported.
- Review MUST focus on compatibility, protocol applicability, operation modeling, request and response shape, state transitions, pagination, and trust boundaries.
- A `SHOULD` in the body MUST NOT be upgraded to `MUST` in the Checklist or Enforcement, and a `MUST` in the body MUST NOT be weakened; every `SHOULD` deviation MUST be documented at the definition.

## Checklist

- [ ] Contract is machine-readable, authoritative, and example-consistent; CI lints it and checks breaking changes
- [ ] Changes within a major version are additive; the API major version changes only for breaking changes; compatible increments follow the release policy
- [ ] Enum and unknown-field behavior is explicit; JSON uses strings, Protobuf enum names, enum numbers, and field numbers are never reused; request enums are rejected at the business layer; generated clients tolerate unknown values
- [ ] Version lives in one place; deprecation has a migration path and removal condition; usage telemetry is `SHOULD`
- [ ] HTTP method and safe-method semantics are correct, including DELETE idempotency; RPC and async are not forced into REST; parameters do not hide different operations; identifiers are opaque
- [ ] Each input has one location; absent, `null`, and empty are defined for JSON, PATCH, and Protobuf; time, money, and IDs use canonical formats; integers outside ±(2^53−1) are strings; limits reject instead of truncating; generic binding is allowlisted and sensitive fields change only through authorized operations
- [ ] The representation model is canonical; projections return controlled subsets or declared relationships; unbounded top-level collections are paginated with stable order and a page-size cap; bounded embedded collections are exempt; filtering and sorting are allowlisted
- [ ] Operation idempotency is distinguished from Idempotency-Key replay; retryable writes use keys and same-key concurrency does not re-execute; optimistic concurrency or atomic operations are used; PATCH format is explicit
- [ ] Batches are only for independent items and are bounded, per-item, and explicit about partial success; atomic multi-resource business operations are not disguised as batches; long-running work returns an operation handle with status, terminal result, and retention; cancellation is supported or explicitly declared unsupported
- [ ] Async delivery is signed, at-least-once within a finite window, ends in an observable terminal failure, is idempotent by event id, replayable, and ordered only when guaranteed
- [ ] Limits, throttling, and deadlines are documented and enforced with scope and unit; failures use `api/errors`
- [ ] Public types are contract types; internal models and identifiers do not leak; generic binding is allowlisted; server-controlled fields change only through authorized operations or are declared normally writable; client identity is not trusted for authorization
