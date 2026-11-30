# Status

Last updated: 2026-11-30

## Where we are

**Phase 0 (foundation): done.** Repo conventions, decision record, status and lessons files.

**Phase 1 (spec writer): drafted, untested.** The `spec-writer` skill, the spec template, a strawman "good spec" standard and a draft constitution exist. None has been run yet. The skill has not been tried in Copilot CLI.

## Next

1. Matt reviews and edits `docs/standards/good-spec.md` and `.specify/memory/constitution.md`. Both are strawmen; the real standards are in Matt's head.
2. Run the `spec-writer` skill in Copilot CLI on the NutriTrack seed (`docs/product/seed.md`). Output goes to `specs/001-<name>/spec.md`.
3. Matt approves the spec. That is gate two.
4. Note in `docs/lessons.md` what the interview got wrong or missed. That feedback improves the skill.

## Not started

- Phase 2: planner, implementer, reviewer, locked acceptance tests, run log with cost.
- Phase 3: standing roles, a wake-up trigger, seed evals.

## Parked

- **Mastra** (github.com/mastra-ai/mastra): Matt flagged it as an interesting factory idea on 2026-11-30. Not yet read. Revisit after the first spec; ask Matt what caught his eye before reading.

## Open questions

See the list at the end of `docs/decisions/001-conversation-report.md`. Settled so far: orchestrator shape and tool split (see `docs/decisions/log.md`).
