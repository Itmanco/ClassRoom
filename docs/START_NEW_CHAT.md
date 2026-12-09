# Start a New Chat — ClassRoom Development Handoff

**Last reviewed against source:** 2026-12-07
**Source checkpoint:** `bc9b1ab` (`main`; source/configuration and maintained documentation)

Use this short handoff to resume ClassRoom development. For technical details, read `AI_CONTEXT.md` and the relevant source files instead of relying on older chat summaries. This document describes committed source and pending work; it does **not** certify recent test passes, fully audited security or a verified production deployment.

## 1. Repository and first checks

- GitHub repository: `Itmanco/ClassRoom`
- Usual Mac working directory: `~/Projects/ClassRoom`
- Last confirmed committed branch: `main` at `bc9b1ab`. **Do not assume the local branch or working tree is unchanged** in a later chat.

Start with a read-only batch:

```bash
cd ~/Projects/ClassRoom
git status -sb
git --no-pager log -3 --oneline
```

Check the current source and working tree before proposing edits. Do not automatically checkout, reset, discard uncommitted changes or upgrade dependencies.

## 2. Project at a glance

ClassRoom (Classroom Manager) is a Vue 3 / Firebase school and classroom management project with an English/Japanese interface, multi-school ownership, classroom planning, room reservations and Excel seating-plan export.

```text
Authenticated user / global profile
└── Available schools → Active school
    ├── Dashboard (role-aware activity and summaries)
    ├── Students / Courses / Buildings / Rooms
    ├── Room Reservations (calendar / daily timeline)
    ├── Classes → selected Class Workspace
    │   ├── Overview
    │   ├── Students / Enrollments
    │   └── Seating Plans / recommendations / export
    ├── Settings
    └── Admin (authorized Schools / Users / Activity Log)
```

`DashboardPage.vue` replaces the retired Classroom/Home implementation. Recent Activity is implemented; Messages/announcements are still a placeholder. Navigation and school/class data access vary by effective role. Clear the selected class when changing schools.

The Vue client uses services for Firestore access, callable Cloud Functions for privileged operations, and Firestore Security Rules for direct client authorization. The seating engine (`src/engine/seating/`) is independent of Vue and Firebase. Export logic lives in `src/services/seatingPlanExportService.js`.

## 3. Identity, roles and authorization

```text
Firebase Auth uid
├── users/{uid}                       # global user profile, active, systemRole
└── schools/{schoolId}/members/{uid} # school role, active, userUid == uid
```

- Firebase Authentication UID is canonical. Global privilege is `users/{uid}.systemRole == "system-admin"`; active membership roles are `school-admin`, `teacher` and `student`. `activeSchool` is a UI preference, **not** authorization. Do not use legacy `users/{uid}.role` or school-list fields as fallbacks.
- System Admin controls global schools/users, system roles and global user archive/reactivation, with self-lockout and last-active-System-Admin protections. The Activity Log shows the selected school's entries plus system entries, not every school.
- School Admin manages authorized school users/memberships and cannot change/deactivate/remove their own membership. `getSchoolUsers` is a scoped callable; never broaden `/users/{uid}` reads for UI convenience. `updateManagedUser` permits only approved profile fields (`firstName`, `lastName`, `displayName`, `language`).
- Class `teacherUids` and `mainTeacherUid` refer to school membership identities. Assigned teachers have scoped class rights; main teachers have additional seating-plan lifecycle permissions. A complete standalone teacher-management domain remains a product decision.
- Academic students and login identities are distinct. Backend-managed `studentAccounts/{uid}` links a student to Firebase Auth. Student dashboard/class/own-seat data is obtained from `getStudentClassInfo` and `getStudentOwnSeating`, not unrestricted class rosters.

The inspected `functions/index.js` has **22 callable exports**, covering account/user management, teacher directory, student identity/access, Dashboard activity, school settings, reservations and class lifecycle. See `AI_CONTEXT.md` or current `functions/index.js` for their full exact names; this is a source inventory, **not** a deployed-function list.

## 4. Audit, reservations and seating

