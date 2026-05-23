# Gradle verification (shared across Android skills)

Use this checklist after making build or migration changes unless a skill explicitly
requires a different command.

1. **Gradle sync** — Ensure the IDE or environment reports a successful sync.
2. **`./gradlew help`** — Confirms the Gradle wrapper and project configuration load.
3. **Assemble** — Run `./gradlew :app:assembleDebug` (or the module the user is
   migrating). Prefer a targeted assemble over a full monorepo build when possible.
4. **Tests** — Run only the test tasks relevant to the change (for example
   `./gradlew :app:testDebugUnitTest`), not the entire test matrix, unless the
   skill requires broader validation.

## Avoid by default

- **`./gradlew clean`** — Do not run unless the user asks or official migration
  docs require it. Clean builds waste time and are rarely needed to verify fixes.
- **Full `./gradlew build`** — Use only when the skill explicitly requires it or
  the change touches shared build logic affecting all variants.

## Stepped migrations

For multi-version migrations (for example Play Billing Library), verify each
intermediate major version with `./gradlew assembleDebug` before continuing to
the next version. Do not use `clean assembleDebug` between steps unless a release
note requires it.
