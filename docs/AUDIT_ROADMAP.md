# Audit Roadmap

**Last reviewed against committed source:** 2026-11-30
**Source checkpoint:** `4354d0a` (`main`; verified against current services, callable Functions, and Firestore rules)

Checked items describe features found in committed source or verified at the historical checkpoint noted below. They do **not** establish that every emulator test passes today or that any change is deployed to production. Keep incomplete coverage distinct from client-audit integrity hardening.

## Core rule

Audit destination follows the **affected resource**, not the actor's privilege level.

```text
School-scoped resource/change → schools/{schoolId}/auditLogs/{logId}
System-only change           → systemAuditLogs/{logId}
```

For user profile/status changes, every current school membership is an affected school. A user with memberships in A/B/C produces one event in each school and no duplicate system event. A user with zero memberships produces one system event.

## Phase 1 — Audit Log foundation ✅

- [x] `student.created`
- [x] `student.updated`
- [x] `student.archived`
- [x] `student.reactivated`
- [x] changed fields
- [x] before → after values
- [x] friendly entity names
- [x] actor UID/email/role
- [x] expandable Activity Log UI

## Phase 2 — System vs School scope ✅

- [x] `schools/{schoolId}/auditLogs`
- [x] `systemAuditLogs`
- [x] System/School scope badges
- [x] All/System/School filters for System Admin
- [x] School Admin limited to authorized selected-school history
- [x] System Admin “All” = selected school + system, not every school

## Phase 3 — User administration audit ✅

- [x] `user.created`
- [x] `user.systemRoleChanged`
- [x] `user.updated`
- [x] `user.archived`
- [x] `user.reactivated`
- [x] before → after details
- [x] translated changed-field labels
- [x] server-side System Admin protection for system-role/account lifecycle operations
- [x] last active System Admin protection

### Current user-event distribution ✅

`user.updated`, `user.archived`, `user.reactivated`:

```text
Target memberships = A, B, C
→ A school audit event
→ B school audit event
→ C school audit event
→ no system duplicate
```

```text
Target memberships = none
→ one system audit event
```

This behavior was emulator-tested for membership and zero-membership cases at the September 2026 Admin checkpoint; the complete current regression suite was not rerun for this documentation review.

`user.created`:

- initial school supplied → one school event
- no initial school → one system event

## Phase 4 — School membership auditing ✅

- [x] `membership.created`
- [x] `membership.roleChanged`
- [x] `membership.deactivated`
- [x] `membership.reactivated`
- [x] `membership.removed`
- [x] friendly user name/email
- [x] membership change + audit write in the same client batch

Note: membership audit writes are currently allowed to authorized Admin clients. Moving privileged membership mutation/audit generation to trusted callable Functions remains a security-hardening goal.

## Phase 5 — School Admin Activity Log ✅

- [x] School Admin can open Admin module
- [x] School Admin sees school-scoped Users and Activity Log
- [x] System Admin additionally sees global Schools controls and System scope
- [x] Cross-school user discovery is backend-scoped
- [x] self-membership lockout protections

## Phase 6 — More domain audit coverage ◐ PARTLY IMPLEMENTED

Current source includes the following event paths. Their presence does **not** certify every variant, actor field, or lifecycle edge case:

- [x] `class.created` for new class saves in `classService.js`. That service also contains a `class.updated` branch, but current `firestore.rules` deny client updates to existing classes; do **not** count that branch as an authorized direct-update path.
- [x] `class.updated` for reservation-aware class changes and `class.archived` for safe archive (`functions/index.js`)
- [x] `seatingPlan.created`, `seatingPlan.updated`, `seatingPlan.archived`, and `seatingPlan.reactivated` (`seatingPlanService.js`)
- [x] `school.operatingHours.updated` and `school.timeZone.updated` in authorized callable Functions
- [x] `roomReservation.created`, `roomReservation.seriesCreated`, `roomReservation.updated`, `roomReservation.cancelled`, and `roomReservation.seriesCancelled` in reservation callables
- [x] Student create/update auditing in `studentService.js`; coordinated student-account and student lifecycle events also have callable paths

Remaining coverage and validation:

- [ ] Audit `school.created`, general `school.updated` (outside the specific scheduling-setting events), `school.archived`, and `school.reactivated` as separate lifecycle operations.
- [ ] Add missing Course lifecycle events after reviewing actual create/update/archive flows.
- [ ] Add missing Building lifecycle events after reviewing actual create/update/archive flows.
- [ ] Add missing Room lifecycle events after reviewing actual create/update/archive flows.
- [ ] Check class lifecycle completeness (including creation, edits, archive and possible reactivation) and avoid duplicate events between client and server code paths.
- [ ] Verify student/user/account/link lifecycle event names, actor information, affected resource scope and before/after values through targeted tests.
- [ ] Assess additional high-value administrative changes only after an event-by-event inventory.

## Phase 7 — Server-side audit/security hardening ◐ IN PROGRESS

Already implemented in current source/rules:

- [x] Trusted callable user create/profile/status/system-role operations with appropriate administrative checks
- [x] System audit writes blocked from clients; all audit history update/delete blocked by rules
- [x] Membership document identity (`memberId == userUid`) and `userUid` immutability enforced in Firestore rules
- [x] Active membership/role-aware Firestore rules for primary school-domain collections, including class-assigned teacher and student-specific access
- [x] Backend-generated audit records for school operating hours, time-zone changes, reservations, student accounts and reservation-aware class changes

Remaining before production:

- [ ] Inventory and move remaining privileged membership writes from browser to trusted callable Functions as appropriate, retaining self-lockout protections.
- [ ] Review `schools/{schoolId}/auditLogs` direct-client creation: authorized Admin clients can still create records, and narrowly scoped teacher event creation is allowed. Investigate actor attribution, forged actions, and whether a matching domain write is enforced.
- [ ] Review remaining legacy `/artifacts/{appId}/` broad active-user rules; do not conflate their exposure with the hardened primary school-domain collections.
- [ ] Verify current cross-school, multi-school, inactive account, no-school, teacher, student and System Admin authorization paths with emulator regression suites.
- [ ] Define and test the necessary audit integrity checks before changing permissions or moving domain operations to the backend.

**Security boundary:** Client-side `createAuditLogWrite` uses the signed-in user's UID but accepts action/details and an optional `actorRole` from its caller. Auditing in the same client batch helps consistency for ordinary domain operations; it does not, by itself, make the event provenance server-trusted.

## Phase 8 — Security event logging ⬜ FUTURE

Only after normal authorization/audit integrity is hardened:

- meaningful denied privileged attempts
- cross-school attempts
- blocked last-admin operations
- repeated permission-denied behavior
- optional Security category/filter

Do not log routine validation noise as security events.

## Phase 9 — Audit operations/quality ⬜ FUTURE

- [ ] Define date range, actor/action/entity filtering and entity search based on the actual Admin Activity Log workflow.
- [ ] Plan cursor-based pagination and larger history handling; the current `getRecentAuditLogs` query is limited to recent results, not a complete paginated archive.
- [ ] Decide permitted export/reporting audiences and the data included in reports.
- [ ] Establish retention, deletion/archiving, and privacy expectations before production-scale usage.
- [ ] Record a reproducible audit verification suite covering scope distribution, event contents, permissions and representative domain lifecycles.
