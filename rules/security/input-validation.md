---
id: input-validation
title: Input Validation
domain: security
description: "Language-agnostic, high-frequency rules for handling untrusted input: trust boundaries, closed-world schemas, decoding and canonicalization, bounds and parser safety, semantic checks, server-authoritative fields, uploads, dangerous sinks, failure behavior, and tests."
scope: "All code that accepts, parses, decodes, or acts on data crossing a trust boundary: HTTP/RPC requests, webhooks, queues and events, files and uploads, configuration and environment, CLI arguments, third-party responses, and stored data of untrusted provenance. Validation error statuses, codes, and envelopes are governed by `errors`; SQL construction and identifiers by `queries`; contract shape, canonical wire formats, and limits by `design`; failure classification and propagation by `error-handling`; log redaction by `logging`; naming by `naming`; change discipline and single-source constraints by `code-quality`; test strategy by `test-strategy`."
audience: [ai-agents, engineers]
status: draft
version: 0.1.0
updated: 2026-12-02
language: en
tags: [security, input-validation, injection, canonicalization, uploads, ssrf, deserialization]
related: [queries, errors, design, error-handling, logging, naming, code-quality, test-strategy]
---

# Input Validation

Applies to every value that crosses a trust boundary before it is accepted, parsed, decoded, or used: HTTP/RPC requests, webhooks, messages and events, files and uploads, configuration and environment, CLI arguments, third-party responses, and stored data of untrusted provenance. Client-side validation is a usability aid, never the security control. Validation failure statuses, codes, and envelopes are governed by `errors`; SQL construction and identifiers by `queries`; contract shape, canonical wire formats, and limits by `design`; failure classification and propagation by `error-handling`; log redaction by `logging`; naming by `naming`; change discipline and single-source constraints by `code-quality`; test strategy by `test-strategy`. New and modified code MUST comply; do not add validation to unrelated code solely to satisfy this rule. `MUST` / `MUST NOT` mark invariants required for security or correctness; `SHOULD` permits a deviation that MUST record evidence, such as a declared trust model or verified sink behavior. `MAY` marks an explicit option.

## Definitions

- Untrusted input is any value whose producer is outside the trust domain that will use it. Provenance is the origin and handling history of a value and decides trust; storage location does not.
- A trust boundary is a point where data from a lower-trust source enters code with higher privilege or authority.
- Validation accepts or rejects a value against declared constraints. Sanitization transforms content to remove disallowed structure. Encoding renders a value safe for one specific sink context. None substitutes for another.
- A canonical form is the single declared representation of a field after its encoding layers are parsed and any permitted normalization is applied.
- A closed-world schema admits only declared fields, values, and selectors.
- A sink is an interpreter that gives syntax meaning to a value: a query language, shell, filesystem, HTML, URL, template engine, or deserializer.
- Bounded input has an explicit maximum on size, count, depth, or cost before parsing.
- A server-authoritative field has a correct value determined by the server's identity, policy, or state, not by the client.
- Fail closed means an invalid, ambiguous, or unavailable validation path results in rejection, never in proceeding with unvalidated data.

## 1. Trust Boundaries and Provenance

- A trust-boundary inventory MUST be maintained by data source and component boundary. Data sources include network clients, partner and third-party services and their responses, queues and events, files and uploads, configuration and environment variables, CLI arguments, and stored data of untrusted provenance. Component boundaries include the service edge, parsers and deserializers, process and subprocess boundaries, and privileged sinks: query, shell, filesystem, HTML, URL, and template.
- Each boundary MUST have a named validation owner. Validate at the closest boundary that knows the complete schema, and again at the consuming boundary when meaning or privilege changes.
- Client-side validation MUST NOT be the only validation; every server entry point MUST revalidate.
- Stored data MUST NOT be trusted because it is stored; data of untrusted provenance MUST be revalidated before use in a new context.
- Input that requires proof of origin, such as a signed payload, MUST have its origin and integrity verified before it is parsed or used for expensive work; replay window and ordering are governed by `design`.
- Each value MUST have one canonical location. The same input appearing in multiple locations or aliases with conflicting values MUST be rejected, not merged; location and unknown-field policy are governed by `design`.

## 2. Closed-World Shape

