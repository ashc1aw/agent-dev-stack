---
id: errors
title: API Errors
domain: api
description: "Language-agnostic, high-frequency rules for the failure surface of APIs: transport, protocol, and operation outcomes, status classes, error envelopes, public codes, validation details, retry and replay signals, concealment, and failure compatibility."
scope: "Public, partner, and service-to-service HTTP/REST, RPC, async, streaming, and in-band-error APIs crossing a process boundary. Internal exception design, failure classification, propagation, server-side retry policy, and logging are governed by related rules."
audience: [ai-agents, engineers]
status: active
version: 1.0.0
updated: 2026-11-26
language: en
tags: [api-errors, http-status, error-codes, problem-details, validation, retry, idempotency, webhooks, grpc, graphql]
related: [design, error-handling, logging, naming, input-validation, code-quality, test-strategy]
---

# API Errors

Applies to every failure a consumer can observe across a process boundary: HTTP/REST, RPC, asynchronous webhook delivery, streaming, and in-band-error protocols. Common rules apply to every API; HTTP rules apply to any API carried over HTTP, including webhook receivers and RPC-over-HTTP; REST rules apply to APIs that adopt a REST resource style; RPC rules apply to RPC; Async rules apply to asynchronous delivery; Streaming rules apply to streamed responses; In-band rules apply to protocols with an errors channel, such as GraphQL and JSON-RPC. Failure classification, raising, propagation, internal-to-public mapping, fallback semantics, server-side retry policy, cleanup, and logging are governed by `error-handling` and `logging`; contract compatibility, idempotency mechanisms, limits, and async delivery by `design`; field naming by `naming`; validation rules by `input-validation`. New and modified APIs MUST comply; an existing contract MUST NOT be changed solely to satisfy this rule. `MUST` / `MUST NOT` are required; `SHOULD` permits a documented deviation.

## Protocol Applicability

| Class | Applies to | Typical rules |
|---|---|---|
| Common | Every API | Outcome layers, envelope, public codes, correlation, safety, compatibility |
| HTTP | Any API carried over HTTP, including webhook receivers and RPC-over-HTTP transport | Status selection, headers, media type, caching |
| REST | HTTP APIs that adopt a REST resource style | Resource statuses, 404/405/409/412, DELETE idempotency |
| RPC | RPC APIs | Canonical status, details, trailers |
| Async | Webhooks, events, delivery | Receiver retry classes, terminal failure |
| Streaming | SSE, WebSocket, gRPC streams | Error event or trailer after headers |
| In-band | GraphQL, JSON-RPC, protocol-native errors | Protocol error object, partial success |

## Definitions

A transport outcome is whether a response arrived. A protocol outcome is the protocol-level classification of the response. An operation outcome is whether the business operation achieved its contract. The failure surface is the declared channel that carries an operation failure. An error envelope is the declared representation of a failure. A public error code is the stable machine-readable identifier consumers branch on. Retryable means the failure condition is transient and the same request may be attempted again. Replay-safe means repeating the request cannot cause an unintended additional side effect. Concealment is reporting an unauthorized existing resource as absent. Partial success is an outcome where some items or fields succeeded and others failed. A terminal failure is an asynchronous or long-running operation's final failed state. An in-band error channel is a protocol-defined error object carried inside a successful protocol response. A fallback code is the single public code for unmapped or unexpected failures. A catalogue is the machine-readable registry of public codes. A field path identifies a request input location. A request id identifies one transport attempt; a correlation id identifies a logical operation across attempts and services; an idempotency key identifies a business operation for replay.

## 1. Outcome Layers

Three results MUST be distinguished; one MUST NOT be inferred from another.

| Layer | Question | Values | Rule |
|---|---|---|---|
| Transport | Did a response arrive? | `response_received` / `no_response` | No response gives no protocol outcome; operation is `unknown` unless the client can prove the request was never sent; no API envelope; retry only when replay-safe |
| Protocol | What did the protocol say? | `success` / `client_error` / `server_error` / `redirect` / `in_band` | A protocol error does not prove the operation did not execute; a protocol success does not prove it succeeded |
| Operation | Did the business operation achieve its contract? | `succeeded` / `failed` / `not_executed` / `partial` / `pending` / `cancelled` / `unknown` | Drives business handling; `unknown` is valid and MUST NOT be reported as `failed` or `succeeded` |

- A transport response MUST be received before a protocol or operation outcome can be reported; a client timeout or disconnect MUST be recorded as operation `unknown` or `cancelled`, or as `not_executed` only when the client can prove the request was never sent, and never as a server failure.
- A protocol error MUST NOT be assumed to mean "not executed": a 500, gateway error, or timeout can occur after a commit; the response MUST state `failed`, `not_executed`, or `unknown` when that is known.
- A protocol success MUST NOT be treated as operation success where the protocol carries an in-band outcome: GraphQL `errors`, JSON-RPC `error`, batch per-item results, and long-running operation state MUST be inspected.
- Operation `pending` MUST NOT be retried; poll the operation handle. Operation `partial` MUST NOT be retried as a whole; reconcile per item. Operation `unknown` MUST expose a reconciliation path, such as an idempotency key or operation handle.
- Retry requires all three: the condition is retryable, the operation is replay-safe, and the operation outcome is `unknown` or `not_executed`, or the operation is known not to have committed. See §7.
- The failure surface carries `failed`, `not_executed`, `partial`, `cancelled`, or `unknown` when a response was received; `succeeded` has no failure surface, and `pending` is a state, not a failure.

