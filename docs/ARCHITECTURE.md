# Architecture

**Last verified against source:** 2026-11-30
**Source checkpoint:** `f42722e` (`main`; documentation-only commit following the `36c6dee` implementation review)

This describes committed source and rules, not a freshly tested or verified production deployment.

## Overview

Classroom Manager uses a Vue 3 frontend, Firebase Authentication, Cloud Firestore, callable Cloud Functions for privileged account, school-settings, student-access, class-update and reservation operations, a domain service layer, a framework-independent seating engine, and a client-side Excel export service.

```text
App.vue
├── auth/session/account state
├── available schools + active school
├── top-level navigation
├── selected class
└── pages
    ├── Dashboard
    ├── role-gated domain managers + Reservations
    ├── Class Workspace
    └── Admin
         │
         ├── client services ────── Firestore
         ├── callable Functions ─── Admin SDK / trusted domain writes
         ├── seating engine ─────── pure JS
         └── XLSX export ────────── client-side workbook generation
```

## Application session

`App.vue` owns application-level session/navigation state. Conceptually:

```js
session = {
  firebaseUser: null,
  profile: null,
  schools: [],
  activeSchool: null,
  membership: null,
  initialized: false
}
```

`currentPage` defaults to `dashboard`; `selectedClassId` is cleared when leaving class context or changing schools. Larger management pages use `defineAsyncComponent` to split initial loading. Navigation and page access are gated by the effective school role (or the global System Admin role).

## Authentication and account state

Firebase Authentication answers “who is signed in?”. Firestore profile/account state and memberships answer “what may this user access?”.

On auth-state change:

1. Load `users/{uid}`.
2. If `profile.active === false`, stop normal initialization and show the inactive-account view.
3. Determine System Admin status from `profile.systemRole`.
4. Resolve available schools/memberships.
5. Validate/fallback `activeSchool`.
6. Resolve the active membership for non-System-Admin users.
7. Render Dashboard/domain content, Admin content when authorized, or `NoSchoolPage` when appropriate.

Authentication and authorization are intentionally separate.

## Canonical identity

Firebase Authentication UID is the canonical identity:

```text
Firebase Auth uid
├── users/{uid}
└── schools/{schoolId}/members/{uid}
```

Legacy `users/{uid}.role` and profile school-list fields must not be used as authorization fallbacks.

## Multi-school context

School access for normal users is membership-driven.

```text
users/{uid}
├── activeSchool
├── systemRole
└── active

schools/{schoolId}/members/{uid}
├── userUid
├── role
└── active
```

Membership roles:

```text
school-admin
teacher
student
```

`SchoolSelector.vue` changes the active school. For a non-System-Admin user, the target school must have a corresponding active membership. Changing schools resets selected class state and returns to Dashboard.

System Admin has global school administration and can observe active schools independently of a school membership. Initial System Admin loading still contains limited legacy `profile.schools` compatibility; it is not an authorization model.

Membership document creation enforces `memberId == userUid`; update rules preserve the existing `userUid`. Clients must not infer privilege from the deprecated profile role or school-list fields.

## Dashboard

`DashboardPage.vue` is the default modern home page.

It displays role-aware active summary counts: administrators can see student, class, room and course counts; teachers see student, assigned-class and room counts; students use a dedicated class view rather than general management summaries. Teacher class queries are scoped to assigned classes.

Recent Activity now loads school-scoped, role-aware events through `getDashboardActivity` rather than remaining a placeholder. The Messages/announcements area is still a deliberate placeholder. Student dashboards use trusted `getStudentClassInfo` and `getStudentOwnSeating` callables for their own class details and seating mini-map.

The former `ClassroomPage.vue`, `MyClassroom.vue`, `StudentDesk.vue`, and `classroomService.js` are no longer present in the source tree.

## Administrative authorization

### System Admin

A user is a System Admin when the profile is active and:

```text
users/{uid}.systemRole == "system-admin"
```

System Admin can access:

```text
Admin
├── Schools
├── Users
└── Activity Log
```

