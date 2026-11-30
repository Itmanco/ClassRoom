# Firebase Billing Runbook

**Project:** `classroom-b81c6`
**Last reviewed against source and official Firebase billing guidance:** 2026-11-30
**Source checkpoint:** `90524fe` (`main`)
**Purpose:** Operate the ClassRoom Firebase backend with explicit costs, safe local development, and a reviewable production release plan.

> **Status:** This is a documentation plan, not confirmation of the current billing plan, billing-account settings, deployed functions, enabled service caps, passing tests, or a production release. Firebase prices, no-cost allowances, and billing protections may change; check official documentation immediately before any billing or production action.

## 1. Core policy — separate development and production

| Environment | Operating approach | Billing implication |
| --- | --- | --- |
| Local development | Vue development server plus Firebase Auth / Firestore / Functions emulators | No production Cloud Functions deployment is needed for local logic testing |
| First production release | Clean initial production Firestore dataset, reviewed rules/indexes, required Auth and callable Function paths | A Firebase project deploying Cloud Functions requires Blaze (pay as you go) |
| Sustained production operation | Keep the backend available while the production application requires it | Do not automatically delete critical callables or downgrade to Spark after a demo |
| End of production service | Explicitly plan shutdown, data preservation, service removal and billing changes | Downgrade only after confirming users and critical workflows no longer depend on paid services |

The initial production dataset is **fresh**, not a migration of legacy Firebase documents or emulator fixtures (decision D035). Do not delete the local emulator dataset as part of production setup.

**Do not enable Blaze, deploy functions, change scaling, downgrade a project, or modify production data solely because this runbook contains instructions.** Each is an explicit release or operational decision.

## 2. Why Blaze is needed and what costs can occur

Firebase Cloud Functions deployment requires the **Blaze** plan. Deployments can use Cloud Build, Artifact Registry and Cloud Run / Cloud Functions infrastructure. Firestore, authentication and associated network/compute usage can also generate charges depending on volumes and plan limits. No-cost allowances do **not** guarantee a zero bill.

Before enabling billing, review the actual current pricing and usage quotas for every selected product and service. Do not infer a monthly yen amount from the number of callable functions alone. Invocations, CPU/memory duration, concurrency, database operations, storage, outbound networking, logs, build artifacts and retries can matter.

Current repository facts:

- Firebase project ID in `.firebaserc`: `classroom-b81c6` (alias: `default`).
- Functions codebase: `functions/`; runtime in `functions/package.json`: Node.js 22.
- Functions use the second-generation `firebase-functions/v2/https` callable API.
- `functions/index.js` currently configures `setGlobalOptions({ maxInstances: 10 })`. **This is the existing implementation, not a recommended new setting or a billing limit.**
- The root `npm run deploy` runs a `gh-pages` frontend build/deploy; it **does not** deploy Firebase Functions, Firestore rules or indexes.
- `firebase.json` contains the Functions deploy configuration, Firestore rules/indexes configuration, and local emulator ports.

## 3. Before enabling Blaze — safe local checks

### 3.1 Confirm target and Git checkpoint

From `~/Projects/ClassRoom`:

```bash
firebase projects:list
firebase use
git status -sb
git log -1 --oneline
```

Confirm the intended Firebase project and repository revision. `firebase use` may display the current alias; do not change a project alias merely because this runbook lists a project ID. **Production and emulator data are not interchangeable.**

### 3.2 Work with the existing emulator dataset

Use the normal persisted emulator setup only if `./emulator-data` already exists:

```bash
firebase emulators:start \
  --only auth,firestore,functions \
  --import=./emulator-data \
  --export-on-exit=./emulator-data
```

The app has Auth, Firestore and Functions emulator ports configured in `firebase.json`. Do not assume this automatically confirms that the frontend points at those emulators; inspect the current Firebase initialization code. For isolated tests that intentionally need an empty emulator, use a separate test environment and avoid overwriting the usual saved dataset.

### 3.3 Review and test without making changes

```bash
node --check functions/index.js
npm --prefix functions run lint
npm run build
```

