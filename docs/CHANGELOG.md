# Changelog

This changelog records major project milestones rather than every individual commit.

**Last synchronized with committed source:** 2026-11-30
**Source checkpoint:** `f158220` (`main`)

Entries below describe changes present in the repository. They do **not** certify a fresh passing test run, deployed Firestore rules/indexes/Functions, or production readiness. Historical emulator test statements below apply to the specific checkpoints when recorded.

## 2026-11-30 — Documentation synchronization checkpoint

- Updated `DOCUMENTATION_INDEX.md`, `PROJECT_CONTEXT.md`, `ARCHITECTURE.md`, `FIRESTORE_SCHEMA.md`, `ROADMAP.md`, and `TODO.md` to distinguish committed implementation from incomplete testing and production deployment.
- Documented current teacher/student authorization, audit and reservation architecture, backend-owned scheduling data, and the remaining security/test/release tasks.
- Recorded the planned first production release as a **fresh Firestore dataset**, not a default migration from emulator or legacy data.
- These were documentation-only commits; no application code or Firebase deployment was performed as part of this documentation checkpoint.

## 2026-11-09 to 2026-11-21 — Reservation calendar, school-wide hours, and safe class changes

- Added reservation notes, calendar navigation, weekly scheduling improvements, and 24-hour time-selection controls (`f264a23`, November 9).
- Added preview/apply workflows for class-period changes that affect future reservations and safeguards against archiving classes with future active reservations (`9ac644c`, November 12).
- Standardized room scheduling to inherit school-level operating hours rather than treating per-room availability as a separate scheduling authority (`730221c`, November 15).
- Added missing composite Firestore reservation/membership indexes to source (`9deb073`, November 21).
- Improved reservation form feedback and daily timeline navigation (`36f00d4`, November 21).

## 2026-10-19 to 2026-11-02 — Transactional reservations and recurring lifecycle

- Added transactional room reservation creation, room/day interval conflict coordination, and availability protections (`1eb0f87`, October 19).
- Added administrative room reservation UI and availability presentation (`b4dacd3`, October 19).
- Introduced validated seven-day school operating hours, with backend checks protecting future active reservations (`38d9c98`, October 22).
- Added class scheduling dates and a reservation daily timeline (`e9a6b6d`, October 23).
- Added weekly recurring reservations based on class start/end dates, with occurrence limits and shared `seriesId` (`1c49329`, October 26). The implementation does not create separate `reservationSeries` documents.
- Added cancellation and editing of individual reservations or future occurrences in a series (`f3a6ce6`, October 30).
- Added reservation lifecycle regression **test files** (`7df66be`, November 2); this entry does not claim the full suite was rerun for this documentation review.

## 2026-10-10 to 2026-10-16 — School time zones, availability, and performance

- Lazy-loaded major pages and deferred loading ExcelJS for workbook export (`0e3d57d`, October 10).
- Added foundational school time-zone and availability handling (`12c3618`, October 15).
- Added bilingual school time-zone settings (`c545c0f`, October 16) and protection against changing the time zone after reservation history exists (`3e76846`, October 16).

## 2026-10-02 to 2026-10-09 — Student authentication and restricted self-service

- Introduced dedicated student login accounts and student-to-Auth account linking (`6d733e8`, `59a6914`, October 2).
- Added student account activation/archive, linking validation, and coordinated student archive lifecycle (`c261828`, `c98a20d`, `d314e1b`, October 3–6).
- Added student-facing, backend-authorized own-class data (`09f3cdb`, October 7) and own-seat mini-map on the Dashboard (`f641e5e`, October 9), without opening unrestricted roster or seating-plan reads.
- Added session role visibility (`06da283`, October 6).

## 2026-09-21 to 2026-09-27 — Scoped activity and domain auditing

- Added seating-plan reactivation and main-teacher seating integration (`eb8bb2c`, `5205aa0`).
- Added class-scoped activity auditing, seating-plan change auditing, and class change auditing (`07512dd`, `af403c2`, `9e2e0a2`).
- Added role-aware Dashboard recent activity through `getDashboardActivity` (`97d477d`, September 27).
- These audit additions do not establish complete audit coverage for every school/course/building/room lifecycle action.

## 2026-09-08 to 2026-09-19 — Teacher assignment and role-aware classroom access