System Admin-only account operations include system-role changes and global user archive/reactivate.

### School Admin

A user is a School Admin for the active school when the user profile is active and the active membership is active with:

```text
role == "school-admin"
```

School Admin can access:

```text
Admin
├── Users (scoped)
└── Activity Log (school scope)
```

School Admin cannot access global Schools administration or System Admin controls.

`getSchoolUsers` is the scoped backend discovery path. Do not grant broad direct `/users` reads to make School Admin UI work.

### Self-lockout protections

Current protections include:

- School Admin cannot change, deactivate, or remove their own membership.
- System Admin cannot change their own system role.
- System Admin cannot archive their own account.
- The final active System Admin cannot be demoted or archived.

UI checks improve UX, but trusted backend validation / Firestore rules are the security boundary.

## Privileged callable Functions

Representative callable exports in `functions/index.js` (grouped by responsibility):

```text
Account/Admin:
  createUser, getSchoolUsers, updateManagedUser
  setManagedUserActive, setSystemRole
Student and teacher access:
  createStudentAccount, setStudentActive, setStudentAccountActive
  linkStudentAccount, unlinkStudentAccount
  getStudentClassInfo, getStudentOwnSeating, getClassTeacherDirectory
Dashboard:
  getDashboardActivity
School settings:
  updateSchoolTimeZone, saveSchoolOperatingHours
Reservations:
  createRoomReservation, createWeeklyRoomReservations
  cancelRoomReservations, updateRoomReservations
Class lifecycle:
  updateClassWithReservations, archiveClassSafely
```

This list does not imply that all school-domain mutations have migrated away from client services. Callable authorization and Firestore Rules remain separate enforcement boundaries.

### `createUser`

Creates a Firebase Auth account, then reuses the UID for `users/{uid}` and optional `schools/{schoolId}/members/{uid}`. If the later Firestore work fails after Auth creation, the function attempts to delete the Auth user as rollback cleanup.

School Admin creation is restricted to an administered school; no-school/global creation requires System Admin.

### `getSchoolUsers`

Returns the user data needed by the School Admin interface for members of one authorized school without broad client reads of the global user collection.

### `updateManagedUser`

Allows only whitelisted profile fields:

```text
firstName
lastName
displayName
language
```

A School Admin must identify and administer the school and the target must be an active member of that school. A System Admin may call without a school ID.

### `setManagedUserActive`

System-Admin-only global account archive/reactivate operation. It prevents self-archive and archiving the final active System Admin.

### `setSystemRole`

System-Admin-only system-role change with self-change and last-active-System-Admin protection.

### Student and teacher access callables

Student accounts use trusted creation, activation, linking and unlinking operations. `getStudentClassInfo` and `getStudentOwnSeating` provide student-specific class/seating data without granting direct roster or seating-plan reads. `getClassTeacherDirectory` supplies a scoped teacher directory for class workflows.

### Scheduling and class lifecycle callables

School-wide operating-hours and time-zone settings use validated backend operations. Reservations and weekly series are created, edited or cancelled by authorized callables. `updateClassWithReservations` and `archiveClassSafely` coordinate changes to classes with existing future reservations; the client service exposes preview/apply flows before disruptive class updates.

## Audit architecture

Collections:

```text
schools/{schoolId}/auditLogs/{logId}
systemAuditLogs/{logId}
```

Durable rule: **audit destination is determined by the affected resource, not the actor**.

### User update/status distribution

For `user.updated`, `user.archived`, and `user.reactivated`, the function discovers all current membership documents for the target user.

```text
Target memberships: School A, B, C
├── School A / auditLogs / event
├── School B / auditLogs / event
├── School C / auditLogs / event
└── no system duplicate
```

If the target has zero memberships:

```text
systemAuditLogs / event
```

`user.created` is school-scoped when an initial school is assigned and system-scoped when no school is assigned.

### Activity Log read behavior

School Admin sees the selected authorized school's audit history.

System Admin Activity Log loads:

- selected school's audit history
- system audit history

and merges/sorts those results. It intentionally does not aggregate all schools in one request/view.

