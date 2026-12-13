# Lessons

What failed, what we learned. Add an entry when something goes wrong. Change an agent or skill definition only when the same defect shows up a second time.

Format: date, what happened, which stage and cause, what would change our mind.

## From the first spec-writer run (2026-12-13)

One occurrence each. Change `.github/skills/spec-writer/SKILL.md` only if one recurs.

- **Batching small questions worked better than one at a time.** Matt answered a batch of six minor decisions in one reply and said he liked it. The skill says never to batch. Consider letting it batch minor questions that have a recommended default, while keeping big decisions one at a time.
- **The interview raised conflicts with the constitution well, but the constitution needed edits.** Rules 3 (estimate labels), 2 (spend limit) and 6 (work data) all changed during the interview. A strawman constitution is fine to start from, but ratify it before the interview ends, or the spec is checked against rules that keep moving.
- **A "P1 stories are independently demoable" rule broke on deployment.** The deploy story depends on every other story. Revisit whether the standard should allow a labeled "built last" story.
- **Matt's answers sometimes left a gap.** "Rolling 24 hours" and "defer auth" each meant two things. Re-asking resolved them. The skill's instruction to push back on vague wording did its job here.
- **A long interview ran across several days.** Decisions lived only in the conversation until the spec was written. If an interview may span sessions, save running decisions to a file.

## Carried in from the founding conversation

These are from `docs/decisions/001-conversation-report.md`, kept here so agents read them.

- **Check the repo before reasoning about it.** Wrong assumptions about hosting and data were settled only when the code was audited.
- **A trigger still needs something awake.** "No server needed" was wrong. Name where the wake-up lives.
- **Brainstorming is not executing.** Ask about the why before designing.
- **Don't write an agent before the orchestrator shape is decided.** A spec-writer written first could not have interviewed Matt as a subagent.
- **Open endpoints plus a model key can burn money.** Auth on every route and a spend limit before the first run.
- **Swapping models mostly changed nothing.** The definitions and harness are the bigger lever. Model swaps are mainly a sensitivity test.
