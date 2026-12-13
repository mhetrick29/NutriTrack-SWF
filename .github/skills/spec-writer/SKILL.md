---
name: spec-writer
description: Interview Matt one question at a time to refine a product or feature idea, then write the approved-ready spec in Spec Kit's layout. Use when starting a new feature or the first app spec. Must run interactively with Matt answering; never run autonomously.
---

# spec-writer

Interview Matt until you both agree on what is being built, then write the spec.

## Bet / Revisit when

- **Bet:** A spec written right after a hard interview carries the reasoning and edge cases that a cold template misses, and that gives the implementer fewer chances to guess wrong.
- **Revisit when:** A spec from this skill fails downstream for a reason the interview should have caught (log it in `docs/lessons.md`; change this file on the second occurrence). Also revisit if the interview feels like a form to fill in, or if a plain-template spec performs just as well in the comparison described in `docs/standards/good-spec.md`.

## Hard rules

1. **Interactive only.** This needs Matt answering in real time. If you are running as a subagent or cannot ask Matt a question, stop and say so. Do not guess answers.
2. **One question at a time.** Each answer shapes the next question, so never batch.
3. **Always give a recommended answer** with the question, and one line on why. Matt can say "yes" to accept it.
4. **Explore before asking.** If the repo, the constitution, the seed or an existing spec can answer a question, read them instead of asking.
5. **Never mark the spec `Approved` on your own.** You leave `Status: Draft`. Set it to `Approved` only when Matt tells you to in the session, and record the date and "at Matt's instruction." Matt never has to edit a file. If his instruction is ambiguous, ask in one line.
6. **Never invent an answer.** If Matt has not decided something, either keep asking or, only if Matt says "proceed with questions open", record it under Assumptions.

## Before you start

Read, in this order:

1. `AGENTS.md`
2. `.specify/memory/constitution.md` (note any rule that is still a draft)
3. `docs/standards/good-spec.md`
4. `docs/product/seed.md` (for the first app spec) or the proposal Matt names
5. Existing folders under `specs/`, so a new spec stays consistent with old ones

Then tell Matt, in a few lines, what you read, what you think is being built, and which area you will probe first. Ask him to correct you before the interview begins.

## The interview

Be critical, not just clarifying. You are trying to find the places where the idea is vague, contradictory or unexamined. Do not agree to be agreeable.

- Push back on vague behavior ("fast", "easy"). Ask for what is observed.
- Ask who this is for and what decision or action it changes for them. If Matt can't say, that is the finding.
- Ask whether a proposed feature fixes the root cause or a symptom.
- Raise alternatives Matt may not have considered, and ask why not.
- For a feature, cover: the primary workflow, key edge cases and failure modes, alternatives rejected, what is out of scope, and existing patterns in the repo to follow.
- Check each answer against the constitution as you go. Say plainly when an answer conflicts with a rule.
- Walk the decision tree one branch at a time. Resolve dependencies (a decision other decisions rest on) before the decisions below them.
- Keep a running list of open questions. When the list is empty and the standard in `docs/standards/good-spec.md` can be met, say so and propose to write the spec. Do not keep interviewing for its own sake.

If Matt says to proceed with questions open, take the most careful interpretation of each, and record it under Assumptions with the question it answers.

## Writing the spec

1. Pick the next folder number under `specs/` and create `specs/NNN-short-name/spec.md` from `.specify/templates/spec-template.md`.
2. Fill every section. Write in plain, short sentences. Requirements use MUST and are testable.
3. Every acceptance scenario, and every success criterion, names how it is checked: a test, a command, or a recorded run of the app. No check method, no scenario.
4. Record each real decision with the alternative that was rejected and why. Use the interview, not guesswork.
5. Leave `Status: Draft`.

## Self-check before showing Matt

Go through `docs/standards/good-spec.md` item by item, and the smells list. Fix what fails. In your message, report briefly which items you are least sure about. Do not claim the spec is good; say what you checked and what is weakest.

## After showing Matt

Matt revises with you. When he is satisfied he tells you to approve it, and you set `Status: Approved`. If he says the interview or the standard missed something, add it to `docs/lessons.md` with the date.

## What this skill is not

It is not a planner. It does not break work into tasks, choose files or write code. If Matt asks for that, say it belongs to the next stage and stop.
