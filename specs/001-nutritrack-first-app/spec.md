# Feature Spec: NutriTrack first app

- **Folder:** `specs/001-nutritrack-first-app/`
- **Status:** Approved on 2026-12-15, at Matt's instruction (recorded by Claude)
- **Date:** 2026-12-13
- **Constitution:** checked against `.specify/memory/constitution.md` on 2026-12-13. The constitution was ratified on 2026-12-15, with no change to its rules since the check.

## Summary

Matt is the only user. He overeats on some days and misses his targets on others. NutriTrack helps him stay on track for a daily calorie and macro target (protein, carbs, fat) by letting him log what he eats, quickly, against numbers from a trusted food database. It is a web app he uses on his iPhone. He builds up a personal food list over time, and that list is the most valuable part.

This spec covers the first app that Matt can use on his phone: sign-in, setting targets, logging foods by searching, seeing the day, correcting a food's nutrition, editing entries, exporting data, and a build he can deploy to Railway himself. Favorites, custom foods and the week view follow in P2.

## User Stories

### Story 1: Sign in (Priority: P1)

Only Matt can open the app. There is one account. Nothing works without signing in.

**Why this priority:** Constitution rule 1. Every other story sits behind it.

**Acceptance scenarios:**

1. **Given** I am not signed in, **When** a request is made to any page or data route other than the sign-in page itself, **Then** the request is refused or redirected to sign-in and no data is returned. *Check:* automated test that requests every route without a session.
2. **Given** the account exists, **When** I enter the correct username and password, **Then** I land on the day screen and stay signed in on that phone. *Check:* automated test of the sign-in flow, and a recorded run of the app.
3. **Given** I enter a wrong password, **When** I submit, **Then** I see one message that does not say which field was wrong. *Check:* automated test.
4. **Given** five failed attempts within 15 minutes, **When** I try again, **Then** attempts are refused for 15 minutes and the screen says so. *Check:* automated test. *(Numbers are an open question.)*
5. **Given** the running app, **When** any route is requested that would create an account, **Then** none exists. The account is created only by a one-time setup command. *Check:* automated test for the absence of such a route, plus a command run that creates the account from environment values.

### Story 2: Set my daily targets (Priority: P1)

On first sign-in, Matt enters body details and a goal. The app suggests daily calories and macro targets, labeled as estimates. He can change any number and save. He can return to this any time.

**Why this priority:** Everything on the day screen is measured against these numbers.

**Acceptance scenarios:**

1. **Given** I have never set targets, **When** I sign in, **Then** setup is the first screen. *Check:* recorded run of the app.
2. **Given** a male, age 35, 5 ft 11 in, 200 lb, target weight 190 lb, moderately active, pace 1 lb per week, **When** I request suggestions, **Then** I see 2,390 kcal, 209 g protein, 239 g carbs and 66 g fat. *Check:* automated test of the calculation (worked example in FR-007).
3. **Given** a female, age 30, 5 ft 4 in, 130 lb, target weight 120 lb, sedentary, pace 2 lb per week, **When** I request suggestions, **Then** calories show as 1,200 and a note says the target was raised to the minimum. *Check:* automated test.
4. **Given** my target weight equals my current weight, **When** I request suggestions, **Then** no pace is asked and calories equal maintenance. *Check:* automated test.
5. **Given** my target weight is above my current weight, **When** I choose a pace, **Then** the default is 0.5 lb per week and calories are maintenance plus the pace amount. *Check:* automated test.
6. **Given** suggested numbers, **When** I change calories or any macro percentage, **Then** the grams update and the changed value is mine and no longer marked as an estimate. *Check:* recorded run of the app.
7. **Given** I edit a macro percentage so the three do not total 100, **When** I try to save, **Then** the total shows (for example "105%") in red and Save is disabled. *Check:* automated test that saving is rejected, and Matt's visual check of the red total.
8. **Given** I save new targets, **When** I view any past day, **Then** that day still shows the targets that applied on that day. *Check:* automated test.

