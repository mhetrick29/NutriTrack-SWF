# NutriTrack-SWF

This repo has two jobs:

1. **A personal software factory.** A set of agents, skills and gates that take an idea to merged code. Building it is how Matt learns what a factory needs: feedback loops, craft standards, cost and model-choice visibility, and above all the planning and spec stage that most factories skip.
2. **The app it builds.** NutriTrack, a personal food & nutrition tracker.

The factory is the main experiment. The app is its test subject.

## Operating rule

**Agents propose. Matt decides.**

Agents may suggest ideas, but they never start building one on their own. Three gates belong to Matt alone:

1. Accepting a proposal into the backlog.
2. Approving a spec, and ratifying the constitution.
3. Merging to `main` or deploying.

**How a gate is passed.** Matt passes a gate by telling the agent to, in the session. He never has to edit a file. The agent then records it, with the date and the note "at Matt's instruction." An agent never marks a spec `Approved` or ratifies the constitution on its own judgment, and never treats an ambiguous remark as a go-ahead. If it isn't clear, it asks in one line.

No agent pushes to `main` or holds deploy credentials. Branch protection on `main` is the real enforcement; this text is only the intent.

## How work is orchestrated

- **The main session is the orchestrator.** Whoever is running Copilot CLI or Claude Code, interactively, with Matt, routes the work.
- **Interviews run in the main session.** Subagents cannot ask the user questions, so anything that needs Matt answering live (the spec interview) is a skill the main session runs, never a subagent.
- **Subagents are for non-interactive stages** (planner, implementer, reviewer, later the standing roles). They take a brief and return a result.
- **Matt is the trigger.** Nothing wakes on its own yet. He starts each stage by hand, which also gives the gates for free.

## Interfaces and where instructions live

Matt uses **GitHub Copilot CLI** (the spec interview runs here) and **Claude Code**.

- `AGENTS.md` (this file) is the single source of truth for project instructions.
- `CLAUDE.md` imports this file with `@AGENTS.md` and holds nothing else.
- Skills live in `.github/skills/<name>/SKILL.md`. Where Claude Code needs one, `.claude/skills/<name>/SKILL.md` is a thin pointer to the canonical file. Never duplicate content.
- Unverified: whether Copilot CLI also reads `.claude/skills/`. If it does, the pointer files can go.

## The forward pass (idea to merged code)

| Stage | What it does | Runs as | Gate | Status |
|---|---|---|---|---|
| Proposal | Idea enters the backlog | Matt (steward agent comes later) | Matt accepts | manual |
| Spec | Interview Matt, write the spec | `spec-writer` skill, main session | Matt approves | **built (Phase 1)** |
| Plan | Break the spec into tasks mapped to acceptance checks | subagent | Every check maps to a task | not built |
| Implement | Code and tests on a branch, open a PR | subagent | Tests pass | not built |
| Review | Review the diff against the spec and constitution | subagent | Cannot edit tests or acceptance checks | not built |
| Merge / deploy | Ship | Matt | Matt presses the button | manual |

Standing roles (production monitor, observer, product steward, feature-map keeper) are deliberately **not built**. Build them only after a feature has gone through the whole forward pass and merged, because until then they have nothing to watch.

## Repo map

```
AGENTS.md                      this file
CLAUDE.md                      imports AGENTS.md
docs/
  status.md                    where we are, what's next
  lessons.md                   what failed and what we learned
  decisions/
    log.md                     short dated decisions, with the why
    001-conversation-report.md the report that started this repo
  product/seed.md              raw app ideas, treated as hypotheses
  standards/good-spec.md       craft standard: what a good spec is
.specify/
  memory/constitution.md       product rules every spec, plan and diff must respect
  templates/spec-template.md   the spec layout (Spec Kit format)
specs/NNN-feature-name/        one folder per feature; spec.md, later plan.md and tasks.md
.github/skills/spec-writer/    the interview-and-write skill
```

## Conventions

- **Bet / Revisit when.** Every agent or skill definition states its **Bet** (why it exists, what we're assuming) and **Revisit when** (what would make it obsolete). Put these in the body, not the frontmatter, since tools may reject unknown frontmatter keys.
- **Change a definition only when the same defect recurs.** One failure is an anecdote. Log it in `docs/lessons.md`; edit the definition on the second occurrence.
- **Record the why.** The code holds what exists. It does not hold what was rejected or why. Decisions go in `docs/decisions/log.md`.
- **Assumptions.** An agent records an assumption instead of asking only when Matt has explicitly said to proceed with questions open.
- **Cost.** Track cost per run from the first run. (A run log arrives with Phase 2.)
- **Plain language.** Write specs and docs so the implementer makes no significant design decision of its own.
- **No secrets in the repo.** API keys never go in files. Set a spend limit on any model API before its first use.
- **An external check.** Agents never grade only each other. Something they cannot edit (locked acceptance tests, Matt, or a different model) has to check their work.

## Current phase

See `docs/status.md`.