`npm run build` produces local build output; it does not deploy. The root `npm run lint` is **not** included as a read-only check because Vue CLI lint may apply fixes. Use an explicit non-fixing lint command if needed. Before production, run and record the relevant rules, callable, schedule, authorization and UI regression tests under their required emulator topology. **No current test pass is asserted by this document.**

### 3.4 Inventory callable functions

```bash
grep -nE '^exports\.[A-Za-z][A-Za-z0-9_]*' functions/index.js
```

At checkpoint `90524fe`, the source exposes **22** callable exports:

| Domain | Callable exports |
| --- | --- |
| Identity, roles and school-scoped users | `createUser`, `getSchoolUsers`, `getClassTeacherDirectory`, `updateManagedUser`, `setManagedUserActive`, `setSystemRole` |
| Student identity and student-facing access | `getStudentClassInfo`, `getStudentOwnSeating`, `createStudentAccount`, `setStudentActive`, `setStudentAccountActive`, `linkStudentAccount`, `unlinkStudentAccount` |
| Dashboard and school settings | `getDashboardActivity`, `saveSchoolOperatingHours`, `updateSchoolTimeZone` |
| Room reservation lifecycle | `createRoomReservation`, `createWeeklyRoomReservations`, `cancelRoomReservations`, `updateRoomReservations` |
| Class period and archive lifecycle | `updateClassWithReservations`, `archiveClassSafely` |

A production function selection must cover the **actual frontend call sites** for every supported workflow. A limited single-function demo deployment is not a substitute for a complete release. The above is a source export inventory, **not** a verified deployed-function list.

### 3.5 Protect credentials

Never commit `serviceAccountKey.json`, billing credentials, local credentials or secrets. Confirm `.gitignore` behavior and inspect changes before committing. Deployed Firebase Functions use the managed runtime credentials; they do not require a local service-account key bundled in the frontend or deployed source.

## 4. Enable and configure Blaze deliberately

In the Firebase Console, verify that `classroom-b81c6` is the intended project, then follow the current **Usage and billing** workflow to link the intended Google Cloud Billing account and enable Blaze. Console labels can change. No step here authorizes the upgrade.

Before deploying paid services:

1. Confirm the billing account and who can administer it.
2. Create a small **project-scoped billing budget** appropriate to the expected portfolio usage; decide the amount yourself.
3. Configure monitored alert recipients and thresholds (for example 50%, 75%, 90%, 100%).
4. Where supported and appropriate, evaluate **spend cap budgets** for Cloud Run functions and other relevant services; confirm what each cap actually covers and the service-interruption implications.
5. Verify usage dashboards, product-specific quotas, billing anomaly notifications and recovery contacts.

**Alerts-only budgets are notifications, not cost caps.** Available spend caps are service-specific, can pause functionality, and do not retroactively erase already-incurred charges. Even with caps, review costs and usage regularly. Do not claim a guarantee of zero financial risk.

## 5. Scaling and cost limits

The current code sets global `maxInstances: 10`; it does **not** set a global `minInstances` value. A proposed change to `maxInstances: 1` would be a real application configuration change and would need performance/availability testing and approval. This runbook **does not authorize or implement that change**.

- Keep `minInstances` at zero/unset unless there is a validated need for warmed instances; nonzero minimum instances can generate idle costs.
- Review `maxInstances`, memory, CPU, concurrency, timeout and retry behavior with the actual deployed workload.
- Lower scaling limits reduce possible concurrent capacity but are **not a hard bill cap** and can create timeouts or rejected requests.
- Consider caching, bounded queries, pagination, indexes and avoidance of unnecessary Firestore reads/writes; benchmark rather than guess.
- Apply service-specific spend caps only when an intentional interruption to production functions is acceptable.

## 6. Release checklist — no deployment in this review

Do not start a production deployment until a separate release review has approved the target project and expected impact.

