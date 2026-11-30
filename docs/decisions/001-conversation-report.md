# Agents, software factories & the food app: conversation report

Nov 29, 2026 · Matt

> Saved verbatim from the report Matt pasted, reformatted as Markdown. This is the founding decision record. Later decisions that change it go in `log.md`, not here. The two companion docs it mentions ("Agents, software factories & where to invest time" and "Food & nutrition tracker: factory starter spec") are not in this repo; the second mixed factory and app ideas and was not a spec.

## Summary

This conversation started as "how do I organize all the agent and pet-project things I want to try" and ended with a working design for a personal software factory that builds a new food & nutrition app, plus a set of lessons about factories, evals and agent products that carry back to the work factory at Microsoft.

- **Time allocation:** the work software factory gets most of the time. Jarvis is a lab for architecture (memory, hosting, auth, chat), parked for now. Commercial agents (Duet, dots, Grok Bot) are optional. A personal factory project gives cost and model-choice intuition that work hides.
- **The keystone:** written-down craft standards, meaning what "good" looks like at each stage (a good spec, a good bug find, a good UI feature). Definitions, evals and feedback loops all depend on them.
- **Factory mechanics:** an agent definition is who, a skill is how, an automation is when something wakes the agent. Only the wake-up needs a machine that is on.
- **Starting point:** Warp's MIT-licensed factory examples are a well-liked design to fork and improve, run through Claude Code and GitHub Copilot CLI rather than on Warp. Factory.ai is not worth paying for, but its framing (automations, Missions) is useful.
- **What we add to Warp's design:** a product steward, a feature-map keeper, a production monitor, the "why" memory in repo files, per-stage craft standards, and a human-pressed deploy.
- **Operating rule:** agents propose; Matt decides. Agents can come up with ideas, but Matt answers the grill-me interview, approves the spec, and merges or deploys.
- **First milestone:** refine the first app spec with an interviewer, then have Claude Code build a local prototype where each acceptance scenario visibly passes or fails.
- **Constraint found late:** Claude Code subagents cannot ask the user questions, so the live interview must run in the main session. Decide the orchestrator shape before writing agent definitions.

Two companion docs hold earlier detail: "Agents, software factories & where to invest time" and "Food & nutrition tracker: factory starter spec."

## How it started: work, personal and public lanes

The opening problem: too many things to try (personal agents, software factories, pet projects, Claude Duet, OpenAI dots, Grok Bot), no clear pet project, and a nagging question of whether to invest at work or on personal time, given that work output never lands on a public GitHub.

### Constraints Matt named

- Work data cannot go into any other product.
- Jarvis is essentially a personal version of Duet or dots: fewer service connections, but on a free Hostinger VPS.
- Time is the scarce resource. If time is going into this, doing it at work is attractive because the tools are there and exploring them is part of the job.

### How we framed it: three lanes with different value

| Lane | What it gives you | What it can't give |
|---|---|---|
| Work | Real tasks, real standards, promotion stories, interview stories, the company's tools | Public proof; visible token cost; every model |
| Personal | Real cost on your own bill, any model, a safe sandbox for auth, hosting and memory | Real stakes and scale |
| Public | Thin proof of skill, such as a toy twin on synthetic data | Much on its own; check the IP policy first |

Where Matt landed: explore primarily at work, because the tools and the need are there, and use personal projects for the things work hides (token cost, model choice, the full architecture of an always-on assistant). Public proof is a by-product, not a goal to invest in separately.

## Jarvis: the hosting question and the audit

Matt asked whether a VPS is still the right home for Jarvis, since it is free but SSH and shell work is less comfortable. Rather than guess, Matt ran a Claude Code audit of the personal-assistant repo and pasted the results.

### What the audit found