### Story 3: Log a food by searching (Priority: P1)

Matt taps the plus button on a meal, types a food name, picks a result, sets a quantity and unit, and saves. Results come from his personal layer first, then USDA.

**Why this priority:** This is the whole point of the app.

**Acceptance scenarios:**

1. **Given** my personal layer holds a favorite and a recent that match "chicken", **When** I search "chicken", **Then** the favorite is listed first, then the recent, then USDA results. *Check:* automated test with seeded data.
2. **Given** USDA returns raw and cooked versions of chicken breast, **When** I search "chicken breast", **Then** the raw entry ranks above the cooked entry, and every result shows its state (raw, cooked) in its name. *Check:* automated test against recorded USDA responses, and a recorded run of the app.
3. **Given** a plain search such as "chicken", **When** results show, **Then** no branded products are in the first five results. *Check:* automated test against recorded USDA responses.
4. **Given** a search "chobani yogurt", **When** results show, **Then** Chobani products are in the first three results. *Check:* automated test against recorded USDA responses.
5. **Given** I search with a result filter, **When** I switch between All, Generic and Brands, **Then** results change to match the filter. *Check:* automated test.
6. **Given** USDA cannot be reached, **When** I search, **Then** the screen says USDA is unavailable and shows matches from my personal layer only. *Check:* automated test with USDA failing.
7. **Given** I pick a food, **When** I enter 150 g and change the unit to oz, **Then** the amount converts exactly (5.29 oz) and the calories and macros match the food's values for that weight. *Check:* automated test.
8. **Given** a food with a cup portion in its data, **When** I choose cups, **Then** the quantity is converted using that portion's gram weight and the values show the "~" estimate marker. *Check:* automated test and Matt's visual check.
9. **Given** a food with no piece weight, **When** I choose "piece", **Then** the app asks me for the weight of one piece before saving. *Check:* automated test. *(See Open Questions.)*
10. **Given** I save an entry, **When** I log again, **Then** the food is in my personal layer permanently. It never expires. *Check:* automated test that the food persists across days.
11. **Given** I tap the plus button next to Dinner, **When** I save a food, **Then** it is in Dinner. A general add button defaults to Lunch. *Check:* recorded run of the app.
12. **Given** I opened the app, **When** I search while my network is slow, **Then** my personal-layer matches appear without waiting for USDA. *Check:* automated test that personal results do not wait on the USDA request.

### Story 4: See my day (Priority: P1)

The day screen shows consumed, target and remaining for calories and each macro. Entries are grouped into Breakfast, Lunch, Dinner and Snacks, each with a plus button. A date control moves between days.

**Why this priority:** This is how the app helps Matt stay on track.

**Acceptance scenarios:**

1. **Given** I logged foods, **When** I open the day screen, **Then** it shows consumed, target and remaining for calories, protein, carbs and fat. *Check:* automated test of the totals, and a recorded run of the app.
2. **Given** I am over a target, **When** I view it, **Then** it reads "X over" in plain wording and not as an alarm. *Check:* Matt's visual check.
3. **Given** it is after local midnight, **When** I open the app, **Then** it shows a new, empty day. *Check:* automated test with a controlled clock.
4. **Given** my phone's time zone, **When** I open the app, **Then** "today" follows that time zone, and a setting can override it. *Check:* automated test.
5. **Given** the date control, **When** I go back to yesterday, **Then** I see yesterday's entries and totals against yesterday's targets, and I can add to and edit them. *Check:* automated test and a recorded run of the app.
6. **Given** a phone-width screen, **When** I use the day screen, **Then** nothing needs sideways scrolling. *Check:* recorded run at iPhone width.

### Story 5: Correct a food's nutrition (Priority: P1)

