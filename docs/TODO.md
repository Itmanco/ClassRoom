# TODO

This file contains actionable work only. Completed milestone history belongs in `CHANGELOG.md`; long-term direction and optional product decisions belong in `ROADMAP.md`.

**Last reviewed against source:** 2026-11-30
**Source checkpoint:** `6896b9e` (`main`; implementation verification based on committed source)

Unchecked items are **not confirmed complete**. A test file or previously passing checkpoint does not establish a fresh passing run. Do not equate a committed change with production deployment. Development uses persistent local Firebase emulator data; the first production launch is planned for a fresh Firestore dataset.

## Immediate checkpoint — verify implementation before release

- [ ] Run `npm run build` and record warnings/errors; do not silently change application code to suppress them.
- [ ] Run lint using a non-fixing approach or review potential auto-fixes before accepting them; record results for root and `functions/` where applicable.
- [ ] Run `npm run test:rules` and record the passing/failing suites, including cross-school and role boundaries.
- [ ] Run callable and helper test files with the required Auth/Firestore/Functions emulators and capture reproducible commands/results. Do not assume every test is included in `npm run test:rules`.
- [ ] Exercise classroom management, account lifecycle, seating-plan export, class editing/archive and reservations manually using test accounts in local emulators.
- [ ] Before each approved commit, use `git diff --check`, inspect `git status` and the staged diff, and commit/push only the approved files to the intended branch.

## Authorization and data security

- [ ] Inventory remaining direct client membership create/role/status/remove paths; decide which require authorized callable Functions and migrate them with regression tests.
- [ ] Review legacy `/artifacts/{appId}/students` and `/artifacts/{appId}/classrooms` permissions; restrict or retire broad active-user access before production.
- [ ] Review client-created `schools/{schoolId}/auditLogs` records for forgery, attribution and domain-operation consistency; move sensitive events to a trusted backend as appropriate.
- [ ] Extend tests for multi-school membership changes, no-school users, invalid active school, inactive accounts, teacher assignment removal, main-teacher transitions and student linkage/archive cases.
- [ ] Verify allowed teacher edits to student profiles and seating plans, plus disallowed writes to class documents, enrollments, account links and reservation documents.

## Audit completeness and operations

- [ ] Inventory school create/update/archive/reactivate events and add missing audit coverage where required.
- [ ] Check course, building, room and class lifecycle events individually; close gaps without duplicating existing class/reservation events.
- [ ] Verify actor UID/role, affected school, changed fields and before/after values in client and callable audit paths.
- [ ] Add audit pagination and actor/action/entity/date filters when history and product needs justify them.
- [ ] Define audit retention/export policy before production-scale usage; consider security-event logging only after standard audit integrity is hardened.

## Teachers, student accounts and Dashboard

- [ ] Decide whether a separate teacher profile/model or teacher-management screen is needed beyond current memberships, directory callable and class assignment UI.
- [ ] Review assigned/main-teacher labels in Class Manager, Class Workspace and the Dashboard with real teacher roles and multiple assigned teachers.
- [ ] Verify the current main-teacher name resolution and `seatingPlanExportService.js` integration by exporting representative workbooks; fix only confirmed gaps.
- [ ] Test student account creation, linking/unlinking, activation/archive, dashboard class details and own-seat mini-map, including missing links and inactive records.
- [ ] Specify message/announcement permissions, delivery, retention and EN/JA UI before beginning that feature.
- [ ] Decide whether additional teacher Dashboard metrics/activity filters solve a concrete user need.

## Scheduling and room reservations

- [ ] Run scheduling helper tests and reservation callable suites covering school operating hours, time-zone history lock, class periods, overlapping room/day intervals and 60-occurrence cap.
- [ ] Verify single and future-series edit/cancellation flows, notes, daily timeline and calendar navigation with active/cancelled reservations.
- [ ] Test class-update preview/apply confirmation, stale confirmation and safe archive against future reservations.
- [ ] Confirm behavior around daylight-saving transitions, school-local date boundaries and reservations starting near the current time.
- [ ] Decide whether recurring reservations need a custom date range independent of the class period; current implementation uses class start/end dates.
- [ ] Decide whether separate `reservationSeries` documents are needed; currently weekly occurrences are connected by `seriesId`, without a populated series collection.

## Localization and Planning Engine

- [ ] Localize remaining Firebase Authentication and service/browser validation messages in English and Japanese.
- [ ] Localize remaining Excel workbook labels and review Japanese terminology throughout primary workflows.
- [ ] Capture bilingual screenshots and test long translated labels on narrow screens.
- [ ] Add deterministic Planning Engine v1 tests for previous partner/desk/seat objectives, comparator priorities and candidate uniqueness.
- [ ] Test capacity, empty/incomplete history and other boundary cases before adding Planning Engine v2 constraints.
- [ ] Keep zones, support-seat preferences, pinned students and accessibility rules as proposed v2 scope pending explicit design decisions.

## Engineering and CI

- [ ] Document one repeatable command sequence for root lint/build, Functions lint and all relevant emulator/helper suites.
- [ ] Add GitHub Actions CI after deciding which tests can run safely and reliably without production credentials.
- [ ] Review remaining vendor bundle size and reduce unnecessary production console output.
- [ ] Check frontend/Functions Node and toolchain compatibility, and audit dependencies without automatic forced upgrades.
- [ ] Evaluate a Vue CLI → Vite migration separately; do not combine it with release-critical security changes.

## Production v1.0 readiness — no deployment authorized by this list

- [ ] Perform a focused pre-release review of `firestore.rules`, `firestore.indexes.json`, callable exports, Auth setup, school bootstrap and role-protected access.
- [ ] Review Firebase project/billing status, Blaze requirement, budget alerts, monitoring, rollback procedures and the `FIREBASE_BILLING_RUNBOOK.md` before any deliberate backend deployment.
- [ ] Define and test a **fresh production Firestore bootstrap** (including first System Admin and school configuration); do not migrate local emulator or legacy records by default.
- [ ] Record passing security, account, student seating, reservation and Planning Engine test results, then validate primary EN/JA workflows using production-safe test accounts after an authorized deployment.
- [ ] Synchronize `README.md`, `README.ja.md`, `CHANGELOG.md`, `AI_CONTEXT.md`, `START_NEW_CHAT.md` and relevant specialized documentation with verified release behavior.
- [ ] Check staged changes and deployment scope separately; never treat documentation commits or GitHub Pages hosting as evidence that Firebase Functions/rules/indexes are deployed.