| Case | Transport | Protocol | Operation | Rule |
|---|---|---|---|---|
| Plain HTTP/REST success | response | 2xx | `succeeded` | No error; 2xx MUST NOT carry failure |
| Plain HTTP/REST failure | response | 4xx/5xx | `failed` / `not_executed` / `unknown` | Declared envelope; status MUST be correct on its own |
| In-band protocol | response | often 2xx | protocol-defined | Inspect the in-band outcome; 2xx is not success |
| Batch partial | response | 207/2xx | `partial` | Per-item results; top level MUST declare partial and MUST NOT claim total success |
| Long-running accepted | response | 202 | `pending` | Not success; later failure is a terminal operation state; 202 MUST NOT defer a known failure |
| Streaming | response/stream | 200/101 | `pending` until terminal | Status cannot change after headers; failure uses the declared error event or trailer; the stream MUST NOT end silently as success |
| Async/webhook | response | 2xx | `pending` | 2xx is receiver acknowledgement, not the business result; terminal failure is recorded separately |
| Client disconnect/cancel | no response | none | `cancelled` / `unknown` | A control signal, not 5xx; separate metric; the operation may have committed |

- In-band and out-of-band rules MUST NOT create two independent representations of the same failure: do not add a custom top-level error beside GraphQL `errors[]`, a second error body beside a JSON-RPC `error`, or a second envelope beside gRPC status/details. Protocol-defined layering is required: GraphQL request errors use HTTP 4xx, field errors use 2xx + `errors[]`; batch uses per-item results; gRPC uses status + details.
- Batch itemized 207/per-item 2xx is the only plain-HTTP exception to "2xx carries no failure"; the contract MUST declare the item schema and overall outcome, and the top level MUST NOT claim total success. 207 MUST NOT be a general partial-failure wrapper.
- Plain HTTP/REST MUST NOT return `{success:false}` in a 2xx. Only a protocol-defined result envelope may do so.
- Client disconnect and cancellation MUST NOT be counted as server errors, logged as `ERROR`, or alerted; use a separate `client_cancelled` metric. They MUST be distinguished from 408 (client request timeout) and 504 (upstream timeout).

## 2. Canonical Semantics and Protocol Mapping

- Public error semantics MUST be protocol-neutral: one condition, one semantic class, one public code. Wire status may differ by protocol; the public code, meaning, retryability, and replay safety MUST NOT.
- The mapping applies only after a protocol response was received; transport failures are outside it. A protocol error does not imply operation `not_executed`; operation may be `unknown`.
- Retryability in the table is a property of the condition, not of replay safety. Replay safety is declared per operation; see §7.
- Concealment changes the semantic class: an authorization failure on an existing resource under a concealment policy is classified as `not found`, with a not-found code and message. It MUST NOT expose a `permission denied` or `insufficient_scope` code.
- Every protocol MUST map its wire errors to these classes; per-operation documentation lists public codes, not raw protocol codes. A condition MUST NOT change class across protocols.

| Semantic class | HTTP | gRPC | JSON-RPC / GraphQL | Retryable |
|---|---|---|---|---|
| Malformed request | 400 | `INVALID_ARGUMENT` | -32700 / -32600 / request error (400) | no |
| Validation failed | 400 or 422, declared | `INVALID_ARGUMENT` | -32602 / `errors[]` | no |
| Unauthenticated | 401 + challenge | `UNAUTHENTICATED` | app code / 401 | no, except a documented refresh |
| Permission denied | 403 | `PERMISSION_DENIED` | app code / 403 | no |
| Not found or concealed | 404 | `NOT_FOUND` | app code / 404 | no |
| Conflict | 409 | `ALREADY_EXISTS` / `ABORTED` / `FAILED_PRECONDITION` | app code / 409 | per code |
| Precondition failed / required | 412 / 428 | `FAILED_PRECONDITION` | app code / 412 or 428 | no; re-read or add the precondition |
| Payload too large / unsupported media | 413 / 415 | `RESOURCE_EXHAUSTED` / `INVALID_ARGUMENT` | app code | no |
| Rate limited | 429 + `Retry-After` | `RESOURCE_EXHAUSTED` | app code / 429 | yes |
| Quota exceeded | 429 | `RESOURCE_EXHAUSTED` | app code / 429 | no, or after reset |
| Unavailable | 503 + `Retry-After` | `UNAVAILABLE` | app code / 503 | yes |
| Upstream invalid response | 502 | `INTERNAL` / `UNKNOWN` | app code / 502 | per code |
| Upstream timeout | 504 | `DEADLINE_EXCEEDED` | app code / 504 | yes if replay-safe |
| Internal | 500 | `INTERNAL` | -32603 / 500 | no |
| Unimplemented / gone | 501 / 410 | `UNIMPLEMENTED` / `NOT_FOUND` | -32601 / app code | no |