Matt can change a food's stated amount and its calories and macros for that amount, for example when the database disagrees with the package. When he saves, his corrected version goes into his personal layer and is used from then on. He can also rename a food or remove it from his personal layer.

**Why this priority:** Matt called this important. The personal layer is the most valuable part of the app, and corrections build it.

**Acceptance scenarios:**

1. **Given** I am logging a USDA food, **When** I change its stated amount or its nutrition values and save, **Then** the entry uses my values and a personal copy is saved. *Check:* automated test.
1a. **Given** a food saved as 52 g with 200 kcal, **When** I change the amount to 48 g and the calories to 185 and save, **Then** logging 96 g of it gives 370 kcal. *Check:* automated test.
2. **Given** a personal copy exists, **When** I search for that food, **Then** my copy appears and the original USDA result for that food does not. *Check:* automated test. *(See Open Questions.)*
3. **Given** a food I corrected, **When** I view entries logged before the correction, **Then** they keep their old values. *Check:* automated test.
4. **Given** my corrected food, **When** I view it, **Then** it shows no estimate marker, because the numbers are mine. *Check:* Matt's visual check.
5. **Given** the original USDA record, **When** I correct it, **Then** the original is unchanged. *Check:* automated test.
6. **Given** an entry I already logged, **When** I correct its food from that entry and save, **Then** that entry and all future entries use the correction, and every other past entry is unchanged. *Check:* automated test.
7. **Given** a food in my personal layer, **When** I rename it, **Then** search shows the new name, and past entries keep the name they were logged with. *Check:* automated test.
8. **Given** a food in my personal layer, **When** I remove it by swiping left or using the menu, **Then** it no longer appears in my list or search, past entries are unchanged, and the USDA original appears in search again if it came from USDA. *Check:* automated test and a recorded run of the app.

### Story 6: Edit and delete entries; export my data (Priority: P1)

Matt can change an entry's quantity, unit, meal or date, or delete it. He can export all his data at any time.

**Why this priority:** Constitution rule 4.

**Acceptance scenarios:**

1. **Given** an entry, **When** I change its quantity, **Then** its values recalculate from the values stored with the entry, not from the food's current values. *Check:* automated test.
2. **Given** an entry, **When** I move it to another meal or date, **Then** both days' totals update. *Check:* automated test.
3. **Given** an entry, **When** I delete it by swiping left or using the menu, **Then** it disappears and the totals update. *Check:* automated test and a recorded run of the app.
3a. **Given** I just deleted an entry, **When** I tap Undo within 5 seconds, **Then** the entry returns with the same values and the totals update. *Check:* automated test.
4. **Given** I tap Export, **When** the download finishes, **Then** I have JSON and CSV files containing every entry, food, target and usage timestamp. *Check:* automated test that the export contains every record in the database, and Matt opens the files.

### Story 7: Use it on my phone (Priority: P1, built last)

Matt can open the deployed app on his iPhone over HTTPS and use it. The factory prepares the build and deploy instructions. Matt presses the deploy button. This story depends on stories 1 to 6.

**Why this priority:** Matt will not use the app unless it is on his phone, and the success measure cannot start until then.

**Acceptance scenarios:**

1. **Given** the repository, **When** the build command is run, **Then** it produces a version that starts with one command. *Check:* command run.
2. **Given** the deploy instructions, **When** Matt follows them for Railway, **Then** the app is reachable at an HTTPS address. *Check:* Matt's run, on his iPhone.
3. **Given** the deployed app, **When** Matt signs in on his iPhone, **Then** he can log a food end to end. *Check:* Matt's run, on his iPhone.
4. **Given** the deployed database, **When** a day passes, **Then** a backup exists that can be restored. *Check:* Matt's check of the Railway backup, and a restore test into a copy.
5. **Given** the repository and the running app, **When** searched, **Then** no key, password or token appears in the files. *Check:* automated secret scan.
6. **Given** the agents that built it, **When** the work is done, **Then** none of them holds credentials to deploy or to push to `main`. *Check:* Matt's review of the repository and Railway permissions.

