# 📚 Classroom Manager

**English** | [日本語](README.ja.md)

**Documentation review:** 2026-12-06 · **Source checkpoint:** `8446048` (`main`)

Classroom Manager is a Vue 3 and Firebase web application for managing school data and creating explainable, teacher-controlled classroom seating plans.

The project is designed around explicit school and class context, real-time Firestore data, bilingual English/Japanese support, explainable seating recommendations, and practical classroom workflows.

It is being developed as both a functional school-management application and a portfolio project focused on maintainable frontend architecture, domain modeling, Firebase integration, internationalization, and explainable planning logic.

---

## 🌐 Live Demo

**Frontend URL:** [ClassRoom on GitHub Pages](https://itmanco.github.io/ClassRoom/)

The repository configures GitHub Pages publication through `gh-pages`. The presence of a frontend URL does **not** independently establish that all Firebase callable Functions are deployed, that a production dataset is initialized, or that production workflows have been verified. A full demo requires a separately reviewed backend and suitable test accounts.

---

## 🚀 Current Status

The committed source contains the core school-management, administration, class-planning and scheduling workflows described below. Implemented code and existing test files are **not** evidence of a recent full regression pass or an approved production release.

```text
Authenticated User
  ↓
Dashboard / Active School
  ↓
School domain management
  ↓
Class Workspace
  ↓
Enrollment + Seating Plans
  ↓
Recommendation / Manual Adjustment
  ↓
Classroom Preview
  ↓
Print-ready Excel Export
```

The application currently includes:

- Firebase Authentication with persistent sessions
- Firestore-backed user profiles with active/inactive account state
- Firebase Authentication UID as the canonical user identifier
- Global `system-admin` authorization via `users/{uid}.systemRole`
- School authorization via `schools/{schoolId}/members/{uid}`
- System Admin school/user administration
- School Admin scoped user and membership management
- User profile editing from Admin Users
- User archive/reactivate with inactive-account access blocking
- Protection against self-archive/self-role removal and archiving the last active System Admin
- Administrative Activity Log with system/school scope filters and expandable change details
- Resource-scoped user audit distribution across every affected school membership, with system fallback only for users with no memberships
- Callable Cloud Functions for privileged account/user administration
- Local Firebase Authentication / Firestore / Functions emulator workflow with reusable imported emulator data
- Multi-school context and active-school selection
- Dedicated no-school state
- Role-aware Dashboard summaries and scoped recent activity, including student own-class and own-seat views
- Student, course, building, room, and class management; Class Workspace enrollments and seating plans
- Class teacher assignments (`teacherUids`) and main-teacher designation (`mainTeacherUid`)
- Dedicated student login-account linking and lifecycle through authorized callable Functions
- School operating hours, school-local time zones and room reservations
- Individual and weekly reservations, calendars/timeline, editing, cancellation and notes
- Transactional room/day overlap protection and reservation-aware class period/archive operations
- Manual seating and prioritized history-aware seating recommendations (sampled, not globally optimal)
- Classroom visualization, room geometry, teacher position and print-ready Excel export
- English/Japanese interface, responsive navigation and a documented future multilingual strategy
- GitHub Pages **frontend** deployment tooling; Firebase backend deployment is separate

Foundational membership ID/`userUid` invariants and membership/role-aware school-domain rules are implemented. **Remaining pre-release work** includes reviewing privileged client-side membership mutations, client-created audit integrity, legacy `/artifacts/` rules, broader regression coverage, CI and an explicit production release review. A dedicated comprehensive teacher-management module remains a product decision, not a prerequisite for basic teacher class assignments.

---

## 🎯 Product Philosophy

The application follows several core principles.

### School context is explicit

School-owned data is always accessed through a `schoolId`.

This prevents data belonging to different schools from being accidentally mixed.

### Class workflows belong to a class

Enrollments and seating plans are class-owned operations and are grouped inside the Class Workspace.

### Archive instead of destructive deletion

Records that may be referenced historically should normally be archived rather than permanently deleted.

### Recommend, don't decide

The seating engine proposes arrangements and explains trade-offs.

The teacher remains responsible for the final seating decision.

### Keep domain logic separate from presentation

Firestore access lives in service modules.

The seating engine is framework-independent and does not depend on Vue.

### Internationalization is part of the architecture

User-facing application text should use Vue I18n rather than being hard-coded into components.

### Physical layout and seating assignments are different concerns

A saved seating plan determines **who sits where**.

The current room configuration determines **how the physical classroom is rendered**.

This distinction is particularly important for previews and Excel exports.

---

## 🧭 Main Application Workflow

```text
Authenticated User
└── Active School
    ├── Students
    ├── Courses
    ├── Buildings
    ├── Rooms
    ├── Room Reservations / Calendar
    └── Classes
        └── Class Workspace
            ├── Overview
            ├── Students / Enrollments
            └── Seating Plans
                ├── Manual assignment
                ├── Sequential assignment
                ├── Recommendation engine
                ├── Classroom preview
                └── Excel export
```

---

# ✨ Features

## Authentication and User Profile

The application uses Firebase Authentication and Firestore-backed user profiles.

Current functionality includes:

- Firebase email/password authentication
- Auth-state restoration when the application starts
- User profile loading from Firestore
- Profile editing
- Admin-managed profile editing for approved fields
- Global account archive/reactivate state
- Inactive-account access blocking
- Sign out
- School membership information
- Active-school preference
- Dedicated handling for authenticated users without an assigned school

Changing a Firebase password does not automatically invalidate an already authenticated client session; normal Firebase Authentication session behavior applies.

---

## Multi-school Context and Authorization

Firebase Authentication UID is the canonical user identifier. System-wide privilege and school-specific access are intentionally separated.

```text
Firebase Authentication uid
├── users/{uid}
│   ├── systemRole: system-admin | null
│   └── active: true | false
└── schools/{schoolId}/members/{uid}
    ├── userUid: uid
    ├── role: school-admin | teacher | student
    └── active: true | false
```

The application resolves available schools from active membership documents and stores an `activeSchool` preference.

Changing schools resets school/class-specific UI state so that data from different schools is not mixed.

System Admin has global administration. An active `school-admin` membership grants Admin access only for that school. School Admin can create users for the active school and manage other users' memberships there.

School Admin user discovery is performed through a scoped callable backend rather than broad direct client reads of other `/users/{uid}` profiles. Global account archive/reactivate is System-Admin-only; inactive accounts are blocked from normal application access. Critical protections prevent self-archive/self-role removal and protect the final active System Admin.

Legacy `users.schools[]` / `users.role` fields may remain in historical data, but membership documents are the authorization source of truth for school access and legacy role fields are not authorization fallbacks.

---

## Students

Student Management currently supports:

- Create students
- Edit students
- Search student records
- Archive students
- Real-time Firestore updates
- Stable student IDs
- School-scoped storage

Student IDs remain stable so historical seating plans can continue to reference the same student records.

---

## Courses

Course Management supports:

- Create courses
- Edit courses
- Archive courses
- Stable course codes
- School-scoped storage

Courses provide the academic context used by classes.

---

## Buildings and Rooms

Buildings represent the school's physical facilities.

Rooms define the physical classroom layout.

Room data includes:

- Room code
- Room name
- Building
- Floor
- Room number
- Desk count
- Seats per desk
- Desks per row
- Calculated capacity
- Teacher position
- Active/archive state

Supported teacher positions are:

```text
front-left
front-right
back-left
back-right
```

Room Management also includes a classroom-layout preview so the physical configuration can be checked before it is used by seating plans or exports.

The `desksPerRow` setting is important because the same number of desks can represent different physical classroom arrangements.

For example:

```text
9 desks
2 seats per desk
3 desks per row
Capacity: 18
```

---

## Classes

A class connects academic and physical school context.

Current class information includes:

- Course and room
- Academic year and semester
- Class period (start and end dates)
- Assigned teacher UIDs (`teacherUids`) and designated main teacher (`mainTeacherUid`)
- Active/archive state

The **Manage Class** action opens the Class Workspace. Teacher assignments use school membership identities rather than a separate `teacherIds` collection. Safe class-period updates and archiving must account for existing future reservations.

---

## Class Workspace

The Class Workspace groups class-owned workflows into a single context.

```text
Class Workspace
├── Overview
├── Students
│   └── EnrollmentManager
└── Seating Plans
    └── SeatingPlanManager
```

This keeps enrollment and seating operations associated with the class they belong to.

Enrollment and seating-plan managers support an optional `classId`, allowing them to operate as embedded class workflows.

---

# 🗓️ School Scheduling and Room Reservations

ClassRoom stores school-local operating hours and a school time zone, which remains protected against changes after reservation history is present. The current reservation workflow includes:

- School-wide weekday operating-hours configuration and validation.
- One-off and weekly reservations within a class's dates and a room's availability.
- Calendar navigation, daily room timeline, notes, edits and cancellation of single/future series occurrences.
- Callable backend checks for role access, school/class/room ownership, operating hours and conflicts.
- Transactional room/day coordination to reject overlapping reservation intervals.
- Reservation-aware class-period update preview/apply and safe class archiving.

Weekly occurrences share a `seriesId`; the inspected implementation does not create separate `reservationSeries` documents. Custom recurrence dates independent of the class period are not implemented. See `docs/ARCHITECTURE.md` and `docs/FIRESTORE_SCHEMA.md` for details.

---

# 🪑 Seating Plans

The seating-plan workflow currently supports:

- Manual seat assignment
- Sequential assignment
- Saved seating-plan history
- Editing
- Archiving
- Classroom-style visualization
- Physical desk grouping
- Configurable seats per desk
- Configurable desks per row
- Whiteboard/front-of-room representation
- Teacher position from room configuration
- Multiple generated recommendations
- Excel export of saved plans

A seating plan stores student assignments independently from the current physical room presentation.

This allows an existing seating plan to be printed again after certain room-layout settings have changed.

---

## Seating Recommendation Engine

The seating engine is framework-independent and evaluates historical seating plans when generating recommendations.

Current objective priority:

1. Avoid repeated desk partners
2. Avoid repeated desks
3. Avoid repeated exact seats
4. Use a random tie-break when higher-priority objectives are equal

The engine returns structured recommendation candidates rather than translated UI text.

Results can include:

- Candidate assignments
- Objective counts
- Constraint violations
- Quality information
- Search statistics

Translation and presentation remain responsibilities of the UI layer.

This keeps the planning engine independent of Vue and Vue I18n. The generator compares sampled unique candidates lexicographically; it is not an exhaustive optimizer or a guarantee of the globally best seating assignment. Dedicated engine regression tests and stronger input/history validation remain planned.

---

# 📄 Print-ready Excel Seating Plans

Saved seating plans can be exported as `.xlsx` files using **ExcelJS**.

The export is designed as a printable classroom document rather than a raw spreadsheet dump.

The generated workbook includes:

- Class code
- Class name
- Building
- Classroom code
- Current physical room layout
- Configurable desks per row
- Physical desk grouping
- Student names in assigned seats
- Teacher-desk position
- Whiteboard representation
- Seating-plan name
- Academic year
- Semester
- Printed date and time
- Desk-layout summary
- Room capacity
- Class-based timestamped filename

### Print configuration

The generated workbook uses:

- A4 paper size
- Landscape orientation
- Fit-to-page printing
- One-page width
- One-page height
- Explicit print area
- Horizontal page centering
- Vertical page centering
- Compact print margins

This functionality is implemented in `src/services/seatingPlanExportService.js` using ExcelJS. The Class Workspace passes the resolved main-teacher information to the export workflow; the intended workbook result still needs representative end-to-end verification. Some printed labels, including `Teacher` and `WHITEBOARD`, remain hardcoded in English and are not yet fully localized.

---

## Current Room Geometry vs. Saved Assignments

Excel export intentionally separates physical room configuration from student assignment data.

```text
Saved Seating Plan
        ↓
Determines who sits where

Current Room
        ↓
Determines how the classroom is drawn
```

The current room provides physical information such as:

- `deskCount`
- `seatsPerDesk`
- `desksPerRow`
- `teacherPosition`

The saved seating plan provides the student assignments.

As a result, changes such as:

```text
desksPerRow: 2 → 3
teacherPosition: front-left → back-right
```

can appear in newly generated Excel files without requiring the seating plan to be recreated.

Changes to the number of desks or seats per desk require additional care because old assignments may reference positions that no longer exist.

---

# 🌐 Internationalization

Classroom Manager currently supports:

- English (`en`)
- Japanese (`ja`)

Initial language behavior:

1. Use the previously saved application language when available.
2. Otherwise inspect the browser language.
3. Use Japanese when the browser language resolves to `ja`.
4. Use English for unsupported languages.

The user can change the language from within the application. The selection is stored in browser local storage, independently of the school's scheduling time zone. English is the fallback.

**English and Japanese are the only implemented languages.** Spanish and Italian are future expansion examples, not available options today. The roadmap proposes a shared locale registry, a data-driven selector and automated catalog consistency checks so new demo/release languages can be added without separate application forks. Localization of some errors, exports and regional formatting remains unfinished.

New user-facing text should use Vue I18n. See:

```text
docs/INTERNATIONALIZATION.md
```

---

# 🔥 Firestore Model

The primary Firestore structure is:

```text
users/{uid}
systemAuditLogs/{logId}

schools/{schoolId}
├── members/{uid}
├── auditLogs/{logId}
├── students/{studentId}
├── studentAccounts/{userUid}
├── buildings/{buildingId}
├── rooms/{roomId}
├── roomReservations/{reservationId}
├── roomReservationDays/{roomId}_{localDate}
├── courses/{courseId}
└── classes/{classId}
    ├── enrollments/{studentId}
    └── seatingPlans/{seatingPlanId}
```

School-owned data is scoped under the school document. Class enrollments and seating plans are class-scoped; room reservations are school-owned and refer to a class and room. Reservation-day documents are backend-managed conflict records, not public client-writable availability. Legacy `roomAvailability` and rules for `reservationSeries` exist, but the inspected backend does not persist standalone reservation series documents.

See:

```text
docs/FIRESTORE_SCHEMA.md
```

---

# 🏗️ Architecture

At a high level:

```text
App.vue
│
├── Firebase authentication/session
├── User profile
├── Available schools
├── Active school
├── Top-level navigation
└── Selected class
        │
        ▼
Vue pages / components
        │
        ├── Dashboard / Management pages
        ├── Admin Console
        ├── Class Workspace
        ├── Room preview
        └── Seating-plan UI
        │
        ├───────────────┐
        ▼               ▼
Service layer      Callable Functions
        │               │
        ├── Firestore    └── privileged Admin SDK operations
        └── XLSX export
                │
                └── ExcelJS
        │
        ▼
Firebase

SeatingPlanManager
        │
        ▼
Framework-independent Seating Engine
```

The application intentionally separates:

- Vue presentation
- Firestore persistence
- School/class domain workflows
- Seating recommendation logic
- Excel document generation

See:

```text
docs/ARCHITECTURE.md
```

---

# 🧰 Technology Stack

## Frontend

- Vue 3.2
- Vue CLI 5
- JavaScript
- CSS
- Vue I18n 11

## Backend / Services

- Firebase Authentication
- Cloud Firestore
- Callable Cloud Functions for Firebase (Node.js 22 runtime)
- Firebase Emulator Suite (Auth / Firestore / Functions)
- Firebase Admin SDK for privileged user, student, school-settings, scheduling and class operations

## Seating-plan Export

- `ExcelJS`

## Tooling and Deployment

- ESLint
- Babel
- npm
- Git
- GitHub
- GitHub Pages
- `gh-pages`

---

# 📁 Project Structure

```text
src/
├── App.vue
├── components/
│   ├── LanguageSelector.vue
│   ├── LoginModal.vue
│   ├── NavigationMenu.vue
│   ├── SchoolSelector.vue
│   └── UserProfileCard.vue
├── engine/seating/
│   ├── SeatingEngine.js
│   └── constraints/
│       ├── AvoidPreviousDesks.js
│       ├── AvoidPreviousPartners.js
│       ├── AvoidPreviousSeat.js
│       └── history.js
├── i18n/
│   ├── index.js
│   └── locales/
│       ├── en.json
│       └── ja.json
├── pages/
│   ├── AdminAuditLog.vue
│   ├── AdminPage.vue
│   ├── AdminSchoolManager.vue
│   ├── AdminUserManager.vue
│   ├── BuildingManager.vue
│   ├── ClassManager.vue
│   ├── ClassWorkspace.vue
│   ├── CourseManager.vue
│   ├── DashboardPage.vue
│   ├── EnrollmentManager.vue
│   ├── NoSchoolPage.vue
│   ├── ProfilePage.vue
│   ├── RoomManager.vue
│   ├── SeatingPlanManager.vue
│   ├── SettingsPage.vue
│   └── StudentManager.vue
└── services/
    ├── adminUserService.js
    ├── auditLogService.js
    ├── buildingService.js
    ├── classService.js
    ├── courseService.js
    ├── enrollmentService.js
    ├── membershipService.js
    ├── roomService.js
    ├── schoolService.js
    ├── seatingPlanExportService.js
    ├── seatingPlanService.js
    ├── studentService.js
    └── userService.js

functions/
└── index.js

scripts/
├── createTestSchool.js
└── exportSchoolStructure.js

docs/
├── AI_CONTEXT.md
├── ARCHITECTURE.md
├── AUDIT_ROADMAP.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── DECISIONS.md
├── DEVELOPER_PROFILE.md
├── DOCUMENTATION_INDEX.md
├── FIREBASE_BILLING_RUNBOOK.md
├── FIRESTORE_SCHEMA.md
├── INTERNATIONALIZATION.md
├── PLANNING_ENGINE.md
├── PLANNING_ENGINE_ROADMAP.md
├── PROJECT_CONTEXT.md
├── ROADMAP.md
├── SEATING_ENGINE.md
├── START_NEW_CHAT.md
└── TODO.md
```

The legacy Classroom/Home components and `classroomService.js` have been removed. `DashboardPage.vue` is the current default home page.

---

# 💻 Local Development

## Requirements

You need:

- Node.js
- npm
- A Firebase project
- Firebase web configuration
- Optional Firebase Admin service-account credentials for local administrative scripts

Clone the repository and install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run serve
```

For privileged account, scheduling and security work, use the Auth (`:9099`), Firestore (`:8080`) and Functions (`:5001`) emulators. **Only if `./emulator-data` already exists**, run this persisted-data workflow in another terminal:

```bash
firebase emulators:start \
  --only functions,auth,firestore \
  --import=./emulator-data \
  --export-on-exit=./emulator-data
```

If the directory does not exist, decide whether to create a new local dataset or isolated disposable test fixtures first. Do not overwrite your persisted emulator data. Inspect the current Firebase initialization code to confirm that the frontend really targets emulators; configured emulator ports alone do not guarantee that connection.

```bash
npm run test:rules    # Six Firestore rules suites; not all callable tests
npm run build         # Local dist/ output; does not deploy
```

The root `npm run lint` (`vue-cli-service lint`) may autofix files. For a non-fixing check, use the installed ESLint CLI without `--fix`; review `git status -sb` after any lint command. Callable and scheduling tests require their documented emulator setup; see `docs/CONTRIBUTING.md`.

---

# 🔐 Firebase Configuration and Secrets

Frontend Firebase configuration is initialized by:

```text
src/firebase-init.js
```

Administrative scripts use a local service-account file:

```text
serviceAccountKey.json
```

This file must **never be committed**.

The repository `.gitignore` also excludes generated/local administrative data including:

```text
serviceAccountKey.json
school-structure.json
emulator-data/
emulator-data.zip
```

Before committing administrative scripts, verify that credentials are referenced from ignored local files and are not embedded directly in source code.

A useful check before committing is:

```bash
git status
```

and, when necessary:

```bash
git check-ignore -v serviceAccountKey.json school-structure.json emulator-data/ emulator-data.zip
```

---

# 🛠️ Administrative Scripts

## School Structure Export

Run:

```bash
node scripts/exportSchoolStructure.js
```

This utility exports school/user structure for local inspection and documentation.

The generated:

```text
school-structure.json
```

is intentionally ignored by Git.

---

## Test School

Run:

```bash
node scripts/createTestSchool.js
```

This is a development utility used for multi-school testing.

IDs and the intended Firebase environment should always be reviewed before running administrative scripts.

---

# 🚀 Deployment and Release Readiness

The root `npm run deploy` builds and publishes the **frontend** to GitHub Pages via `gh-pages`. It does **not** deploy Firebase Functions, Firestore rules or indexes. Those backend resources use separate Firebase CLI deployment targets and require independent authorization and verification.

**Do not run deployment commands as part of routine documentation updates.** Before an approved release, review Firebase project selection, required callable Functions, authorization rules, indexes, emulator regressions, security debt, monitoring and billing. The first production Firestore dataset is intended to start clean—not by importing emulator/legacy data and not by resetting an existing live database.

Release smoke tests should cover authorized/unauthorized roles and schools, accounts and student links, Dashboard, class teacher assignments, scheduling/room conflicts, seating plans, Excel export, audit events, and EN/JA presentation. GitHub commits and a reachable frontend URL do not prove a complete tested Firebase production deployment.

See `docs/FIREBASE_BILLING_RUNBOOK.md` and `docs/CONTRIBUTING.md` before any release.

---

# ⚠️ Current Technical Debt

The legacy Classroom/Home implementation has been removed, and the Dashboard is the default page. Canonical membership document ID/`userUid` checks and membership/role-aware school-domain Firestore access are **implemented foundations**, not remaining unchecked tasks.

Known work remaining before declaring production readiness includes:

- Inventorying and hardening remaining privileged client-side membership writes.
- Reviewing legacy `/artifacts/` access and integrity of client-created school audit records.
- Extending automated rules, callable, scheduling, student and seating-engine regression coverage; adding CI.
- Completing representative UI/export verification, security review, logging/error handling and Firebase release checks.
- Localizing remaining Authentication/service/browser errors, Excel labels and regional formats.
- Reviewing the existing Vue CLI bundle and any future modernization separately from feature work.

See `docs/TODO.md`, `docs/AUDIT_ROADMAP.md` and `docs/ROADMAP.md` for tracked scope and decisions.

---

# 🗺️ Roadmap

## Current checkpoint — security verification and release readiness

Class teacher assignments, student access foundations, membership-aware domain rules, school operating hours and reservations are implemented in committed source. The immediate priority is to complete the remaining privileged write/audit reviews, run and record critical regressions, and establish CI and a reviewed production release process.

---

## Teacher Management

Assigned teachers and a designated main teacher already use school membership UIDs in each class document:

```js
{
  teacherUids: ["firebase_teacher_uid"],
  mainTeacherUid: "firebase_teacher_uid"
}
```

Class assignment UI, a scoped teacher directory callable and teacher-aware Class Workspace/Dashboard behavior are present. The main-teacher information is wired into the seating export call; the workbook output still warrants end-to-end verification. A separate comprehensive teacher profile/directory/management domain and additional teacher UX remain **future product decisions**, not implemented requirements.

---

## Future Planning Features

The seating engine is intentionally designed so additional constraints can be introduced later.

Possible future objectives include:

- Student placement preferences
- Front/back seating requirements
- Accessibility requirements
- Additional history-aware constraints
- Teacher-defined seating rules
- More detailed recommendation explanations
- Additional recommendation comparison tools

---

# 📖 Documentation

The repository contains a larger documentation pack under `/docs`.

Start with:

```text
docs/DOCUMENTATION_INDEX.md
```

Important documents include:

- `ARCHITECTURE.md`
- `FIRESTORE_SCHEMA.md`
- `DECISIONS.md`
- `SEATING_ENGINE.md` / `PLANNING_ENGINE.md` / `PLANNING_ENGINE_ROADMAP.md`
- `INTERNATIONALIZATION.md`
- `FIREBASE_BILLING_RUNBOOK.md`
- `AUDIT_ROADMAP.md`
- `CONTRIBUTING.md` / `DEVELOPER_PROFILE.md`
- `ROADMAP.md` / `TODO.md` / `CHANGELOG.md`
- `PROJECT_CONTEXT.md` / `AI_CONTEXT.md` / `START_NEW_CHAT.md`

The README is intended as the public project overview.

The `/docs` directory contains the deeper technical and architectural documentation.

---

# 👤 Author

Developed as a portfolio and learning project focused on practical application architecture and real school-domain workflows.

Key areas demonstrated by the project include:

- Vue application architecture
- Firebase Authentication
- Cloud Firestore modeling
- Multi-school context
- Domain-oriented service design
- Internationalization
- Explainable recommendation algorithms
- Historical seating constraints
- Excel document generation
- Print-layout configuration
- Responsive UI design
- Incremental migration of legacy application architecture

Classroom Manager continues to evolve toward a practical school/class management and classroom-planning application.

## Admin identity, account lifecycle, audit scope, and local Firebase development

Firebase Authentication UID is the canonical identity used by `users/{uid}` and `schools/{schoolId}/members/{uid}`. System-wide privilege is stored as `users/{uid}.systemRole`; school-specific access is stored in the membership document. Legacy profile role fields are not authorization fallbacks.

Privileged account operations are implemented with callable Cloud Functions: `createUser`, `getSchoolUsers`, `updateManagedUser`, `setManagedUserActive`, and `setSystemRole`. Archived users have `users/{uid}.active === false`; the application blocks normal authenticated access for those accounts.

Audit scope is based on the affected resource, not the actor. For `user.updated`, `user.archived`, and `user.reactivated`, a target user with memberships receives one school audit event in every affected school and no duplicate system event. A target with zero memberships receives one `systemAuditLogs` event.

For development, Authentication, Firestore, and Functions run together in the Firebase Emulator Suite using the persisted `./emulator-data` import/export workflow so privileged changes do not modify production data. Production Cloud Functions deployment requires Blaze; see `docs/FIREBASE_BILLING_RUNBOOK.md` before enabling billing.