- `CANCELLED` is not a semantic class: it is a control signal, not a public error code. The operation outcome is `cancelled` or `unknown`; it is not mapped to an HTTP error status and is not counted as a server error. See §10.
- JSON-RPC error codes MUST be integers. The range `[-32768, -32000]` is reserved; `-32700`, `-32600`, `-32601`, `-32602`, and `-32603` are predefined, and `-32000..-32099` is reserved for implementation-defined server errors. Application and domain codes MUST be outside the reserved range. A JSON-RPC response MUST contain exactly one of `result` or `error`, never both; `message` is short and `data` is optional, bounded, and safe.
- GraphQL layering is not a duplicate representation: request errors use HTTP 4xx with `errors[]`; field errors and partial success use 2xx with `data` and `errors[]`; server errors use 5xx. `extensions.code` is stable and `path` identifies the field.
- gRPC does not map HTTP 502 or 504; it uses `INTERNAL`, `UNAVAILABLE`, or `DEADLINE_EXCEEDED` for the corresponding cause.

## 3. HTTP Status Selection

| Status | Use for | Do not use for |
|---|---|---|
| 400 | Syntax, format, or parse errors; policy A validation; missing or malformed `Idempotency-Key` | Authenticated-but-forbidden; server fault |
| 401 | Missing or invalid authentication; MUST include `WWW-Authenticate` | Authenticated-but-forbidden; insufficient scope |
| 403 | Authenticated-but-forbidden; insufficient scope only when existence is not sensitive | Unauthenticated; invalid, expired, or revoked token; concealing an existing resource |
| 404 | Absent resource; unauthorized existing resource under a concealment policy | A known route with a wrong method, which uses 405 |
| 405 | Method not allowed; MUST include `Allow` | A resource that does not exist |
| 406, 415 | Unacceptable representation; unsupported media type | Business validation failure |
| 409 | Current-state conflict: duplicate create, version conflict without a precondition header, idempotency mismatch, expiry or in-progress, storage constraint conflict | Malformed input; an `If-Match` failure, which uses 412 |
| 410 | A contract-declared permanent removal | Permission concealment |
| 412, 428 | `If-Match` precondition failed; a conditional request precondition is required | General conflict; a missing `Idempotency-Key` |
| 413, 414, 431 | Request body, URI, or headers too large | Business limits |
| 422 | Well-formed but semantically invalid under policy B | Mixed with 400 for the same class |
| 429 | Rate limit or quota exhausted; include `Retry-After` when known | Authentication or validation failure |
| 500 | Unexpected fault in the API itself; internal invariant or integrity failure | Caller error; known dependency failure; client disconnect |
| 501 | A contract-declared but unimplemented operation | An unknown route |
| 502 | As a gateway or proxy, an upstream returned an invalid, unparseable, or incomplete response | Upstream timeout, unavailability, or caller error |
| 503 | This service or a required dependency is temporarily unavailable, overloaded, or under maintenance; include `Retry-After` when known | Permanent failure, quota, or validation |
| 504 | As a gateway or proxy, an upstream did not respond within the deadline | Client request timeout, which uses 408; local processing timeout, which uses 500 or 503 |

- Status MUST be correct on its own; the code only refines it. A proxy or gateway may discard the body, so status MUST NOT depend on the code to make sense.
- Choose one request-validation policy per API: policy A uses 400 for all request validation; policy B uses 400 for syntax or format and 422 for semantics. The same class MUST NOT mix both.
- 401 is only for missing or invalid authentication; 403 is only for authenticated-but-forbidden or insufficient scope. MUST NOT use 403 for unauthenticated requests or 401 for insufficient scope.
- OAuth: missing credentials return 401 with a `WWW-Authenticate: Bearer` challenge and SHOULD NOT include an error code. A malformed request, header, repeated parameter, or multiple token methods returns 400 `invalid_request`. An invalid, expired, or revoked token returns 401 `invalid_token`; the body code MAY refine it to `TOKEN_EXPIRED` or `TOKEN_REVOKED` for refresh guidance but MUST NOT contradict the challenge. Insufficient scope returns 403 `insufficient_scope` only when existence is not sensitive, and SHOULD include the challenge with the required scope. `error_description` MUST be safe; `error_uri` is optional; the body code and challenge MUST agree. A non-OAuth scheme MUST use an equivalent taxonomy and the same 401/403 semantics. No refinement may reveal whether an account exists.
- Concealment wins over `insufficient_scope`: if a 403 would reveal an existing resource, return the concealment 404 with a not-found code and MUST NOT include `WWW-Authenticate: insufficient_scope`.
- 409 is a current-state conflict. If the conflict is detected through `If-Match` or `If-Unmodified-Since`, use 412. 428 is only for requiring a conditional request precondition, such as a mandatory `If-Match`; it MUST NOT be used for a missing `Idempotency-Key`. A version or precondition conflict SHOULD return the current version or ETag when safe, or a safe re-read pointer; it MUST NOT force a blind retry.
- Storage constraints MUST be attributed before mapping: a unique-key conflict caused by a duplicate request is a 409 with a caller-attributed code; a foreign-key conflict caused by an invalid reference is a 409 or 422 with a caller-attributed code; a check, not-null, or type conflict that input validation should have caught is 422 when caller-caused and 500 when it is an internal bug; a deadlock or serialization failure is a retryable 409 or 503 with a specific code; an internal invariant, orphaned data, or corrupted state is the 500 fallback and MUST NOT be reported as a caller conflict. Constraint names, SQL, and table names MUST NOT leak.
- 429 is only for rate limits or quota exhaustion; 503 is only for temporary unavailability, overload, or maintenance. They MUST NOT be used interchangeably, and rate limit and quota MUST use different codes.
- 502 is only for an invalid, unparseable, or incomplete upstream response. 504 is only for an upstream deadline miss. 503 is only for temporary unavailability, overload, or maintenance. 500 is only for an unexpected fault in the API, including an internal integrity failure. A deterministic upstream 4xx caused by our own bad request is 500, not 502; an upstream 4xx caused by the caller and contractually passed through is the corresponding 4xx, not 502. Outside a gateway or proxy architecture, use 503 for dependency unavailability and 500 for internal faults.
- DELETE idempotency MUST be declared: repeating a delete of an already-deleted resource returns 404 or 204 consistently across the API, never 500.
- An unknown route is 404; a known resource with a wrong method is 405 with `Allow`; a contract-declared but unimplemented operation is 501. 501 MUST NOT hide an unknown route.
- MUST NOT invent nonstandard statuses such as 499, 520, or 529. Gateway-generated statuses MUST be documented and normalized at the boundary. 202, 207, and 2xx semantics are defined in §1.

