# Architecture and Product Decisions

This file records durable decisions. Completed implementation history belongs in `CHANGELOG.md`; temporary work items and unresolved product choices belong in `TODO.md` / `ROADMAP.md`.

**Last reviewed against committed source:** 2026-11-30
**Source checkpoint:** `b6c479e` (`main`; implementation checked against current code/rules)

New entries describe **current implementation choices**, not approval of optional future features or a claim of production deployment.

## D001 — School-scoped domain data

**Decision:** School-owned data lives below `schools/{schoolId}`.

**Reason:** Prevent accidental cross-school mixing and keep ownership explicit.

## D002 — Keep school and class context separate

**Decision:** `schoolId` identifies organization context; `classId` identifies the selected class workspace.

**Reason:** Class workflows should not leak across school changes.

## D003 — Membership-based school access

**Decision:** Firebase Auth UID is canonical. `users/{uid}.systemRole` controls system-wide privilege; `schools/{schoolId}/members/{uid}` controls school access/role. `activeSchool` is preference/session state, not authorization.

**Reason:** System privilege and school membership are different concerns.

## D004 — Dedicated no-school state

**Decision:** An authenticated, active non-System-Admin user with no available school sees `NoSchoolPage.vue`.

**Reason:** Rendering school managers with null/invalid context is unsafe and confusing.

## D005 — Class-owned enrollments and seating plans

**Decision:** Enrollments and seating plans live inside Class Workspace rather than primary top-level navigation.

**Reason:** Both require selected class context.

## D006 — Archive instead of destructive deletion

**Decision:** Preserve historically referenced records using active/archive state where appropriate.

**Reason:** Historical enrollment/seating/audit context must remain understandable.

## D007 — Framework-independent seating engine

**Decision:** Keep recommendation logic under `src/engine/seating/` independent from Vue/Firebase.

**Reason:** Testability, reuse, and separation of concerns.

## D008 — Lexicographic seating objectives

**Decision:** Prioritize repeated partners, then repeated desks, then repeated exact seats.

**Reason:** Higher-priority fairness goals should not be traded away by a weighted aggregate.

## D009 — Recommend, don't decide

**Decision:** Generated seating arrangements are recommendations; teachers retain final control.

**Reason:** Classroom context contains human factors outside the current model.

## D010 — Internationalization at the presentation layer

**Decision:** Engine/services return structured/domain information; components translate it through Vue I18n.

**Reason:** Keep language concerns out of domain logic.

## D011 — Browser language with persisted override

**Decision:** Saved language first, browser language second, English fallback.

**Reason:** Sensible first load plus respect for explicit choice.

## D012 — Room owns teacher position

**Decision:** Store teacher position on the room using `front-left`, `front-right`, `back-left`, or `back-right`.

**Reason:** Teacher-desk placement is a reusable physical room property.

## D013 — Classroom-style seating visualization

**Decision:** Display seats grouped by physical desks with whiteboard/front-of-room context.

**Reason:** Seating is spatial information.

## D014 — Excel export as a separate service

**Decision:** Generate `.xlsx` seating plans in `seatingPlanExportService.js`.

**Reason:** Keep export formatting outside Firestore persistence and recommendation logic.

## D015 — Responsive sidebar

**Decision:** Navigation can collapse and adapt on smaller screens.

**Reason:** Preserve usable classroom/seating workspace width.

## D016 — Replace legacy Classroom page with Dashboard

**Decision:** Retire the original Classroom/Home implementation and use `DashboardPage.vue` as the default home page.

**Status:** Implemented; the old Classroom page/components/service are removed.

**Reason:** Modern domain workflows superseded the original mixed-concern page.

## D017 — Controlled modernization

**Decision:** Avoid forced dependency upgrades during feature work.

**Reason:** Toolchain modernization should be isolated and regression-tested.

## D018 — Privileged account creation uses Cloud Functions

**Decision:** Creating another Firebase Authentication user is a callable Cloud Function operation, not a Vue-client Admin SDK operation.

**Reason:** Cross-account Auth administration requires trusted server privileges. The generated Auth UID is reused for the profile/membership documents.

## D019 — Emulator-first privileged development

**Decision:** Privileged Firebase operations are tested with Auth/Firestore/Functions emulators before production deployment, preserving the existing emulator dataset by default.

**Reason:** Protect production identities/data and allow backend development without enabling Blaze.

## D020 — Audit scope follows the affected resource

**Decision:** Audit destination is determined by affected resource scope, not by the actor role.

Examples:

- school resource → that school's audit log
- no-school/system-only user resource → system audit log
- user update/archive/reactivate with memberships A/B/C → one event in A, B, C and no system duplicate

**Reason:** Relevant School Admins need local history, while duplicate System copies make scope ambiguous and noisy.

## D021 — System Admin Activity Log is selected-school aware

**Decision:** System Admin “All” combines system events with the currently selected school's events; it does not aggregate every school's audit history.

**Reason:** Preserve active-school context and avoid unbounded cross-school aggregation.

## D022 — Protect administrators from self-removing critical access

**Decision:** School Admin cannot change/deactivate/remove their own membership. System Admin cannot change their own system role or archive their own account. The last active System Admin cannot be demoted or archived.

**Reason:** Prevent accidental administrative lockout. Backend/rule enforcement is required in addition to UI affordances.

## D023 — School Admin user discovery remains scoped

**Decision:** Do not grant School Admin broad direct read access to other `/users/{uid}` documents. Use the privileged `getSchoolUsers` backend for the authorized school.

**Reason:** School administration needs selected identity fields without exposing the global user collection.

## D024 — Managed user profile edits use an explicit whitelist

