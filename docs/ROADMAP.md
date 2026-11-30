# Classroom Manager Roadmap

**Last reviewed against source:** 2026-11-30
**Source checkpoint:** `cf8eec9` (`main`; documentation commits following the `36c6dee` implementation review)

Checkboxes distinguish **implemented in committed source** from **remaining work**; they are not a claim that all regression tests recently passed or that the application is deployed. Historical milestones belong in `CHANGELOG.md`, while granular executable tasks belong in `TODO.md`.

## Vision

Build a bilingual, explainable school/classroom management platform that keeps organization context explicit, protects multi-school data boundaries, and keeps teachers in control of classroom decisions.

## Completed foundation

### Authentication, identity, and multi-school context

- [x] Firebase Authentication
- [x] Firestore user profiles
- [x] Canonical Auth UID identity
- [x] Active/inactive account state
- [x] School membership documents
- [x] `system-admin` global role
- [x] `school-admin`, `teacher`, `student` school roles
- [x] Membership-based available schools
- [x] Active-school selector
- [x] No-school state

### School domain

- [x] Student Management
- [x] Course Management
- [x] Building Management
- [x] Room Management
- [x] Class Management
- [x] Enrollment Management
- [x] Seating Plan Management

### Dashboard and Class Workspace

- [x] Dashboard as default page
- [x] Student/class/room/course summary cards
- [x] Remove legacy Classroom/Home code
- [x] Selected class context
- [x] Overview
- [x] Embedded EnrollmentManager
- [x] Embedded SeatingPlanManager
- [x] Preserve school/class context boundaries

### Planning Engine v1

- [x] Framework-independent engine
- [x] Previous-partner avoidance
- [x] Previous-desk avoidance
- [x] Previous-seat avoidance
- [x] Multiple recommendations
- [x] Structured violations
- [x] Teacher selection/manual override

### Physical classroom and export

- [x] Desk count / seats per desk / capacity
- [x] Teacher position
- [x] Room preview
- [x] Classroom-style seating-plan view
- [x] Saved seating-plan `.xlsx` export
- [x] Teacher/whiteboard representation
- [x] Print-oriented page setup and filename

### Internationalization

- [x] Vue I18n
- [x] English/Japanese catalogs
- [x] Browser-language initialization
- [x] Persisted language selection
- [x] Modern management/Admin/Dashboard coverage
- [x] Responsive navigation

### Admin and audit foundation

- [x] System Admin Schools/Users/Activity Log
- [x] School Admin scoped Users/Activity Log
- [x] Callable `createUser`, `getSchoolUsers`, `updateManagedUser`, `setManagedUserActive`, `setSystemRole`
- [x] User profile editing
- [x] User archive/reactivate and inactive-account blocking
- [x] Last-active-System-Admin and self-access protections
- [x] Membership management and audit events
- [x] System/school audit scopes and UI filters
- [x] Multi-school distribution for user update/archive/reactivate
- [x] Zero-membership system audit fallback
- [x] Firebase Auth / Firestore / Functions emulator workflow

### Authorization, teacher ownership and student accounts (implemented foundations)

- [x] Firestore membership document ID == `userUid` creation invariant
- [x] Firestore membership `userUid` immutability on update
- [x] Membership/role-aware rules for school-owned students, buildings, rooms, courses, classes, enrollments and seating plans
- [x] Class teacher assignment through `teacherUids` and main teacher through `mainTeacherUid`
- [x] Assigned-teacher class access and main-teacher seating lifecycle permissions
- [x] Scoped teacher directory callable for class assignment (`getClassTeacherDirectory`)
- [x] Dedicated student login creation, linking/unlinking, activation/archive lifecycle and restricted own-class/own-seat callables
- [x] Role-aware Dashboard and recent school activity through `getDashboardActivity`
- [x] Rule/callable regression **test files** for membership, roles, student seating and class access (not freshly rerun in this review)

### Scheduling and reservation workflow (implemented foundations)

- [x] School time-zone setting and reservation-history lock
- [x] School-wide seven-day operating hours and validation against future reservations
- [x] One-off room reservations with school-local times, class period checks and conflict protection
- [x] Weekly reservations within class dates, selected weekdays and maximum 60 occurrences
- [x] Room/day transaction coordination to prevent overlapping reservations
- [x] Reservation notes, calendar/date navigation and room timeline
- [x] Single/future-series reservation edit and cancellation workflows
- [x] Reservation-aware class update preview/apply and safe class archiving
- [x] Reservation/rule regression **test files** (fresh passing results not verified here)

## Current milestone — pre-release security and verification

The foundational school-domain authorization rules are implemented, but release readiness still requires explicit checks:

- [ ] Move remaining privileged membership writes behind trusted backend authorization where appropriate
- [ ] Review/limit legacy `/artifacts/` collection read/write permissions
- [ ] Review client-created school audit records and protect audit integrity end to end
- [ ] Run and extend emulator regressions for cross-school, multi-school, no-school, inactive-account and role transitions; close identified gaps
- [ ] Run all relevant callable/rules tests and verify results, not only test-file presence
- [ ] Add CI for lint, build and critical automated tests
- [ ] Complete production security/rules/index/Functions review before launch

