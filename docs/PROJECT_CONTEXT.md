# Project Context

**Last verified against source:** 2026-11-30
**Source checkpoint:** `36c6dee` (`main`)

This describes the committed implementation, not a verified production deployment.

## Product

Classroom Manager is a Vue 3 + Firebase school-management and classroom-planning application. It combines structured school/class data management, bilingual administration, and explainable seating-plan generation while keeping final classroom decisions with the teacher.

## Current hierarchy

```text
Authenticated User
├── User profile / account state
├── Available Schools
└── Active School
    ├── Dashboard
    ├── Students
    ├── Courses
    ├── Buildings
    ├── Rooms
    ├── Room Reservations
    ├── Classes
    │   └── Selected Class Workspace
    │       ├── Overview
    │       ├── Students / Enrollments
    │       └── Seating Plans
    ├── Settings
    └── Admin (authorized users only)
        ├── Schools (System Admin)
        ├── Users (System Admin / School Admin)
        └── Activity Log (scope depends on role)
```

## Current application state

Implemented:

- Firebase Authentication and Firestore user profiles
- Canonical Firebase Auth UID identity
- Active/inactive user accounts; inactive accounts are blocked from normal application access
- Membership-driven school access
- `system-admin` global authorization
- `school-admin`, `teacher`, and `student` school roles
- Multi-school school selector and no-school state
- Dashboard as the default page
- Role-aware student/class/room/course summary cards and recent activity
- Student, course, building, room, class, enrollment, and seating-plan management
- Class Workspace
- Explainable seating recommendation engine
- Classroom-style seating visualization and Excel export
- English/Japanese i18n and responsive navigation
- Admin Schools, Users, and Activity Log surfaces
- School Admin scoped user discovery through `getSchoolUsers`
- User creation, profile editing, archive/reactivate, and system-role management
- Last-active-System-Admin and administrator self-access protections
- School membership creation/role/status/removal management
- Resource-scoped user auditing and translated audit field labels
- Firebase Auth / Firestore / Functions emulator workflow with reusable imported data

- Membership document identity and immutability rules
- Membership- and role-aware school-domain access
- Class teacher assignments and main teacher designation
- Dedicated student accounts, linking and coordinated archive lifecycle
- Student dashboard class information and own seating visualization
- School operating hours, school time zone and room reservations
- Individual and weekly reservations, editing, cancellation, notes, calendars and daily timeline
- Safe class-period updates and class archiving with reservation protection
- Automated regression test files for authorization, scheduling and student seating

Remaining work and limitations:

- Review remaining privileged membership writes for server-side migration
- Review legacy artifact rules and remaining audit integrity boundaries
- Expand automated coverage and establish CI
- Friendly localization of remaining platform/service errors
- Localized Excel labels
- Messages/announcements workflow
- Custom weekly reservation date ranges (not confirmed as implemented)

## Navigation

The legacy Classroom/Home implementation is no longer part of the source tree. `DashboardPage.vue` is the default top-level page.

Current primary navigation:

```text
Dashboard
Students
Courses
Buildings
Rooms
Room Reservations
Classes
Settings
Admin (when authorized)
Profile (via profile card)
```

Enrollments and Seating Plans remain class-owned workflows accessed from Class Workspace. Navigation and page access depend on the effective role; the list above is not available in full to every user.

## Identity and authorization model

```text
Firebase Authentication uid
├── users/{uid}
│   ├── systemRole: system-admin | null
│   ├── active: true | false
│   └── activeSchool
└── schools/{schoolId}/members/{uid}
    ├── userUid: uid
    ├── role: school-admin | teacher | student
    └── active: true | false
```

`users/{uid}.role` and legacy school-list fields are not authorization fallbacks. School access is derived from membership documents. System Admin privilege is derived from `users/{uid}.systemRole`.

## Admin authorization

System Admin:

- Global school administration
- Global user administration
- System-role changes
- Global account archive/reactivate
- Selected-school + System Activity Log visibility

School Admin:

- Admin access only while the active membership is `school-admin` and active
- Create users only for a school they administer
- Load users through the scoped `getSchoolUsers` callable
- Manage other users' memberships in that school
- Cannot change, deactivate, or remove their own membership
- Cannot access global Schools administration or System Admin controls

