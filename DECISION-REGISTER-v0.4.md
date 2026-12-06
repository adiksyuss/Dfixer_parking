# D’FIXER PARKING — DECISION REGISTER
## Consolidated Register v0.4 — 2 December 2026

**Status:** WORKING DOCUMENT — NOT A NEW BASELINE. PRD v1.0, TECHNICAL-SPEC v1.0, and DATABASE-SCHEMA v1.0 remain locked.

## 1. Baseline and change control

| ID | Item | Status | Notes |
|---|---|---|---|
| BASE-01 | PRD v1.0 | APPROVED / LOCKED | Available Library copy is a reconstruction, not proven verbatim |
| BASE-02 | TECHNICAL-SPEC v1.0 | APPROVED / LOCKED | Available Library copy is a reconstruction, not proven verbatim |
| BASE-03 | DATABASE-SCHEMA v1.0 | APPROVED / LOCKED | Exact original and DB-01..DB-89 remain unavailable for verified comparison |
| BASE-04 | FIX-01..FIX-15 | APPROVED — PRESERVE | Traceability updated; physical schema/test evidence open |
| CHANGE-001 | Remove member balance/deposit, top-up, debit, ledger, adjustment, deposit refund | APPROVED | Monthly/yearly subscription remains; Admin registration/renewal; no stored-value account |

## 2. P0 decision status

| ID | Topic | Status | Approved direction | Still open |
|---|---|---|---|---|
| P0-01 | Audit log persistence & integrity | APPROVED — CONCEPTUAL | DB-backed logically append-only audit; sensitive mutation and required audit write in one atomic durable commit; attributable user/service/device; controlled read/export; permanent logical retention | Physical table/DDL/privileges/triggers; privileged DBA threat controls; event catalogue; final API/permission |
| P0-02 | Ticket and print semantics | APPROVED — CONCEPTUAL | Transaction and ticket separate; one primary ticket per transaction; print attempts 1:N; UNKNOWN physical reconciliation; retry same ticket/barcode; trusted issuance evidence before Gate In open | Physical schema/DDL; printer/controller event contract; DTO |
| P0-03 | Gate Out claim and fencing | APPROVED — CONCEPTUAL | One active claim per transaction; 60s lease; heartbeat every 20s; fencing generation; takeover only after expiry; preserve payment/command state; separate claim-history concept | Physical mapping/locking/clock/isolation; final DTO/token/error/permission |
| P0-04 | API idempotency | APPROVED — CONCEPTUAL | Request scope, key, fingerprint, lifecycle, safe replay/conflict/in-progress/uncertain handling; correlation ID is tracing only | Retention; physical persistence/locking; endpoint OpenAPI |
| P0-05 | Inbound event deduplication | APPROVED — CONCEPTUAL | Authenticated source identity; source-scoped event identity; payload hash/conflict; durable receipt before ACK; duplicate/quarantine/reconciliation | Physical schema; exact MQTT/provider/webhook contract; retention |
| P0-06 | Payment amount semantics | APPROVED — CONCEPTUAL | Separate amountDue, allocatedAmount, cashReceived, changeAmount, cashRetained, currency; backend authoritative; shift cash uses retained cash; mixed tender inactive | Physical fields/cardinality; provider mapping; DTO |
| P0-07 | Rupiah precision | APPROVED — CONCEPTUAL | Canonical IDR domain amounts are whole Rupiah integer units; no IEEE-754 for authoritative calculations | PostgreSQL BIGINT vs NUMERIC, range, tariff/percentage rounding, API serialization |
| P0-08 | Lifecycle/state dictionary | APPROVED — CONCEPTUAL | Entity-specific state machines under common standard; lifecycle/payment/approval/reconciliation/health/command/claim dimensions separate; UNKNOWN not success/failure | Final state IDs/transitions, DB representation, DTO/permissions |
| P0-09 | Manual gate-open command | APPROVED — CONCEPTUAL | One single-use unique command per authorized request; retry/reconcile same command; UNKNOWN fail-closed; execution ≠ passage evidence; no unsupported bypass | Physical schema; controller protocol/timeouts; emergency policy; API/permission |
| P0-10 | File metadata registry | APPROVED — CONCEPTUAL | PostgreSQL authoritative metadata; controlled local binary storage; stable identity; validation/hash; partial-failure reconciliation; evidence retention; backup covers metadata and bytes | Physical schema/path/key/encryption/scanning/retention; API/permissions |

