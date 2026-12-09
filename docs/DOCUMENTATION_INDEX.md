# Documentation Index

This directory is the maintained documentation set for Classroom Manager.

**Documentation inventory and index review:** 2026-12-09
**Repository checkpoint:** `d047c85` (`main`; final preceding handoff commit)
**Original source-audit baseline:** `36f00d4` (historical)
**Synchronization status:** Maintained documentation reviewed and incrementally updated through the checkpoint above; a final cross-document consistency pass and fresh application test/deployment verification remain separate work.

The repository tree at this checkpoint contains **19 Markdown documents in `docs/`**, including this index and the dated historical handoff, plus two root README files. Document-level review dates and source checkpoints vary. This index is a map of the documentation, **not** proof that all current source paths, tests or production services were independently reverified on 2026-12-09.

## Start here

| Document | Purpose |
| --- | --- |
| [../README.md](../README.md) | English public overview, implemented features, local development and release boundaries |
| [../README.ja.md](../README.ja.md) | Japanese counterpart to the English public README; keep product claims aligned |
| [PROJECT_CONTEXT.md](PROJECT_CONTEXT.md) | Current implemented product state, roles, scheduling and release boundaries |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Vue/Firebase architecture, callable boundaries, authorization and scheduling flows |
| [FIRESTORE_SCHEMA.md](FIRESTORE_SCHEMA.md) | Firestore collections, identity, reservation data and current rules |
| [ROADMAP.md](ROADMAP.md) | Implemented milestones, planned scope and release acceptance criteria |
| [TODO.md](TODO.md) | Unchecked verification, security, engineering and release tasks |
| [CHANGELOG.md](CHANGELOG.md) | Historical record of completed repository milestones (not a test log) |
| [FIREBASE_BILLING_RUNBOOK.md](FIREBASE_BILLING_RUNBOOK.md) | Firebase billing, Functions deployment, monitoring, cost and safe shutdown runbook |
| [AUDIT_ROADMAP.md](AUDIT_ROADMAP.md) | Audit coverage, integrity boundaries and proposed security-hardening stages |

## Seating and planning

| Document | Purpose |
| --- | --- |
| [PLANNING_ENGINE.md](PLANNING_ENGINE.md) | Product behavior, recommendation philosophy, explainability, and teacher control |
| [SEATING_ENGINE.md](SEATING_ENGINE.md) | Technical algorithm notes, API, historical constraints, and extension rules |
| [PLANNING_ENGINE_ROADMAP.md](PLANNING_ENGINE_ROADMAP.md) | Implemented engine capabilities, testing and hardening, future objectives, and product boundaries |

## Internationalization

| Document | Purpose |
| --- | --- |
| [INTERNATIONALIZATION.md](INTERNATIONALIZATION.md) | Localization architecture, locale initialization and persistence, bilingual UI coverage, translation rules, testing, and remaining work |

## Development continuity

| Document | Purpose |
| --- | --- |
| [AI_CONTEXT.md](AI_CONTEXT.md) | Detailed AI handoff: current source state, callables, boundaries and development rules |
| [START_NEW_CHAT.md](START_NEW_CHAT.md) | Short new-chat entry point, Git checks and continuation rules |
| [DECISIONS.md](DECISIONS.md) | Numbered architecture and product decisions, design rationale, and durable engineering principles |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Development workflow, emulator usage, testing, security, commit standards, and documentation practices |
| [DEVELOPER_PROFILE.md](DEVELOPER_PROFILE.md) | Project portfolio narrative, demonstrated engineering skills, and development philosophy |
| [ClassRoom_Development_Handoff_2026-10-22.md](ClassRoom_Development_Handoff_2026-10-22.md) | Historical snapshot dated 2026-10-22; not an authoritative current status |

## Current implementation checkpoint and release boundary

At the source checkpoint used for this documentation sweep, the committed application includes Vue 3, Firebase Auth/Firestore, role-aware multi-school administration, class teacher assignments, student account and own-seat access, a framework-independent seating recommendation engine, printable Excel export, English/Japanese UI, school operating hours and time zones, and individual/weekly room reservations with backend conflict checks. The reviewed `functions/index.js` exposes **22 callable Functions**. These are **committed-source descriptions**, not freshly executed end-to-end results or confirmation of deployed backend services.

The remaining pre-release review includes privileged client-side membership changes, legacy `/artifacts/` Firestore access, client-created audit event integrity, regression coverage/CI, export and error localization, and explicit Firebase security, billing and deployment checks. Spanish and Italian remain **proposed future locales**; the current UI is English/Japanese. The intended first production Firestore dataset starts **fresh**, without copying emulator/legacy records, and this decision does **not** authorize wiping any existing live database. GitHub Pages frontend publication and Firebase Functions/rules/indexes deployment are separate.

For the actual next tasks see [TODO.md](TODO.md) and [ROADMAP.md](ROADMAP.md); for production safety see [FIREBASE_BILLING_RUNBOOK.md](FIREBASE_BILLING_RUNBOOK.md). None of these planning documents authorizes implementation or deployment by itself.

