# AI Context

**Last reviewed against source:** 2026-12-07
**Source checkpoint:** `b154e7b` (`main`; current source/configuration and maintained project documents)

This is a concise development handoff for the committed ClassRoom repository, **not** evidence of a newly passing test suite, fully audited security, complete backend deployment or production readiness. Verify important details against current code before implementing changes.

## Project

ClassRoom (Classroom Manager) is a Vue 3 + Firebase school/classroom management and planning project with multi-school ownership, role-aware administration, English/Japanese UI, room scheduling and reservations, explainable seating recommendations, classroom visualization and Excel export.

Repository: `Itmanco/ClassRoom`
Local Mac path: `~/Projects/ClassRoom`

## Current architecture and navigation

```text
Authenticated User / global user profile
└── Available Schools → Active School
    ├── Dashboard (role-aware)
    ├── Students / Courses / Buildings / Rooms
    ├── Room Reservations / calendar and timeline
    ├── Classes → selected Class Workspace
    │   ├── Overview
    │   ├── Students / Enrollments
    │   └── Seating Plans / recommendations / export
    ├── Settings
    └── Admin (authorized roles only)
        ├── Schools (System Admin)
        ├── Users (System Admin / School Admin)
        └── Activity Log (role- and school-scoped)
```

The exact navigation is role-dependent. `DashboardPage.vue` is the default page; its active summaries and scoped Recent Activity are implemented (`getDashboardActivity`). Student dashboards show permitted class and own-seat information via dedicated callables. **Messages/announcements remain a placeholder.** Old Classroom/Home components and `classroomService.js` are retired; do not reintroduce them as current architecture. Clear selected class when school context changes.

Vue presentation calls services for Firestore access and callable Functions for trusted privileged operations. Firestore rules and backend authorization, not hidden UI controls, enforce access. The seating engine in `src/engine/seating/` is framework-independent; Excel generation is in `src/services/seatingPlanExportService.js`.

## Canonical identity and authorization

```text
Firebase Authentication uid
├── users/{uid}
│   ├── systemRole: system-admin | null
│   ├── active: true | false
│   └── activeSchool (preference, not authorization)
└── schools/{schoolId}/members/{uid}
    ├── userUid: uid
    ├── role: school-admin | teacher | student
    └── active: true | false
```

- Firebase Auth UID is canonical. Never use legacy `users/{uid}.role` or school-list fields as authorization fallbacks.
- Inactive global users must not regain access through stale client state. Membership status, school role and assigned-class ownership further narrow access.
- System Admin manages global schools/users, system role, global user lifecycle and selected-school plus system audit history; it cannot change its own system role or archive itself, and the last active System Admin is protected.
- School Admin must have an active `school-admin` membership, manages only authorized schools/users and cannot change or remove its own school membership. User discovery uses scoped callable `getSchoolUsers`, not broad `/users/{uid}` reads.
- School class documents use `teacherUids` and `mainTeacherUid` (membership UIDs). Assigned teachers have scoped class/student/seating access; main teachers have additional seating lifecycle rights. A separate comprehensive teacher management/profile module is **not** implemented.
- Academic `students/{studentId}` and login accounts are distinct. Backend-managed `studentAccounts/{uid}` links students to Auth identities. Student views use `getStudentClassInfo` and `getStudentOwnSeating`, not unrestricted roster or seating-plan document reads.

## Trusted callable Functions

At the reviewed implementation checkpoint, `functions/index.js` exports **22 callable Functions** (source inventory, not deployed-service verification):

```text
Identity/admin:
  createUser, getSchoolUsers, getClassTeacherDirectory,
  updateManagedUser, setManagedUserActive, setSystemRole
Student identity/access:
  getStudentClassInfo, getStudentOwnSeating, createStudentAccount,
  setStudentActive, setStudentAccountActive,
  linkStudentAccount, unlinkStudentAccount
Dashboard and school settings:
  getDashboardActivity, saveSchoolOperatingHours, updateSchoolTimeZone
Reservations:
  createRoomReservation, createWeeklyRoomReservations,
  cancelRoomReservations, updateRoomReservations
Class lifecycle:
  updateClassWithReservations, archiveClassSafely
```

