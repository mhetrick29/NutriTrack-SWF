# Status

Last updated: 2026-12-13

## Where we are

**Phase 0 (foundation): done.**

**Phase 1 (spec writer): first run complete.** The `spec-writer` interview ran in Claude Code and produced `specs/001-nutritrack-first-app/spec.md`, status **Draft**. It is not ready to approve: it has open questions and facts to verify (see the end of the spec).

## Next

1. Matt answers the 3 remaining open questions at the end of `specs/001-nutritrack-first-app/spec.md` (6 of 9 earlier ones are resolved).
2. The remaining facts are checked during planning and building (USDA key, license and rate limits, brand field, generic data types, Railway backups).
3. Matt ratifies the constitution (`.specify/memory/constitution.md`) and approves the spec. That is gate two. Matt cannot edit files in the app, so he must tell Claude explicitly to record each.
4. Then Phase 2: planner, implementer and reviewer, with locked acceptance tests derived from the spec's scenarios.

## Not started

- Phase 2: planner, implementer, reviewer, locked acceptance tests, run log with cost.
- Phase 3: standing roles, a wake-up trigger, seed evals, the deployment agent.
- Later specs: barcode scanning, natural-language entry, notifications.

## Parked

- **Mastra** (github.com/mastra-ai/mastra): Matt flagged it as an interesting factory idea on 2026-11-30. Not yet read. Revisit after the first spec; ask Matt what caught his eye before reading.
- **Deployment agent.** Matt wants one in future. The design from the founding report is that the factory prepares a release and Matt presses the button. Until then Matt deploys by hand.

## Open questions

See the end of the spec for the app. For the factory, see the list at the end of `docs/decisions/001-conversation-report.md`. Settled so far: orchestrator shape and tool split (see `docs/decisions/log.md`).