## 4. Error Envelope

- Each API MUST declare one envelope schema. HTTP uses `application/problem+json` (RFC 9457) or one documented custom envelope; endpoints MUST NOT mix them.
- Required fields are `code`, a stable machine-readable string; `message`, safe human text; and `correlation_id`, an opaque logical-operation identifier.
- Optional fields are `status`, which MUST equal the transport status when present; `outcome`; `details[]`; `retryable`; `replay_safe`, only when the operation's safety is dynamic and the API declares the field; `retry_after`; `documentation_url`; `request_id`; `timestamp` in UTC; and `meta`, bounded and safe.
- `outcome` is `failed`, `not_executed`, `partial`, `cancelled`, or `unknown`. `succeeded` and `pending` MUST NOT appear in an error envelope. When `outcome` is omitted, the code and the operation contract MUST define it.
- `retryable` describes the condition; `replay_safe` describes whether repeating the request has an unintended additional effect. `retryable=true` MUST NOT imply `replay_safe=true`. When `replay_safe` is absent, the client MUST use the operation contract or idempotency key.
- `code` is the only machine branch point. `message` MUST NOT be parsed or used for branching; it MUST be safe, non-empty, bounded, free of secrets and internal detail, and localizable.
- Each `details[]` item MUST contain `path`, `code`, and `message`; the path source and syntax are defined in §6. The envelope MUST be additively compatible: clients ignore unknown fields, and no field may be renamed, removed, or change meaning.
- The envelope MUST NOT expose stack traces, SQL, internal paths, hostnames, dependency names or versions, internal identifiers, or secrets. Its size MUST be bounded; the number of details and the message length MUST be capped, and overflow MUST be signaled rather than silently dropped. Detail order SHOULD be deterministic, such as by path.
- The body is JSON in UTF-8 and MUST NOT contain HTML. Error responses MUST NOT enter shared caches by default; sensitive or authenticated errors MUST use `Cache-Control: no-store`. A protocol-native error object, such as gRPC status and details, a JSON-RPC error, or GraphQL errors, is the envelope and MUST NOT be wrapped in a second one.

| RFC 9457 field | Rule |
|---|---|
| `type` | A stable documentation URI, optionally the public code's URI; `about:blank` when no documentation exists. It MUST NOT change randomly. |
| `title` | A stable short summary for the `type`, not instance detail. |
| `status` | MUST equal the transport status. |
| `detail` | A safe explanation for this instance; it MUST NOT be the machine branch point. |
| `instance` | Optional; identifies this occurrence, may carry the request or correlation id, and MUST NOT contain secrets. |
| extensions | `code` when `type` is not the code, `correlation_id`, `outcome`, `retryable`, `replay_safe`, and `errors[]` for validation. |
| validation | `errors[]` items contain `detail`, `pointer` as a JSON Pointer, and `code`; alternatively use the `invalid-params` extension. Each API chooses one. |

- `type` and `code` MUST NOT express different codes. When `type` is the code URI, `code` may be omitted but MUST NOT contradict it; when `type` is `about:blank`, `code` MUST be present.
- A custom envelope uses `details[]`; problem+json uses the `errors[]` extension. Their items map one-to-one: `path` to `pointer`, `message` to `detail`, and the same `code`.
- `Content-Type` MUST be `application/problem+json` for JSON problem responses; `application/json` MUST NOT be used to impersonate it. `message` and `detail` MUST NOT be treated as two different sources of truth.

| Field | Scope | Stable across retries | Source | Use |
|---|---|---|---|---|
| `request_id` | One transport request or attempt | No | Client or server | Transport logs and single-request diagnosis |
| `correlation_id` | A logical operation across services | Yes | Client, server, or trace | Correlated logs, traces, and support |
| `Idempotency-Key` | A business operation for deduplication | Yes | Client | Replay, not tracing |

