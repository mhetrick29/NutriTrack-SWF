# NutriTrack Constitution

**DRAFT.** These come from the version 1 draft and the lessons of the Jarvis security audit. Matt edits and ratifies. Until he does, treat them as proposed.

Every spec, plan and diff must respect these rules. A spec or plan that cannot is not approved until Matt amends the rule or the spec. This file is amended rarely, and each amendment is logged in `docs/decisions/log.md`.

This file holds rules about **the app**. Rules about how the factory behaves are in `AGENTS.md`.

## Rules

1. **Auth on every route.** No endpoint, page, API or admin path is reachable without authentication. There are no "temporary" exceptions.
2. **Spend limit before first run.** A spend limit is set on every model API before the app first calls it. Rate limits protect any route that triggers a model call.
3. **Estimates are labeled as estimates.** Any nutrition value that was inferred, not read from a trusted source, is shown with a clear estimate marker and a confidence note. The app never presents an estimate as a measurement.
4. **The user owns their data.** Every entry can be edited and deleted. All of a user's data can be exported at any time in a documented, open format.
5. **No medical advice.** The app reports and summarizes what was logged. It does not diagnose, prescribe or tell a user to change medication or treatment.
6. **No work data.** Nothing from Matt's employer is ever used as input, test data or example.
7. **No secrets in the repo.** Keys and tokens are read from the environment, never committed.
8. **Failures are visible.** When something fails (a model call, a save), the user sees it and nothing is silently dropped.

## Ratification

- Proposed: 2026-11-30
- Ratified by Matt: _not yet_
