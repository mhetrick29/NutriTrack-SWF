# What a good spec is

Matt's working standard, started from the founding report and Warp's spec agent. Refine it from real failures: log the failure in `docs/lessons.md`, and change this list when the same defect recurs. The `spec-writer` skill checks its output against whatever is here.

## Bet / Revisit when

- **Bet:** A spec's quality can be judged against a short written list, and the list can be improved when a spec fails downstream.
- **Revisit when:** Implementers keep building the wrong thing from specs that pass this list. Then the list is missing something.

## The standard

A good spec:

1. **Is self-contained.** The implementer makes no significant design decision. If a decision matters, the spec made it.
2. **States who it is for and what changes for them.** One or two sentences, no jargon.
3. **Has validation criteria that each name how they are checked.** A test, a command, or a recorded run of the app. A criterion with no check method is a wish. This is the most important rule.
4. **Records decisions with the alternatives rejected.** "We chose X over Y because Z." Without this, the why is lost.
5. **Says what is out of scope.** Explicit non-goals, so the implementer doesn't invent features.
6. **Covers the edges.** Key edge cases and failure modes, including what the user sees when something fails.
7. **Is prioritized.** Each user story has a priority (P1, P2, P3), and each P1 story is independently buildable and demoable.
8. **Respects the constitution.** Every rule that applies is satisfied or the spec says why not.
9. **Has no open questions, or lists them as recorded assumptions.** Assumptions are allowed only when Matt told the interviewer to proceed with questions open.
10. **Uses plain language.** Short sentences. No "should probably." Requirements use MUST, and each is testable.

## Smells (a spec with these is probably not done)

- "Fast", "simple", "intuitive", "robust" with no number or observable behavior.
- A requirement nobody could write a test for.
- A feature with no mention of what happens on failure.
- Scope that grew during the interview and was never cut back.
- A decision that sounds obvious but has no rejected alternative recorded.

## How we'll know the standard works

Hold the implementer fixed and compare a grilled spec with an ungrilled one for the same feature. If the grilled one produces fewer defects traced to the spec stage, the interview earns its cost.