### Story 8: Favorites (Priority: P2)

Matt can star any food in his personal layer. Starred foods list first in search and have their own list.

**Acceptance scenarios:**

1. **Given** a food in my personal layer, **When** I star it, **Then** it appears in my favorites list and ranks first in matching searches. *Check:* automated test.
2. **Given** a favorite, **When** I un-star it, **Then** it leaves the list and stays in my personal layer. *Check:* automated test.

### Story 9: Custom foods (Priority: P2)

Matt can create a food that is not in USDA.

**Acceptance scenarios:**

1. **Given** the add-food form, **When** I enter a name, one serving definition (for example "1 bar = 45 g") and calories, protein, carbs and fat for that serving, **Then** the food is saved to my personal layer and can be logged. *Check:* automated test.
2. **Given** a missing name or serving, **When** I save, **Then** the form refuses and says what is missing. *Check:* automated test.

### Story 10: Week view (Priority: P2)

Matt can see each day of the week with its calories against that day's target.

**Acceptance scenarios:**

1. **Given** logs for several days, **When** I open the week view, **Then** each day shows calories against the target that applied on that day. *Check:* automated test and a recorded run of the app.

### Story 11: Apply a correction to past entries (Priority: P3, stretch)

When Matt saves a correction to a food, he can choose to also update past entries that used it. By default nothing past changes. Build this only after the rest.

**Acceptance scenarios:**

1. **Given** I am saving a correction to a food I have logged before, **When** I choose "also update past entries" and save, **Then** every past entry that used that food is recalculated from the corrected values and the day totals update. *Check:* automated test.
2. **Given** the same screen, **When** I do not choose it, **Then** past entries are unchanged. *Check:* automated test.

## Edge Cases and Failures

- **USDA unreachable or rate-limited.** Search says so and shows personal-layer matches. Nothing already saved is affected. (Constitution rule 7.)
- **A save fails.** The screen says so and keeps what I typed. Nothing is dropped silently.
- **Quantity is zero, negative or empty.** The form refuses and says why.
- **Macro percentages do not total 100.** Save is disabled and the total shows in red.
- **Calculator suggests below the minimum.** The app shows the minimum and says it raised the number. I can still set any number.
- **Offline.** Not supported. The app needs a connection, and a failed request shows an error.
- **A food in my personal layer was deleted upstream.** Cached records never depend on USDA again. Logging works from the stored record.
- **Time zone changes while travelling.** "Today" follows the phone's time zone, and entries stay on the day they were logged for.

## Requirements

**Access**
- **FR-001:** The system MUST require sign-in for every route except the sign-in page.
- **FR-002:** The system MUST have exactly one account, created by a one-time setup command that reads its values from the environment.
- **FR-003:** The system MUST NOT expose any route that creates an account.
- **FR-004:** The system MUST refuse further sign-in attempts for 15 minutes after five failures within 15 minutes.

