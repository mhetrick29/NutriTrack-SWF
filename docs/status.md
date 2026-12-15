# Status

Last updated: 2026-12-13

## Where we are

**Phase 0 (foundation): done.**

**Phase 1 (spec writer): done.** The first interview produced `specs/001-nutritrack-first-app/spec.md`. **Approved 2026-12-15**, and the constitution was **ratified** the same day, both at Matt's instruction. Gate two is passed.

## Next

1. **Phase 2 design.** Decide the planner, implementer and reviewer, and how acceptance tests are derived from the spec's scenarios and locked against edits by the implementer. Plan how the 7 P1 stories are ordered and built one at a time.
2. **Matt's setup tasks.** Request a USDA API key. Have a Railway project ready for the deploy step. Turn on branch protection for `main`.
3. Push one small story through the whole forward pass by hand, tracking cost, before any larger run.

## Not started

- Phase 2: planner, implementer, reviewer, locked acceptance tests, run log with cost.
- Phase 3: standing roles, a wake-up trigger, seed evals, the deployment agent.
- Later specs: barcode scanning, natural-language entry, notifications.

## Parked

- **Mastra** (github.com/mastra-ai/mastra): Matt flagged it as an interesting factory idea on 2026-11-30. Not yet read. Revisit after the first spec; ask Matt what caught his eye before reading.
- **Deployment agent.** Matt wants one in future. The design from the founding report is that the factory prepares a release and Matt presses the button. Until then Matt deploys by hand.

## Open questions

See the end of the spec for the app. For the factory, see the list at the end of `docs/decisions/001-conversation-report.md`. Settled so far: orchestrator shape and tool split (see `docs/decisions/log.md`).