The audit system also covers teacher/student and class/seating workflows, plus school time-zone, operating-hours and reservation changes. Client-created school audit events still exist for authorized operations; audit documents cannot subsequently be modified or deleted by clients. Audit integrity and expanded lifecycle coverage still require review before production.

## Firestore rule boundary

Authorization is enforced in Firestore Rules for direct client access, and again in trusted callable Functions for privileged operations. Current rules distinguish active users, global System Admins, active school members, school administrators, teachers assigned to a class, main teachers, and students resolving their own account link.

Current security properties include:

- Active user and membership checks; cross-school access is not granted merely by signing in.
- `members/{uid}` creation requires its document ID and `userUid` to match; updates cannot alter that identity.
- School administrators manage school structure and membership subject to self-protection; teachers can read assigned classes and permitted domain resources rather than administering all school entities.
- A student's linked record and class/seating information are restricted; student-facing aggregated views use trusted callables.
- Existing class document updates/deletion and room reservation/series writes are denied to direct clients; reservation-day coordination documents are backend-only.
- School and system audit history cannot be updated or deleted from clients. System audit creation is backend-only; some school audit creation is allowed for validated clients.

**Remaining security review:** membership mutations still have client-side paths, school audit event creation is not fully backend-exclusive, and legacy `/artifacts/{appId}/students` and `/artifacts/{appId}/classrooms` rules retain broad active-user access. Do not treat the application as fully security-audited.

## Class context and Class Workspace

```text
Classes
→ Manage Class
→ selectedClassId
→ ClassWorkspace
```

`ClassWorkspace.vue` composes:

```text
ClassWorkspace
├── Overview
├── EnrollmentManager
└── SeatingPlanManager
```

Leaving the workspace or changing schools clears selected class state. Class creation and structural edits are school-administrator operations; teachers are restricted to their assigned classes. Class documents store assigned `teacherUids` and a `mainTeacherUid`; the main teacher has additional seating lifecycle permissions. Admin class-period updates use preview/confirmation and backend coordination when existing reservations would be affected.

## Service layer

Domain Firestore access is separated into services:

```text
adminUserService.js
auditLogService.js
buildingService.js
classTeacherDirectoryService.js
classService.js
courseService.js
enrollmentService.js
membershipService.js
roomReservationService.js
roomService.js
schoolService.js
schoolSettingsService.js
seatingPlanExportService.js
seatingPlanService.js
studentAccountService.js
studentClassService.js
studentService.js
userService.js
```

Typical responsibilities:

- validate required context
- build Firestore paths
- normalize input
- subscribe to snapshots
- persist/archive/reactivate data
- build client-side audit writes where currently authorized
- preserve stable IDs

Privileged cross-account operations that require Admin SDK authority belong in callable Functions rather than client services. Reservation services validate client inputs and subscribe to changes, but submit mutations through backend callables. The class service also coordinates changes through reservation-aware callables where needed.

## Room model and physical layout

Rooms own physical classroom configuration including building/floor/room identity, desk count, seats per desk, capacity, and teacher position.

Teacher position values:

```text
front-left
front-right
back-left
back-right
```

Older room data falls back to `front-left` in UI/service behavior. Scheduling availability is governed by school-wide operating hours rather than a separate independently editable room schedule.

## School scheduling, reservations and time zones

`schools/{schoolId}` owns `timeZone`, `operatingHours` and scheduling state. Operating hours are defined for the seven weekdays, each with zero or more non-overlapping local `HH:mm` intervals; an empty day is closed. `SchoolOperatingHoursEditor.vue` uses `schoolSettingsService.js` and the `saveSchoolOperatingHours` callable. The server checks that changed operating hours do not invalidate future active reservations.

A school time-zone change is blocked after reservation history has been recorded. Scheduling uses school-local dates/times, and the backend validates corresponding timestamps, class/room eligibility, opening hours and conflicts. The former room availability approach must not be described as an independent active booking authority.