- The three identifiers MUST NOT be conflated: a request id MUST NOT be used as an idempotency key, and an idempotency key MUST NOT be returned as a correlation id.
- A client-supplied `request_id` or `correlation_id` MUST be validated for length and character set and MUST NOT be reflected or logged verbatim, to prevent injection. `correlation_id` MUST be opaque, unique, and non-sensitive; it MUST NOT encode personal data or secrets. When both ids exist, both SHOULD be returned; at minimum the correlation id MUST be returned for support.

## 5. Public Codes and Catalogue

- Codes MUST be stable, ASCII, machine-readable, namespaced, and consistent in casing and separator within an API. They MUST NOT contain dynamic values, identifiers, personal data, or prose.
- Every code MUST be registered in a machine-readable catalogue with its code, semantic class, protocol status or class, retryability, client action, introduction version, and deprecation state. Replay safety is an operation-contract property and MUST NOT be inferred from the code or catalogue.
- One condition maps to one code; the same condition MUST return the same public code across operations, versions, and protocols. Conditions that require different client action MUST use different codes even when they share a status. `BAD_REQUEST` MUST NOT be a catch-all for distinguishable caller errors.
- Distinguishable high-frequency conditions MUST have distinct codes: authentication missing, malformed, expired, or revoked; permission denied versus insufficient scope; rate limit versus quota; absent versus concealed; version conflict versus precondition failure; unique-key conflict; invalid versus expired cursor; unknown or unsupported parameter; unsupported enum value.
- Each operation contract MUST list the known, caller-actionable codes. The fallback is a global terminal for unmapped or unexpected failures and MUST NOT be an operation-specific failure mode. A known and caller-actionable condition MUST have a specific code; the fallback MUST NOT be used to avoid declaring it. A condition that moves from the fallback to a specific code is an observable contract change and follows the compatibility rules. The fallback MUST be registered once and MUST NOT be redefined per operation.
- The selection semantics of the fallback are governed by `error-handling`; this document governs only its wire form: registered, mapped to the protocol's server-error class, and accompanied by a correlation id.
- Under concealment, the public code and message MUST use the not-found form; `PERMISSION_DENIED` or `INSUFFICIENT_SCOPE` MUST NOT be returned, because the code itself would reveal existence.
- Internal codes MUST NOT be serialized, and vendor or dependency codes MUST be mapped to public codes. Adding a code is compatible for clients that tolerate unknown codes; removing, renaming, or changing a code's meaning, status, or retryability is breaking and follows `design` deprecation.
- Clients MUST tolerate unknown codes and MUST NOT crash or treat them as success; generated clients MUST map unknown codes to a safe fallback. A code MUST identify the business condition, not duplicate the transport status. Public messages MUST come from the catalogue, not be assembled at call sites. The catalogue, contract, and implementation MUST have one source of truth or a CI drift check.

## 6. Validation Failures

- Syntax or parse failures and semantic validation failures MUST be distinguishable through the status policy and codes.
- Authorization MUST precede validation for resources and fields the caller cannot access. Validation errors MUST NOT reveal whether a field, resource, or tenant exists.
- Validation MUST return all field failures in one response, each with a path, code, and safe message, except when continuing would be unsafe or would leak information; then it MUST fail fast with a reason.
- The response MUST distinguish missing or required, invalid format, out of range, unknown field, forbidden field, and conflicting fields.
- Field paths: a JSON body uses JSON Pointer (RFC 6901), such as `/items/0/price`; query, path, and header inputs use a declared prefix, such as `query.limit`, `path.id`, or `header.X-Request-Id`, or a declared `{in, path}` structure. Each API chooses one convention. Paths MUST point at request input, not internal model names, database columns, or table names. Arrays use explicit indexes; a field name containing a dot MUST use JSON Pointer to avoid ambiguity. Cross-field validation MUST use a `paths[]` array for all involved inputs or a declared field-group path. A non-JSON protocol MUST define an equivalent path syntax.
- A message MUST NOT echo secrets or the whole input; sensitive values MUST be redacted and echoed values MUST be length-bounded. `details` MUST be bounded; when the limit is exceeded, return a summary code with the count and a deterministic first N. Duplicate identical failures MUST be deduplicated.
- The unknown-field policy, reject, ignore, or preserve, follows `design`; a rejected unknown field MUST return a specific code, not a generic parse error.
- Request-shape failures MUST use specific codes and MUST NOT become a 500 or a silent empty result: an invalid or expired pagination cursor, a page size over the maximum with the allowed maximum returned, an unknown or unsupported filter, sort, or expand field, and an unsupported enum or parameter value with allowed values when safe.
- A localized message MAY vary with `Accept-Language`; code, path, and status MUST NOT vary. Validation errors MUST NOT be usable to probe hidden fields or resources: an authorization failure and a validation failure MUST NOT produce distinguishable existence signals.

## 7. Retryability, Replay Safety, and Idempotency

Retryable and replay-safe are orthogonal; neither implies the other. Retryable describes whether the failure condition is transient and may disappear on another attempt, signaled by status, code, and `Retry-After`. Replay-safe describes whether repeating the request can cause an unintended additional side effect, determined by operation idempotency, a safe method, or an idempotency key and declared in the operation contract.