- **Stack:** Python and FastAPI, Postgres 16, Redis and RQ workers, the Claude API, nginx with certbot, and two systemd services (pa-api, pa-worker) on the Hostinger VPS. Deploys run from GitHub Actions over SSH.
- **Hosting reality:** everything runs on the VPS. The deployment doc is stale and still describes Azure. There is no Railway config; Railway is used for Matt's other mini projects, not Jarvis.
- **Auth:** only /admin/* is authenticated, with the admin key compared using a plain `!=`. Briefing, item stats and config, the UI, the API docs, chat, item edits and deletes, sweep, and ingest are unauthenticated in code; ingest has a 10 per hour limit.
- **Secrets:** an untracked plaintext Anthropic key file sits in the repo folder. No OAuth or Gmail code exists.
- **Data safety:** backups are pg_dump to the same disk with 30-day retention, and the cron job is unverified. The database URL has no SSL mode. The health check is shallow.
- **Security checklist:** 0 of 94 items ticked.
- **Migration estimates:** app to Railway about 8 to 14 hours; Postgres stays put or moves in 1 to 3 hours.

**Decision:** do not work on Jarvis now. Hardening is parked (auth on every route, offsite backups, firewall check, a deeper health check). The one quick item worth doing is setting an Anthropic spend limit, because open endpoints plus a model key can burn money.

**Lesson carried forward:** "auth on every route from day one" and "spend limit before the first run" became requirements for the food app.

## The why behind all of it

When I started jumping to execution ("bake-offs" and fixes), Matt pulled us back to the why. It came out in three parts.

1. **Build a software factory inside Microsoft.** Figure out how to hook the pieces together, which feedback loops and gates are needed, and especially how to bring the planning, design and spec part of the SDLC into the factory. Most factories today start from a well-defined task and execute it; few help write the spec that leads to good execution.
2. **Use Jarvis as an architecture lab.** Get hands-on with how memory is structured, where things are hosted, how the chat interface works end to end, and what auth, privacy and security need to be in place.
3. **Get experience with agent products.** Setting up OpenClaw was fun even though the personal use cases were thin; in practice personal agents mostly help with travel exploration and to-do tracking.

The underlying gap Matt named: there is no system today for evaluating agent products against each other, or for evaluating a new model when it comes out. That matters for the work factory, and it is the shape of a likely interview question: "What is your system for evaluating agents and new models, and how do you test new products?"

## Matt's work factory, as it stands

- It was built to produce a report. The repo holds the report (the product) and the agent definitions for the factory, rather than using a factory-as-a-service like Warp or Factory.
- GitHub Copilot wrote most of the agent definitions, and Matt mostly trusted them.
- The model never came up while designing it. When models were swapped there was no functional difference in output, and working at an AI company means token cost and model routing stay invisible.
- Scheduled triggers depend on Matt's work computer being on.

Matt's loose model-evaluation habits today: how fast it is; bias for action vs brainstorming; how autonomous it is vs how often it asks clarifying questions; how specific asks need to be before it "gets it." Matt's observation: the right harness (hooks, memory, personality definitions) hides a lot of those differences.

## Evaluating agents, models and harnesses

**What good looks like is the missing piece.** Matt's realization: beyond the outcome goals of a factory (faster development, less human maintenance, higher reliability), there is no definition of good inside the implementation. What does a good bug find look like? A good UI feature? A good spec? These craft standards live in Matt's head. Bugs have some ground truth (did the fix hold, did it recur); UI leans on taste.

### Ideas we developed for evals

- **A test kitchen:** a fixed set of real tasks you re-run on every new model or product. Start from real failures, not invented ones.
- **Judge the product first,** then trace each defect to the stage and cause that introduced it. This mirrors Matt's UPE model (two axes: stage by cause).
- **Per-stage evals only where the end result is wrong.** For the spec stage, hold the implementer fixed and vary the spec writer. For a reviewer, plant bugs and measure recall.
- **Blind rubric, run twice,** and keep a taste layer separate from correctness.
- **Model swap as a sensitivity test.** If little changes, the definitions carry the quality. If a lot changes, they lean on one model's habits. Matt agreed the agent eval and the harness matter more than model comparison, and that swapping is mainly useful as this test.
- **Two views of a model:** bare-model (its native dispositions, like a dyno test) and in-harness (what you get, like a road test).
- **An external anchor:** agents should never only grade each other. Something outside the generating agents (tests they cannot edit, a human, a different model) has to check.

**Agents giving each other feedback.** Matt flagged this as the part still to figure out. Three kinds came up: handoff feedback inside a run, retrospective edits to definitions after a run, and product-level judgment. A definition should change only when the same defect recurs. Designing this, along with the "why we decided that" memory, is a parked follow-up to the work factory.

**Harness upkeep.** The harness (agent definitions, tools, memory) goes stale when the model, the standards or the product change, so it needs constant re-evaluation. Ideas:

- Give each instruction a **Bet** (why it exists) and a **Revisit when** (what would make it obsolete).
- Prune like human memory: when a belief is superseded, keep what changed and why rather than silently overwriting.
- Count harness upkeep against the maintenance the factory saves. Matt's framing: it's a different level of abstraction, maintaining the thing that lets you move faster instead of doing everything yourself.
- Keep a rejection log with "what would change my mind."

### Interview answer skeleton for "How do you evaluate agents, models and products?"

1. Define what good looks like for the task before testing.
2. Judge the product first, then trace failures by stage and cause.
3. Re-run a fixed set of real tasks on every new model or product.
4. Treat the model as swappable; compare bare-model and in-harness behavior.
5. Keep an external check so agents never grade only each other.
6. Log why something was rejected and what would change your mind.
7. Count cost and harness upkeep, not only quality.

Back each point with a real example from the work factory or Jarvis, such as the audit that found open endpoints.

## Software factories: what they are and where agents live

**Definition.** A software factory is a repeatable pipeline where agents do defined work and pass results through checks and review. Humans own the edges: intent, constraints, acceptance criteria and approval policies. One vendor (Qodo) put the key point well: a factory is only as good as the checks its generating agents cannot rewrite.

### Where agent definitions live

| Where | Example | What is stored |
|---|---|---|
| Files in your repo | GitHub Copilot custom agents (`.github/agents/NAME.md`, plus org, enterprise and user levels); Claude Code subagents (`.claude/agents/`) | Markdown with YAML frontmatter, versioned like code |
| Factory-as-code in your GitHub | Warp Factories (`factory.yaml` plus agent, skill, runner, automation, scorer and benchmark files) | Configuration only; run history and metrics live in Warp's app |
| Vendor-managed | Warp's default mode; Factory.ai | Definition or workflow sits in the vendor's app |

**Is "definitions in the repo" good?** Matt worried that repo-scoped agents can't have the human-ness of an OpenClaw, since per-agent context and memory are hard to stuff into one repo. He compared it to a team: a handful of people with different technical knowledge, all sharing some knowledge of the product. Where we landed: purpose-built agents don't need broad personal memory. Their definition, the repo, and a few shared files (decisions, lessons, specs) cover most of it. The part the code can't hold is why things were decided.

### Levels of abstraction for always-on agents and app builders

| Level | Examples | What you control and see | Who runs it |
|---|---|---|---|
| 1. Open-source harness on your hardware | OpenClaw | Everything; memory as Markdown; cron, webhook and message triggers | You, on an always-on machine; API billed by provider |
| 2. Factory infrastructure | Warp Factories | Definitions as code; any model or harness | Warp-hosted, self-hosted workers, or your CI |
| 3. Integrated platform | Factory.ai | Its own Droids, router, automations, Missions | SaaS, hybrid, on-prem, air-gapped |
| 4. Vendor cloud agents | Claude Duet, OpenAI dots, Grok Bot | You approve actions and read briefs; little visibility inside | Vendor's cloud computer; plan pricing (Grok Bot $200/month with Cursor Ultra; Duet waitlist on Pro, Max, Ultra) |
| 5. App builders | Replit, Lovable | Replit code always exportable; Lovable code editing on paid plans with GitHub sync | Subscription (Replit Core $20/month, Lovable Pro $25/month) |

**Where the waking-up lives.** Matt corrected me here: even a cron job or an on-trigger agent needs a server that's on. At work, the trigger is a scheduled automation that depends on his laptop. The options are your own machine, a server you run, a hosted runner (GitHub Actions, Warp cloud agents, CI), or a vendor's cloud computer. OpenClaw grew out of exactly this gap: agents that needed a CLI had nothing to wake them on rented compute. The earlier attempt to build NutriHome or the mindful app with agents stalled on this overhead, and hosted runners now remove the blocker.

## The food app factory design

**The project.** A brand-new personal food & nutrition tracker (not NutriHome, not the mindful app), built by a factory of agents. The point is twofold: ship something useful, and learn how a factory works where cost and model choice are visible. Photo-to-nutrients is a measurable AI feature that can be scored against meals with known nutrition.

**Draft product scope.** Candidate use cases: quick logging by photo, voice or text; "what should I eat next"; weekly pattern review; meal plan and grocery list; sharing with a coach or partner. Version 1 draft: log a meal fast, show the day and week, label estimates as estimates with a confidence note, edit and delete, export everything, auth on every route, spend limit on model APIs. Non-goals: social, medical advice, barcode database, wearables. Five scope questions are still open, starting with who the app is for.

**What Matt wants the factory to be.** Not a team that spins up once requirements are clear, but a team that is persistently on across all stages of the SDLC and understands the product's goals and design well enough to come up with and implement features with minimal steering.

**Is an orchestrator needed?** It splits into three jobs: a router (which stage is this work in), a run coordinator (handoffs within a run), and a product steward (holds goals and design, proposes what to build). The first two exist in most open-source factories. The steward is the missing layer.

**The approval rule.** Matt was clear: "I don't want agents to just go off and figure out that they want to build something, and go build it, and then push it." So agents propose and Matt decides. Three gates only Matt passes: accepting a proposal into the backlog, approving a spec, and merging or deploying. No agent holds push rights to main or deploy credentials. Agents may come up with ideas, but Matt does the answering in the grill-me interview.

### Roster

| Agent | Job | Gate |
|---|---|---|
| Spec writer | Interviews Matt grill-me style, writes the spec | Matt approves the spec |
| Planner | Breaks the spec into tasks mapped to acceptance checks | Every check maps to a task |
| Implementer | Writes code and tests on a branch, opens a PR | Tests pass |
| Reviewer | Reviews the diff against the spec; seeded-bug recall tracked | Cannot edit tests or acceptance checks |
| Observer | Reads run traces and the defect log; proposes PRs to definitions | Only when a defect recurs; Matt merges |
| Product steward | Holds the brief, principles, backlog, decision log; proposes features with a "what would change my mind" line | Matt accepts or rejects |
| Production monitor | Watches performance traces and errors while the app runs | Read-only; findings go to the steward as proposals |
| Feature-map keeper | Owns the map of every feature, how a user gets there, what it should do; updates by PR after each merge | Matt merges; reviewer checks the map against the diff |

Start with the steward and keeper as one agent and split them if the map goes stale. The observer watches the factory; the monitor watches the app. Neither acts on what it sees.

### Forward pass vs standing roles

- **Forward pass** (idea to merged code): steward proposal, spec writer, planner, implementer, reviewer. Per-feature testing lives here because acceptance checks come from the spec.
- **Standing roles** (after a merge): monitor, observer, keeper, steward. They watch and propose; they don't build.
- **Gaps not yet designed:** deployment (the factory prepares a release, Matt presses the button), upkeep of the whole test suite over time, and maintenance such as dependency updates and security patches. Each needs a definition of good before it gets an agent.

**Status and lessons files.** The existing repo's status and lessons files are logs, not agents. In the factory they become inputs: the steward reads them before proposing and proposes updates after each merge. The feature map is a different kind of file, because it says what the product should do, so a mismatch with the code becomes a proposal.

**Memory.** Matt's point: the codebase is the memory. It holds what exists. It doesn't hold why something was chosen, what was rejected, or what failed, so the decision log, specs, status and lessons files carry that. Per-agent memory can likely stay small: the definition plus a lessons file. That is a hypothesis to test.

**First milestone.** Matt and an interviewer refine the first app spec together, then a Claude Code session builds a local prototype. Done when it runs locally and each acceptance scenario visibly passes or fails. Before any large run, push one small feature through the whole forward pass by hand, so failures can be traced to a stage.

## Spec tooling: grill-me, Spec Kit and alternatives

Matt raised that spec-writing tools like "grill me" exist to refine ideas and write good specs. This connects directly to the gap he named in most factories: they start from a well-defined task.

**Grill-me.** A tiny Claude Code skill from Matt Pocock that flips the interview direction: the AI interrogates the human until both agree on what is being built. Its core is about three sentences: interview relentlessly about every aspect of the plan, walk each branch of the decision tree resolving dependencies one by one, and ask one question at a time with a recommended answer. Variants add "if the codebase can answer the question, explore it instead of asking." One variant states it must never run autonomously, because the loop needs a human answering in real time. Specs written right after a grilling carry the reasoning and edge cases; a cold spec is a template.

### Spec-driven development tools

| Tool | What it is | Our take |
|---|---|---|
| GitHub Spec Kit | CLI and templates with checkpoints; commands constitution, specify, plan, tasks, implement, converge | Use its spec layout so other steps and tools can pick it up |
| OpenSpec | Iterative, tool-agnostic, spec stays alive after the build (spec-anchored) | Read for ideas |
| BMAD | Brief, PRD and architecture before stories; multi-agent; the heaviest | Too heavy to start |
| Kiro | AWS IDE with specs built in | Ties you to their environment |

Spec Kit's layout (from third-party descriptions, since the README doesn't list it): one numbered folder per feature under `specs/` (for example `specs/001-feature-name/`) holding `spec.md`, with `plan.md` and `tasks.md` added by later steps, and a project-wide `constitution.md` under `.specify/memory/`. The spec template has prioritized user stories (P1, P2, P3) with given / when / then acceptance scenarios, edge cases, functional requirements (FR-001: system MUST ...), key entities, and measurable success criteria. The README doesn't say how its commands run under Claude Code.

### What we decided

- Our spec writer uses a grill-me interview and outputs in Spec Kit's format, so the rest of development can run with it. Everything from spec to merged code is the forward pass.
- Agents can propose ideas, but a human answers the grilling. The path: steward or monitor proposes, Matt accepts into the backlog, the interviewer grills Matt, Matt approves the spec, then planning starts.
- Spec Kit's plan and tasks steps overlap with our planner. Using Spec Kit's stages first, and replacing one only when its output disappoints, would cut the first milestone down to the interview plus Spec Kit. The trade-off is learning less about those stages.
- A cheap test of the approach: hold the implementer fixed, give it a grilled spec and an ungrilled spec for the same feature, and compare.

## Warp Factories: what we learned

Matt read the Warp docs extensively and shared the examples repo and the configuration page. The conclusion: Warp's examples are good enough to use as our starting agents and modify over time, rather than writing our own from scratch.

### How Warp's factory works

- **Definition as code:** a versioned tree rooted at `factory.yaml`, with `agents/<name>/agent.md` (YAML frontmatter plus Markdown instructions), skills as directories with a `SKILL.md` (shared in `skills/`, per-agent in `agents/<name>/skills/`, or referenced from another repo), plus `automations/`, `runners/`, `routers/`, `scorers/`, `benchmarks/` and `webhooks/`.
- **Where it lives:** Warp-managed by default, or your own GitHub on paid plans, where merges to main update the factory.
- **Roles:** FOREMAN, TRIAGE, SPEC, IMPLEMENT, REVIEW, VERIFY or CUSTOM. Every factory has exactly one foreman. The foreman routes work and talks to the requester; it never does the work itself. A default "lifecycle worker" carries one change through triage, planning, implementation and review in a single conversation, the opposite of one agent per stage.
- **Flow:** intake, foreman, triage, plan if needed, a human review of the plan (default policy), build, review. The lifecycle diagram also shows spec, verify, ship and monitor. One guide uses GitHub labels as the state machine (new issue, ready-to-spec, ready-to-implement), with a human setting the label after reviewing the spec.
- **Gates:** a plan-review gate waits for a human answer. Merge rights come from repository permissions and branch protection, never from workflow policy.
- **Improvement loop:** scorers classify runs against your own criteria, benchmarks compare configurations on the same tasks (Warp's page cites cost per PR falling from about $80 to about $30, a vendor claim), and self-improvement proposes definition changes as PRs for human review.
- **Triggers:** Slack, Teams, GitHub, GitLab, Azure DevOps, Linear, Jira, schedules, webhooks, and the Factory MCP (a possible bridge from a local coding agent).
- **Compute:** runs execute on Warp-hosted compute by default. Runners set OS, image and size; workerHost points at Warp or a connected self-hosted worker. Deployment options listed: Warp-Hosted, Self-Hosted, Hybrid.
- **Memory:** run history, work items and metrics live in Warp's web app, not the definition. Nothing read describes memory carried across runs.
- **Access:** Early Access, by request. Free credits are offered to teams of 10 or more engineers. Pricing not found.

### The examples repo (MIT)

| Example | What it shows | Why it matters to us |
|---|---|---|
| 00 default agents | The five default agents, prompts and models | Baseline roster |
| 01 single-repo quickstart | Foreman routes labeled issues to an implementer that opens a PR | Smallest working factory |
| 02 SDLC issue to PR | Triage, spec, implement, review; custom agents, models, compute, skills, automated scoring | Closest base for our roster |
| 03 multi-harness | Warp coordinates, Claude Code implements, Codex reviews | Different model reviewing is a cheap external anchor |
| 04 code review only | One agent as foreman and reviewer | Smallest review loop |
| 05 UI verification | Agent runs the app in a browser; screenshots and recordings | Per-feature check against the running app |
| 06 common automations | CI failure triage, weekly dependency audits, docs checks on push | Covers part of our maintenance gap |
| 07 self-hosted worker | Quickstart on your own infrastructure | Option for running on a machine we control |
| 26 product change implementation | Spec, human approval, implementation, review on one PR | Our forward pass with the approval gate |

Others cover Slack, Linear, Jira and GitHub-assignment intake, a monorepo product, and related services. To use one, copy its directory into your repo, follow its customization checklist, and validate with the included script.

### Warp's spec agent (the file Matt shared)

- **Purpose:** reduce ambiguity before work starts, capture constraints and trade-offs, align product, design and engineering, and create a durable reference.
- **Procedure:** seed context from the issue and code, interview, choose product spec, tech spec or both, commit to a draft PR, get approval, revise on the same branch.
- **Interview style:** critical, not just clarifying. Push back on vague behavior, ask whether the fix hits the root cause or the symptom, raise alternatives not considered. For a feature: primary workflow, key edge cases and failure modes, alternatives rejected, out of scope, existing patterns to follow. If told to proceed with questions open, take the most careful interpretation and record it as an assumption.
- **Spec content:** self-contained, so the implementer makes no significant design decision. Plain language in the spirit of Simplified Technical English. Decisions with alternatives. Validation criteria are the most important part, and each names how it is checked (a test, a command, or video proof for UI).
- **Constraint:** it cannot talk to the user; questions relay through the orchestrator, so it batches them.

**What we adopt and skip from it.** Adopt the critical interview, recorded assumptions (only when Matt says proceed), self-contained specs, plain-language rules and validation criteria with a check method. Skip the batching (in a live session one question at a time is better, since each answer shapes the next) and the PR label and attribution plumbing.

### What Warp's design doesn't give us, so we add it

- A product steward. The foreman routes; nothing holds product direction or proposes features.
- A feature-map keeper that keeps every feature, path and expected behavior in sync with the code.
- A production monitor. Monitor appears in the lifecycle diagram, but no example we saw defines that agent.
- The why memory in repo files, since run history lives in Warp's app.
- Craft standards per stage, which scorers need as criteria.
- A human-pressed deploy, test-suite upkeep, and the rest of maintenance beyond example 06.

## Factory.ai: the framing we keep without buying

**What the software factory page describes.** "Signal in, software out, humans govern." Components: Droid CLI and Desktop, Droid Computers for coordinated multi-agent work, Automations, Missions, Triage, quality gates (code review on every PR, browser-driven QA, security review), operations tools (/incident, AutoWiki for always-current documentation, rollouts, analytics), and a foundation of model routing, deployment options and governance (per-repo risk tiers, validation gates, command allow and deny lists, an audit trail). Stages: signal, triage, plan, execute, validate, ship, monitor, automate. Deployment tiers: SaaS, hybrid with your own compute, on-prem, air-gapped. It doesn't say where definitions live, pricing is "contact sales," and the outcome metrics on the page looked like placeholders.

**Matt's framing of automations.** Factory makes it clear that an automation is basically a skill an agent runs on a schedule: like a scheduled job in Copilot or Claude Code that wakes an agent on some server and runs a skill. Its prebuilt recipes (scheduled code review, security scanning, lint autofix, dependency and secret scanning, nightly docs and test generation) are exactly that. This gave us the vocabulary: **agent definition is who, skill is how, automation is when.**

**Missions.** Structured workflows for large, multi-feature projects. You run a command in a session, the agent asks clarifying questions and builds a plan of features grouped into milestones, you approve, then an orchestrator coordinates workers. You can pause, redirect, or ask it to recover. Each feature gets user-facing QA. It is explicitly "not fire-and-forget," and recommends a repo at Agent Readiness Level 4 or higher with a scriptable way to exercise the app end to end.

**What we took from it.** Matt's point was about intent, not purchase: Missions share the intent of our forward pass, at a larger scale. We will not pay for Factory for a learning project, and Missions in particular assume an existing app, so they don't fit a 0 to 1 build. Ideas worth borrowing:

- Group larger work into milestones and approve the plan before anything runs.
- Validate each feature against the running app, not only by reading code.
- Allow pause and redirect mid-run.
- AutoWiki is the closest existing analog to our feature-map keeper.

**The 0 to 1 lesson.** A brand-new app has no tests to check against, so the first run has to build the skeleton and test harness from the product brief. Ordinary feature runs take over once those exist.

## Building in Claude Code and Copilot CLI

Matt will build with Claude Code and GitHub Copilot CLI, not on Warp. That changes a few things.

- **Warp is a reference, not a runtime (for now).** Warp's agent files are Markdown with YAML frontmatter, the same shape Claude Code subagents (`.claude/agents/`) and Copilot custom agents (`.github/agents/`) use. Fork the examples and rewrite each for the tool that runs it. Warp-only frontmatter (runners, worker hosts, schedules) is dropped.
- **Matt is the trigger at first.** Nothing wakes on its own until an automation is added. Starting each stage by hand also gives the approval gates for free.
- **Split tools by agent, so nothing is written twice.** One natural split: Claude Code for the interview and implementation, Copilot CLI for review. That also puts a different model on review, the cheap external anchor from Warp's multi-harness example. Not decided.
- **Subagents cannot interview you.** Claude Code's own docs say AskUserQuestion is not available in subagents spawned via the Agent tool; a subagent that hits ambiguity has to return to the parent. So a live, one-question-at-a-time interview must run in the main session. This is the same constraint behind Warp's spec agent batching questions through an orchestrator.
- **That forces the orchestrator question first.** One proposal: the main Claude Code session is the orchestrator and runs any interview, and subagents handle the non-interactive stages (planner, implementer, reviewer, and later the standing roles). Not decided, and it should be settled before writing agent definitions.

## Where I went wrong, and what it taught

These corrections shaped the conclusions, so they are worth keeping.

- **Wrong facts about Jarvis.** I assumed Postgres lived on the VPS and that Jarvis held Gmail tokens; Matt thought Postgres was on Railway. The audit settled it: everything is on the VPS, there is no OAuth code, and Railway is for other projects. Lesson: check the repo before reasoning about hosting.
- **Executing instead of thinking.** I jumped to bake-offs, fixes and designs when Matt was thinking out loud. Lesson: in brainstorming mode, ask about the why and don't design unless asked.
- **Overselling model comparison.** I pushed model-vs-model evals; Matt's experience showed swapping models changed nothing. The harness and definitions are the bigger lever, and swapping is mainly a sensitivity test.
- **"No server needed."** I said a factory doesn't need a server. Matt pointed out a trigger still needs something awake. Lesson: name where the waking-up lives.
- **Reading Missions as a plan to buy.** Matt meant the intent of Missions matches our forward pass, not that we'd use them.
- **Not opening the example links.** I summarized the Warp examples page without opening the agent files. When I tried, my fetch tool was blocked by GitHub, and Matt pasted the spec agent himself.
- **Writing an agent too early.** I wrote and rewrote a spec-writer definition before the orchestrator shape was decided. It read repo files directly instead of taking a brief from an orchestrator, and it couldn't have interviewed Matt as a Claude Code subagent anyway.
- **Building files.** I built a seed repo when Matt wanted a brainstorming partner. Matt will build the repo himself in Claude Code.
- **Overfitting the lessons.** My first summary leaned on the spec agent. The bigger lessons were about the whole factory: Warp's examples as the base, and the agents we add around them.

## Open questions and next steps

### Open

1. **Orchestrator shape.** Is the main session the orchestrator, does a router agent exist, and where does the steward sit?
2. **Tool split.** Which agents run in Claude Code and which in Copilot CLI.
3. **Planner.** Do Spec Kit's plan and tasks steps replace our planner, and how do Spec Kit's commands run under Claude Code?
4. **Product scope.** Who the app is for, what decision the log should change, web vs mobile, data sources, and whether the app speaks up on its own.
5. **Craft standards.** Thresholds for a good spec, a good review finding, and a good nutrition estimate.
6. **Seed evals.** About fifteen meals with known nutrition, ten planted bugs, five messy feature requests.
7. **Waking up later.** CI runner, Warp (can a personal account self-host, what does Early Access cost), or a machine Matt controls.
8. **Gaps.** Deployment, test-suite upkeep, maintenance.
9. **Memory hypothesis.** Whether a definition plus a lessons file is enough per-agent memory.
10. **Cost tracking** per run from the first run.

### Parked

- The agent-to-agent feedback loop and the "why we decided that" memory, as a follow-up to the work factory.
- Jarvis hardening. The one quick item: set an Anthropic spend limit.
- Hands-on time with Duet, dots and Grok Bot.
- Reading Matt's old manager's open-source agent-team repo, if Matt shares it.

### Next steps in Claude Code

1. Create the repo and put this report and the two companion docs in it as the starting decision record.
2. Read the agent files in Warp examples 00, 02, 03, 05, 06 and 26 directly.
3. Decide the orchestrator shape and tool split.
4. Fork the Warp agents as the base roster; draft the steward, feature-map keeper and monitor as our additions.
5. Run a grill-me interview in the main session to produce the first spec in Spec Kit's layout.
6. Build the skeleton and test harness, then push one small feature through the whole forward pass by hand, tracking cost.

## Sources

Most Warp and Factory facts come from their own pages, several read only as summaries. Nothing was tried hands-on.

- **Warp:** Factories overview · Definition syntax · Factory agents · How factories work · Set up a software factory · Run it in the cloud · Configuration page · warp-factory-examples · oz-for-oss · The foreman, explained · Factory as code blog · Program a factory as code · Build or buy
- **Factory.ai:** Software factory · Missions
- **Spec tooling:** Matt Pocock's skills (grill-me) · GitHub Spec Kit · Spec Kit layout (Microsoft Learn) · OpenSpec (Thoughtworks Radar) · Kiro · Fowler on SDD tools
- **Other factories (unvetted):** awesome-software-factories · factory-skills (OpenSpec plus TDD, closest to our roster) · agent-factory (evals built in; GPLv3; its agents decide what to build)
- **Claude Code and Copilot:** Claude Code subagents · Agent SDK user input limitations · GitHub Copilot custom agents
- **Companion docs from this conversation:** Agents, software factories & where to invest time · Food & nutrition tracker: factory starter spec
