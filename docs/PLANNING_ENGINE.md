# Planning Engine

**Last reviewed against source:** 2026-11-30
**Source checkpoint:** `191508f` (`main`; verified against `SeatingEngine.js`, constraint modules and `SeatingPlanManager.vue`)

This document describes committed implementation, not a fresh test run, guaranteed optimization result or production deployment.

## Purpose

The Planning Engine helps teachers create fairer seating arrangements by
comparing candidate plans against seating history.

Its product principle is:

> **Recommend, don't decide.**

The engine should explain why one candidate is stronger without taking
the final decision away from the teacher.

## Current inputs

``` js
{
  students,
  positions,
  historyPlans,
  options
}
```

`students` must be a nonempty array with stable `id` values. `positions` must provide at least one seat per student; an insufficient-capacity input throws an error. `historyPlans` defaults to an empty list and `options` defaults to an empty object.

`positions` represent physical room seats using:

``` js
{
  deskNumber,
  seatNumber
}
```

## Current historical objectives

Priority order:

1. Repeated desk partners: a pair sharing a desk again after sharing one in **any supplied historical plan**.
2. Repeated desks: a student returning to a desk used in **any supplied historical plan**.
3. Repeated exact seats: a student returning to the same desk and seat as their **latest historical assignment** (based on `planDate` ordering).

The engine minimizes these violation counts **lexicographically**: a lower-priority improvement cannot compensate for a worse higher-priority count. Each avoidance objective can be disabled; a disabled objective has zero violations for ranking. When counts match, a random tie-breaker determines order. Constraint modules also return `penalty` and `score` data, but the candidate comparator uses violation counts, not weighted totals.

## Generation behavior

The current UI offers 100, 500, 1,000, 2,500 or 5,000 attempts (default 1,000), and requests three displayed candidates. The engine accepts 3–10,000 attempts and 1–5 results through normalized options, with defaults of 1,000 and three respectively.

The engine:

1. Randomly shuffles students and positions to generate assignments.
2. Evaluates enabled historical constraints.
3. Deduplicates identical student-to-seat mappings, independent of assignment order.
4. Ranks distinct candidates lexicographically and then by random tie-breaker.
5. Returns up to the requested number of strongest **sampled** distinct candidates.

The returned object includes `candidates`, `attemptsRequested`, `uniqueCandidatesEvaluated` and `historyPlansConsidered`. Candidates include `assignments`, `objectives`, `violations`, `rank`, `quality`, `attempt` and `tieBreaker`. The randomized search does **not** guarantee a global optimum or a fixed candidate count when few unique layouts exist.

## Teacher control

The teacher can:

-   Enable/disable historical avoidance options
-   Generate recommendations
-   Inspect candidate quality/conflicts
-   Select a candidate
-   Manually modify assignments
-   Save the final plan

The UI applies the top candidate to the editable seat layout immediately after generation; choosing another candidate replaces that in-memory arrangement. It is **not persisted** until the teacher explicitly saves the final plan. Manual changes remain possible before saving.

## Explainability

Violations are structured rather than stored as translated sentences.

Examples:

``` text
previous-partner
previous-desk
previous-seat
```

`SeatingPlanManager.vue` converts these structures into localized
messages.

## History

In the current UI, `SeatingPlanManager.vue` passes saved plans for the selected class where `active !== false`; archived plans are excluded. It does **not** currently filter active history by the new plan date or room, and it does not automatically exclude the plan being edited. The engine itself trusts the `historyPlans` supplied by its caller and indexes plans with an `assignments` array.

`buildHistoryIndex()` sorts plans by `planDate` and tracks desk usage, partner pairs and each student's latest encountered seat. Incomplete/missing dates can affect which exact seat is considered latest; equal dates preserve input ordering. Better temporal filtering and history validation remain hardening questions, not existing behavior.

## Relationship to room layout

The engine reasons in terms of `deskNumber` and `seatNumber`. Visual
concepts such as:

-   Whiteboard
-   Teacher position
-   Classroom drawing
-   Excel layout

belong to the UI/export layer and do not alter the current engine
objectives.

## Non-goals for v1

The current engine does not yet model:

-   Front/back classroom zones
-   Accessibility/support seats
-   Pinned students
-   Student preference voting
-   Attendance
-   Grades
-   Social relationships beyond prior desk partners

These are future features and should be added deliberately. Dedicated engine constraint, comparator, deterministic-generation, capacity and history regression tests are still planned; see the roadmap. Existing Firestore/callable tests do not establish comprehensive engine-unit-test coverage.

## Related documents

-   `SEATING_ENGINE.md` --- implementation/API notes
-   `PLANNING_ENGINE_ROADMAP.md` --- future algorithm roadmap
-   `DECISIONS.md` --- architecture/product decisions