| | Replay-safe | Not replay-safe |
|---|---|---|
| Retryable | Retry the same request with backoff | Retry only with an idempotency key or reconciliation path; otherwise do not retry automatically |
| Not retryable | Retrying is pointless; fix the cause | Fix the cause or issue a new request; do not retry automatically |

- `retryable` and `Retry-After` express the condition only and MUST NOT be interpreted as replay-safe. A non-idempotent write that returns a transient 503 MUST NOT be retried automatically without an idempotency key or a reconciliation path. An idempotent GET that returns a deterministic 400 MUST NOT be retried. When the operation outcome is `unknown`, replay safety and reconciliation MUST be assessed before any retry.
- A 409's retryability and replay safety MUST be declared per code: a duplicate-resource conflict is not retryable but replaying it has no additional effect; an idempotency-key reuse is neither; an in-progress idempotency request is retryable with the same key and replay-safe with it; a version conflict is not retryable as-is but a stale request has no effect, so the client re-reads and reapplies; a transient deadlock or serialization conflict is retryable and replay-safe only when the operation is idempotent or keyed; an expired idempotency key is neither, because the original outcome cannot be proven.
- A 412 precondition failure is not retryable and is replay-safe but pointless; the client MUST re-read and reapply on the new version. A 428 is neither retryable nor replay-safe without the precondition; the client MUST add it. 500 and 501 are not retryable and MUST NOT advertise retryability. 502 and 504 are retryable only when transient and replay-safe. 503 and 429 are retryable with `Retry-After`; replay safety is still per operation.
- Idempotency-Key lifecycle MUST be declared: a required key that is missing returns 400 `IDEMPOTENCY_KEY_REQUIRED` and MUST NOT be accepted silently; a malformed key returns 400 `INVALID_IDEMPOTENCY_KEY`; the same key with the same payload MUST NOT re-execute and MUST replay the stored outcome, success or terminal failure, within the retention window; the contract MUST state whether a transient failure is replayed or may re-execute; the same key with a different payload returns a specific 409 or 422 and one choice is used consistently; concurrent requests with the same key wait and replay or return 409 `IDEMPOTENCY_IN_PROGRESS` with `Retry-After`, never execute twice; an expired key returns 409 `IDEMPOTENCY_KEY_EXPIRED`, is not retryable, requires a new key and reconciliation, and MUST NOT execute silently; when the key is optional, the contract MUST state that requests without it are unprotected.
- A client timeout means the operation outcome is `unknown`; the API MUST provide a retrieval path through the idempotency key or operation handle, and a retry is allowed only when replay-safe. 408 MUST NOT be used for an upstream timeout, which uses 504; 401 MUST NOT be retried with the same credentials, only through a documented refresh flow. A transient storage deadlock or serialization failure MUST map to a retryable 409 or 503 specific code, not 500; replay safety remains per operation.
- Rate limit and quota MUST be separated: a rate limit is per-window and returns 429 with a short `Retry-After`, retryable after the window; a quota is a cumulative entitlement and returns 429 `QUOTA_EXCEEDED`, with `Retry-After` only when the reset is known, and the client waits for reset or upgrades rather than retrying immediately. They MUST NOT share a code or semantics, and 402 MUST NOT be used unless the contract explicitly defines it.
- `Retry-After` MUST NOT appear on a deterministic error, MUST NOT hide an unbounded outage, and MUST be honest, bounded, and in one format per API, either seconds or an HTTP date.

## 8. Safety and Concealment

Each API MUST choose one policy and apply it uniformly; it MUST NOT choose per endpoint, resource, or method.

| Policy | Unauthorized access to an existing resource | Semantic class and code | `WWW-Authenticate` |
|---|---|---|---|
| Concealment | 404 | `not_found`; not-found code and message | MUST NOT include `insufficient_scope` or another challenge that reveals the real reason |
| Transparent | 403 | `permission_denied` or `insufficient_scope` | MAY include `error="insufficient_scope"` only when existence is not sensitive |

- Under concealment, unauthorized access and genuine absence MUST be indistinguishable in status, code, message, and body shape, and SHOULD be indistinguishable in size and timing. The policy MUST be consistent across GET, PUT, PATCH, and DELETE; the same hidden resource MUST NOT return 404 on one method and 403, 409, or 422 on another.
- A collection endpoint MUST define its behavior and MUST NOT reveal existence through a count, an empty list versus an error, or a pagination difference. Cross-tenant resources MUST follow the same policy; 403, 409, or 422 MUST NOT reveal their existence.
- `insufficient_scope` is a 403 under the transparent policy. When existence is sensitive, concealment wins and the response is 404 with a not-found code. A 401 authentication challenge does not reveal resource existence and may be returned normally. Internal logs MAY record the true reason; the external response MUST use the concealed result.
- Error responses MUST NOT contain secrets, credentials, tokens, session data, personal data, internal hostnames, IP addresses, file paths, SQL, stack traces, dependency versions, or internal identifiers.
- Authentication failures MUST NOT reveal whether an account or credential exists; an unknown user and a wrong password MUST be indistinguishable in status, code, and message.
- Validation errors MUST NOT expose hidden fields, server-side rules beyond policy, or whether a hidden resource exists; see the authorization-before-validation rule in §6.
- Dependency failures MUST be summarized; raw upstream error bodies and codes MUST NOT be passed through. Error payloads MUST be safe for logs and user interfaces: no control characters, no unescaped HTML, bounded length, and rendering clients MUST escape.
- Error responses MUST NOT enter shared caches by default; only explicitly safe, non-sensitive errors MAY set cache headers, and sensitive or authenticated errors MUST use `Cache-Control: no-store`.
- Request and correlation ids MUST NOT encode personal data or secrets; client-supplied values MUST be validated for length and character set and MUST NOT be reflected verbatim. Production MUST NOT enable verbose or debug errors through a request header; a diagnostic mode MUST be authenticated, off by default, and non-public.
- A public code MUST NOT reveal internal architecture, such as `REDIS_DOWN`; use a stable public condition such as `SERVICE_UNAVAILABLE`.