**Targets**
- **FR-005:** The system MUST collect height (feet and inches), age, sex (female or male), current weight (lb), target weight (lb) and one of five activity levels.
- **FR-006:** The five activity levels MUST be sedentary (1.2), lightly active (1.375), moderately active (1.55), very active (1.725) and extra active (1.9).
- **FR-007:** The system MUST calculate daily calories with the Mifflin-St Jeor formula: BMR = 10 × kg + 6.25 × cm − 5 × age, plus 5 for male or minus 161 for female, multiplied by the activity factor. Pounds convert at 0.45359237 kg and inches at 2.54 cm. Worked example: male, 35, 71 in, 200 lb, moderately active gives BMR 1,864.3 and maintenance 2,889.7. At 1 lb per week the daily adjustment is 500, giving 2,390 kcal.
- **FR-008:** The system MUST subtract 500 kcal per day for each 1 lb per week of loss, and add the same for gain. The pace options MUST be 0.25, 0.5, 1, 1.5 and 2 lb per week. The default is 1 for loss and 0.5 for gain.
- **FR-009:** The system MUST NOT suggest a loss target below 1,200 kcal for female or 1,500 kcal for male. When it raises the number it MUST say so. The user MAY set any value.
- **FR-010:** The system MUST ask for no pace when the target weight equals the current weight, and suggest maintenance calories.
- **FR-011:** The system MUST split calories into macros at 40% carbs, 35% protein and 25% fat by default, using 4 kcal per gram for protein and carbs and 9 for fat, rounded to whole grams.
- **FR-012:** The system MUST require the three percentages to total exactly 100 to save, show the total in red while it does not, and disable Save.
- **FR-013:** The system MUST show suggested values with the estimate marker and remove it from any value the user changes or saves.
- **FR-014:** The system MUST store targets with the date they take effect, apply them from that day forward, and keep each past day's targets.
- **FR-015:** The system MUST NOT track activity or change targets automatically.

**Food data and search**
- **FR-016:** The system MUST get food nutrition from the USDA FoodData Central API, using a key kept in the environment.
- **FR-017:** The system MUST save the full record of every food the user logs in their personal layer, and MUST NOT remove it automatically.
- **FR-018:** The system MUST order search results as: favorites, then personal-layer foods (recents and corrected or custom foods), then USDA generic foods, then USDA branded products.
- **FR-019:** The system MUST order results within a group by name match: exact name, then name starting with the query, then name containing every query word, then name containing some query words.
- **FR-020:** The system MUST rank a raw entry above a cooked entry of the same food, and MUST show each result's state in its name.
- **FR-021:** The system MUST rank branded products in the same group as USDA generic foods when the query contains a word matching a brand name on the returned results, or is 8 to 14 digits. Results from a named brand MUST show the brand name; other results MUST show no brand label.
- **FR-022:** The system MUST show an always-visible All, Generic and Brands filter.
- **FR-023:** The system MUST show matches from the personal layer without waiting for USDA, and MUST say so when USDA is unavailable.
- **FR-024:** The system MUST NOT show the original USDA result for a food that has a personal copy.

**Logging**
- **FR-025:** The system MUST offer grams and ounces for every food, with exact conversion between them.
- **FR-026:** The system MUST offer fl oz, cups, tablespoons, teaspoons and ml only where the food's data gives a matching portion and weight, and MUST NOT guess a density.
- **FR-027:** The system MUST offer a "piece" unit and MUST ask for the weight of one piece when the food has none.
- **FR-028:** The system MUST mark any value entered in a non-weight unit with the estimate marker.
- **FR-029:** The system MUST show a plus button next to each of Breakfast, Lunch, Dinner and Snacks, and a general add button that defaults to Lunch.
- **FR-030:** The system MUST NOT choose a meal by the time of day.
- **FR-031:** The system MUST store with each entry the nutrition values it was logged with, and MUST NOT change them when the food is later corrected, except as FR-051 allows.
- **FR-032:** The system MUST track and display calories, protein, carbs and fat only, while storing the full USDA nutrient record.
- **FR-033:** The system MUST let the user edit a food's calories and macros when logging it, and on saving MUST store a personal copy that is used from then on.

**Day, edit and export**
- **FR-034:** The day screen MUST show consumed, target and remaining for calories, protein, carbs and fat, and "X over" when over.
- **FR-035:** A day MUST be the calendar day in the user's local time, resetting at local midnight. The time zone comes from the browser, with a setting to override it.
- **FR-036:** The system MUST provide a date control, and MUST allow adding to and editing any past day.
- **FR-037:** The system MUST let the user edit an entry's quantity, unit, meal and date, and delete it.
- **FR-038:** The system MUST export all data as JSON and CSV on request.
- **FR-039:** The system MUST record a timestamp each time the app is opened, for the usage measure.