- Hardened school membership and class-specific Firestore authorization; established automated rules-test coverage for membership, role, school, and class access (`ced1d1a`, `28ceaa1`).
- Added one-or-more teacher assignments and a protected main-teacher designation in classes (`a6bd733`, `fabd6b0`).
- Introduced teacher-scoped Class Workspace, seating plans, enrollment visibility, Class Manager, navigation, and Dashboard access (`458e63f`, `e13fe28`, `13452ac`, `242e1b9`, `5218687`).
- Restricted teacher student-profile edits, blocked direct teacher class-document changes, and strengthened seating-plan active-status/deletion rules (`e161a10`, `2deffa1`, `1ba4108`).
- Added main-teacher name resolution in seating export paths (`5205aa0`); full end-to-end export verification remains a release task.

## 2026-09-06 — User lifecycle, audit distribution, Dashboard/documentation checkpoint

- Added Admin user profile editing through callable `updateManagedUser` with an explicit field whitelist.
- Added `user.updated` Activity Log events with changed fields and before/after values.
- Added translated EN/JA audit field labels for editable user profile fields.
- Added global user archive/reactivate through callable `setManagedUserActive`.
- Added application-level blocking for `users/{uid}.active === false` accounts.
- Added protection against self-archive and against archiving/demoting the final active System Admin.
- Corrected `user.updated`, `user.archived`, and `user.reactivated` audit distribution: one event per target-user school membership, no duplicate system event when memberships exist, and one system fallback when none exist.
- Added an explicit Refresh action to Admin Users in English/Japanese.
- Verified the membership and zero-membership audit paths in the local Firebase emulators; lint passed after the changes.
- Confirmed Dashboard is the default page and the old Classroom/Home implementation has been removed.
- Refreshed the complete documentation set against the current source tree.

## 2026-09-01 — School Admin authorization and membership management

- Added school-scoped Admin access for active `school-admin` memberships.
- Added School Admin user creation restricted to the administered school.
- Added School Admin membership role changes, deactivation, reactivation, and removal.
- Added UI and Firestore-rule protection preventing School Admins from changing, deactivating, or removing their own school membership.
- Added backend protection preventing a System Admin from changing their own system role.
- Added scoped School Admin user discovery without broad client reads of other `/users/{uid}` profiles.
- Scoped `user.created` audit events to the affected school when a school is assigned; no-school user creation remains system-scoped.
- Added membership deactivation/reactivation audit coverage.
- Completed emulator E2E regression coverage through cross-school isolation and Teacher regression.

## 2026-08-23 — Admin identity, memberships, and local Firebase emulators

- Added system-level `system-admin` administration.
- Added school membership documents at `schools/{schoolId}/members/{uid}` with `school-admin`, `teacher`, and `student` roles.
- Added Admin School and Admin User management interfaces with English/Japanese translations.
- Added callable `createUser` Cloud Function using Firebase Admin SDK.
- Standardized Firebase Authentication UID as the canonical identifier for Auth, user profiles, and memberships.
- Added local Authentication, Firestore, and Functions emulator workflow for isolated privileged development.
- Added Firebase billing runbook; production Functions deployment remains intentionally separate from local development.

## August 2026 — School/classroom foundation

### Added

- Multi-school application context and school selector
- Dedicated no-school state
- Responsive/collapsible navigation
- User profile improvements
- Room teacher-position configuration and room preview
- Classroom-style seating-plan visualization
- Physical desk grouping by seats-per-desk
- Whiteboard/front-of-room representation
- Excel (`.xlsx`) seating-plan export
- Print-oriented Excel layout and filename generation
- Dashboard with school summary cards

### Changed

- Browser language initializes Japanese for Japanese browser locale and English otherwise unless a saved locale exists.
- School/class context resets more safely when navigation context changes.
- Seating-plan presentation became spatial/classroom-oriented.
- Legacy Classroom/Home components/services were removed after Dashboard replacement.

## Previous milestone — Class Workspace

- Added `ClassWorkspace.vue` with Overview, EnrollmentManager, and SeatingPlanManager.
- Moved enrollment and seating-plan workflows under selected class context.
- Preserved Classes as the navigation context while the workspace is open.

## Previous milestone — Internationalization

- Added Vue I18n
- Added English/Japanese catalogs
- Added language selector/settings and locale persistence
- Localized modern management workflows

## Previous milestone — Planning Engine v1

- Added framework-independent seating engine
- Added historical partner/desk/seat constraints
- Added multiple candidate generation
- Added structured violations and candidate selection

## Previous milestone — School domain migration

- Introduced school-scoped Firestore structure
- Added buildings, rooms, courses, classes, enrollments, and seating plans
- Migrated student data toward school ownership