## Teachers and student access — remaining product work

The app already uses membership role `teacher`, class `teacherUids`/`mainTeacherUid`, class assignment UI, an authorized teacher directory callable and teacher-scoped Dashboard/Class Workspace. The student login and own-seat flow also exists. This does **not** mean a separate full teacher-management feature is complete.

- [ ] Decide whether a dedicated teacher profile/model beyond school membership is necessary
- [ ] Decide whether dedicated teacher directory/management screens are needed beyond the class assignment workflow
- [ ] Review teacher information in Class Workspace and class details for UX completeness
- [ ] Verify the main-teacher value reaches exported Excel workbooks in the intended user flows; finish any remaining integration
- [ ] Extend teacher/student access testing for all supported role and lifecycle transitions

## Dashboard follow-up

- [x] Role-aware school summary counts and assigned-teacher class views
- [x] Recent activity via scoped `getDashboardActivity`
- [x] Student dashboard with own class information and seating mini-map (when a seat is assigned)
- [ ] Add messages/announcements only after a concrete workflow, permissions and retention policy are agreed
- [ ] Review additional teacher-related summaries or activity filters based on actual user needs

## Audit expansion

Existing audit coverage now includes student/user/membership activity, teacher seating/class changes, and server-side school time-zone, operating-hours and reservation changes. Preserve historical event shapes and the rule that the destination follows the affected resource. Coverage across **all** lifecycle operations still needs an event-by-event audit rather than a blanket completed claim.

- [ ] Audit completeness for school create/update/archive/reactivate events
- [ ] Audit completeness for course/building/room lifecycle events and remaining class lifecycle variants
- [ ] Verify audit actor/field accuracy across direct-client and backend workflows
- [ ] Pagination and richer actor/action/entity/date filters
- [ ] Retention/export policy
- [ ] Security-event logging only after normal audit integrity is server-hardened

## Internationalization hardening

- [ ] Friendly Firebase auth errors
- [ ] Review browser/service validation
- [ ] Localize export labels
- [ ] Final Japanese terminology review
- [ ] Bilingual screenshots and narrow-layout checks

## Planning Engine v2

Only after automated v1 tests:

- [ ] Classroom zones
- [ ] Support-seat preferences
- [ ] Pinned students
- [ ] Accessibility constraints
- [ ] Candidate comparison improvements

## Engineering improvements

- [x] Lazy-loading for major management pages and on-demand ExcelJS import
- [x] Initial authorization, scheduling and student-seating test files
- [ ] Broader unit/component/E2E test strategy and reliable execution commands
- [ ] GitHub Actions CI
- [ ] Review and reduce remaining vendor bundle size
- [ ] Reduce unnecessary console logging
- [ ] Safe dependency vulnerability review
- [ ] Confirm toolchain/Node compatibility for local, CI and Functions deployment
- [ ] Evaluate Vue CLI → Vite migration separately

## Reservation follow-up and scope decisions

- [ ] Decide whether weekly reservation creation needs a custom start/end range independent of class dates; current recurrence uses the class period and does **not** offer an independent range
- [ ] Verify cancellation/edit behavior and conflict coordination across all documented date and time-zone edge cases
- [ ] Consider whether dedicated `reservationSeries` documents are needed. Current recurring occurrences share `seriesId`; no separate series documents are created by the inspected Functions implementation

## v1.0 definition / release acceptance

The following are **acceptance criteria**, not claims of completed testing or deployment:

- [ ] Validate multi-school/class workflows and school/teacher/student authorization end to end
- [ ] Verify primary English/Japanese flows, including remaining auth/service error presentation and Excel labels
- [ ] Run and record passing Admin/account lifecycle, audit, room reservation and student access regressions
- [ ] Add/execute Planning Engine v1 tests for historical objectives, determinism and edge cases
- [ ] Confirm class ownership, teacher assignment and Excel export flows in the UI
- [ ] Make production rules, indexes, callable set, Auth setup, billing and monitoring reviewable and repeatable
- [ ] Test a clean initial production dataset/bootstrap; **do not migrate emulator or legacy Firestore data by default**
- [ ] Verify deployment behavior and access with production-safe test accounts before declaring v1.0 ready
- [ ] Synchronize public README files, current technical documentation, changelog and developer handoff

## Production Functions and deployment

Development remains emulator-first. The committed code includes significantly more callable Functions than the original user administration set: student accounts, teacher directory, Dashboard activity, school settings, reservations and class lifecycle. Review the **actual current exports** rather than following any old short deployment list.

Deploy Functions only after deliberately enabling Blaze and reviewing security rules, composite indexes, callable deployment targets, billing alerts/monitoring and rollback procedures in `FIREBASE_BILLING_RUNBOOK.md`. Static GitHub Pages hosting does not replace the callable backend. No production provisioning or deployment was verified by this documentation review.
