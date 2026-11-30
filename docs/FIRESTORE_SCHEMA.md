# Firestore Schema

**Last verified against source:** 2026-11-30
**Source checkpoint:** `fc8019c` (`main`; documentation-only commits after the `36c6dee` implementation checkpoint)

This documents committed source and rules, not a fresh passing test suite or a verified production deployment.

## Overview

User identity/profile data is global under `users/{uid}`. School-owned domain data is stored below `schools/{schoolId}`. Global audit history is separated from school audit history.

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
├── roomAvailability/{roomId}                # legacy compatibility; backend writes only
├── roomReservations/{reservationId}
├── roomReservationDays/{roomId_localDate}    # backend conflict coordination
├── courses/{courseId}
└── classes/{classId}
    ├── enrollments/{studentId}
    └── seatingPlans/{seatingPlanId}

# reservationSeries/{seriesId}: reserved in rules, but no series
# documents are created by the current Functions implementation.
```

The schema favors stable IDs and archive flags so historical references remain understandable.

## Canonical identity

Firebase Authentication UID is canonical:

```text
Auth uid == users/{uid}.documentId == schools/{schoolId}/members/{uid}.documentId
```

Membership documents also carry `userUid`. The target invariant is:

```text
member document ID == userUid
```

This invariant is **enforced in current Firestore rules**: membership creation requires `request.resource.data.userUid == memberId`; updates preserve `resource.data.userUid` and ensure it matches `memberId`. Some privileged membership writes still occur directly from clients and remain a future hardening task.

## Users

Path:

```text
users/{uid}
```

Current/observed profile fields include:

```js
{
  email: "user@example.com",
  firstName: "Jaime",
  lastName: "Motta",
  displayName: "Jaime Motta",
  language: "en",              // en | ja
  activeSchool: "school_japan",
  systemRole: "system-admin",  // or null
  active: true,
  createdAt: Timestamp,
  updatedAt: Timestamp
}
```

Notes:

- `systemRole` is application-wide privilege; current privileged value is `system-admin`.
- `active` controls global account lifecycle. `active === false` blocks normal application access.
- `activeSchool` is current working-school preference/session state, not authorization by itself.
- School authorization comes from membership documents.
- Legacy profile fields such as `role` or `schools[]` may exist in historical data but must not be used as authorization fallbacks.

### Managed profile update whitelist

`updateManagedUser` currently allows Admin-managed changes only to:

```text
firstName
lastName
displayName
language
```

It does not accept `systemRole`, `active`, `email`, legacy `role`, or membership data.

## School memberships

Path:

```text
schools/{schoolId}/members/{uid}
```

Current shape:

```js
{
  userUid: "firebase-auth-uid",
  role: "school-admin", // school-admin | teacher | student
  active: true,
  createdAt: Timestamp,
  updatedAt: Timestamp
}
```

Memberships are the school-access source of truth.

Current membership lifecycle supports:

- create
- role change
- deactivate
- reactivate
- remove

School Admin self-role/status/removal changes are blocked. Membership ID and `userUid` consistency are now enforced by rules; the remaining improvement is to move additional privileged membership changes behind trusted backend validation where appropriate.

## Schools

Path:

```text
schools/{schoolId}
```

Current service shape includes fields such as:

```js
{
  name: "Japanese Language School",
  country: "Japan",
  city: "Sapporo",
  ownerUid: "",
  active: true,
  createdAt: Timestamp,
  updatedAt: Timestamp
}
```

School IDs are normalized/stable document IDs. Schools are archived/reactivated by changing `active` rather than changing IDs.

### School time zone and operating hours

Scheduling configuration is stored on the school document:

```js
{
  timeZone: "Asia/Tokyo", // IANA time zone
  operatingHours: {
    monday: [{ startTime: "09:00", endTime: "17:00" }],
    tuesday: [], // closed
    wednesday: [],
    thursday: [],
    friday: [],
    saturday: [],
    sunday: []
  },
  scheduling: { hasReservationHistory: true }
}
```

This example illustrates the shape, **not** required hours or an initial default dataset. The current validator expects all seven weekday keys; each day has up to 20 non-overlapping local `HH:mm` intervals. A closed day uses `[]`. The school time zone defaults to `Asia/Tokyo` in several existing code paths when unset, but is otherwise a configured IANA identifier. `scheduling.hasReservationHistory` becomes true when reservations are created and prevents later time-zone changes. School operating hours are authoritative for **every** room; changing them must preserve future active reservations.

The client cannot directly update `timeZone`, `operatingHours` or `scheduling`; authorized callables `updateSchoolTimeZone` and `saveSchoolOperatingHours` validate and audit changes.

## Students

Path:

```text
schools/{schoolId}/students/{studentId}
```

Student IDs are stable. Student lifecycle uses active/archive semantics (`isActive` in the current student model). Student create/update/archive/reactivate events are already represented in school audit logs.

Student records can include `userUid`, linking an academic student to a Firebase Auth user. This reverse link is coordinated with `studentAccounts/{userUid}` by trusted account callables. Student activation/archiving and associated account lifecycle are coordinated through backend operations.

Detailed student fields remain defined by `studentService.js` and the current UI; this document intentionally does not duplicate every presentation field.

### Student login account links

Path: `schools/{schoolId}/studentAccounts/{userUid}`

```js
{
  studentId: "student-document-id",
  createdAt: Timestamp,
  updatedAt: Timestamp
}
```

The document ID is the linked Firebase Auth UID. Its `studentId` points to `students/{studentId}`, whose `userUid` must reciprocally match. An active user profile, active `student` membership, active academic student and valid reciprocal link are checked for student-facing callable access. Students may directly read only their own mapping and own active academic record; they do not receive unrestricted roster or seating-plan reads. Creation, update, and deletion of link documents are backend-only.

## Buildings

Path:

```text
schools/{schoolId}/buildings/{buildingId}
```

Buildings describe school facilities and can be archived without breaking room references.

## Rooms

Path:

```text
schools/{schoolId}/rooms/{roomId}
```

Room configuration includes physical classroom properties used by preview, seating-plan visualization, and export. Important fields include desk count, seats per desk, capacity, building/floor/room information, active state, and:

```js
teacherPosition: "front-left"
```

Supported teacher positions:

```text
front-left
front-right
back-left
back-right
```

Older room documents without `teacherPosition` fall back to `front-left` in current application behavior. Room-specific legacy `roomAvailability/{roomId}` documents are readable to authorized administrators/teachers but not client-writable; the current scheduling authority is the school-level `operatingHours` configuration, not independent per-room schedules.

## Courses

Path:

```text
schools/{schoolId}/courses/{courseId}
```

Courses use stable identifiers/codes and archive state.

## Classes

Path:

```text
schools/{schoolId}/classes/{classId}
```

Classes are school-owned and act as the parent context for enrollments and seating plans. Scheduling and teacher assignment fields include:

```js
{
  roomId: "room-document-id",
  startDate: "2026-12-01", // YYYY-MM-DD, nullable/empty when unset
  endDate: "2027-03-31",   // YYYY-MM-DD, must pair with startDate
  teacherUids: ["teacher-auth-uid"],
  mainTeacherUid: "teacher-auth-uid", // member of teacherUids when set
  active: true
}
```

These are illustrative fields rather than a full class schema. A teacher's read access to a class is scoped to `teacherUids`; main teachers have additional seating-plan lifecycle permissions. Class creation is admin-controlled. Direct client modification/deletion of an existing class is disallowed; `updateClassWithReservations` previews/applies edits with reservation impact checks, and `archiveClassSafely` protects future reservations.

## Enrollments

Path:

```text
schools/{schoolId}/classes/{classId}/enrollments/{studentId}
```

Enrollment is class-owned. The stable student ID connects class participation to school student records. Administrators can write enrollments; assigned teachers can read those of their classes but cannot directly modify enrollment records.

## Seating plans

Path:

```text
schools/{schoolId}/classes/{classId}/seatingPlans/{seatingPlanId}
```

Assignments preserve physical position information such as:

```js
{
  studentId,
  deskNumber,
  seatNumber
}
```

Historical plans are used by the recommendation engine for previous-partner/desk/seat avoidance. Administrators and teachers assigned to the class can read/create plans. Assigned teachers can edit plans, but changing a plan's `active` state and deleting a plan additionally require main-teacher status (or administrator privileges). Students obtain only their own current seating through the `getStudentOwnSeating` callable.

## Room reservation data

### Individual and weekly occurrences

Path: `schools/{schoolId}/roomReservations/{reservationId}`

An individual occurrence is stored as a dated document. A representative creation shape is:

```js
{
  classId: "class-document-id",
  roomId: "room-document-id",
  localDate: "2026-12-02", // YYYY-MM-DD in school time zone
  localStartTime: "09:00",
  localEndTime: "10:00",
  timeZone: "Asia/Tokyo",
  startsAt: Timestamp, // actual backend writes Firestore Date/Timestamp values
  endsAt: Timestamp,
  status: "active", // changes to "cancelled" on cancellation
  seriesId: null,   // shared non-null string for weekly occurrences
  notes: "",
  createdByUid: "admin-auth-uid",
  createdAt: Timestamp
}
```

Individual and weekly reservations use the same occurrence collection. Weekly creation assigns a shared `seriesId` across occurrences. Generation uses class `startDate`/`endDate`, selected ISO weekdays (Monday=1 to Sunday=7), a current-date cutoff, and at most **60** occurrences. The current callable does not accept an independent custom recurrence date range. Updates/cancellations can target one reservation or future occurrences in its series. Cancelled occurrences are retained with lifecycle metadata, rather than being silently deleted.

**`reservationSeries/{seriesId}` distinction:** `firestore.rules` reserves this collection and denies direct writes, but the inspected `functions/index.js` does **not** create separate series documents. Series are currently represented by `seriesId` on the occurrence documents. Do not assume a populated series collection.

### Room/day conflict coordination

Path: `schools/{schoolId}/roomReservationDays/{roomId_localDate}`

```js
{
  roomId: "room-document-id",
  localDate: "2026-12-02",
  intervals: [{
    reservationId: "reservation-document-id",
    startsAtMillis: 1796187600000, // example timestamp values only
    endsAtMillis: 1796191200000
  }],
  updatedAt: Timestamp
}
```

This backend-only materialized coordination document is keyed as `${roomId}_${localDate}`. Callables read and update its intervals in Firestore transactions to reject overlap and coordinate edits, cancellation and class-period changes. Clients cannot read or write this collection. The interval timestamp numbers above illustrate types, not actual reservation dates.

### Reservation authority and checks

Only school administrators or System Admins can read `roomReservations` directly. Creation, editing and cancellation require backend callables; direct client writes are denied. Backend operations validate active school/class/room, class-to-room association, school-local time, class date range, operating hours and conflicting reservations. `scheduling.hasReservationHistory` locks subsequent time-zone changes. The operating-hours update callable checks all future active reservations before accepting new hours.

## Audit logs

### School audit

Path:

```text
schools/{schoolId}/auditLogs/{logId}
```

Typical shape:

```js
{
  action: "user.updated",
  entityType: "user",
  entityId: "uid",
  actorUid: "admin-uid",
  actorEmail: "admin@example.com",
  actorRole: "system-admin",
  schoolId: "school-a",
  changedFields: ["displayName"],
  details: {
    entityName: "Target User",
    email: "target@example.com",
    changes: {
      displayName: {
        before: "Old",
        after: "New"
      }
    }
  },
  createdAt: Timestamp
}
```

School audit history is immutable after creation (`update`/`delete` denied). Some school audit events are still created by authorized clients in the same Firestore batch as the domain change; user lifecycle/profile events are created by callable Functions with Admin SDK.

### System audit

Path:

```text
systemAuditLogs/{logId}
```

System audit records use the same general event shape, normally with `schoolId: null`. Client create/update/delete is denied; trusted Functions create these records.

### Audit destination rule

Audit destination follows the affected resource.

For `user.updated`, `user.archived`, and `user.reactivated`:

```text
memberships A/B/C → one event in A, B, C; no system duplicate
zero memberships  → one system event
```

For `user.created`:

```text
initial school → school event
no school      → system event
```

## Archive policy

Use archive/inactive state rather than destructive deletion for records that may be referenced historically.

Examples:

- users: `active`
- schools/classes/rooms/courses: `active`
- students: `isActive`
- memberships: `active` for access suspension; removal is also supported for membership lifecycle

## Current Firestore security status

Implemented/important rule behavior:

- active-user helper for privileged authorization
- System Admin from `users/{uid}.systemRole`
- School Admin from active school membership
- self profile updates limited to allowed profile fields
- activeSchool changes require valid membership unless System Admin
- System Admin system-role field update restriction
- School membership reads scoped to self/Admin
- School Admin self membership update/delete blocked
- System audit logs readable only by System Admin and not writable by clients
- School audit logs readable by authorized school Admins; creation also permits narrowly validated teacher student/seating-plan audit events; immutable after creation
- membership collection-group reads scoped to own membership or System Admin

Current role-aware security boundary (already implemented in `firestore.rules`):

- `students`: administrator/teacher reads; linked students only read their own active academic record. Updates by teachers or administrators are restricted to the profile fields listed in the current rule.
- `buildings`, `courses`: school administrators/System Admins only.
- `rooms`: administrators and teachers read; administrators write.
- `roomAvailability`: administrators and teachers read; client writes denied.
- `classes`: administrators read/create, assigned teachers read; existing class updates/deletes are backend-only.
- `enrollments`: administrators and assigned teachers read; administrators write.
- `seatingPlans`: administrators and assigned teachers read/create; main teacher required for teacher-driven active-state transitions and deletion.
- `studentAccounts`, `roomReservations`, `reservationSeries`, `roomReservationDays`: server-managed writes. Reservation-day coordination is not readable by clients.
- Membership creation requires matching document ID/`userUid`; updates cannot change the identity.

Remaining review targets:

- Some privileged membership mutations still use direct client writes.
- School administrators can directly create school audit events; rules also allow constrained teacher audit creations. Audit integrity should be reviewed end-to-end.
- Legacy `/artifacts/{appId}/students` and `/artifacts/{appId}/classrooms` collections retain broad active-user read/write rules.
- Existing test files do not by themselves establish newly passing emulator regression results or production readiness.

## Composite indexes

`firestore.indexes.json` declares four composite indexes:

| Scope | Collection group | Fields, in ascending order |
| --- | --- | --- |
| Collection | `roomReservations` | `roomId`, `status`, `endsAt` |
| Collection | `roomReservations` | `status`, `endsAt` |
| Collection | `roomReservations` | `classId`, `localDate` |
| Collection group | `members` | `active`, `userUid` |

These are source-declared indexes; their presence does not confirm that production indexes have been deployed or finished building.

## Local schema inspection

Use the Firebase Emulator Suite for development and security testing:

```bash
cd ~/Projects/ClassRoom
firebase emulators:start \
  --only functions,auth,firestore \
  --import=./emulator-data \
  --export-on-exit=./emulator-data
```

`emulator-data/`, `emulator-data.zip`, `school-structure.json`, and local credentials are development artifacts and are excluded from version control.

The first production deployment is planned to use a **fresh Firestore database**, without migrating emulator or legacy records by default. Review security rules, composite indexes, callable Functions, expected seed/admin setup and billing before launch. No production deployment or new passing test run is established by this documentation review.