```text
[ ] Confirm production Firebase project and owner/billing account
[ ] Confirm intended production environment and hosting target
[ ] Review all current callable exports and frontend dependencies
[ ] Review Firebase Auth configuration and authorized domains
[ ] Review Firestore rules, indexes and legacy /artifacts/ access
[ ] Review remaining direct membership/audit writes and access boundaries
[ ] Run/build/test the relevant emulator-based regression suites
[ ] Decide documented first-admin and first-school bootstrap procedure
[ ] Explicitly use an initially clean production Firestore dataset
[ ] Confirm no demo or emulator data will be copied into production
[ ] Configure and verify billing alerts/caps before paid deploys
[ ] Review function scaling settings and Artifact Registry cleanup
[ ] Prepare smoke-test, incident-response and rollback plan
[ ] Get explicit approval for the deployment and any production writes
```

A clean production dataset is **not** an instruction to wipe any existing project database. First-admin bootstrap must be carefully reviewed to avoid privilege escalation and unintended administrative access. Use the current school/UID/membership model; do not import legacy or emulator student data.

### Deployment target distinction

- Root `npm run deploy` currently publishes the built Vue frontend via `gh-pages`.
- `firebase deploy --only functions` targets the complete current Firebase Functions codebase; invoke only after reviewing all 22 exports, projected services, runtime and cost.
- `firebase deploy --only functions:<functionName>` can target an individual reviewed function, but partial deployment may break other app workflows.
- Firestore rules and indexes are separate Firebase deployment targets; inspect the planned command and preview review before executing.

Avoid blanket deploy commands while only updating documentation. Confirm the Firebase CLI version and syntax just before the release.

## 7. After a separately authorized production deployment

1. Run `firebase functions:list` and compare actual deployed functions/regions to the approved inventory.
2. Verify first System Admin and school bootstrap without exposing privileged endpoints publicly.
3. Smoke-test authorized System Admin, School Admin, teacher and student paths, including rejection of unauthorized and cross-school access.
4. Confirm expected school operating hours, time zone, room reservations, class period changes and audit records.
5. Review function logs for errors, Firestore usage, Cloud Run activity, billing reports and Artifact Registry storage.
6. Recheck costs shortly after the first real usage and continue scheduled monitoring, especially after launches or traffic changes.

These are future checklist steps; the documentation review did not perform them.

## 8. Artifact Registry cleanup

Cloud Functions deployments may generate container images and build artifacts. Review current Firebase CLI support for Artifact Registry cleanup policies and configure suitable retention after verifying rollback needs. An automatic cleanup policy can reduce artifact-storage accumulation, but verify its scope and impact before enabling it. Do not manually delete live Cloud Run revisions or resources without confirming service dependencies.

## 9. Routine production operation and shutdown

For an actively used ClassRoom production installation, **do not routinely delete callables or downgrade to Spark after each demo**. Functions support identity, student access, settings and reservation changes; removing them can disrupt core workflows.

If intentionally ending the service, plan in order: user notice and access freeze as appropriate, data retention/export needs, confirmed backup/recovery approach, final billing usage review, authorized removal of services, and then any downgrade. Downgrading from Blaze to Spark prevents new Functions deployments and removes access to paid Cloud services; it can disable critical production functionality. The Firestore documents are not automatically deleted solely by a plan downgrade, but some other non-default resources can become inaccessible. Check the current Firebase plan guidance.

## 10. Unexpected spend or security incident

1. Verify the affected Firebase project, Cloud Billing account, product/SKU, time range and whether the spike represents genuine usage or delayed reporting.
2. Review Cloud Run functions, deployed Functions, logs, invocation counts, concurrency, and Firestore activity.
3. Apply a previously approved service-specific spend cap or other targeted mitigation if supported and appropriate; preserve evidence before changing or deleting critical services.
4. If immediate service interruption is necessary, document the impact to active users and use an explicitly approved rollback/disable action.
5. Only as a last resort, consider deleting deployed functions or downgrading/unlinking billing, understanding that doing so can interrupt live app functionality. These changes do not erase already-incurred costs.
6. Record the incident, root cause, costs, mitigations and follow-up controls.