**Platform**
- **FR-040:** The system MUST be a web app that works at iPhone width without sideways scrolling.
- **FR-041:** The system MUST be served only over HTTPS when deployed.
- **FR-042:** The system MUST need a network connection. There is no offline logging.
- **FR-043:** The system MUST keep all keys, passwords and tokens out of the repository.
- **FR-044:** The deployed database MUST have a daily backup that can be restored.
- **FR-045:** The build MUST start with one command, and the repository MUST include deploy instructions for Railway.
- **FR-046:** No agent MUST hold credentials to deploy or to push to `main`.

**Corrections and removals**
- **FR-047:** The correction form MUST let the user edit the food's stated amount (in grams or ounces) and its calories, protein, carbs and fat for that amount, as a package label shows them. Logging MUST scale the saved values by weight.
- **FR-048:** A correction made from an already-logged entry MUST apply to that entry and to future entries, and MUST NOT change any other past entry.
- **FR-049:** The system MUST let the user rename a personal food and remove it from the personal layer. Neither action MUST change past entries, which keep the name and values they were logged with.
- **FR-050:** Delete actions for entries and personal foods MUST be reachable by swiping left or from a three-dot menu.
- **FR-052:** Deleting an entry or removing a personal food MUST show an Undo for 5 seconds and MUST NOT ask for confirmation first. Undo MUST restore it exactly, including its totals.
- **FR-051 (P3):** When saving a correction, the system MAY let the user choose to also update past entries that used the food. The default MUST be not to.

## Key Entities

- **Account:** the one user. Username, hashed password, time zone setting.
- **Targets:** calories and the three macro percentages and grams, with the date they take effect.
- **Food:** a record in the personal layer. Source (USDA, corrected copy or custom), name, full nutrient record, portions, the USDA record it is based on, favorite flag, last logged date.
- **Entry:** one logged food. Day, meal, quantity and unit, weight in grams, and the calories and macros as logged, plus whether the amount is an estimate.
- **Session:** a timestamp for each app open.

## Decisions and Rejected Alternatives

| Decision | Chosen | Rejected | Why |
|---|---|---|---|
| Who it is for | Matt alone | Multi-user, sharing | The factory is the experiment. Extra users add accounts and privacy work unrelated to it. |
| Targets | Calculator suggests, user overrides | Manual entry only; automatic adjustment | The calculator is what online tools do. Adjustment needs activity tracking, which is later. |
| Macro default | 40% carbs, 35% protein, 25% fat | Protein per pound | Matt's choice. Presets like high protein come later. |
| Nutrition data | USDA API with local caching | Download the dataset; build our own | Lightest working option. A download is the fallback if ranking proves too weak. |
| Search order | Personal first, USDA generic, then branded | USDA only | The personal layer is the most valuable part. |
| Brand detection | Simple rule and manual filter | Smart guessing | A plain rule is testable and fails visibly. |
| Raw or cooked | Raw first | Cooked first | Matt's choice. |
| Day | Calendar day, resets at midnight | Rolling 24 hours | The day needs an end. The week view needs days. |
| Meals | User picks, default Lunch | Choose by time of day | Matt's choice. Time-based is a later option. |
| Corrections | Apply to future entries, and to the entry being corrected | Rewrite all past entries | History stays stable. An optional choice to apply backward is a P3 stretch. |
| Editing nutrition | Edit the stated amount and the values for it | Edit per 100 g only | Matches how package labels read, and lets Matt fix a wrong serving size. |
| Removing foods | Rename or remove by hand | Never allow removal | A typo should not stay forever. Nothing is removed automatically. |
| Search duplicates | Hide the USDA original when a personal copy exists | Show both | Avoids duplicate results. |
| Usage measure | Computed from the export | A usage page | Less to build. |
| Target changes | Forward only | Retroactive | Same reason. |
| Platform | Web app on iPhone | Native app | Agents can build and test web in Linux containers. |
| Host | Railway | Vercel, Hostinger | One place for server and database. Matt knows it. |
| Sign-in | Simple login now, two-factor later | Defer | Rule 1, and no retrofit. |
| Deployment | In this spec, Matt presses deploy | Separate spec | Matt will only use it on his phone. |
| Notifications | Later | In this spec | Matt said deferrable. |
| Offline | Not supported | Offline logging | Matt's choice. |
| Units | g, oz, volume where USDA gives it, "piece" | Inferring units from names | Never invent a weight. |