The privileged backend additionally prevents a System Admin from changing their own system role and prevents archiving the final active System Admin.

## Account lifecycle

`users/{uid}.active === false` means the account is archived/inactive. The application detects this during session initialization and shows the inactive-account screen rather than normal school content.

`setManagedUserActive` is System-Admin-only. Archiving and reactivation are audited.

## Audit model

Collections:

```text
schools/{schoolId}/auditLogs/{logId}
systemAuditLogs/{logId}
```

Core rule: **audit destination follows the affected resource, not the actor**.

For `user.updated`, `user.archived`, and `user.reactivated`:

- If the target user has memberships in A/B/C, create one audit record in each A/B/C school log and no system copy.
- If the target user has zero memberships, create exactly one system audit record.

`user.created` is school-scoped when an initial school is supplied and system-scoped when created without a school.

The System Admin Activity Log intentionally reads only the selected school's logs plus system logs; it does not aggregate every school's history into one view.

## Teacher and student access

Teachers are assigned to classes, with a designated main teacher. Class access and permitted student, enrollment and seating operations depend on role and class assignment. Teachers retain final control over seating recommendations.

Dedicated student login accounts can be created, linked, unlinked and activated or archived through trusted callable Functions. Student access is distinct from administrative student management. The student dashboard obtains class information and the student's own seating assignment through `getStudentClassInfo` and `getStudentOwnSeating`; it does not grant general access to class rosters or seating-plan documents.

## Dashboard state

The Dashboard presents role-aware summary cards and recent activity through `getDashboardActivity`. Students have a dedicated class and own-seat view, including a seating mini-map when an assignment is available. Messages remain a placeholder rather than an implemented messaging workflow.

## Scheduling and room reservations

School operating hours are the scheduling authority for all rooms. The seven weekday schedules contain zero or more non-overlapping local-time intervals; an empty day is closed. Legacy room availability is not an independent scheduling authority. The school time zone is protected against changes after reservation history exists.

School administrators and System Admins manage reservations through authorized callable Functions. Reservations belong to a school, class and room; weekly series use the class start and end dates and are limited to 60 occurrences. Creation validates the entire series before writing. Transactional day-level coordination protects against overlapping reservations. Operating-hours changes must not invalidate future active reservations.

The reservation UI provides individual and weekly creation, editing and cancellation, notes, calendars and a daily room timeline. Class-period updates and class archiving use `updateClassWithReservations` and `archiveClassSafely` to coordinate future reservations. Preserve historical reservations and audit records. Custom recurrence date ranges independent of the class period are not confirmed as implemented.

## Current security boundary

School-domain rules now enforce membership and role boundaries, including class-specific teacher access. Membership creation requires the document ID to equal `userUid`, and updates preserve that identity. Reservation and series writes, reservation-day coordination and class updates/deletion are protected from direct client writes. Student account operations use trusted backend authorization.

Audit records are immutable after creation; school audit creation and remaining client-side membership operations still warrant review. Legacy `/artifacts/` rules retain broad active-user access and should be reviewed before production. Do not describe the application as fully security-audited.

## Verification and release status

Regression test files exist for membership, school and role access, class access, room availability, reservation rules and callable lifecycle, class periods, operating hours, time zones, weekly recurrence and student own-seating access. Their presence does not establish a fresh passing test run. Production deployment and production behavior have not been verified in this review.

The initial production release is planned to use a fresh Firestore dataset rather than migrating emulator or legacy data by default. Review rules, indexes, callable Functions, billing and deployment procedures before release.

## Development workflow

Use the persisted local emulator data by default:

```bash
cd ~/Projects/ClassRoom
firebase emulators:start \
  --only functions,auth,firestore \
  --import=./emulator-data \
  --export-on-exit=./emulator-data
```

Do not start this project with an empty emulator unless that is intentional.

## Design philosophy

- Keep school and class ownership explicit.
- Prefer archive state over destructive deletion where history matters.
- Keep Firestore access in services; privileged cross-account operations belong on trusted backend boundaries.
- Keep the seating engine framework-independent.
- Keep UI strings in Vue I18n.
- Let teachers make final seating decisions.
- Make small, tested, reviewable changes and keep documentation synchronized with source code.