- Every input MUST have a declared type, format, constraints, requiredness, and default or absence semantics; absent, `null`, and empty semantics follow `design`.
- Validation MUST be closed-world by default: fields, parameters, enum values, and selectors that are not declared MUST follow the API's declared unknown-field policy; a security-sensitive object MUST reject unknown fields and MUST NOT ignore them silently.
- Enums, sort and filter keys, operators, expansion fields, content types, languages, file types, redirect targets, and template names MUST be allowlisted; user input MUST NOT select code paths or syntax structure.
- Parsing MUST use a strict parser. Duplicate keys or parameters, conflicting representations, and inputs for which the parser would choose one of several values arbitrarily MUST be rejected.
- Types MUST be exact: implicit cross-type coercion MUST NOT be used; `NaN`, infinities, overflow, and precision loss MUST be rejected; booleans and numbers MUST come from the declared type.
- The request media type and character set MUST match the contract; unsupported types MUST be rejected; status and code selection are governed by `errors`.
- Map and dictionary inputs MUST reject keys that can alter runtime object internals or metadata and MUST use safe map construction or a key allowlist; do not rely on naming one specific key.

## 3. Decoding and Canonicalization

- Each encoding layer declared by the protocol or format MUST be decoded exactly once by the parser that owns it; validation MUST apply to the representation the consumer will interpret. Extra or repeated decoding MUST NOT be applied, and a less-decoded form MUST NOT be validated while a more-decoded form is used.
- The character encoding MUST be declared. Malformed, overlong, or invalid sequences, NUL, and control characters without a declared purpose MUST be rejected; UTF-8 is the default.
- Unicode normalization, where applied, MUST be declared per field and MUST be limited to treating canonically equivalent human-readable text as equal. Opaque identifiers, credentials, passwords, cryptographic material, signed payloads, and values whose contract requires exact bytes MUST NOT be normalized unless the contract explicitly declares it.
- Case folding, where applied, MUST be declared per field; protocol tokens and identifiers SHOULD use ASCII rules; case and trimming MUST NOT depend on the process locale.
- Leading and trailing whitespace MUST be trimmed or rejected by a declared policy; empty and whitespace-only values MUST be distinguished.
- Every variable-length value MUST be bounded in bytes and code points after any permitted normalization; security-sensitive identifiers SHOULD reject confusable or mixed-script forms.
- Dates and times MUST be parsed strictly with an explicit timezone; ambiguous or nonexistent local times MUST be rejected. Numbers MUST be parsed exactly and locale-independently; money and precision follow `design`.
- URLs and hostnames MUST be parsed by a standards-compliant parser; scheme, host, and port MUST be allowlisted; userinfo, backslashes, and control characters MUST be rejected; allowlist comparison MUST use the canonical form.

## 4. Bounds and Parser Safety

- Every variable-length or variable-count input MUST have an explicit maximum before parsing: request-body bytes, header count and length, field bytes and characters, array and map element count, nesting depth, batch and page size, upload size, decompressed size, archive entry count, and regex input length.
- Input over a limit MUST be rejected; it MUST NOT be truncated or silently dropped. Decompression and archive expansion MUST be bounded by total size and ratio, and streaming MUST carry a hard cap.
- `Content-Length` MUST NOT be trusted; limits MUST be enforced on actual bytes, and parsing and reads MUST have a timeout.
- Parser cost MUST be bounded: user-supplied regular expressions MUST NOT be executed; a library regular expression over untrusted input MUST use a linear-time implementation or a timeout and input cap; JSON, XML, and multipart depth, entity count, and part count MUST be capped; XML MUST disable DTD, external entities, and network access.
- Memory MUST NOT be allocated from an untrusted declared length; integer digit count and sequence length MUST be bounded.
- Standard formats MUST use a maintained parser; `eval` or dynamic evaluation MUST NOT be used to parse input.

## 5. Semantic Validation

- Validation MUST cover requiredness, type, format, range, length, enum membership, cross-field consistency, and domain invariants; syntax and shape alone are insufficient.
- Ranges MUST declare whether bounds are inclusive or exclusive; an out-of-range value MUST be rejected, not clamped or defaulted.
- Validation failures SHOULD be aggregated into one response with a path and code for each field; validation MUST fail fast when continuing would be unsafe or would leak information. The error envelope, status, and path syntax are governed by `errors`, including any stronger aggregation its contract requires.
- Authorization MUST precede validation for protected resources so validation errors cannot reveal existence; see `errors`.
- Business and domain invariants MUST also be enforced in the layer that owns them; input validation MUST NOT substitute for authorization or a database constraint (`queries`).
- Referenced identifiers MUST be format-checked; existence, ownership, and tenant checks belong to the operation and authorization boundary and MUST NOT rest on format validation.
- An omitted optional field MUST follow its declared absence semantics; when the field is present, validation MUST NOT be skipped.

