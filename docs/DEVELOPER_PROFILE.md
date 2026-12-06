# Developer Profile

**Last reviewed against source:** 2026-12-06

**Source checkpoint:** `a9eefce` (`main`; current product, architecture, schema, roadmap, planning, internationalization and contribution documentation)

This profile describes **engineering capabilities demonstrated by the committed ClassRoom codebase**. It is not a personal resume, proof of individual authorship of every change, a record of freshly passing tests, or confirmation that the complete backend has been deployed to production.

## Project role

ClassRoom (Classroom Manager) is a Vue 3 and Firebase school-management and classroom-planning portfolio/learning project. It combines multi-school data ownership, role-aware workflows, trusted backend operations, scheduling and room reservations, and explainable seating-plan recommendations. Teachers retain control over final seating decisions.

The project demonstrates the design and evolution of a practical full-stack application rather than a claim of complete commercial or production readiness.

## Skills demonstrated by the project

### Frontend application and user experience

- Vue 3 component architecture and JavaScript service-layer organization.
- Role-aware navigation, Dashboard views, selected-school/class context, and Class Workspace workflows.
- School, student, course, building, room, class, enrollment and seating-plan management interfaces.
- Responsive layouts and English/Japanese localization with Vue I18n, browser-language detection, saved preference and English fallback.
- Client-side Excel seating-plan generation, physical room layout and printable worksheet formatting.

### Firebase, identity and application security

- Firebase Authentication, Cloud Firestore document modeling, real-time data access and Firebase callable Cloud Functions using the Admin SDK.
- Canonical Auth UID identity: global `users/{uid}` profiles and school-scoped `schools/{schoolId}/members/{uid}` membership roles.
- Distinct `system-admin`, `school-admin`, `teacher` and `student` authorization paths, including class-teacher assignments and main-teacher rights.
- Privileged account creation and lifecycle operations, student account linking/archiving, and protections against administrator self-lockout.
- Firestore security rules and authorization/callable regression **test files**, with emulator-first workflows for privileged changes.
- Resource-scoped audit events, separating school audit logs from system-wide audit logs.

### Domain logic, algorithms and scheduling

- Framework-independent JavaScript seating engine with historical partner/desk/seat constraints and prioritized, explainable candidate recommendations.
- Teacher-controlled candidate selection, manual changes and explicit saving rather than automatic assignment decisions.
- School-local operating hours and time zones, validated room reservations, and day-level transactional conflict coordination.
- Individual and weekly reservation creation, calendar/timeline presentation, editing and cancellation, and reservation-aware class-period updates/archiving.
- Separation of presentation, domain services, Firestore persistence, privileged backend operations, algorithms and export formatting.

### Engineering process and documentation

- Git/GitHub workflow, focused commits, code/diff review and maintained technical documentation.
- Recorded architecture decisions, a roadmap, actionable TODOs and operational guidance for Firebase billing and deployment.
- Frontend GitHub Pages publication configuration distinct from Firebase backend deployment.
- Incremental, reviewable modernization and security hardening rather than relying on hidden UI elements for access control.

## Engineering themes

The project intentionally emphasizes:

- **Explicit ownership:** keep school and class context separate; preserve stable identifiers and referenced history.
- **Authorization at the correct boundary:** use Firestore rules and trusted backend checks, not UI visibility alone.
- **Explainable assistance:** the Planning Engine recommends; the teacher decides.
- **Safe change management:** review impact, use development emulators, select relevant tests and inspect diffs before committing.
- **Modular design:** keep seating algorithms, backend rules, localization and Excel export concerns separated.
- **Internationalization by design:** currently implement EN/JA; document a single-codebase path for possible Spanish, Italian and other future locales.
- **Evidence-based claims:** distinguish implementation, automated test existence, executed test results and verified deployment.

## Portfolio narrative

ClassRoom began as a simpler classroom/seating application and developed into a structured school-management system with a Dashboard and Class Workspace. The repository documents the evolution toward canonical membership-based authorization, role-scoped school and class access, privileged user/student operations, audited changes, a historical seating recommendation engine, and school-wide scheduling with transactional reservation conflict protection.

The engineering challenge is not only presenting management screens: it is coordinating school ownership, authorization, identity lifecycle, scheduling history, teacher control and explainable recommendations across frontend, backend and Firestore boundaries.

## Current scope and honest limitations

The following are **implemented foundations in committed source**, not claims that every path has passed fresh end-to-end verification:

- EN/JA UI translation catalogs; Spanish/Italian are future expansion options, **not** supported languages today.
- Assigned-teacher and student-account access flows; a dedicated comprehensive teacher-management domain/screen remains a product decision.
- Role-aware Dashboard and student own-class/own-seat views; messaging/announcements remain unimplemented.
- Scheduling and reservation lifecycle workflows; further edge-case and regression verification remains necessary.
- Authorization, scheduling and student-seating regression test files; their presence is **not** evidence of a recent passing full-suite run.

Important remaining work includes reviewing privileged client-side membership writes, legacy `/artifacts/` Firestore permissions, client-created audit integrity, broader automated and Planning Engine tests, CI, localized error/export behavior, and full production release checks. The first production dataset is intended to start clean rather than importing historical emulator/legacy records; this does not authorize deleting existing data.

The repository's GitHub Pages frontend deployment configuration and code commits do not independently verify production readiness or deployment of all Firebase Functions. No production security audit, live service review or fresh full test run was performed for this document.

## Portfolio presentation guidance

When describing ClassRoom in a resume, interview or project demonstration, show specific source files, architecture decisions and verified behavior rather than claiming that every feature is independently authored, globally optimized, fully secure or already production deployed. Distinguish planned improvements from completed implementations and explain technical trade-offs and the next validation steps.

Related evidence: `PROJECT_CONTEXT.md`, `ARCHITECTURE.md`, `FIRESTORE_SCHEMA.md`, `PLANNING_ENGINE.md`, `SEATING_ENGINE.md`, `INTERNATIONALIZATION.md`, `CONTRIBUTING.md`, `ROADMAP.md`, `TODO.md` and `DECISIONS.md`.
