# Status

Last updated: 2026-12-13

## Where we are

**Phase 0 (foundation): done.**

**Phase 1 (spec writer): first run complete.** The `spec-writer` interview ran in Claude Code and produced `specs/001-nutritrack-first-app/spec.md`, status **Draft**. It has no open questions left and is waiting for Matt's go-ahead to approve. A short list of facts is checked during planning (see the end of the spec).

## Next

1. Matt tells Claude to ratify the constitution and approve the spec (gate two). No open questions remain in the spec; it is still `Draft` until he says so.
2. Then Phase 2: planner, implementer and reviewer, with locked acceptance tests derived from the spec's scenarios.
3. Matt requests a USDA API key, and has a Railway project ready for the deploy step.

## Not started

- Phase 2: planner, implementer, reviewer, locked acceptance tests, run log with cost.
- Phase 3: standing roles, a wake-up trigger, seed evals, the deployment agent.
- Later specs: barcode scanning, natural-language entry, notifications.

## Parked

- **Mastra** (github.com/mastra-ai/mastra): Matt flagged it as an interesting factory idea on 2026-11-30. Not yet read. Revisit after the first spec; ask Matt what caught his eye before reading.
- **Deployment agent.** Matt wants one in future. The design from the founding report is that the factory prepares a release and Matt presses the button. Until then Matt deploys by hand.

## Open questions

See the end of the spec for the app. For the factory, see the list at the end of `docs/decisions/001-conversation-report.md`. Settled so far: orchestrator shape and tool split (see `docs/decisions/log.md`).
