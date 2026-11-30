# NutriTrack Constitution

**DRAFT.** These come from the version 1 draft. Matt edits and ratifies. Until he does, treat them as proposed.

Every spec, plan and diff must respect these rules. A spec or plan that cannot is not approved until Matt amends the rule or the spec. This file is amended rarely, and each amendment is logged in `docs/decisions/log.md`.

This file holds rules about **the app**. Rules about how the factory behaves are in `AGENTS.md`.

## Rules

1. **Auth on every route.** No endpoint, page, API or admin path is reachable without authentication. There are no "temporary" exceptions.
2. **Spend limit before first paid call.** Before the app first calls any paid service (for example a model API), a spend limit is set in that provider's account. Any route that triggers a paid call is rate-limited.
3. **Estimates are labeled as estimates.** Every inferred nutrition value carries a small, consistent estimate marker, such as a "~" before the number. A confidence note is available on tap or hover and is never shown inline. The app never presents an estimate as a measurement. A value the user has overridden is theirs and is no longer an estimate. The marker must be present on every estimated value; Matt checks that it is noticeable but not dominant.
4. **The user owns their data.** Every entry can be edited and deleted. All of a user's data can be exported at any time in a documented, open format.
5. **No medical advice.** The app reports and summarizes what was logged. It does not diagnose, prescribe or tell a user to change medication or treatment.
6. **No secrets in the repo.** Keys and tokens are read from the environment, never committed.
7. **Failures are visible.** When something fails (a model call, a save), the user sees it and nothing is silently dropped.

## Ratification

- Proposed: 2026-11-30
- Ratified by Matt: _not yet_