## 3. GO-R03 route

**APPROVED — METHOD/PATH ONLY**

`POST /api/v1/parking-transactions/{transactionId}/claim/renew`

Candidate B `POST /api/v1/gate-out-claims/{claimId}/heartbeat` is **NOT SELECTED** and must not be an alias. DTO, headers, token, response/error, permission, rate limits, OpenAPI, and DB mapping remain open.

## 4. FIX-01..FIX-15 register

| ID | Required rule | Owner | Current documentation status |
|---|---|---|---|
| FIX-01 | Canonical tariff snapshot stored separately and referenced by transaction | DB/API | Concept present; physical baseline match unverified |
| FIX-02 | Transaction total is summary; calculation history immutable; exemption snapshot informational, not revenue | PRD/DB/API | Concept present; tests not executed |
| FIX-03 | Membership expiry checked at Gate Out; entry snapshot is context, not unconditional entitlement | PRD/DB/API | Aligned with CHANGE-001; tests not executed |
| FIX-04 | Payment allocation retained; mixed tender inactive until approved; prevent over-allocation | DB/API | Retained; P0-06 conceptual alignment; physical constraint open |
| FIX-05 | Refund and approval separated; not complete until settlement verified; method follows Admin policy | PRD/DB/API | Concept present; lifecycle/tests open |
| FIX-06 | Shift cannot close while transaction/payment unsafe or unresolved | PRD/DB/API | Concept present; test vectors not executed |
| FIX-07 | Direct Gate In controller and Gate Out Hardware Service architecture supported | Technical/DB | Concept present; physical integration not tested |
| FIX-08 | Sensor 2 is independent safety device/controller; application integration optional | Technical/DB | Concept present; hardware-in-loop test not executed |
| FIX-09 | Alert and incident lifecycles separate; acknowledge does not resolve incident | Technical/DB/API | Concept present; lifecycle tests not executed |
| FIX-10 | Notification routing separated from user preferences | DB/API | Concept present; routing tests not executed |
| FIX-11 | One authoritative source per configuration group; cache non-authoritative | Technical/DB | Concept present; version/history tests open |
| FIX-12 | Numbering uses PostgreSQL sequence/atomic counter, never MAX(number)+1 | DB | Concept present; concurrency test open |
| FIX-13 | Backup VERIFIED only after successful verification | Operations/DB | Concept present; backup/restore drill not executed |
| FIX-14 | Monitoring retention defined before production | Operations/DB | Requirement retained; numeric retention open |
| FIX-15 | Transaction/audit/financial history retained; avoid hard delete | All relevant docs | Concept present; enforcement/tests open |

## 5. Explicit non-approvals

P0 approvals do not approve physical table/column names, types, constraints, indexes, triggers, DDL, migrations, SQL locking/isolation, final DTOs/OpenAPI, role-permission matrix, provider/device protocol, code, deployment, production DB mutation, or runtime/hardware tests unless separately approved.

## 6. Provenance blockers

Exact verbatim original PRD v1.0, TECHNICAL-SPEC v1.0, DATABASE-SCHEMA v1.0, and original DB-01..DB-89 register are **NOT VERIFIED**. A thematic list or reconstruction must not substitute for the original 89 entries.

## 7. Readiness

| Gate | Status |
|---|---|
| P0-01..P0-10 conceptual approvals | COMPLETE |
| Decision Register synchronization | COMPLETE IN THIS WORKING REVISION |
| FIX traceability | COMPLETE AT DOCUMENTATION LEVEL |
| API conceptual crosswalk | COMPLETE AT DOCUMENTATION LEVEL |
| State dictionary worklist | COMPLETE AS WORKING DESIGN; NOT FINAL ENUM |
| Exact baseline reconciliation | BLOCKED |
| OpenAPI / physical DB readiness | NOT READY |
| Implementation/runtime verification | NOT EXECUTED |

**This v0.4 register is a working synchronization artifact, not a replacement baseline.**