## 6. Identity, Ownership, and Mass Assignment

- A server-authoritative field has a correct value determined by the server's identity, policy, or state. Such fields MUST be derived server-side and MUST NOT be accepted through generic request binding. A field is not permanently forbidden by name: when the contract permits it, it MAY change through a dedicated, authorized operation that validates the state transition and the actor's authority.
- Typical examples are identity, tenant, role and permissions, price and totals, status, timestamps, and audit fields; the test is who has authority to decide the value, not the field name.
- Generic create and update MUST bind only to an explicit writable allowlist; they MUST NOT bind directly to an internal model or entity, and unknown or read-only fields MUST be rejected.
- Client-supplied tenant, owner, or role values MUST NOT be used for authorization; after format validation, authorization MUST be enforced server-side against the authenticated principal.
- Tokens, signatures, and claims MUST be verified server-side before use; a client-asserted role or a value that merely looks signed MUST NOT be trusted.
- Client IP, scheme, host, and forwarding headers MUST be trusted only when received from a declared trusted proxy; otherwise they MUST be derived from the connection.

## 7. Files and Uploads

- File size and count MUST be capped before reading; uploads MUST be streamed and rejected when over the cap, not read fully into memory first.
- A client-declared media type or extension MUST NOT be trusted; accepted types MUST be allowlisted, and a security-relevant type MUST be verified against content signatures or magic bytes.
- A client file name MUST NOT be used as a path: directory components MUST be removed; absolute paths, traversal, and control characters MUST be rejected; and length MUST be capped. The stored name MUST be generated server-side, and files MUST be stored outside the web root and executable paths.
- Archives MUST cap entry count, total expanded size, expansion ratio, and nesting depth; traversal paths and symbolic links MUST be rejected.
- Untrusted files MUST be parsed with least privilege and isolation; malware scanning MUST be used where the threat model requires it; uploaded content MUST NOT be executed.
- Serving MUST set a safe content type and `nosniff`, and an attachment content disposition where appropriate; uploaded content MUST NOT be executable from the application origin.

## 8. Sinks and Encoding

- A value MUST be safe for the interpreter it enters. The boundary validates structure; the sink encodes for its context; untrusted input MUST NOT be concatenated into syntax.
- Each sink below imposes an invariant. Details specific to a sink remain with the related rule.

| Sink | Required handling |
|---|---|
| SQL / query builder | Bind values; allowlist identifiers, sort keys, and operators; construction is governed by `queries`. |
| Shell / subprocess | Use an argument-vector API with a fixed executable; never build a shell command string; shell escaping is not the primary control. |
| Filesystem / path | Resolve to a canonical absolute path, including symlinks and reparse points, and test containment by path components, never by string prefix; reject traversal, absolute, and device paths; open relative to a directory handle or use no-follow, TOCTOU-safe APIs. |
| HTML / UI | Encode at render time for the body, attribute, script, and URL context; sanitize rich text with an allowlist; CSP is defense in depth only. |
| URL / HTTP client | Allowlist schemes; resolve DNS, validate every resolved address, and bind that check to the address actually connected to, through resolve-once or a connect-time check, to prevent rebinding; re-resolve and revalidate every redirect, bound redirects, reject userinfo, and use an egress allowlist where required. |
| Template / expression | Never compile or evaluate untrusted input; allowlist template names; pass values as data. |
| Deserialization | Use data-only formats; never accept untrusted polymorphic type tags; allowlist types when unavoidable; verify integrity where required. |
| XML | Disable DTD, external entities, and network access; bound entity expansion. |
| Headers / redirects | Reject CR, LF, and control characters; allowlist header names and values; redirect only to relative paths or allowlisted targets. |
| Logs | Use structured records and escape untrusted values; redaction is governed by `logging`. |

- A denylist or escaping routine MUST NOT be the primary control; structured APIs, allowlists, and context-specific encoders take precedence.
- Sanitization is permitted only for declared free-form content, MUST be allowlist-based and idempotent, and MUST NOT replace output encoding; structural inputs MUST be rejected rather than cleaned.

## 9. Failure Behavior

