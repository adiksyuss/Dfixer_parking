# D’FIXER PARKING — API-SPEC
## P0 Consolidation Addendum v0.1 — 2 December 2026

**Status:** WORKING API DESIGN ADDENDUM — NOT FINAL / NOT LOCKED  
**Parent:** API-SPEC draft v0.6. This addendum does not amend locked PRD/TECHNICAL-SPEC/DATABASE-SCHEMA baselines and does not approve DTOs, OpenAPI, physical DB mapping, permissions, code, or deployment.

## 1. Global API rules

- Backend remains sole business authority for transactions, tariff, payment verification, authorization, and gate-open permission.
- `X-Correlation-ID` is traceability, not an idempotency key.
- Eligible mutations use the approved generic idempotency concept with `Idempotency-Key`; exact endpoint coverage and wire contract remain TBD.
- Same scope/key/fingerprint safely replays the recorded result; same key with a different fingerprint conflicts. In-progress and uncertain outcomes remain distinct and require reconciliation.
- Inbound device/provider events use a separate event-receipt/deduplication mechanism. API idempotency does not create exactly-once external side effects.
- UNKNOWN is neither success nor failure. Print, payment, command, event, and file outcomes require reconciliation paths; unsafe blind retries are prohibited.
- IDR domain amounts are whole Rupiah integer units; no floating-point authority. PostgreSQL physical type remains open.
- State labels in existing drafts are provisional until entity-specific transition tables are approved.

## 2. P0 behavior by API domain

### P0-01 Audit
Sensitive mutations requiring audit persist the mutation and required audit record atomically. If required audit persistence fails, the mutation must not be reported successful. Records attribute user/service/device, action, resource, time, outcome, source, reason where applicable, sanitized before/after, and correlation. Read/search/export are permission-controlled and auditable. Secrets are excluded. Exact routes and DTOs remain TBD.

### P0-02 Ticket and print
Transaction and ticket are separate resources. One primary ticket per transaction. Print attempts are distinct child operations. UNKNOWN print outcome is held for physical reconciliation. Retry reuses the same ticket/barcode; it does not create a new ticket. Gate In automatic opening requires trusted successful ticket-issuance evidence. Transaction, ticket, print dispatch/result/reconciliation, and gate authorization must be distinguishable operations.

### P0-03 Gate Out claim / GO-R03
One active claim per transaction; 60-second lease; 20-second heartbeat; takeover only after expiry with a new fencing generation. Stale owners cannot mutate after takeover. Payment and gate-command state survive takeover.

Canonical route (method/path approved):
`POST /api/v1/parking-transactions/{transactionId}/claim/renew`

Do not expose `POST /api/v1/gate-out-claims/{claimId}/heartbeat` as an alias. Other route/DTO/header/token/error/permission details remain draft.

### P0-04 API idempotency
Each eligible mutation defines scope, principal/source, key, canonical request fingerprint, replay behavior, conflict behavior, in-progress behavior, uncertain side-effect handling, and retention. Replay must not repeat physical printer/payment/gate side effects. External effects need independent correlation and reconciliation.

### P0-05 Inbound event deduplication
Authenticate/authorize source; validate payload and domain state; identify event within source scope; compare canonical payload hash; persist durable receipt before successful ACK; handle duplicate, conflict, late, out-of-order, stale, and quarantined events. Sequence/epoch only where source protocol supports it. Do not claim exactly-once delivery.

### P0-06/P0-07 Payment and money
Distinguish `amountDue`, `allocatedAmount`, `cashReceived`, `changeAmount`, `cashRetained`, and `currency`.
For single cash tender: `cashReceived >= amountDue`; `changeAmount = cashReceived - amountDue`; `allocatedAmount = amountDue`; `cashRetained = cashReceived - changeAmount`. Insufficient cash rejects. Backend change is authoritative. Do not apply cash tender semantics to noncash. Mixed tender remains inactive.
If cash may have been received before a crash but no durable commit exists, cashier physically reconfirms; discrepancy/uncertainty goes to review, no duplicate posting, gate closed. If commit succeeded but response was lost, idempotent replay returns the committed result. IDR values are whole Rupiah units; physical DB type and wire serialization details remain open.

### P0-08 Lifecycle
Each resource owns its lifecycle. API must not overload a generic status field to combine transaction, payment, approval, reconciliation, device health, command execution, or claim lease. UI labels are presentation only. Corrections to terminal resources require authorized compensating actions.

### P0-09 Manual gate opening
One authorized logical request creates one uniquely identified single-use command for one gate and purpose. Retry/reconciliation addresses the same command. New command only after prior outcome and gate state are reconciled. UNKNOWN fails closed. Command accepted/sent/executed is not vehicle passage proof. Manual open cannot fabricate payment/ticket/passage evidence or bypass unresolved P0-02/P0-03/P0-04 states without separately approved emergency policy.

### P0-10 File metadata
Upload/retrieval uses stable logical file identity; client filesystem paths/storage keys are never authoritative. Validate purpose, authorization, media type, size, and content. Preserve originals; derivatives have separate identities. Metadata/binary partial failure is detectable and reconcilable. Backup/restore covers metadata and bytes. Exact routes, formats, limits, scanning, encryption, and retention remain TBD.

## 3. Endpoint contract checklist

Before any route is final, specify method/path, resource owner, actor/service, permission, DTO/validation, success/error status, idempotency, concurrency/fencing/version, audit event, event correlation, side effects, UNKNOWN/recovery behavior, persistence cross-reference, and acceptance-test evidence.

## 4. Open items

Complete DCR-01..DCR-28 against P0-04 and security review; endpoint inventory and DTOs; authorization matrix; event source contracts; idempotency retention; provider-specific payment verification; file categories/limits/scanning/encryption/retention; final P0-08 state transitions; exact DB baseline reconciliation.

**Status:** Conceptual synchronization complete; not OpenAPI-ready or implementation-ready.