```text
schools/{schoolId}
├── timeZone / operatingHours / scheduling
├── classes/{classId}
│   ├── roomId
│   └── startDate / endDate
├── roomReservations/{reservationId}
├── reservationSeries/{seriesId}
└── roomReservationDays/{dayId}       # backend conflict coordination
```

School administrators and System Admins manage reservations from `RoomReservationManager.vue` through `roomReservationService.js`. The UI includes one-off and weekly recurrence creation, notes, a room/day timeline, date navigation, calendars and editing/cancellation of an occurrence or relevant future series occurrences. The room is derived from the selected class rather than independently chosen for the booking.

Weekly reservation dates derive from the class period and selected weekdays, with a 60-occurrence limit. The series is validated before being written; backend transactions coordinate room/day conflicts to avoid double booking. The class update and archive callables protect or explicitly reconcile future active reservations. Historical reservations and audits are preserved rather than silently deleted.

**Not confirmed implemented:** choosing an independent custom start/end date range for a weekly series apart from the class period. Do not infer this feature from existing recurrence support.

## Seating-plan and Planning Engine boundary

A seating plan stores physical assignments such as:

```js
{
  studentId,
  deskNumber,
  seatNumber
}
```

`src/engine/seating/` is framework-independent JavaScript. It does not read Firestore, depend on Vue, translate text, or export files.

Current historical objectives are lexicographic:

1. avoid previous partners
2. avoid previous desks
3. avoid previous exact seats

The engine recommends; the teacher selects/adjusts the final plan.

## Excel export boundary

`seatingPlanExportService.js` receives saved plan/class/room/student data and creates a printable `.xlsx` workbook (loaded on demand rather than at initial application startup). It reflects current classroom geometry (whiteboard, teacher position, desk groups, student assignments) without mixing export formatting into Firestore or the recommendation engine.

## Internationalization

Vue I18n lives under `src/i18n/`. New user-visible UI strings must be represented in aligned `en.json` and `ja.json` keys. Services/engine should return structured/domain errors rather than importing i18n.

Current Admin/Dashboard UI, including user refresh and audit fields, has EN/JA coverage. Some Firebase/service/browser validation messages and Excel labels remain localization work.

## Local Firebase emulator workflow

Development mode connects the Vue app to:

```text
Authentication Emulator :9099
Firestore Emulator      :8080
Functions Emulator      :5001
Emulator UI             :4000
```

Preserve the existing dataset by default:

```bash
cd ~/Projects/ClassRoom
firebase emulators:start \
  --only functions,auth,firestore \
  --import=./emulator-data \
  --export-on-exit=./emulator-data
```

`emulator-data/` and `emulator-data.zip` are local ignored artifacts. These local datasets should not be deleted, reset or migrated without explicit intent.

`tests/firestore/`, `tests/functions/` and `functions/test/` contain authorization, student-seating, operating-hours and reservation regression tests. Their presence does not establish a fresh passing run; lint, build and relevant emulator tests must still be executed before a release.

## Production and deployment boundary

Development remains emulator-first. Vue CLI builds the frontend; GitHub Pages is configured for static hosting, while privileged operations depend on Firebase Cloud Functions. Firebase production rules, composite indexes, callable deployment set and Blaze billing should be reviewed using `FIREBASE_BILLING_RUNBOOK.md` before intentional deployment.

The first production launch is planned to use a **fresh production Firestore dataset**, not a migration of historical emulator or legacy data. This is a deployment strategy, not evidence that production has already been provisioned, deployed or tested.

## Future architecture

Near-term direction (distinguish remaining work from completed foundations):

```text
Security
├── review client-side privileged membership mutation paths
├── harden school audit integrity and remaining entity coverage
├── review legacy artifact collection permissions
└── add more automated authorization/audit regression coverage

Teachers / Students
├── assess dedicated teacher directory and management UX
├── retain existing class assignments and main teacher semantics
└── expand class/export workflows only when needed

Scheduling
└── evaluate custom recurrence date-range requirements

Engineering
├── broader test automation + CI
├── bundle-performance and lazy-loading follow-up
└── evaluate Vue CLI → Vite migration separately
```