**Decision:** `updateManagedUser` accepts only `firstName`, `lastName`, `displayName`, and `language`.

**Reason:** Profile editing must not become a path for changing email, system role, account status, legacy roles, or membership authorization.

## D025 — Global user archive is separate from school membership status

**Decision:** `users/{uid}.active` controls global account access; `members/{uid}.active` controls access to a specific school. Archiving the user is System-Admin-only and does not replace membership lifecycle management.

**Reason:** Account lifecycle and school membership lifecycle have different scopes and consequences.

## D026 — Do not claim school-domain authorization is complete until rules are membership-aware

**Decision:** School-owned domain rules must check the appropriate active membership, school role and (where applicable) class assignment rather than broadly authorizing any active user.

**Current status:** Membership-ID identity/immutability and role-aware rules for the primary students/buildings/rooms/courses/classes/enrollments/seating-plans collections are implemented. Review remaining privileged client membership writes, client-created audit records and the legacy `/artifacts/{appId}/` access rules before production.

**Reason:** Admin UI checks and canonical memberships do not by themselves prevent cross-school domain reads/writes.

## D027 — Class teacher assignments use school membership identities

**Current implementation choice:** Classes store `teacherUids` (zero or more assigned teachers) and `mainTeacherUid` (when set, one of the assigned teachers). A separate teacher-profile collection is not needed for the current assignment flow; an authorized `getClassTeacherDirectory` callable resolves the relevant teacher records.

**Reason:** Reuse the canonical membership/Auth identity and explicitly scope class access instead of duplicating a second authoritative teacher identity.

**Boundary:** Assigned teachers can access their classes and authorized seating/student views; main-teacher status controls certain seating-plan lifecycle operations. Dedicated teacher profile/management screens remain a product decision, not an approved implementation requirement.

## D028 — Academic student records and login accounts are distinct

**Current implementation choice:** Academic students remain school-owned `students/{studentId}` documents. Optional login accounts use Firebase Auth, canonical `users/{uid}`, a student school membership, and backend-managed `studentAccounts/{uid}` linking to the student ID. The academic record reciprocally tracks `userUid`.

**Reason:** A student's academic identity and optional authentication identity have different lifecycles, while reciprocal linking allows the backend to check a consistent and active association.

**Boundary:** Student-facing class and own-seating data is obtained through restricted `getStudentClassInfo` / `getStudentOwnSeating` callables, not general roster or seating-plan permissions. Account creation, linking and coordinated archive operations require trusted backend authorization.

## D029 — School-local scheduling time and time-zone history lock

**Current implementation choice:** Room reservations are entered using the school's configured IANA time zone and stored with school-local date/time plus absolute start/end timestamps. Once reservation history has been created, `scheduling.hasReservationHistory` prevents changes to the school's time zone.

**Reason:** Preserve the meaning of already recorded reservation dates and intervals; time-zone changes could otherwise reinterpret existing school-local schedules.

## D030 — School operating hours are the shared scheduling authority

**Current implementation choice:** The school owns a seven-day `operatingHours` schedule, including empty/closed days. All rooms inherit these hours. The backend validates schedule changes against future active reservations; older per-room availability documents are not a separate scheduling authority.

**Reason:** Avoid conflicting room-level and school-level interpretations of when reservations are permitted.

## D031 — Room conflict prevention uses backend day-level transactions

**Current implementation choice:** Reservation creation/edit/cancellation is performed by authorized callable Functions. `roomReservations/{reservationId}` records occurrences; server-managed `roomReservationDays/{roomId}_{localDate}` coordinates active time intervals in Firestore transactions. Direct client reservation and day-coordination writes are denied.

**Reason:** An atomic room/day conflict check is necessary so two concurrent requests cannot successfully reserve overlapping times based only on stale client-side availability.

## D032 — Weekly recurrence is represented by occurrences and a shared series ID

**Current implementation choice:** Weekly creation generates individual reservation occurrences across the class's start/end dates, for selected weekdays, with a maximum of 60 occurrences per request. Occurrences share `seriesId`. The current backend does not create separate `reservationSeries/{seriesId}` documents.

**Reason:** Keep each dated occurrence individually checkable against room/day conflicts while allowing single-occurrence or future-series lifecycle operations.

**Boundary:** An independent custom recurrence date range and a separate series-document model remain open design decisions, not completed functionality.

## D033 — Class period edits and archive respect future reservations

**Current implementation choice:** `updateClassWithReservations` supports a preview/confirmation flow for class changes affecting future reservations; apply validates the preview against current records. `archiveClassSafely` protects classes from archiving while future active reservations remain.

**Reason:** A class's dates or status cannot be changed independently of the reservations whose validity depends on that class. Preserve historical reservation and audit context rather than deleting it silently.

## D034 — Sensitive scheduling configuration is backend-controlled

**Current implementation choice:** School time zone, school operating hours, room reservation writes and class update/archive lifecycle operations use authorization-aware callable Functions, with client writes restricted by Firestore rules.

**Reason:** The backend needs to validate cross-document and time-dependent invariants atomically or consistently and generate the corresponding audit events.

**Boundary:** This does not assert that all remaining school administration, membership or audit pathways have been fully hardened; those are tracked as pending security tasks.

## D035 — First production dataset starts clean

**Release approach:** The initial production deployment is planned to bootstrap a new Firestore dataset, including first System Admin, school and configuration records, rather than migrating local emulator or legacy Firestore data by default.

**Reason:** Keep development fixtures and historical/legacy test data out of the first production release and make initialization reproducible.

**Boundary:** The bootstrap, security review, billing controls, tests and deployment remain release tasks; documenting this approach does not authorize a deployment or data reset.