- Audit collections: `schools/{schoolId}/auditLogs/{logId}` and `systemAuditLogs/{logId}`. **The affected resource, not the actor, determines the destination.** For target-user update/archive/reactivate events: one event per target school membership, no duplicate system event; when there are zero memberships, one system event. `user.created` uses the initial school when present. Audit write integrity and complete lifecycle coverage still need review.
- School-wide `operatingHours` covers seven days; the school `timeZone` is protected after reservation history exists. Reservation callables validate class period, ownership, operating hours and room conflict rules. `roomReservationDays/{roomId}_{localDate}` coordinates overlaps transactionally.
- One-off/weekly reservations, notes, calendar/timeline, single/future-series edits and cancellation are implemented. Weekly occurrences share a `seriesId` and derive from class dates (at most 60 occurrences); separate `reservationSeries` records and custom independent recurrence ranges are **not** implemented. Class period changes and archive are reservation-aware.
- The seating engine prioritizes avoiding historical desk partners, then repeated desks, then repeated exact seats. It samples candidates using randomness; **it does not guarantee a global optimum**. Teachers select, adjust and save their plans. Room teacher-position values: `front-left`, `front-right`, `back-left`, `back-right` (legacy fallback `front-left`).
- ExcelJS creates printable seating-plan workbooks. The main-teacher value is passed to the exporter, but workbook integration still requires testing; some labels remain hardcoded in English.
- Implemented locales are **English (`en`) and Japanese (`ja`)**. Spanish and Italian are possible future additions, not selectable now. A shared language registry, dynamic selector and automated key checks are proposed, not already implemented. Display language is independent of school scheduling time zone.

## 5. What remains before a release

Membership document ID/`userUid` invariants and membership/role-aware school-domain rules are **implemented foundations**; do not incorrectly list them as entirely pending.

Important unfinished items are remaining privileged client-side membership writes, broad legacy `/artifacts/` Firestore rules, client-created school audit integrity, fuller authorization/scheduling/student regression coverage, dedicated seating-engine tests, CI, localization of some errors/Excel output, and a production security/release review. The messaging workflow, full teacher-management domain and optional recurrence/multilingual enhancements are not complete.

Test files exist, but **a committed test file is not evidence of a fresh passing test run**. Root `npm run test:rules` covers six rules suites, not all callable tests. Root `npm run lint` may autofix; prefer a non-fixing inspection when no edits are authorized. `npm run build` produces local `dist/` output without deploying.

## 6. Local emulators and production boundaries

When `./emulator-data` already exists, preserve it using the usual Auth/Firestore/Functions emulator setup:

```bash
cd ~/Projects/ClassRoom
firebase emulators:start \
  --only functions,auth,firestore \
  --import=./emulator-data \
  --export-on-exit=./emulator-data
```

If the directory does not exist, decide on a new local dataset or isolated disposable fixtures first. Do not overwrite saved emulator data. Check that the Vue app actually connects to emulators rather than relying only on port configuration. Never commit `serviceAccountKey.json`, local credentials, real student data or emulator exports.

The `.firebaserc` default project is `classroom-b81c6`; verify project and endpoints before privileged operations. Root `npm run deploy` publishes the **GitHub Pages frontend**, not Firebase Functions, rules or indexes. Production Functions, billing changes and data operations require separate explicit approval. The **first production Firestore dataset is planned to be fresh**, not migrated from emulator/legacy data; this is **not** an instruction to delete existing live data. See `FIREBASE_BILLING_RUNBOOK.md`.

## 7. Working agreement for the next conversation

1. **Review first; edit only after approval.** Inspect the exact code/document, explain the intended scope and implications, and provide a proposed diff or patch for review.
2. Prefer **simple, batched, copy-paste terminal commands** for the Mac. Use nonmutating checks first, verify Git status and preserve unrelated changes.
3. Do **not** commit, push, deploy, change billing, wipe data, reset emulators or make irreversible changes without explicit authorization. Distinguish implemented, tested, committed and deployed states.
4. Keep canonical identity, school/class ownership, audit distribution, scheduling time zones and EN/JA translation coverage intact. Avoid speculative rewrites or unrelated cleanup.
5. Read current source/configuration before deciding that a feature is missing. Maintain `README.md` and `README.ja.md` together and update architecture/roadmap/decisions when their underlying behavior changes.

## 8. Where to continue

1. **Documentation:** The 19 planned synchronization milestones were committed through `bb6a24b`. Complete the separate post-synchronization consistency review; keep current handoffs aligned with subsequent verified implementation changes. Do not repeat already completed documentation-commit tasks.
2. **Application after documentation:** Review current `TODO.md` and `ROADMAP.md`. Verify appropriate lint/build/rules/callable/UI tests; prioritize remaining membership, legacy Firestore and audit integrity boundaries before any production release.
3. **Sources to open:** `AI_CONTEXT.md` for detailed AI context; `PROJECT_CONTEXT.md`, `ARCHITECTURE.md`, `FIRESTORE_SCHEMA.md`, `DECISIONS.md` for authority/ownership; `CONTRIBUTING.md` for workflow; `INTERNATIONALIZATION.md`, `SEATING_ENGINE.md` and scheduling documents for specialized behavior. `DOCUMENTATION_INDEX.md` is the navigation index, not a substitute for current source.

**Do not assume this handoff is the latest state after new commits.** Begin with `git status -sb` and the actual repository files.