## Out of Scope

- Barcode scanning (needed for the MVP, in a later spec).
- Natural-language entry such as "6 oz chicken and a cup of rice".
- Notifications and reminders.
- Photo or voice logging.
- A deployment agent. For now, Matt deploys by hand.
- Macro presets such as high protein or high carb.
- Renaming foods to show a size, such as "medium (~Xg)".
- Two-factor sign-in.
- A day that starts at a time other than midnight.
- Choosing a meal automatically by time.
- Tracking activity, tracking weight over time, or adjusting targets automatically.
- Offline use.
- Sharing, coaching, social features and other users.
- Medical advice (constitution rule 5).
- Visual design polish. Matt will refine the interface after he can use it.
- A logging-speed target. None is set yet. Measure first.

## Success Criteria

**Build success**
- **SC-001:** Every acceptance scenario above passes. *Check:* the automated test run, plus the recorded runs reviewed by Matt.
- **SC-002:** Matt signs in on his iPhone and logs a food end to end. *Check:* Matt's run.

**Product success (starts when Matt can use it on his phone, measured over 14 days)**
- **SC-003:** On at least five days of each week, Matt logs at least three foods. *Check:* count entries per day from the export.
- **SC-004:** On at least five days of each week, the app is opened in at least one session, where a session starts after 30 minutes away. *Check:* count timestamps from the export.
- **SC-005 (reported, not pass or fail):** How many days land within about 10% of that day's calorie target. *Check:* computed from the export.

## Assumptions

None. Matt has not said to proceed with questions open.

## Open Questions

This list must be empty before Matt approves.

None.

## To check during planning and building

- **USDA API key.** Matt will request one. It goes in the environment, never the repository.
- **USDA license terms and rate limits.** Check when the key is issued.
- **Brand name field.** Whether USDA branded entries carry a brand name, which FR-021 depends on. Confirm with a real call.
- **Generic data types.** Which USDA data types count as generic (assumed Foundation and SR Legacy, with the FNDDS survey type excluded). Settled by testing real searches, starting with "chicken". Matt supplies the searches that went wrong before.
- **Railway backups.** Confirm the chosen plan gives a restorable daily backup (FR-044). Pricing is not a concern for now.

## Resolved by Matt on 2026-12-13

- "Piece" is a unit label. Its weight comes from the food's portion data or is entered once and saved.
- Nutrition is edited for a stated amount, as the label shows it. The amount itself is also editable (for example 52 g to 48 g).
- A correction made from a logged entry applies to that entry and to future ones.
- A personal food can be renamed or removed by hand. Delete uses swipe-left or a three-dot menu.
- A USDA original is hidden once a personal copy exists.
- Usage is measured from the export, with no usage page.
- Sign-in limits (five failures, 15-minute lockout, stay signed in until sign-out) are accepted for now.
- Body inputs use US units and two sex options.
- No logging-speed target for now.
- Calorie minimums of 1,200 kcal (female) and 1,500 kcal (male) are verified by Matt.
- Deleting shows an Undo for a few seconds, with no confirm step. (The 5-second length is my number.)
- "Apply a correction to past entries" stays in this spec as Story 11, a P3 stretch.
- The brand rule is for named brands such as Chick-fil-A or McDonald's. Generic results carry no brand label.
