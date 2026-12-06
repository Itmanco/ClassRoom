# Internationalization

**Last reviewed against source:** 2026-12-05

**Source checkpoint:** `0e76220` (`main`; `src/i18n/index.js`, `LanguageSelector.vue`, EN/JA catalogs, application bootstrap and seating export service)

This document separates **implemented behavior** from **proposed multilingual expansion**. Reviewing the source and catalogs is not a fresh lint/build/test run, a production readiness certification or a language release.

## Overview and current language support

ClassRoom uses Vue I18n (`createI18n`, `legacy: false`) with two statically imported catalogs:

```text
src/i18n/
├── index.js
└── locales/
    ├── en.json
    └── ja.json
```

- **Implemented languages:** English (`en`) and Japanese (`ja`).
- **Default and fallback:** English (`en`), including for missing translation keys.
- **Not implemented:** Spanish (`es`), Italian (`it`) or a configurable registry of additional languages.
- `src/main.js` installs the i18n plugin on the Vue app.

A source-level catalog comparison at this checkpoint found **956 leaf translation keys in each EN/JA catalog**, no missing paths on either side and no differences in simple `{name}` interpolation placeholder sets. This is a limited static consistency check, **not** a complete translation-quality, pluralization, rendering or test-suite audit.

## Initial locale selection and persistence

In `src/i18n/index.js`, initial locale selection follows this priority:

1. A supported saved value from `localStorage` under `classroom-language`.
2. The base of `navigator.language` (lowercased, split at `-`) if supported.
3. English otherwise.

Current examples:

```text
ja-JP → ja
en-US → en
es-CO → en  (Spanish is not registered yet)
it-IT → en  (Italian is not registered yet)
```

Calling `setLocale(locale)` accepts only configured locales, updates `i18n.global.locale.value`, saves the selection in local storage and updates `document.documentElement.lang`. Unsupported values are ignored with a console warning. The current language preference is **local to the browser**, not a persisted school or user-profile setting.

`src/components/LanguageSelector.vue` currently has **two hardcoded choices** (`en` and `ja`). It does not automatically discover newly added catalogs; extending the selector is required when adding languages under the present implementation.

## Current UI coverage

The existing translation catalogs cover the modern application including:

- Login, profile, settings, language selector and navigation.
- Dashboard, school selection and no-school flows.
- Students, Courses, Buildings, Rooms and Classes.
- Class Workspace, enrollments, seating plans and planning UI.
- Admin Console, school/user administration and membership management.
- User create/edit/archive/reactivate workflows and account status messages.
- Activity Log filters, details, actions and translated changed-field labels.
- Inactive-account screen.

The old Classroom/Home UI has been removed and is no longer a localization concern. **Catalog coverage is not proof that every visible string is translated**: hardcoded export text and some raw service or platform errors still need review.

## Translation architecture and responsibility boundaries

### Components

Components translate presentation text using keys from the active catalog:

```vue
{{ $t("navigation.students") }}
```

Dynamic messages use interpolation:

```js
this.$t("example.key", { value })
```

Keep the **same semantic translation keys** across every supported catalog. Use language-specific text only at the display boundary, not in stored identifiers or business rules.

### Services, Cloud Functions and Firebase

Services and Cloud Functions should validate operations and return stable technical/domain errors or codes; they should **not** import Vue I18n or determine a user's display language. UI layers should map known codes to localized messages. This is a design rule, not a claim that all existing error paths already use stable codes. Firebase Authentication errors, raw service/domain errors and browser-native validation are still areas for localization review.

Adding a UI language does **not normally require** changing Firebase Authentication, Firestore document schemas, security rules, seating-engine logic or reservation algorithms. New country-specific product requirements are a separate matter and must be assessed independently.

### Seating Engine

The engine returns structured objectives and violations, not translated end-user sentences. The UI translates explanations in the active locale. Engine quality labels are internal English heuristics; callers should localize any displayed labels rather than embed translations in engine logic.

## Adding or changing user-visible text (current EN/JA workflow)

1. Add or update a key in `src/i18n/locales/en.json`.
2. Add or update the corresponding key in `src/i18n/locales/ja.json`.
3. Use `$t(...)` or the Composition API `t(...)` rather than hardcoded text.
4. Check interpolation placeholders and context-sensitive terminology in both catalogs.
5. Run lint/build and test both languages, including errors, long strings and narrow layouts.

The project currently relies on these manual conventions; the one-time catalog comparison above is **not** an installed continuous translation-validation workflow.

## Planned expansion: Spanish, Italian and other languages

**Design objective:** retain **one ClassRoom application/codebase** and make new locales an additive configuration-and-translation task, avoiding separate language-specific branches, databases or deployment forks.

Spanish (`es`) and Italian (`it`) are **examples for future demos or releases**, not currently registered locales or promised deliverables. A proposed extension using the existing architecture would involve:

1. Add complete `es.json` and/or `it.json` catalogs using the English key structure as the initial reference.
2. Import/register these catalogs in `src/i18n/index.js` and include their codes in the supported-locale list.
3. Extend the language selector with translated language names and options for the new locales.
4. Check all catalog keys, placeholder parameters, plurals and locale-specific phrasing; validate education and administrative terminology with a proficient reviewer.
5. Exercise representative workflows in the selected locale; inspect overflow, errors, date/time displays and exports.
6. Mark a locale **demo-ready** or **production-ready** only after the applicable review checklist is met.

