---
id: secrets
title: Secrets Management
domain: security
description: "Language-agnostic, high-frequency rules for classifying, storing, injecting, exposing, rotating, revoking, and responding to leaked secrets."
scope: "All code, configuration, build and deployment pipelines, and operational practices that create, store, inject, use, rotate, or expose credentials or cryptographic key material. Password hashing, authentication and authorization, cryptography design, log redaction mechanics, and input validation are out of scope; adjacent rules are referenced, not restated."
audience: [ai-agents, engineers]
status: draft
version: 0.1.0
updated: 2026-12-02
language: en
tags: [security, secrets, credentials, rotation, revocation, leak-response, ci-cd]
related: [input-validation, logging, error-handling, design, queries]
---

# Secrets Management

Applies to any code, configuration, pipeline, or operational practice that creates, stores, injects, uses, rotates, revokes, or exposes a secret. Password hashing and authentication flows, authorization policy, cryptographic algorithm and protocol design, log redaction mechanics, and untrusted-input handling are out of scope; where a related rule governs them, it is referenced rather than restated. New and modified code and pipelines MUST comply; existing secrets MUST NOT be migrated solely to satisfy this rule. `MUST` / `MUST NOT` mark invariants required for security or correctness; `SHOULD` permits a deviation that MUST record evidence, such as a platform limitation and a compensating control. `MAY` marks an explicit option.

## Definitions

- A secret is any value whose disclosure grants access, impersonates an identity, or weakens protection: passwords, API keys, access and refresh tokens, session and signing keys, private keys, encryption keys, connection strings containing credentials, webhook signing secrets, and recovery codes. Classification depends on capability, not on name, format, or storage location.
- Non-secret configuration is a value whose disclosure grants no capability, such as an endpoint, a tenant-independent identifier, a public key, or a publishable key explicitly designed for client use with no privileged access.
- Scope is the set of actions and resources a secret authorizes; least privilege is the minimum scope and duration required.
- A secret store is the system of record for secret values; it restricts reads to identified workloads or users and supports versioning, rotation, and access audit.
- Rotation replaces a secret with a new value; revocation invalidates it without replacement. A short-lived credential expires automatically and, where supported, is bound to a workload identity.
- A client-visible value is any value distributed to, or observable by, an end user: web and mobile bundles, rendered markup, public configuration, source maps, URLs, and error pages.
- A leak is any exposure of a secret to a reader outside its intended scope, including version-control history, build artifacts, logs, telemetry, tickets, and third-party tools.

## 1. Classification and Scope

- A value MUST be classified by capability: if disclosure grants access or weakens protection, it is a secret regardless of its name, format, or whether it looks random. Public and explicitly publishable keys are non-secret only when they grant no privileged access.
- Each secret MUST have one purpose, one environment, and one owning service. Production and non-production secrets MUST NOT be shared. Unrelated services SHOULD NOT share a secret; reuse MUST record its blast radius and compensating controls.
- A secret MUST be least privilege: only the actions and resources it needs. Broad, administrative, or cross-tenant credentials require a documented exception and additional monitoring.
- A server-side secret MUST NOT be client-visible. A client-visible value MUST be treated as public and MUST NOT be the only protection for privileged operations.
- Every secret MUST have a named owner; an unowned secret is a defect.

## 2. Source Control and Artifacts

- Secret values MUST NOT appear in source, configuration, test fixtures, documentation, scripts, notebooks, generated code, or any committed or published artifact.
- Example and sample configuration MUST use obvious placeholders; default credentials MUST fail closed or be generated per environment at startup, never shipped as working values.
- Local development MUST use separate non-production secrets. Production secrets MUST NOT be stored on developer machines or in local files; secret-bearing local files MUST be excluded from version control and never shared.
- Secret scanning SHOULD run before commit and in CI over changed files, with full history scanned periodically; a clean scan is not proof of absence and MUST NOT replace storage and access controls.
- A secret that reaches version control or a published artifact MUST be treated as leaked: revoke or rotate it first, then purge history and artifacts. Deleting a commit, rewriting history, or making a repository private MUST NOT be treated as remediation.

## 3. Storage and Access

- Secrets MUST have a system of record with read restriction, versioning, rotation, and access audit. A managed secret store or equivalent platform facility is the default; plaintext code, configuration files, and databases MUST NOT be the system of record. An alternative store MUST provide equivalent controls and record the evidence.
- Environment variables MAY deliver secrets only when injected at runtime by the platform; they MUST NOT be committed, baked into images and artifacts, or set globally for every process and user.
- A secret persisted outside a store MUST be encrypted at rest with a key protected separately from the ciphertext; keys MUST be separated by purpose and MUST NOT be co-located with the data they protect.
- Read access MUST be limited to the workloads and operators that need the secret and MUST be auditable. A secret MUST NOT be readable by every process or user in the environment.
- Backups, database dumps, snapshots, and support bundles MUST exclude secrets or receive protection equivalent to the primary store.
- Just-in-time and short-lived access SHOULD be used where the platform supports it.

## 4. Exposure Surfaces