## Source of truth

For questions about **what the application currently does**, use this order:

1. Current code, Firestore rules/indexes, callable Functions, and application/deployment configuration.
2. Relevant automated tests **together with their observed results**, emulator checks or verified runtime behavior; a test file alone is not a passing result.
3. [ARCHITECTURE.md](ARCHITECTURE.md), [FIRESTORE_SCHEMA.md](FIRESTORE_SCHEMA.md), [PROJECT_CONTEXT.md](PROJECT_CONTEXT.md) and applicable specialized technical documents, checked against source.
4. The aligned English/Japanese root READMEs as public-facing product summaries, not security or backend authority.
5. [ROADMAP.md](ROADMAP.md) and [TODO.md](TODO.md) for intended next work, not evidence it is done.
6. [CHANGELOG.md](CHANGELOG.md) and dated historical notes for past checkpoints.

For **why a design was chosen**, consult [DECISIONS.md](DECISIONS.md). If a current implementation differs from an approved decision, investigate and explicitly document the divergence rather than treating either as automatically correct.

`AI_CONTEXT.md` and `START_NEW_CHAT.md` summarize the current
project state for development continuity. They must remain
consistent with the source code and maintained documentation.

Distinguish between local implementation, tested behavior,
committed repository state, deployed functionality, and
verified production behavior. A GitHub commit alone does
not establish that a change has been deployed.

Roadmap and backlog entries describe planned work and must
not be treated as implemented functionality without
verification.

`Project Markdown.md` at the repository root is a historical pointer, not current planning. The former `MIGRATION_PROGRESS.md` document and legacy student-copy script were retired during the documentation/migration cleanup; do not cite or recreate them as current instructions. Historical references to past UI or data migrations are not directions to migrate emulator records into the first production dataset.

The dated `ClassRoom_Development_Handoff_2026-10-22.md` preserves its original milestone context. It must not override current source, `AI_CONTEXT.md` or `START_NEW_CHAT.md`.

## Synchronization rule

Do not append isolated “latest update” fragments indefinitely. When a milestone changes the current state, rewrite the relevant sections/files so the documentation reads as one coherent snapshot. Keep historical detail in `CHANGELOG.md` and durable rationale in `DECISIONS.md`.

### Preserve existing knowledge

Before updating documentation, inspect the existing content
and compare it with the relevant current implementation.

Preserve accurate technical explanations, examples,
architectural reasoning, approved decisions, relevant
historical context, and pending development plans.

Prefer focused, reviewable changes over unnecessary
full-document replacements. Remove or relocate information
only when its removal or relocation is justified.

### Documentation review workflow

For substantial documentation updates:

1. Inspect the existing document and relevant source code.
2. Identify accurate, outdated, missing, and historical
   information.
3. Propose focused changes and explain their purpose.
4. Review and obtain approval for the affected sections.
5. Apply only the approved changes.
6. Verify the resulting diff, technical accuracy, links,
   and consistency with related documents.
7. Commit the verified changes after authorization.

Do not overwrite existing documentation, commit, push, deploy, change billing, reset emulators, or modify/delete production data without explicit approval for the relevant operation. Use small, reviewable changes and stage only intended files.

### Synchronize with development milestones

When completing a development milestone, identify and
update the affected documentation as part of the
milestone closure process.

Keep the English and Japanese README files aligned
when changing shared product information.

Update the architecture, schema, security, planning,
and operational documentation when their respective
implementation changes.

Keep `ROADMAP.md` and `TODO.md` aligned with the current
development priorities, `CHANGELOG.md` with completed
milestones, and `DECISIONS.md` with durable design rationale.

Keep `AI_CONTEXT.md` and `START_NEW_CHAT.md` aligned
with the latest verified development checkpoint.

### Preserve pending work

Distinguish completed functionality, approved pending work,
proposed improvements, known limitations, and deferred work.

Do not silently remove previously recorded development
plans during a documentation synchronization update.

Record changes in development priorities explicitly.

### Post-synchronization consistency review

After the index is committed, separately review and approve any final corrections across documents rather than silently changing unrelated files. In particular:

- Replace the now-expired documentation-commit tasks in `AI_CONTEXT.md` (Immediate development priorities) and `START_NEW_CHAT.md` (Where to continue) with the actual next verification/security work.
- Review source checkpoints and stale product-status claims without rewriting historical dates. In `ROADMAP.md`/`TODO.md`, retain unchecked **release-validation** tasks even when a documentation-only synchronization has been completed.
- Reconcile small cross-document wording/technical inconsistencies only after checking the exact source (for example, class/audit lifecycle descriptions and scheduling language). Preserve approved design decisions and historical checkpoints.
- Check relative links, EN/JA README alignment and whether documents clearly distinguish implemented code, tested behavior, committed source and deployment status.

This consistency review is a pending documentation QA step, **not** a completed application audit, CI run or production sign-off.

### Verification metadata

Update a document's verification date or commit reference only after reviewing that document against the corresponding source. An index inventory review does not update the individual documents' verification dates. Preserve earlier valid checkpoints and record later changes with their real scope.