With these changes, the existing browser-language mechanism would select `es` for a browser such as `es-CO` and `it` for `it-IT` (unless a supported saved preference takes priority). **This is expected future behavior, not current behavior.** Base-language matching does not distinguish `es-CO` from `es-ES` or `it-IT` from other Italian regional variants; specialized variants would require a separate locale policy.

### Proposed centralized language registry and selector

As the language list grows, consider consolidating locale metadata (code, self-name, display-name key and enabled/demo status) into **one registry** shared by i18n setup and a data-driven selector. Today, supported locale codes and the selector's choices are maintained separately. Registry work is **proposed**, not implemented.

Lazy-loading translation catalogs may reduce initial bundle weight when many languages are added; current EN/JA catalogs are statically imported. Defer such optimization until measured need, keeping fallback behavior and load-failure handling explicit.

### Proposed translation validation

Before introducing more catalogs, add an automated nonmutating check for:

- Missing and extra translation keys relative to the reference catalog.
- Mismatched interpolation variables and relevant plural/message structures.
- JSON parsing errors and empty/untranslated placeholder values.
- Missing language names and invalid supported-locale registration.

Static checks supplement, rather than replace, human translation review and browser-based visual tests. They are **not yet present as an established CI gate** at this checkpoint.

## Interface language versus regional and school settings

**Design principle:** the user's chosen interface language must remain independent of the school's configured time zone, scheduling rules and stored identifiers. For example, a Spanish-speaking teacher working at a Japanese school should be able to select Spanish without changing that school's Japanese scheduling time zone.

- Do not translate or change Firestore IDs, role codes, reservation status codes, audit action codes or planning-violation identifiers.
- Preserve canonical scheduling timestamps and school-level time zone rules; changing locale must not reinterpret or mutate reservation data.
- Localized date, time and numeric **display formatting** should be handled at presentation/export boundaries with a deliberate locale policy. This is a future audit/improvement, not verified comprehensive behavior today.
- Locale selection is currently browser-wide; per-user or per-school language defaults would be separate future features requiring explicit product decisions.

## Multilingual demo and release preparation (proposed procedure)

For an international demo:

1. Choose the target locale(s) and assess whether the required workflows have translated, reviewed strings.
2. Add/register the catalogs and language selector choices, or use an approved future registry.
3. Prepare **synthetic** demonstration data; do not import legacy/emulator student records into production or reset a live database to switch languages.
4. Run the agreed validation, lint/build and representative login, admin, teacher, student, seating and scheduling smoke tests in each target language.
5. Review overflow, mobile/narrow screens, forms, error paths, export content and regional formatting.
6. Record demo readiness separately from production readiness and obtain normal approval before deploying.

A language is **demo-ready** when the intended demonstration paths have credible translations and have been checked. **Production-ready** requires substantially broader workflow, accessibility, terminology, exception/error, export and regression review. Merely adding a JSON catalog does not establish either state.

This is a repeatable future workflow, **not a current one-click multilingual demo/build generator**. Different language catalogs can coexist in one deployment; creating separate builds is optional and should be justified by product requirements rather than language alone.

## Excel export and non-UI localization

`src/services/seatingPlanExportService.js` still includes hardcoded printable text such as `"Teacher"`, `"WHITEBOARD"` and the worksheet name `"Seating Plan"`. Some caller-supplied information, including the main-teacher label, is already passed into the export path, so the entire export should **not** be described as wholly untranslated. A systematic review is needed to pass localized labels and formatting into workbook creation without coupling the export service directly to Vue I18n.

Apply the same review to downloaded filenames, platform-generated dialogs and validation messages, and document which strings are intentionally invariant.

## Rules

- Keep translation-key structures aligned across **all supported** locales.
- Do not translate stored IDs, role/status codes or domain identifiers.
- Do not store localized planning violations; translate them at the UI boundary.
- Do not introduce one-language-only Admin or security-related content.
- Prefer stable backend error codes and explicit UI-side localization.
- Keep interface locale separate from school time zone and business data.
- Distinguish implemented locales from planned options and distinguish demo review from full production localization.
- Do not silently change application behavior, localization configuration or deployment settings during a documentation-only update.

## Remaining work and roadmap

**Existing EN/JA completion:**

- [ ] Friendly localized Firebase Authentication errors and raw domain/service errors.
- [ ] Browser-native validation and presentation-layer date/time/number formatting audit.
- [ ] Complete Excel export labels and formatting localization.
- [ ] Final Japanese terminology review and representative bilingual screenshots.
- [ ] Long-string, mobile/narrow-screen and relevant accessibility checks.

**Expansion infrastructure (proposed, not implemented):**

- [ ] Add and enforce automated translation-key and interpolation validation.
- [ ] Decide whether to introduce a centralized locale registry and dynamic language selector.
- [ ] Consider lazy-loaded catalogs if bundle size justifies them.
- [ ] Write and test a standard locale onboarding/demo-readiness checklist.
- [ ] Evaluate Spanish and Italian catalogs only when a demo/release scope is approved.
- [ ] Consider regional variants and per-user locale preferences only with explicit requirements.

The implementation and language-release work above remain future tasks. No application code, additional catalogs, test suite, Firebase settings or deployment was changed by this documentation review.