**Do not run** a blanket `firebase functions:delete` or disconnect the billing account in response to a noncritical alert without first assessing the impact on users and data access.

## 11. Restore or re-enable production service

Before re-enabling any intentionally disabled Cloud service, review the current plan requirements, billing alerts and caps, runtime support, source revision, rules, datasets, scaling and regression tests. Restore only the approved services. Recheck Auth, school membership, student account links and reservation flows after restoration.

## 12. Local-development posture

Emulator-first work remains the default for developing privileged functionality. Use a saved emulator dataset where available, keep development fixtures separate from production, and use isolated throwaway emulator data for specific test cases. Never rely on emulator test state as production initialization data.

## 13. Security boundaries for callable Functions

Privileged callables must authorize requests using trusted server-side identity and role/membership checks. A client-side navigation guard, hidden button or claimed `actorRole` is not sufficient authorization. The current canonical model uses the Firebase Auth UID, global `users/{uid}` status/system role and school-scoped `schools/{schoolId}/members/{uid}` status/role. Teacher class assignment, main-teacher rights and student-account linking add narrower access constraints.

Before production, finish reviewing remaining privileged client membership writes, client-created audit events and legacy `/artifacts/{appId}/` Firestore rules. Preserve self-lockout checks and administrative role restrictions. Never put Admin SDK credentials in Vue code.

## 14. Recommended ClassRoom cost posture

```text
Development: Auth + Firestore + Functions emulators
Production: Blaze if deploying the callable backend
Production Firestore: fresh first dataset, with approved bootstrap
Functions: 22 source exports at checkpoint 90524fe
Scaling: current maxInstances=10; change only after review
Billing controls: alerts, monitoring, and available targeted caps
Shutdown/downgrade: intentional end-of-service operation only
```

The best production budget and maximum-instance values depend on observed traffic, acceptable downtime and an explicit spending preference; no specific amount or scale change is approved by this document.

## 15. Monthly and release-day checklist

```text
[ ] Check billed and forecast usage by product/SKU/project
[ ] Check budget alert delivery and available spend-cap status
[ ] Compare deployed Functions with the approved inventory
[ ] Review Cloud Run concurrency, errors, logs and abnormal spikes
[ ] Check Firestore reads/writes, indexes and operational errors
[ ] Check Artifact Registry accumulation and cleanup policy
[ ] Review cost changes after feature releases
[ ] Revalidate authorized users and critical callable flows
[ ] Revisit the spend budget and incident response contacts
[ ] Do not downgrade while production depends on Cloud Functions
```

## 16. Official references

These resources were consulted during the 2026-11-30 review; recheck them before enabling billing or shipping:

- Firebase pricing plans: https://firebase.google.com/docs/projects/billing/firebase-pricing-plans
- Firebase pricing: https://firebase.google.com/pricing
- Avoid surprise bills: https://firebase.google.com/docs/projects/billing/avoid-surprise-bills
- Firebase budget alerts: https://firebase.google.com/docs/projects/billing/budget-alerts
- Firebase spend caps: https://firebase.google.com/docs/projects/billing/spend-caps
- Google Cloud budgets: https://docs.cloud.google.com/billing/docs/how-to/budgets
- Google Cloud spend cap budgets: https://docs.cloud.google.com/billing/docs/how-to/budgets-spend-caps
- Cloud Functions quotas and limits: https://firebase.google.com/docs/functions/quotas
- Manage Cloud Functions: https://firebase.google.com/docs/functions/manage-functions
- Firebase launch checklist: https://firebase.google.com/support/guides/launch-checklist

## 17. Change log

### 2026-08-23

Created the original conservative portfolio/demo billing runbook.

### 2026-09-06

Documented the then-current five privileged Admin callable Functions and emulator-first development model.

### 2026-11-30

Updated the runbook against checkpoint `90524fe` to reflect the 22 callable exports, Node.js 22, current `maxInstances: 10`, separate GitHub Pages deployment, clean production dataset, production continuity requirements and current billing guidance. No billing change, deployment, production data operation or scaling change was performed.
