# Decision log

Newest first. Each entry: the decision, the why, and what would change our mind.

## 2026-12-13 — Stack: TypeScript, Next.js and Postgres
- **Decided:** NutriTrack is built in TypeScript with Next.js and Postgres, tested with Vitest and Playwright, hosted on Railway.
- **Rejected:** Python FastAPI with HTMX (recommended by Claude because Matt already runs FastAPI on Jarvis and it has fewer moving parts) and Django with HTMX (more framework magic, plus an admin site to lock down for constitution rule 1).
- **Why:** Matt's choice. Next.js makes richer phone UI such as swipe-to-delete easier, and agents have seen a lot of it. Accepted cost: more framework surface to review. _Matt to add his own reason here if it differs._
- **Revisit when:** Reviewing diffs is slowed by framework complexity, or the auth-on-every-route check (rule 1) is hard to prove in Next.js routing.

## 2026-12-13 — First factory slice: sign-in and targets
- **Decided:** The first feature through the Phase 2 forward pass is spec 001 Stories 1 (sign-in) and 2 (set daily targets). The planner takes only these two stories. Food logging (Story 3) is the second slice.
- **Why:** The first run should test the factory, not USDA. Stories 1 and 2 need no outside service or API key, and Story 2's worked example (2,390 kcal, 209 g protein, 239 g carbs, 66 g fat) gives exact numbers for locked acceptance tests. A failure can then be blamed on the planner, implementer or reviewer, not on USDA data. Rejected: sign-in plus logging one food (needs the USDA key, recorded responses and the most complex ranking rules in the spec) and sign-in plus a Railway deploy (little logic for the reviewer to check).
- **Accepted cost:** Matt cannot use the app after slice 1.
- **Revisit when:** The slice turns out too thin to exercise the planner (for example, the plan is trivially one task), or the loop works and slice 2 is due.

## 2026-12-13 — A gate is passed by telling the agent, not by editing a file
- **Decided:** Matt approves a spec or ratifies the constitution by telling the agent in the session. The agent records it with the date and "at Matt's instruction." Agents still never approve on their own judgment.
- **Why:** Matt cannot edit files in the app, and requiring him to would make the gate a bottleneck. The gate is his decision, not the keystrokes.
- **Revisit when:** An agent records an approval Matt did not mean to give. Then ask for a more explicit phrase.

## 2026-11-30 — Constitution rule 3: estimate marker is small, note is on demand
- **Decided:** Estimated values carry a small, consistent marker (such as "~"). The confidence note moves behind a tap or hover. Overridden values lose the marker.
- **Why:** The first draft required a clear marker and an inline confidence note. Matt said that would be a visual distraction. The marker is what protects against trusting a guess; the note is what clutters.
- **Revisit when:** Matt's visual check finds the marker is too easy to miss, or he catches himself trusting an estimate.

## 2026-11-30 — Standing roles wait for a merged feature
- **Decided:** Build only the forward pass first. No steward, feature-map keeper, monitor or observer until one feature has merged.
- **Why:** They watch things that do not exist yet. The report itself says to push one small feature through by hand before any large run.
- **Revisit when:** A feature has merged and the map or the product direction starts to drift.

## 2026-11-30 — Skills are canonical in `.github/skills/`
- **Decided:** The canonical skill file lives in `.github/skills/<name>/SKILL.md`. Claude Code gets a thin pointer in `.claude/skills/`.
- **Why:** The interview runs in Copilot CLI.
- **Revisit when:** Copilot CLI is confirmed to read `.claude/skills/`, which would make the pointers unnecessary.

## 2026-11-30 — `AGENTS.md` is the single instruction file
- **Decided:** Main instructions live in `AGENTS.md`. `CLAUDE.md` contains only `@AGENTS.md`.
- **Why:** Matt uses both Copilot CLI and Claude Code. Copilot CLI reads `AGENTS.md`; Claude Code reads `CLAUDE.md` and can import another file. One source stops them drifting.
- **Revisit when:** The two tools diverge enough that shared instructions stop working.

## 2026-11-30 — Copilot CLI is an interface, not a second reviewer
- **Decided:** Copilot CLI is one of the two tools Matt works through, and the spec interview runs in it. A different-model reviewer is a possible later experiment, not a current goal.
- **Why:** Matt's stated intent. Earlier planning wrongly treated it as a review anchor.

## 2026-11-30 — The main session is the orchestrator; interviews are skills
- **Decided:** No router agent. The interactive main session routes work and runs the spec interview as a skill. Subagents handle only non-interactive stages.
- **Why:** Subagents cannot ask the user questions (Claude Code's docs say so), and the interview needs Matt answering one question at a time.
- **Revisit when:** A trigger wakes the factory without Matt present. Then something has to route.

## 2026-11-30 — Use Spec Kit's layout, not its tooling
- **Decided:** Specs use Spec Kit's layout (`specs/NNN-name/spec.md`, a constitution, prioritized stories with given/when/then). We do not install Spec Kit yet.
- **Why:** Other tools can pick up the format later. Our interview is the part we want to learn from, so we write that ourselves.
- **Revisit when:** Planning begins. Spec Kit's plan and tasks steps are the first thing to try for the planner.

## 2026-11-30 — A constitution holds app rules, not factory rules
- **Decided:** `.specify/memory/constitution.md` holds rules about the product (auth, estimates labeled, export). Rules about how the factory behaves live in `AGENTS.md`.
- **Why:** The planner and reviewer check plans and diffs against the constitution. Mixing factory rules into it would make those checks meaningless.
