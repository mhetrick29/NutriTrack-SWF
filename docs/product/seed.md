# NutriTrack seed

Raw starting ideas for the spec interview. **Everything here is a hypothesis.** It came from a planning conversation, not from a user or a decision. The interview should question it, not inherit it.

## The idea

A brand-new personal food & nutrition tracker. Not NutriHome, not the mindful app.

Two reasons to build it: ship something useful, and give the factory a real subject where cost and model choice are visible. A photo-to-nutrients feature is a good subject because it can be scored against meals with known nutrition.

## Candidate use cases

- Quick logging by photo, voice or text.
- "What should I eat next."
- Weekly pattern review.
- Meal plan and grocery list.
- Sharing with a coach or partner.

## A first draft of version 1

- Log a meal fast.
- Show the day and the week.
- Label estimates as estimates, with a confidence note.
- Edit and delete entries.
- Export everything.
- Auth on every route.
- A spend limit on model APIs.

## Draft non-goals

- Social features.
- Medical advice.
- A barcode database.
- Wearables.

## Open scope questions (unanswered)

1. Who is the app for?
2. What decision should the log help change?
3. Web or mobile?
4. Where does the nutrition data come from?
5. Does the app speak up on its own, or only when asked?

## Known constraints from the founding conversation

- Work data must never go into this project.
- The app will call a model API, so a spend limit must exist before the first run.
- The first build is a local prototype in which each acceptance scenario visibly passes or fails.