The Functions use Node.js 22 and second-generation callable APIs. Do not infer that every client-side membership or school-domain write has migrated to trusted callables. Check current function exports, frontend call sites, rules and emulator results before proposing deployment or authorization changes.

## Audit architecture

```text
schools/{schoolId}/auditLogs/{logId}
systemAuditLogs/{logId}
```

**Audit destination follows the affected resource, not the actor.** For `user.updated`, `user.archived` and `user.reactivated`, write one school event for each membership of the **target** user and no duplicate system event; when the target has no memberships, write exactly one system event. `user.created` goes to its initial school audit or the system audit when no school is assigned.

System Admin Activity Log merges only the **selected school** and system history, not all school logs. Current audit coverage also includes student/seating/class changes and backend-managed school settings/reservation operations, but **full lifecycle coverage is not verified**. Some authorized client-created school audit records remain; their integrity needs review. Client updates/deletes of audit records are denied. Keep event attribution and authorization separate from UI-supplied roles.

## School scheduling, room reservations and class lifecycle

- School-wide `operatingHours` governs all rooms: seven day-of-week schedules, each with nonoverlapping local `HH:mm` intervals; empty intervals mean a closed day. Legacy `roomAvailability` is not the authoritative scheduling source.
- The school `timeZone` is protected against changes once reservation history exists. Keep school-local scheduling rules distinct from display locale.
- Reservation callables validate role, school/class/room relationships, class period, school hours and overlapping room bookings; `roomReservationDays/{roomId}_{localDate}` coordinates conflicts transactionally.
- One-off and weekly reservations are implemented, with notes, calendar/day timeline, editing and cancellation. Weekly occurrences share `seriesId`, use class-period dates and are capped at 60 occurrences; the backend does **not** create separate `reservationSeries` documents.
- `updateClassWithReservations` provides preview/apply handling for affected future reservations; `archiveClassSafely` protects existing future bookings. Preserve reservation and audit history. Custom weekly date ranges independent of class dates are **not currently implemented**.

## Seating and Excel export

- `src/engine/seating/SeatingEngine.js` samples and ranks unique candidate assignments by lexicographic priorities: repeated historical desk **partners**, then repeated **desks**, then repeated exact **seats** (latest indexed history). It uses `Math.random()`, not exhaustive optimization or a global-best guarantee.
- Teacher selects or adjusts recommended assignments and explicitly saves. History eligibility, malformed input, duplicate IDs/positions and dedicated engine unit tests remain hardening areas. See `SEATING_ENGINE.md`, `PLANNING_ENGINE.md` and `PLANNING_ENGINE_ROADMAP.md`.
- Room geometry (desk count, seats per desk/row, teacher position) is separate from saved student assignments. Teacher positions: `front-left`, `front-right`, `back-left`, `back-right`; older rooms fall back to `front-left`.
- ExcelJS exports printable `.xlsx` seating plans; main-teacher information is passed to export, but the workbook result needs end-to-end verification. Some labels (`Teacher`, `WHITEBOARD`, `Seating Plan`) remain hardcoded English.

## Internationalization

- Implemented locales: **English (`en`) and Japanese (`ja`)** through Vue I18n, English fallback, saved browser preference and base browser-language detection. The selector currently has hardcoded EN/JA options.
- Spanish (`es`) and Italian (`it`) are **future demo/release examples**, not implemented languages. One shared codebase is preferred; a centralized locale registry, selector and automated catalog checks are proposed, not implemented.
- Keep translation keys aligned, localize at UI/export boundaries, and never translate Firestore IDs or canonical role/status codes. Interface language does **not** change school time zone or reservation timestamps. Error messages, Excel labels and regional formatting remain incomplete.

## Current security and testing boundaries

