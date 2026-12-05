# Planning Engine Roadmap

**Last reviewed against source:** 2026-11-30
**Source checkpoint:** `191508f` (`main`)

Checked items indicate implemented source paths, not newly executed test passes or approved v2 scope.

## Current v1

Implemented:

-   [x] Multiple candidate generation
-   [x] Historical partner avoidance
-   [x] Historical desk avoidance
-   [x] Historical exact-seat avoidance
-   [x] Priority-based comparison
-   [x] Structured violations
-   [x] Teacher candidate selection
-   [x] Manual override after generation
-   [x] Saved-plan history integration (active class plans supplied by the UI; archived plans excluded)

Implementation boundaries:

- Repeated partners and desks are checked against any supplied historical plan; exact-seat repeats use each student's latest historical assignment.
- Candidate generation samples randomized layouts; it does not prove a globally optimal result.
- The UI automatically previews the top recommendation on the editable seating layout, but saving remains a separate explicit action.
- The engine uses a lexicographic violation-count comparator and a random tie-breaker, not a combined weighted score.

## v1 hardening

-   [ ] Unit tests for each constraint
-   [ ] Comparator tests
-   [ ] Candidate uniqueness tests
-   [ ] Deterministic seeded generation for tests
-   [ ] Capacity edge-case tests
-   [ ] Empty/incomplete history tests
-   [ ] History date ordering and equal/missing-date edge cases
-   [ ] Decide whether active future plans, the plan being edited and different-room layouts should count as history; implement explicit filtering if approved
-   [ ] Test enabled/disabled objectives and the difference between all-history desks/partners and latest-history exact seats
-   [ ] Performance tests

No dedicated seating-engine unit-test files were found in the reviewed repository tree at this checkpoint. The checkboxes above remain open; no test suite was run during this documentation update.

## v2 candidate features

Potential objectives:

-   [ ] Classroom zones (front/middle/back)
-   [ ] Support-seat preferences
-   [ ] Pinned/fixed students
-   [ ] Accessibility constraints
-   [ ] Distribution fairness
-   [ ] Better side-by-side candidate comparison

Any new objective must define its priority relative to existing
objectives.

## Separate product workflows

The following should not be silently mixed into the engine:

-   Attendance
-   Grades
-   Student voting
-   Messaging
-   Discipline records

If such data influences seating in the future, the product and privacy
implications should be designed explicitly.

## Teacher control remains mandatory

Future optimization should continue to produce recommendations rather
than automatically committing a final seating plan.
