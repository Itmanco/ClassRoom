# Contributing / Development Workflow

**Last reviewed against source:** 2026-12-06

**Source checkpoint:** `9520bdc` (`main`; package scripts, Firebase configuration, `.gitignore`, current technical and operational documentation)

ClassRoom is currently developed as a focused portfolio/learning project. These rules keep changes understandable, testable, reversible and safe for future contributors. This document describes source configuration and a recommended workflow; it does not certify a fresh test pass or authorize a deployment.

## Before changing code

1. Identify ownership: application, system administration, school, class, room, reservation backend or seating engine.
2. Check the current source rather than relying on historical planning notes. Use `docs/DOCUMENTATION_INDEX.md` to locate related documents.
3. Preserve Firebase Authentication UID as canonical identity.
4. Do not use legacy `users/{uid}.role` as an authorization fallback.
5. Preserve stable Firestore IDs, historical references and school/class ownership.
6. Do not weaken Firestore rules to make an Admin UI query convenient; use an appropriately scoped backend boundary.
7. Define the intended change, affected paths, safety implications and verification steps before editing. Keep unrelated fixes separate.

## Development cycle

Start by checking repository state:

```bash
cd ~/Projects/ClassRoom
git status -sb
git --no-pager log -3 --oneline
```

During frontend development:

```bash
npm run serve
```

Relevant root scripts as currently defined in `package.json`:

| Command | Current meaning | Important distinction |
| --- | --- | --- |
| `npm run serve` | Vue CLI development server | Local frontend process; verify Firebase emulator connections separately |
| `npm run build` | Vue CLI production build | Writes local `dist/`; does **not** deploy |
| `npm run lint` | `vue-cli-service lint` | May apply autofixes; review the working tree afterward |
| `npm run test:rules` | Firestore emulator execution of six rule-test files | Not the complete callable or UI regression suite |
| `npm run test:room-availability` | Firestore emulator execution of the availability rules test | Focused rules coverage |
| `npm run test:reservation-lifecycle` | Runs a callable lifecycle test directly | Requires the appropriate emulator processes/setup; it does not start them |
| `npm run deploy` | Build and `gh-pages -d dist` | Publishes the frontend; requires separate release approval |

For a non-fixing lint inspection, invoke the installed ESLint CLI without `--fix` (for example, `./node_modules/.bin/eslint src --ext .js,.vue`). Use `npm run build` when appropriate, but remember that it produces local files and does not establish test or deployment success. For documentation-only edits, `git diff --check` and review of the exact diff are the immediate baseline; a frontend build is not automatically required.

### Emulator-first Firebase development

The configured local emulator services are Auth (9099), Firestore (8080) and Functions (5001); the Emulator UI uses port 4000. If an existing `./emulator-data` directory is available, preserve the usual development dataset:

```bash
firebase emulators:start \
  --only functions,auth,firestore \
  --import=./emulator-data \
  --export-on-exit=./emulator-data
```

If the dataset does not exist, do not use `--import` blindly. Decide explicitly whether to initialize an isolated fixture or a new local dataset. For tests requiring a clean emulator, use a separate disposable environment and do **not** overwrite the saved development dataset. Confirm that the frontend actually connects to the local emulators; configured ports alone do not establish this.

The `.firebaserc` default alias currently resolves to Firebase project `classroom-b81c6`. Treat any real Firebase call or deployment as potentially targeting that project: verify the selected project and endpoint before running privileged commands. Emulator fixtures and production data are separate. The first production Firestore dataset is intended to start clean, without importing legacy or emulator records; this is **not** permission to erase any existing database. See `FIREBASE_BILLING_RUNBOOK.md` and decision D035 in `DECISIONS.md`.

### Tests and checks

Select checks based on affected behavior; do not assume one command covers the entire application:

- Firestore rule changes: run `npm run test:rules` and the applicable focused rules tests.
- Auth, membership, student account, scheduling or reservation callable changes: use the corresponding files under `tests/firestore/` or `tests/functions/` with the required Auth/Firestore/Functions emulator setup. Some test files are **not** included in `npm run test:rules`.
- Weekly recurrence helper changes: review `functions/test/weeklyReservationDates.test.js` and the applicable helper tests under `tests/functions/`.
- Seating-engine changes: add and execute focused comparator, constraint, uniqueness and history tests as necessary; the dedicated coverage is still planned.
- UI or translation changes: test representative EN/JA workflows, error paths, narrow layouts and exports, in addition to relevant lint/build checks.

For Cloud Functions changes, run the existing Functions lint and syntax checks:

```bash
cd functions
npm run lint
node --check index.js
cd ..
```

`functions/package.json` declares Node.js 22 for deployed Functions. Record the exact checks run and their results; do not describe tests as passed unless they were actually executed.

## Review, staging and commits

Before staging, inspect the exact intended changes:

```bash
git diff --check
git diff --stat
git diff
git status -sb
```

Prefer staging specific files, not generated artifacts or unrelated work:

```bash
git add path/to/file another/file
git diff --cached --check
git diff --cached
git status -sb
```

To unstage a file without discarding its work:

```bash
git restore --staged path/to/file
```

Review first and obtain the required approval before committing or pushing. Prefer small, descriptive commits:

```text
feat: add room teacher position
feat: add admin account lifecycle
fix: scope user audit events to memberships
docs: refresh project documentation
refactor: remove legacy classroom workflow
```

Avoid combining unrelated cleanup with a feature. After an approved push, verify the updated commit and `git status -sb` rather than assuming synchronization succeeded.

## Secrets and local artifacts

Never commit:

```text
serviceAccountKey.json
school-structure.json
emulator-data/
emulator-data.zip
firebase-debug.log
firestore-debug.log
.env
.env.local
```

The repository's `.gitignore` excludes these common paths, but an ignore rule is not a substitute for inspecting staged files. Never embed Firebase service-account credentials, API secrets, personal/student data or production credentials in commits, screenshots, demonstration fixtures or frontend bundles. Administrative scripts may reference ignored local credentials but must never embed secrets.

## Architecture rules

- Firestore access belongs in services unless the operation is a trusted privileged backend operation.
- School-owned operations require explicit `schoolId` context.
- Class-owned operations require explicit `classId` context.
- Firebase Auth UID is canonical for `users/{uid}` and `members/{uid}`.
- Global role = `users/{uid}.systemRole`; school role = membership role.
- Inactive user accounts must not regain access through stale client state.
- The seating engine remains independent of Vue/Firebase; the UI interprets its structured results.
- User-facing text belongs in aligned Vue I18n catalogs. English and Japanese are implemented; Spanish/Italian are planned examples, not supported locales yet.
- Archive referenced records rather than deleting them when history matters.
- Clear selected class when school context changes.
- Preserve reservation conflicts, school operating hours, school time zone and historical scheduling protections when modifying scheduling workflows.

## Internationalization contributions

Follow `INTERNATIONALIZATION.md` when adding or changing display text:

1. Keep semantic translation keys and interpolation parameters aligned across **all implemented** locale catalogs (currently `en.json` and `ja.json`).
2. Translate presentation text at the UI boundary; do not translate persisted IDs, role/status codes, audit action types or seating violation types.
3. Preserve separation between the user's display language and the school's scheduling time zone and canonical timestamps.
4. For a proposed new locale (for example Spanish or Italian), add/register a complete catalog and extend the current hardcoded language selector, then validate terminology, errors, layouts, formatting and exports.
5. Distinguish a limited **demo-ready** review from a comprehensive **production-ready** localization review. Do not introduce new locales or automate language releases as part of a docs-only change.

A centralized locale registry, dynamic selector and automatic catalog validation are **future improvements**, not implemented prerequisites today.

## Audit rules

Audit destination follows the affected resource, not the actor.

For target-user update/archive/reactivate operations:

- one audit record per target-user school membership
- no duplicate System audit when memberships exist
- exactly one System audit when there are zero memberships

Do not change this rule without updating `DECISIONS.md`, `ARCHITECTURE.md`, `FIRESTORE_SCHEMA.md`, and the regression tests/checklist. Preserve backend transactional audit writes and review client-created audit integrity as an outstanding hardening area; do not assume all domain lifecycle paths are already audited.

## Dependencies

Do not use forced upgrades casually:

```bash
npm audit fix --force
```

Toolchain modernization should use a dedicated branch and regression testing. Review compatibility across Vue CLI, Firebase, ESLint and Node.js before changing versions; do not equate a dependency upgrade with a routine documentation update.

## Deployment and production boundaries

- Root `npm run deploy` publishes the GitHub Pages frontend; it does not deploy Firebase Functions, Firestore rules or indexes.
- Functions are configured separately under `functions/` and Firebase CLI targets. `firebase.json` defines Functions predeploy lint, Firestore rules/indexes and local emulators.
- Do **not** run a blanket `firebase deploy`, `firebase deploy --only functions`, reset a database, downgrade billing or change production access merely because a document describes such a procedure.
- Before an approved release, verify the target project, required Functions/callers, rules/indexes, clean initial dataset policy, relevant emulator checks and Firebase/Cloud billing alerts. Follow `FIREBASE_BILLING_RUNBOOK.md`.
- Production deployments, billing changes, data imports/removals and other irreversible operations require explicit separate approval and verification.

## Documentation

Update the documentation pack as a coherent current-state snapshot when changing:

- identity/authorization/account lifecycle
- Firestore schema/rules
- navigation or Dashboard behavior
- audit scope/events
- school/class ownership and scheduling/reservations
- planning objectives
- localization catalogs and locale support
- export behavior
- deployment/emulator workflow and billing
- major roadmap status

`README.md` is the public entry point. `PROJECT_CONTEXT.md`, `ARCHITECTURE.md`, `FIRESTORE_SCHEMA.md`, `AI_CONTEXT.md`, and `START_NEW_CHAT.md` must not contradict the current source tree. Keep `README.md` and `README.ja.md` aligned on shared product information; update `DECISIONS.md` for approved architecture decisions and `CHANGELOG.md` for completed milestones.

For substantial documentation work: inspect current sources and the existing text, propose targeted changes, obtain review/approval, apply only the approved changes, verify the resulting diff, and commit/push only after approval. Do not silently replace correct explanations, remove pending work or treat a commit as proof of testing or production deployment. See `DOCUMENTATION_INDEX.md` for the full documentation synchronization policy.