## 9. Compatibility and Consistency

- Each API MUST have one envelope, one set of public codes, and one semantic-to-wire mapping; the same condition MUST return the same code and meaning across operations.
- The error schema and every public code are contract. They MUST be in the machine-readable contract, documented per operation, and versioned with `design`.
- Changes MUST be additive: new optional fields and new codes. Fields or codes MUST NOT be renamed or removed, and a code's meaning, status, or retryability MUST NOT change. Changing the status or code for an existing condition is breaking under `design`.
- Clients MUST ignore unknown error fields and tolerate unknown codes; generated clients MUST NOT treat an unknown code as success. The `details` shape MUST be consistent across operations; operation-specific fields MUST be additive and documented.
- Localization MUST NOT change the code, status, or path. When messages are cached, use `Vary: Accept-Language` or `no-store`.
- Error codes, fields, endpoints, and API versions MUST have a deprecation marker, migration path, and removal condition; a removed code or field name MUST NOT be reused. An unsupported API version or deprecated endpoint MUST return a specific code, not a generic 404. Changing the concealment or transparent policy is a security and contract change and MUST be documented and assessed for information leakage.
- Error documentation MUST list per-operation codes and shared catalogue entries. Examples MUST be generated from the schema or tested. Catalogue, contract, and implementation drift MUST be detected in CI. Undocumented error behavior MUST NOT be treated as supported.

## 10. Protocol-Specific Failures

- gRPC: use the canonical status with `google.rpc.Status.details`; the machine code MUST NOT exist only in the message. `ErrorInfo.reason` is the public code in `SCREAMING_SNAKE_CASE`, `domain` is stable, and `metadata` is bounded and safe. `BadRequest.FieldViolation` carries field, description, and reason for validation. `RetryInfo.retry_delay` is used only when retryable. `LocalizedMessage` carries a safe localized message, and `Help.Link` carries a documentation link. Clients MUST ignore unknown details; details MUST NOT contain secrets or internal data.
- gRPC `CANCELLED` is a control signal, not a public error code; the operation outcome is `cancelled` or `unknown`. It MUST NOT be mapped to an HTTP error status, MUST NOT be turned into 499, 408, or 520, and MUST NOT be counted as a server error or retried automatically; only a new replay-safe attempt may retry. It MUST be distinguished from `DEADLINE_EXCEEDED`, which is a timeout, and `UNAVAILABLE`, which is transient. A write that may have committed MUST provide a reconciliation path.
- JSON-RPC: the response contains exactly one of `result` or `error`. Error codes are integers; `[-32768, -32000]` is reserved, with `-32700` and `-32600..-32603` predefined and `-32000..-32099` reserved for implementation-defined server errors. The rest of the reserved range is reserved for future use, and application or domain codes MUST be outside the reserved range. `message` is short and `data` is optional, bounded, and safe. The HTTP status follows the protocol binding, and a second error body MUST NOT be added.
- GraphQL: `errors[]` is the in-band channel and `extensions.code` is stable. A response is classified as follows.

| HTTP | `data` | `errors` | Operation outcome | Rule |
|---|---|---|---|---|
| 200 | non-null | empty | `succeeded` | Success |
| 200 | non-null | non-empty | `partial` | Use the data and inspect the errors; MUST NOT treat as total success |
| 200 | null | non-empty | `failed` or `unknown` | No data; handle the errors |
| 200 | null | empty | protocol violation | Treat as an error, never as success |
| 400 | not applicable | request errors | `not_executed` | Request-level error |
| 5xx | not applicable | may be present | `failed` or `unknown` | Server error; do not assume the operation did not execute |

