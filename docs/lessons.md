# Lessons

What failed, what we learned. Add an entry when something goes wrong. Change an agent or skill definition only when the same defect shows up a second time.

Format: date, what happened, which stage and cause, what would change our mind.

## Carried in from the founding conversation

These are from `docs/decisions/001-conversation-report.md`, kept here so agents read them.

- **Check the repo before reasoning about it.** Wrong assumptions about hosting and data were settled only when the code was audited.
- **A trigger still needs something awake.** "No server needed" was wrong. Name where the wake-up lives.
- **Brainstorming is not executing.** Ask about the why before designing.
- **Don't write an agent before the orchestrator shape is decided.** A spec-writer written first could not have interviewed Matt as a subagent.
- **Open endpoints plus a model key can burn money.** Auth on every route and a spend limit before the first run.
- **Swapping models mostly changed nothing.** The definitions and harness are the bigger lever. Model swaps are mainly a sensitivity test.