**Implemented foundations:** membership document ID equals `userUid` at creation, immutable `userUid` updates, membership/role-aware school-domain rules, assigned-teacher and student-own-data controls, and trusted backend reservation/class lifecycle operations. Do **not** describe these as all still missing.

**Outstanding pre-release work:** review/migrate remaining privileged direct-client membership mutations; restrict/retire broad legacy `/artifacts/{appId}/students` and `/artifacts/{appId}/classrooms` rules; review client-created audit attribution/integrity; expand callable, rules, student, scheduling and seating-engine coverage; establish CI and perform a production security/release review.

Rule/callable/helper test files exist under `tests/firestore/`, `tests/functions/` and `functions/test/`. Their existence is **not a freshly passing run**. Root `npm run test:rules` executes six Firestore rules suites; callable tests are separate and require their intended emulator processes. `npm run lint` uses Vue CLI and may autofix files; prefer non-fixing checks for inspection. Root `npm run build` creates `dist/` but does not deploy.

## Emulator and production boundaries

```bash
cd ~/Projects/ClassRoom
# Only when ./emulator-data already exists:
firebase emulators:start \
  --only functions,auth,firestore \
  --import=./emulator-data \
  --export-on-exit=./emulator-data
```

Preserve saved emulator data. For isolated tests, use separate disposable fixtures; never overwrite usual emulator data accidentally. Verify the Vue Firebase initialization actually connects to local emulators. `emulator-data/`, local service-account keys and other secrets must not be committed.

`.firebaserc` sets the `default` alias to `classroom-b81c6`; **confirm target project and endpoints before any privileged operation**. Root `npm run deploy` builds/publishes the **GitHub Pages frontend only**. Firebase Functions, rules and indexes deploy separately; deployment and billing changes require explicit review/approval. The planned **first production Firestore dataset starts fresh**, without copying emulator/legacy records; do not interpret this as permission to wipe existing live data. Follow `FIREBASE_BILLING_RUNBOOK.md`.

## Working rules for future AI-assisted development

- Work **review-first, approval-before-edit**. Inspect exact code/doc sources, propose targeted changes, obtain approval, then apply and inspect the diff. **Do not commit, push, deploy, change billing, delete data or reset emulators without explicit authorization.**
- Prefer **simple batched terminal commands** for the user's Mac, with precise paths and nonmutating verification first. Stage only intended files. Do not claim an operation or a test succeeded without its output.
- Keep school/class ownership explicit; validate backend/rules, not only UI controls. Avoid speculative rewrites and preserve stable Firestore IDs, archived references and audit invariants.
- Separate implemented source, test-file presence, executed test results, committed code, deployed resources and verified production behavior.
- Keep EN/JA catalogs aligned and distinguish proposed multilingual expansion from current behavior.
- For substantial documentation revisions, preserve accurate material; review the proposed changes and resulting patch before committing. Keep `README.md` and `README.ja.md` synchronized.
- Use `DOCUMENTATION_INDEX.md` to navigate the maintained documentation; prioritize actual code/rules/configuration over outdated historical notes. Consult `PROJECT_CONTEXT.md`, `ARCHITECTURE.md`, `FIRESTORE_SCHEMA.md`, `TODO.md`, `ROADMAP.md`, `DECISIONS.md`, `CONTRIBUTING.md`, `START_NEW_CHAT.md` and relevant specialist documents.

## Immediate development priorities (not approvals to implement)

1. Complete the post-synchronization documentation consistency review, then keep handoff and technical documents aligned with verified code changes; the 19 planned documentation synchronization milestones are already committed (through `bb6a24b`).
2. Verify relevant lint/build/rules/callable/UI workflows and record reproducible results without unintended data changes.
3. Address remaining membership, legacy Firestore and audit-integrity boundaries before production.
4. Add targeted seating-engine tests and CI; review export/localization and reservation edge cases.
5. Decide additional Teachers-domain, messaging, recurrence and multilingual scope explicitly rather than treating them as completed work.