- GraphQL `errors[].path` identifies the field and `locations` identifies the query position. A partial response MUST NOT be cached as total success, and per-field errors MUST be preserved. `errors[]` MUST NOT be accompanied by a second top-level error envelope. A request error may use HTTP 4xx with `errors[]`; that is protocol layering, not duplication.
- Batch: return a per-item status and code. The response MUST declare all-or-nothing or best-effort, and partial success MUST NOT be reported as total success. A top-level envelope MUST NOT hide item failures. 207 is only for itemized results, and the item count MUST be bounded.
- Async and webhooks: producer-facing failures use the normal API error surface. A webhook receiver returns 2xx only after durable acceptance; a permanent rejection returns 4xx with a code and is not retried; a transient rejection returns 408, 429, or 5xx with `Retry-After` and is retried. Signature or replay failures are permanent 401 or 403. The same event id MUST be idempotent. A delivery failure MUST end in an observable terminal state, such as a dead-letter record, with a code, and one consumer MUST NOT block other deliveries.
- Long-running: 202 is accepted and `pending`, not success. A failure is a terminal state of the operation resource, returned by polling as 200 with a `failed` state and carrying a code, safe message, correlation id, and retention. Cancellation is a terminal state, not a failure. A failure MUST NOT be lost silently.
- Streaming: the status cannot change after headers. A mid-stream failure MUST use the declared error event or trailer with a code and message, and the stream MUST NOT end silently as success. A transport disconnect is not a business error.
- Partial failure MUST preserve a per-item index or correlation id for reconciliation. Client cancellation is a control signal; it MUST NOT be returned as 5xx, counted as a server error, or alerted, and a possibly committed operation MUST have a reconciliation path.

## 11. Documentation, Testing, and Enforcement

- The error catalogue MUST be machine-readable and authoritative. The envelope schema and per-operation codes MUST be in the contract. CI MUST validate the schema, code registration, semantic-to-wire consistency, status/code/body agreement, and drift between catalogue, contract, and implementation.
- CI or lint SHOULD detect plain-HTTP 2xx-with-error, a missing envelope, a 429 or 503 without `Retry-After`, a 500 that advertises retryability, 428 used for a missing `Idempotency-Key`, leaked stack traces, SQL, or secrets, undocumented codes, sensitive errors in shared caches, and inconsistent 403/404 policies.
- Every public code MUST have at least one triggering test asserting its status, code, envelope, and absence of leakage; this complements, and does not restate, the failure-path coverage required by `error-handling`.
- Tests MUST cover the three outcome layers, including a transport reset, a 500 after commit with an `unknown` outcome, and an in-band partial; OAuth missing, malformed, expired, revoked, and insufficient scope; authorization before validation; concealment and transparent policies; the idempotency-key lifecycle; retryable and replay-safe combinations for 409; GraphQL partial success; JSON-RPC reserved codes; gRPC `CANCELLED`; batch partial; webhook retry classes; streaming mid-stream failure; long-running terminal failure; request and correlation id separation; and localization invariance.
- The server MUST log each failure once at the boundary with the internal code and correlation id, following `logging`. Metrics MUST be labeled by status and public code, which are bounded, and MUST NOT be labeled by message. Client disconnects use a separate metric. Logs MUST NOT contain sensitive response data.
- Review MUST focus on outcome layers, semantic-to-wire mapping, status and code mapping, envelope shape, catalogue, authentication classification, validation leakage, retryability versus replay safety, concealment, compatibility, and partial failure. Every `SHOULD` deviation MUST be documented at its definition.

## Checklist

- [ ] Transport, protocol, and operation outcomes are separate; 2xx is not success, 4xx/5xx is not proof of no execution, and no response is not failure; `unknown` is explicit
- [ ] Plain HTTP/REST has no 2xx-with-error; in-band, 207, 202, streaming, async, and disconnect semantics are explicit; GraphQL partial success is defined
- [ ] Public semantic classes and HTTP, gRPC, JSON-RPC, and GraphQL mappings agree; concealment changes the semantic class
- [ ] OAuth: missing returns 401 with a challenge; malformed returns 400 `invalid_request`; invalid, expired, or revoked returns 401 `invalid_token`; insufficient scope returns 403 only when existence is not sensitive
- [ ] 403/404: concealment is 404 with a not-found code; transparent is 403 with `insufficient_scope`; a 404 carries no authentication challenge; the policy is uniform across methods, resources, and tenants
- [ ] One envelope, RFC 9457 or documented custom, with correct `type`, `title`, `status`, `detail`, and `instance` mapping and `code` as the only branch point; `request_id`, `correlation_id`, and `Idempotency-Key` have separate responsibilities
- [ ] Codes are stable, namespaced, registered, and never reused; unknown codes degrade safely; operation modes and the fallback are distinguished
- [ ] Validation returns every field path and rule code; authorization precedes validation; cursor, parameter, and enum errors have specific codes; path sources are defined
- [ ] Retryable and replay-safe are orthogonal; the 2×2 matrix and 409 subtypes are explicit; `retryable` does not imply replay-safe
- [ ] 428 is only for conditional requests; idempotency-key missing, expired, mismatched, in-progress, and failed-replay semantics are defined; a non-idempotent write without a key is not retried automatically
- [ ] 500 is not retryable; 502/503/504 attribution is tight; database constraints and internal integrity failures are distinguished; client disconnects are not 5xx; rate limit and quota are separate, and `Retry-After` is used only when known and retryable
- [ ] No secrets, personal data, stack traces, SQL, internal names, or dependency internals; sensitive errors are not cached; correlation id input is validated
- [ ] JSON-RPC reserved range and result/error exclusivity are enforced; gRPC `CANCELLED` is a control signal; gRPC details are correct
- [ ] Error schemas and codes evolve additively; the catalogue has one source of truth; deprecations are never reused; batch, async, stream, and long-running failures are explicit