- Validation MUST fail closed: invalid, ambiguous, or unvalidated input MUST be rejected; a validator error or an unavailable validator MUST be treated as failure, never as permission to skip validation or continue with a default.
- Validation MUST complete before observable state changes; a rejected request MUST NOT write or cause side effects.
- Error responses MUST NOT echo input or secrets, MUST NOT expose parser internals, stack traces, queries, or whether a hidden resource exists, and MUST be bounded; the response shape follows `errors`.
- Validation MUST NOT silently coerce, truncate, or normalize in a way that changes meaning; when normalization is permitted, storage and comparison MUST use only the canonical form.
- Validation MUST be deterministic and free of side effects, and MUST NOT depend on locale, current time, randomness, or process-wide mutable state (`code-quality`).
- Rejection is a security decision and MUST NOT depend on whether logging or metrics succeed; a logging or metrics failure MUST NOT allow a request. Rejections SHOULD be counted by path and code rather than recording raw values, and spikes SHOULD alert; sampling and alerting are observability, not enforcement.

## 10. Validation Architecture

- Each component MUST have one authoritative schema or validator for its constraints, shared with the contract; drift is governed by `design` and `code-quality` and checked in CI.
- Validation MUST be layered explicitly: parse and syntax, shape and schema, then semantics and domain invariants; partial checks MUST NOT be scattered across call sites.
- Validators MUST be pure, deterministic, framework-independent, and reusable; they MUST return structured results and MUST NOT depend on request objects or framework types.
- A security-critical constraint MUST be enforced in the layer that owns it; boundary validation MUST NOT be the only protection for a domain invariant.
- Configuration, environment variables, and CLI arguments are untrusted input: they MUST be validated at startup or entry, invalid configuration MUST fail fast, and secrets MUST NOT appear in logs or errors.

## Enforcement

- CI and static checks SHOULD cover only mechanically decidable faults: raw string construction at a sink, direct binding to an internal model, a detectable missing body or upload limit, and direct binding of a server-authoritative field; they MUST NOT claim to detect semantic correctness, canonicalization order, authorization completeness, or sink-safety completeness.
- Tests MUST cover every declared constraint and boundary: missing and extra fields, wrong type, `null` and empty, minimum and maximum, duplicate keys and parameters, the encoding-bypass matrix (raw, percent-encoded, double-encoded, Unicode, duplicate), oversized and deeply nested payloads, traversal paths, SSRF targets, archive bombs, mass assignment, and attempts to write server-authoritative fields.
- Property-based or fuzz tests SHOULD cover parsers and validators; canonicalization SHOULD be tested for idempotence and absence of re-decoding. Contract tests MUST assert agreement between the schema, validator, and constraint source, and authorization before validation for protected resources.
- Review MUST assess the boundary inventory, closed-world shape, decode order, resource bounds, server-authoritative fields, sink binding, and fail-closed behavior; every `SHOULD` deviation MUST record its evidence, and the Checklist MUST match the body's strength.

## Checklist

- [ ] Boundaries are inventoried by data source and component; every server entry point revalidates; client validation is not a control; stored and third-party input is treated as untrusted
- [ ] Schemas are closed-world; unknown fields follow a declared policy; selectors are allowlisted; types are exact; duplicate and ambiguous input is rejected; runtime-internal keys are rejected
- [ ] Each declared encoding layer is decoded once by its owning parser; validation targets the consumed representation; invalid encodings and control characters are rejected; normalization is field-specific with exceptions for opaque, credential, cryptographic, and exact-byte values; length is bounded after normalization
- [ ] Parsing has explicit limits; over-limit input is rejected, not truncated; decompression, archives, and parser cost are bounded; no user-supplied regex, XXE, or `eval`
- [ ] Semantic validation covers range, length, enum, cross-field, and domain invariants; ranges are not clamped; aggregation is the default with fail-fast exceptions; authorization precedes validation
- [ ] Server-authoritative fields are derived server-side; writable fields use an allowlist; tenant, owner, and role are not authorization; proxy metadata is trusted only from a trusted proxy
- [ ] Uploads have size and count limits; type is verified by allowlist or content; file names are not paths; archives are bounded; parsing is least-privilege; serving is safe
- [ ] Every sink encodes for its context or uses structure; SQL binding is governed by `queries`; shell uses an argument vector; path containment is by component; SSRF checks bind to the connected address and every redirect; no template evaluation or unsafe deserialization; XML external entities are disabled; headers reject CRLF; logs are redacted
- [ ] Validation fails closed; validator errors are failures; rejection has no side effects; no silent coercion or echo; validation is deterministic; rejection does not depend on observability
- [ ] Constraints have one authoritative source; layers are explicit; validators are pure and framework-independent; security-critical constraints are enforced by their owner; configuration and CLI are validated; tests cover the bypass matrix and fuzzing; review and Checklist coverage
