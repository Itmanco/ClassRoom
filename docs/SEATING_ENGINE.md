# Seating Engine Technical Notes

**Last reviewed against source:** 2026-12-05
**Source checkpoint:** `caee762` (`main`; `SeatingEngine.js` and all constraint modules)

This document describes committed implementation, not a new test run or a guarantee that a sampled recommendation is optimal.

## Location

```text
src/engine/seating/
├── SeatingEngine.js
└── constraints/
    ├── AvoidPreviousDesks.js
    ├── AvoidPreviousPartners.js
    ├── AvoidPreviousSeat.js
    └── history.js
```

The engine is plain JavaScript and is intentionally independent of Vue, Firebase, i18n and Excel export. The UI supplies inputs and interprets structured violations separately.

## Input and options

```js
{
  students,
  positions,
  historyPlans,
  options
}
```

- `students`: a nonempty array of objects with `id`. The engine converts IDs to strings; it does not reject duplicate IDs.
- `positions`: an array of at least as many entries as students, using `{ deskNumber, seatNumber }`. Values are converted with `Number(...)`; unique seat coordinates and valid numbering are not independently checked by this engine.
- `historyPlans`: optional, default `[]`; each indexed plan must have an `assignments` array. The engine does not itself filter archived, future-dated or different-room plans.
- `options`: optional, default `{}`. Generation options are normalized as follows:

| Option | Default | Current behavior |
| --- | --- | --- |
| `attempts` | `1000` | Numeric input clamped to 3–10,000; falsy numeric values use the default |
| `resultCount` | `3` | Numeric input clamped to 1–5; falsy numeric values use the default |
| `avoidPreviousPartners` | `true` | Enabled unless explicitly `false` |
| `avoidPreviousDesks` | `true` | Enabled unless explicitly `false` |
| `avoidPreviousSeat` | `true` | Enabled unless explicitly `false` |

The engine's normalized numeric options are not explicitly checked for integer values. The current UI provides fixed integer attempt choices; input validation and direct API edge cases still need tests.

## Candidate lifecycle

1. Shuffle the students and physical positions independently using `Math.random()`.
2. Assign one student to each of the first *student-count* shuffled positions, leaving surplus positions unused.
3. Build a sorted student-to-seat key; skip equivalent assignments before evaluation.
4. Evaluate enabled historical constraints for each distinct sampled assignment.
5. Sort the distinct candidates lexicographically by historical violation counts, then use a random tie-breaker.
6. Return up to `resultCount` best sampled candidates, ranked starting at 1.

The function does not perform exhaustive search or guarantee a globally optimal result; repeated samples can yield fewer distinct candidates than requested. `attemptsRequested` is the normalized loop limit, while `uniqueCandidatesEvaluated` is the number of distinct assignments evaluated.

## Objective order

1. `repeatedPartners` — previously shared desk pairs.
2. `repeatedDesks` — students placed at a desk used in supplied history.
3. `repeatedSeats` — students placed at the exact seat in their latest historical assignment.
4. Random `tieBreaker` when all objective counts are equal.

`compareCandidates(first, second)` uses the three objective counts in this order; lower-priority improvements cannot outweigh a worse higher-priority count. Disabled constraints return zero violations. Constraint modules expose `score`/`penalty` fields, but the generator does **not** rank candidates by a weighted total.

## Public API and result shapes

### `generateSeatingCandidates({ students, positions, historyPlans, options })`

Returns an object containing:

```js
{
  candidates,                 // up to resultCount ranked candidates
  attemptsRequested,          // normalized attempt limit
  uniqueCandidatesEvaluated, // deduplicated assignments evaluated
  historyPlansConsidered      // indexed plans having assignments arrays
}
```

Each candidate has `assignments`, `objectives`, `violations`, `attempt`, `tieBreaker`, `rank` and `quality`.

- An assignment contains `{ studentId, deskNumber, seatNumber }`.
- `objectives` contains `{ repeatedPartners, repeatedDesks, repeatedSeats }` counts.
- Violations use structured types `previous-partner`, `previous-desk` and `previous-seat`, including relevant student/desk/seat fields and `penalty`.
- `quality` is an English heuristic label: `Excellent`, `Very good`, `Good`, `Acceptable` or `Best available`. It is not a statistically validated fairness score.

### `generateSeatingPlan(input)`

Convenience wrapper requesting one candidate. Returns the best sampled candidate plus the generation statistics and `perfect`, which is true when all three enabled-objective counts are zero. If objectives are disabled, `perfect` can be true even without evaluating those historical conflicts.

### `compareCandidates(first, second)`

Exported comparator: compares `first.objectives` against `second.objectives` in priority order, then subtracts `tieBreaker`. It expects the candidate fields already to exist.

## Constraint modules and historical index

### `AvoidPreviousPartners.js`

Groups current assignments by desk. Emits one `previous-partner` violation for each pair that shared **any desk** in at least one supplied historical plan. Multiple past occurrences of the same pair are represented as a single historical relationship.

### `AvoidPreviousDesks.js`

Emits `previous-desk` when a student is assigned to a desk used in **any** indexed historical plan. Each current matching student assignment generates one violation, regardless of how many times that desk appeared historically.

### `AvoidPreviousSeat.js`

Emits `previous-seat` when a student's proposed desk **and** seat match that student's **latest encountered historical assignment**, not every seat previously occupied.

### `history.js`

`buildHistoryIndex(plans)` filters out plans without an `assignments` array, sorts remaining plans by string `planDate` ascending, and builds:

- `desksByStudent`: historical desk-number sets.
- `partnersByStudent`: sets of past desk partners.
- `latestSeatByStudent`: the last encountered `{ deskNumber, seatNumber, planId }` per student.
- `plansConsidered`: number of plans indexed.

For missing or equal dates, the latest encountered seat depends on the ordering of the supplied plans and assignments. The caller controls which plans enter the index. The UI currently supplies active saved plans of the selected class; see `PLANNING_ENGINE.md` for history-filtering limitations.

## Validation and operational boundaries

- Generation throws on empty/non-array students or when positions are not an array or there are fewer positions than students.
- This engine does **not** reject duplicate student IDs, duplicate physical coordinates, invalid seat numbers, malformed history assignment entries or inconsistent room geometry.
- Historical desk numbers are compared without a room identifier; history from other room layouts can affect the result if the caller supplies it.
- Generation is synchronous and randomized (`Math.random()`); no seeded interface, deterministic output or performance guarantee exists.
- The engine returns recommendations only. The UI is responsible for preview, manual changes, final saving and user-facing localization.

## Extension rules

New constraints should:

- Remain framework-independent.
- Return structured data rather than localized strings.
- Be independently testable.
- Have a clearly defined priority relative to the existing objectives.
- Avoid hidden coupling to Vue component state.

## Planned engineering work

- Comparator and individual constraint unit tests.
- Candidate uniqueness and deterministic/seeded generation tests.
- Room capacity, duplicate-ID/position and malformed-history validation tests.
- Missing/equal-date history ordering and latest-seat edge cases.
- Review which active future plans, edited plans and different-room plans should contribute to history before changing filtering.
- Performance characterization for larger classes and many attempts.

See `PLANNING_ENGINE_ROADMAP.md` for planned hardening and possible v2 objectives. The current source review did not run a test suite or change application behavior.