- Runtime: secrets MUST NOT be passed as command-line arguments or otherwise exposed in process listings. Child processes MUST NOT inherit secrets they do not need. Crash dumps, core dumps, and telemetry MUST exclude secret-bearing memory and environment where the runtime supports it.
- Clients: server-side secrets MUST NOT appear in web or mobile bundles, rendered markup, public configuration variables, source maps, or error pages. Obfuscation and minification MUST NOT be treated as protection.
- URLs: secrets MUST NOT be placed in query strings, paths, file names, or fragments. A URL containing a secret MUST NOT be logged, cached, or sent as a referrer, and credentials MUST NOT be forwarded across origins or through redirects.
- Logs and errors: secrets MUST NOT enter logs, exception messages, stack traces, traces, metric labels, analytics, or error trackers. Redaction mechanics and personal data are governed by `logging`; a denylist MUST NOT be the only control.
- Debug and administration: debug modes, health checks, configuration dumps, and administrative endpoints MUST NOT expose secret values; enabling verbose diagnostics MUST NOT widen what may be emitted.
- Third parties: secrets MUST NOT be pasted into tickets, chat, screenshots, shared documents, or AI and code-assistant prompts; these channels MUST be treated as disclosure.
- Transport: secrets MUST cross only authenticated encrypted channels, and responses containing secrets MUST NOT be cached by shared caches.

## 5. Lifecycle: Expiry, Rotation, Revocation

- Every secret MUST have a declared maximum lifetime. Where the platform supports it, short-lived or workload-bound credentials SHOULD replace static long-lived credentials.
- Rotation MUST be possible without downtime. Where the platform supports credential versions, the old and new values MUST both be accepted for the rotation window. Rotation SHOULD be automated or scheduled rather than manual-only.
- Rotation and revocation MUST NOT require code changes or depend on a hardcoded value; code MUST reference a secret by name or indirection.
- Each credential MUST be individually revocable; revoking one MUST NOT require rotating unrelated secrets.
- A leak, departure, environment copy, or loss of confidence MUST trigger revocation or rotation of every affected secret.
- An expired, revoked, or missing secret MUST fail closed. Authentication MUST NOT fall back to a default credential, a previous value, or an unauthenticated mode.
- Rotation of signing or encryption keys MUST preserve verification or decryption of data protected by the previous key for a declared window, then retire it.

## 6. CI/CD and Untrusted Builds

- CI logs, artifacts, caches, and build metadata MUST be treated as long-retained and broadly readable. Secrets MUST NOT be echoed, including under debug or trace modes.
- CI log masking SHOULD be enabled, but MUST NOT be the only control; steps that handle secrets MUST NOT enable verbose or debug output.
- Pipelines for forks and untrusted pull requests MUST NOT receive repository or production secrets.
- Secrets MUST NOT be used as build inputs — build arguments, image layer contents, or dependency caches — and MUST be injected at deploy or runtime.
- Pipeline steps that require secrets MUST run with least privilege and the narrowest scope, and artifacts SHOULD be scanned before publication.

## 7. Detection and Leak Response

- Any exposure MUST be treated as a leak, regardless of whether the medium was believed private. Revocation and rotation MUST precede investigation and cleanup.
- The response order MUST be: revoke or rotate; assess use and scope; notify according to policy; purge artifacts and history; add a mechanical guard against recurrence.
- Detection SHOULD cover the version-control working tree and history, CI logs and artifacts, container images, and client bundles. Each finding MUST have an owner and a resolution deadline.
- Anomalous credential use SHOULD be monitored, and alerts MUST be actionable rather than informational only.
- A post-incident review SHOULD record the root cause and add a check that prevents the same exposure mechanically.

## Enforcement

- CI and static checks SHOULD cover only mechanically decidable faults: secret patterns and high-entropy strings in tracked files and history, secrets in build arguments or image layers, and server-side secret values in client bundles. They MUST NOT claim to detect over-broad scope, rotation quality, or improper handling.
- Tests MUST assert that expired, revoked, and missing credentials fail closed and that rotation accepts both versions during the window. Tests SHOULD assert that logs and errors do not contain seeded secret values and that client bundles do not contain server-side secrets.
- Review MUST assess classification and scope, the storage and access path, the injection path, every exposure surface, lifecycle and revocation, CI trust boundaries, and leak response. Every `SHOULD` deviation MUST record its evidence, and the Checklist MUST match the body's strength.

## Checklist

- [ ] Secrets are classified by capability, have one owner and one purpose, and are least privilege; production and non-production are separate; client-visible values are non-secret
- [ ] No secret in source, fixtures, docs, images, caches, build artifacts, or generated output; examples use placeholders; local files are excluded; committed secrets are rotated first, then purged
- [ ] Secrets have a restricted, versioned, audited system of record; environment variables are runtime-injected; stored secrets are encrypted with separated keys; backups exclude secrets
- [ ] No secret in process arguments, unneeded child processes, dumps, client bundles, URLs, logs, errors, telemetry, debug endpoints, tickets, chat, or AI prompts
- [ ] Secrets cross only authenticated encryption; secret-bearing URLs are not logged, cached, referred, or forwarded across origins
- [ ] Lifetimes are declared; rotation is downtime-free with overlapping validity and no code change; credentials are individually revocable; leaks and departures trigger rotation; failures fail closed
- [ ] CI logs and artifacts are safe, masking is not the only control, fork pipelines have no secrets, and build steps do not embed secrets
- [ ] Leak response revokes first; scans cover history, artifacts, images, and bundles; findings have owners and deadlines
- [ ] Enforcement and tests cover fail-closed behavior, rotation overlap, log/error redaction, and client-bundle exclusion; review covers all surfaces
