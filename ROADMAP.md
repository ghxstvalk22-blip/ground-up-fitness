# Roadmap

Add an idea anywhere under **Up next** and the daily update will build it, top item first.
Write it in plain words, like `- [ ] Add a page about stretching before workouts`.

## Up next

Owner priorities (2026-10-12): more workout plans, more ways to move around the site, a site people
actually use (personal, beginner-friendly, not "AI-looking"), in a YoungLA / DFYNE / Gold's Gym style.

From the 2026-10-13 phone walkthroughs (four testers playing real gym-goers), still to do, most important first:

(Nothing queued. The daily run picks from Ideas.)

## Ideas

- [ ] More exercise variety: add guides for more machine and cable variations so the weekly rotation has even more options.
- [ ] Muscle map: link each muscle to a ready-made plan that focuses on it, and let people pick muscles to build a custom workout.
- [ ] Tiered strength (GZCLP): a 3-day option that rotates through the 4 workouts, like the original.
- [ ] Accounts: once Firebase is set up, show a small "Signed in" marker in the header on every page.
- [ ] Habit check-in: a small weekly checklist on My progress for the six pro habits (logged sets, trained on planned days, slept 7+ hours most nights) to show which habit to work on next.
- [ ] Link the "Train like a pro" box on the home page to a random habit's "How to start" guide, so returning visitors see a new tip.
- [ ] Light week reminder: after about 6 to 8 straight weeks of logged training, gently suggest a light week in the week bar.
- [ ] Show "Light week" on the Your plan bar and the My progress dashboard when the current week is a light week.
- [ ] Up next card: when the week is done, show which day starts next week and when.
- [ ] Home page "Last time" line: tap it to see every set from that session (a small list that opens in place).
- [ ] My progress dashboard: a "Welcome back" line after a long break, with how long it has been and the plan day you're on.

- [ ] Your best lifts: tap a lift to see its heaviest set from each session as a small list or chart.
- [ ] Swap list: a small "Show more" to reveal other equipment for the same muscle (handy when a machine is taken).
- [ ] Swap: when you change how many days a week you train, offer to carry your every-week swaps over to the new version of the plan.
- [ ] Swap list: when picking a new exercise, show the suggested first weight (from the one it replaces) next to "New to you".
- [ ] Undo for more actions: clearing this week's checkmarks and turning a light week off could use the same "Undo" message instead of a confirm box.
- [ ] Fitness Coach: when it adds a workout to Your plan, offer "Replace today's day instead" in its reply for people who wanted a swap, not an extra day.
- [ ] Log form: a small "Warm-up" tick on a set, so warm-ups are marked for sure instead of guessed from the weight.
- [ ] Editing a day: a short "Suggested for this day" list (3 or 4 exercises for muscles the day misses) above the full exercise list.

- [ ] Lifts chart: mark the session "Now" comes from (a ring on its dot) when it isn't the latest one.
- [ ] Home page bodyweight line: when someone has been at their goal weight for a few weeks, a small "Set a new goal?" link to the Bodyweight card.
- [ ] Bodyweight card: a short "Your pace" note when the weekly change has been faster than a safe pace for two weeks in a row, pointing to a doctor or registered dietitian.
- [ ] Log tab: a small "Morning / Afternoon / Evening" summary of when you usually train, once there are a few weeks of timed workouts.
- [ ] Couch to 5K: on My progress, a small "Weeks repeated: 1" note so people see repeating is normal and still counts.
- [ ] Couch to 5K "You did it" card: a "Keep running" button that sets up 3 easy 30-minute runs a week as Your plan.
- [ ] Home page Up next card: a small "You finished Couch to 5K" line once the plan is done, linking to the next-steps card.
- [ ] Goal weight: when the goal is reached, offer a one-tap "Hold steady" that switches the safe-pace note to keeping weight within a small range.
- [ ] Protein foods list: a "kg / lb" note or metric-first servings for people who set kg in Your starting point.
- [ ] Fitness Coach: a "Swap a meal" button under the whole high-protein day that trades one meal for another idea and updates the total.
- [ ] Fitness Coach: when someone says "I don't eat meat" or "I'm vegan", offer a button to save that as the Vegetarian/Vegan choice (same setting as the protein foods list), so later ideas start meat-free.
- [ ] Fitness Coach: a "Swap" button on each vegan idea that trades it for another vegan idea of the same meal, so tofu twice in a day is easy to avoid.
- [ ] Protein foods list: a "Plan my day" link under the sample day that asks the Fitness Coach for a whole high-protein day with the same Vegetarian/Vegan choice.
- [ ] Fitness Coach: vegetarian dinner ideas could include a tempeh option too, now that the vegan list has one.
- [ ] Gym basics: the same "Jump to" and "Back to top" links for other long answers, if any grow past a couple of screens on a phone.
- [ ] Fitness Coach: when someone types "gluten-free", offer a button to save it as the Gluten-free choice on the protein foods list, so later ideas start gluten-free.
- [ ] Protein foods list: tapping a group's "4 of 6 shown" count could show the hidden foods greyed out for a moment, so people see what the filter left out.
- [ ] Fitness Coach: when Gluten-free is on, the vegan note could leave seitan out instead of naming it with a "skip it" warning.
- [ ] Up next card on the home page: when today's workout is in progress and other days are unfinished, a short "Finish older ones" hint in the In progress line.
- [ ] Log tab: after "Not a workout" clears a day, briefly highlight the next unfinished day in the picker so it is clear what is left.
- [ ] Home page Up next card: tapping the "Plan says" line could open the Log sets form for that lift directly.
- [ ] Fitness Coach: when asked "why didn't my bench go up?", answer with the same "Plan says" reason the log form and Lifts tab give.
- [ ] Lifts tab: mark a smaller lift's row with a small "New best" tag for a few days after the heaviest set goes up.
- [ ] Log form: keep the "Use it" choice when the page reloads mid-workout (today's draft already keeps the weight; the target reps hint could come back too).
- [ ] Log sets form: when easing back in, a short "Lighter on purpose" note on the saved set so next time's target isn't lowered by the easier session.
- [ ] Download everything: include your plan and settings too, so moving to a new phone brings your whole setup, not just your logs.
- [ ] Accounts: before turning Firebase on, split the saved log into smaller pieces (one per year, for example). Firestore limits each record to about 1 MB, and several years of logs could go past that.
- [ ] My progress → You: a small "Storage used" line (for example "About 2% of this browser's space") so people can see how close they are to full.
- [ ] Level picker (Plans and Build your own workout): say "Not saved" if a new level can't be saved because storage is full, and put the old level back.
- [ ] Weight trend tool and Bodyweight card: say "Not removed" if Remove can't save because storage is full, instead of the weigh-in coming back on the next visit.
- [ ] What's next card (after Finish workout): list any "New best!" sets from today's smaller lifts, so they're celebrated again at the end.
- [ ] Plans: the same jump-and-back links from the "Optional if you're short on time" note, so people can see which exercises they could skip.
- [ ] Your swaps list: when the only swaps are for this week, a short line under the summary on the next week saying last week's swaps ended on their own.
- [ ] Swap message: say "Picked 3 weeks running" (the same count as Your swaps) instead of just "last week too" when a one-week swap keeps coming back.
- [ ] Swap list on a day card: mark the exercise you picked last week for that spot ("Last week") so it is quick to pick again.

## Blocked

(Nothing yet.)

## Done
- [x] 2027-01-02: Your swaps list: the "Picked 2 weeks running" tag now counts up ("Picked 3 weeks running", 4, and so on) when the same one-week swap keeps coming back; a week without it starts the count over.
- [x] 2027-01-01: Your swaps list: a small "Picked 2 weeks running" tag on a this-week swap that matches last week's pick, right above its Keep it every week button.
- [x] 2026-12-31: Protein foods list (Gym basics): a small "4 of 6 shown" count next to a food group heading when a filter (like Gluten-free) hides some of its foods.
- [x] 2026-12-30: Swap list on a day card: picking the same exercise as a one-week swap two weeks running offers "Keep it every week" in the Swapped message, with Undo.
- [x] 2026-12-29: Your swaps list (Plans): each "This week only" swap has a "Keep it every week" button that turns it into an every-week swap from this week on, with Undo (not on week-by-week plans).
- [x] 2026-12-28: Your swaps list (Plans): a "This week only" section lists swaps made for just the week on screen, each with the exercise it replaced, a tap-to-jump name, and its own Put back with Undo.
- [x] 2026-12-27: Your swaps list (Plans): once there are three or more every-week swaps, a "Put them all back" button ends them all at once (this week's own one-off swaps stay), with Undo.
- [x] 2026-12-26: Your swaps list (Plans): after tapping an exercise's name to jump to it, a small "Back to Your swaps" link on that exercise takes you one tap back up to the list.
- [x] 2026-12-25: Your swaps list (Plans): tap an exercise's name to jump straight to it on its day card, where it is briefly outlined.
- [x] 2026-12-24: Your starting point (home page and My progress): when the browser's storage is full and your bodyweight, details, lifts or level can't be saved, a "Not saved" box says so, keeps what you typed, and links to Download everything.
- [x] 2026-12-23: Weight trend tool (Tools): when the browser's storage is full and a weigh-in can't be saved, a "Not saved" box says so, keeps the number you typed, and links to Download everything.
- [x] 2026-12-22: Bodyweight card (My progress): when the browser's storage is full and today's weight or a goal weight can't be saved, a "Not saved" box says so, keeps the number you typed, and links to Download everything.
- [x] 2026-12-21: Plans page: a "Your swaps" list above the days shows every exercise you swapped for every week, which day it's on and what it replaced, with "Put back" next to each and Undo.
- [x] 2026-12-20: PR warm-up (Tools): when the browser's storage is full and "I hit it" can't save the new best, a "Not saved" box says so, links to Download everything, and the button stays ready to try again.
- [x] 2026-12-19: Log sets form (and cardio log): when the browser's storage is full and sets can't be saved, a "Not saved" box shows right in the form, keeps your numbers, doesn't tick the exercise off, and links to Download everything.
- [x] 2026-12-18: Finish workout: when the browser's storage is full (or turned off) and the workout can't be saved, a plain "Not saved" box says so and links to Download everything.
- [x] 2026-12-17: Swap: a "This week / Every week" choice above the swap list, plus a one-tap "Keep ... every week" on an exercise you already swapped. Put back ends it, and weeks before the swap stay as they were.
- [x] 2026-12-16: Workout history keeps your last 2,000 finished workouts (about 10 years at 4 days a week) instead of 200, so older days no longer drop off the Log tab. My progress also opens much faster with years of logs.
- [x] 2026-12-15: My progress → You: "Add from a file" brings a downloaded workout log (CSV) onto a new phone or into the Home Screen app. It shows what it found first, skips days already there, and has Undo.
- [x] 2026-12-14: Log sets form: after more than two weeks off, the same "Ease back in" note at the top, with a one-tap "Use 10% less" that puts a lighter weight (loadable, never below the empty bar) in set 1. Tap Undo to put it back.
- [x] 2026-12-13: Home page "Last time" line: a short "Ease back in" note (start about 10% lighter, build back up over a session or two) when your last finished workout was more than two weeks ago.
- [x] 2026-12-12: Home page Up next card: a small "Last time" line with the date of your last finished session of that day and its best set (heaviest by estimated max; bodyweight moves by most reps).
- [x] 2026-12-11: Home page Up next card: a one-line "Plan says" for the day's first big lift (not done yet) when its weight stays or drops next time, with the weight and the same reason as the log form, Lifts tab and What's next card.
- [x] 2026-12-10: What's next card (after Finish workout): big lifts whose next target stays or drops show a short "Plan says" line under it in the Next time list, the same reason the log form and Lifts tab give.
- [x] 2026-12-09: Log form: saving a smaller lift's set that beats your heaviest set (heavier, or more reps at your heaviest weight) shows a "New best!" message in the same words as the beat-your-best line ("27.5 lb each × 10, your heaviest set yet (was 25 × 10)") instead of an estimated max.
- [x] 2026-12-08: Log form: the "Beat your best on set 1" line has a "Use it" button that puts the heavier weight in set 1 only (the other sets stay at the planned weight) and sets the target reps for set 1. Tap Undo to put it back.
- [x] 2026-12-07: Log form: big lifts (squat, bench, deadlift and the like) show a short "Plan says" line at the top of Log sets when the target stays the same or drops ("Plan says: stay until you get 6 reps on every set."), the same reason the Lifts tab gives.
- [x] 2026-12-06: Lifts tab: when a big lift's "Next time" target stays the same or drops, a short "Plan says" line explains why ("stay until you get 6 reps on every set", "two tough sessions in a row, so drop a little and build back up").
- [x] 2026-12-05: Log form: smaller lifts (curls, raises) show a "Beat your best on set 1" line when today's weight is your heaviest so far ("27.5 × 10 or 25 × 11"), the same step as the Lifts tab's "Next time". Hidden when the plan already moves the weight up, on light or recover weeks, and for big lifts.
- [x] 2026-12-04: Lifts tab: big lifts (squat, bench, deadlift and the like) now show a "Next time" line under the estimated max ("Next time: 3 × 6 at 145 lb"), using the same target your plan's log form gives. The chart note says it in words ("Stay at 145 lb and try to get 6 reps on every set"). Every row now has one clear thing to try.
- [x] 2026-12-03: Lifts tab: smaller lifts (curls, raises) now show a "Next time" line under the heaviest set ("Next time: 27.5 × 10 or 25 × 11"): the next weight up at the same reps, or one more rep at the same weight. The chart note says it too.
- [x] 2026-12-02: Lifts tab on My progress: smaller lifts (curls, raises, other lifts that aren't big compound lifts) now show the heaviest set ("25 lb × 10") and a real set to aim for in 8 weeks (a heavier weight at the same reps, or more reps first) instead of an estimated one-rep max. Their chart shows the heaviest set each session. Big lifts keep the estimated max.
- [x] 2026-12-01: Log tab: when the unfinished sets are from several days, the unfinished line has a small day picker (date and set count) with "Not a workout", so a mistaken day can be cleared right there, with Undo.
- [x] 2026-11-30: Log tab: the "logged in a workout you haven't finished yet" line now has a "Not a workout" button next to "Finish it now" (when those sets are all from one day). It clears them right there, with an Undo button in the message. When they span several days, the line points to the Overview note to clear them.
- [x] 2026-11-29: Unfinished workouts note on My progress: each day now has a small "Not a workout" button that clears sets logged by mistake (only that day's unfinished sets; finished workouts are never touched), with an Undo button in the message that puts them back.
- [x] 2026-11-28: Home page Up next card: a small "1 workout isn't finished" link (or "2 workouts aren't finished") when sets from the last 30 days were logged without Finish workout. It opens My progress right at the "A workout isn't finished" note. Today's sets stay out of it while today's workout is in progress.
- [x] 2026-11-27: Log tab: the "exercises logged in a workout you haven't finished yet" line now has a "Finish them now" link that opens the Overview tab right at the "A workout isn't finished" note. The line also clears itself once everything is finished.
- [x] 2026-11-26: My progress: an "A workout isn't finished" note on Overview when sets from the last 30 days were logged but Finish workout was never tapped. "Finish it now" finishes today's plan workout on Plans (day checked off, usual Workout saved screen) or saves an older day as a finished workout right there, so those sets count in the log, lifts and weekly count.
- [x] 2026-11-25: Fitness Coach: gluten-free meal ideas. Picking Gluten-free on the protein foods list, or typing "gluten-free", "no gluten" or "celiac", swaps bread and pasta for quinoa (same protein on the list), seitan for tempeh, and asks for gluten-free oats, with a note that names tamari and points people with celiac disease to a doctor or registered dietitian. Buttons keep it gluten-free; "with gluten" shows every idea.
- [x] 2026-11-24: Protein foods list: a "Showing: Vegan, Gluten-free" line at the top of the list when filters are on (also when coming back later), with a "Show all foods" button that turns every filter off.
- [x] 2026-11-23: Protein foods list: a "Gluten-free" filter that hides seitan, wheat bread and pasta and points out gluten-free grains (quinoa, rice, potatoes, oats labeled gluten-free).
- [x] 2026-11-22: Fitness Coach: tempeh and seitan in vegan ideas. Vegan lunch ideas now include tempeh with black beans and rice (about 39 g), vegan dinner ideas include a seitan and edamame stir-fry (about 43 g, with a note that seitan is wheat gluten and tofu works instead), the vegan note names both (with a gluten note), and the "which foods have protein" answer lists them. The Vegan note on the protein foods list mentions tempeh too.

- [x] 2026-11-21: Protein foods list: added tempeh, seitan (with a note that it is wheat gluten) and pea protein milk to Plant foods, with typical grams per serving.

- [x] 2026-11-20: Protein foods list: the "An easy day could look like" line under the list follows the Vegetarian/Vegan choice: Vegetarian swaps chicken and salmon for eggs and a bean chili, Vegan gives a plant-only day (oats with soy milk, tofu or black bean wrap, lentils with pasta or rice, edamame or almonds).
- [x] 2026-11-19: Fitness Coach: true vegan meal ideas. Asking for vegan breakfast, snack, lunch, dinner or a whole day (or having Vegan saved on the protein foods list) now gives plant-only ideas with no eggs or dairy (tofu scramble, black beans on toast, roasted chickpeas, lentil pasta, bean chili), grams from the protein foods list, a whole vegan day of about 105 g, and a note on mixing plant proteins with a registered dietitian and vitamin B12. Vegan buttons follow, and vegetarian ideas offer a Vegan button.
- [x] 2026-11-18: Fitness Coach uses the Vegetarian or Vegan choice saved on the protein foods list: high-protein snack, lunch, dinner, which-meal and whole-day ideas start meat-free (Vegan adds the vegan note), with a line saying why, a link to change it, and a "with meat" button to see every idea. With the AI coach on, these meal-idea questions are answered on the device, so the choice is never sent anywhere.
- [x] 2026-11-17: Protein foods list on Gym basics: a "Vegan" button next to Vegetarian hides meat, fish, eggs and dairy (and their Jump to links), with a short plant-protein note pointing to a registered dietitian. Remembered on this device; Vegetarian and Vegan swap with one tap. Added unsweetened soy milk to plant foods.
- [x] 2026-11-16: Protein foods list on Gym basics: a "Vegetarian" button under the Jump to row hides the meat and fish group (and its Jump to link), says what it hid with a short vegan tip, and is remembered on this device. Tap again to show everything.
- [x] 2026-11-15: Fitness Coach: a vegetarian twist on the high-protein meal ideas. Saying "vegetarian", "veggie", "meatless" or "I don't eat meat" gets meat-free snack, lunch and dinner ideas (eggs, dairy, beans, lentils, tofu; breakfast ideas were already meat-free), a vegetarian whole day (about 105 g), and vegetarian buttons for the next meal. Regular meal ideas offer a "Vegetarian" button. Vegan questions add a short note on which foods to skip and lean on.
- [x] 2026-11-14: Fitness Coach: a fifth "A whole high-protein day" button after the which-meal buttons (or asking for "a sample high protein day" or "a protein meal plan") strings breakfast, lunch, a snack and dinner from the meal ideas into one sample day with grams for each and a total (about 100 g), with links to the calorie and protein estimator and the protein foods list, and a doctor-or-dietitian note. "How much protein a day?" still gets the protein-amount answer.
- [x] 2026-11-13: Fitness Coach: asking for high-protein meal ideas without naming a meal ("high protein meal ideas", "any protein meal ideas?") asks which meal, with four buttons (breakfast, lunch, dinner, snack) that each give that meal's three quick ideas. Questions like "how much protein per meal?" still get the protein-amount answer.
- [x] 2026-11-12: Fitness Coach: asking for high-protein lunch or dinner ideas gets three quick ideas with grams from the protein foods list (chicken or tuna sandwiches, lentils and rice, beef pasta, salmon and rice, tofu and edamame stir-fry), a link to the list, a doctor-or-dietitian note, and buttons for the next meal.
- [x] 2026-11-11: Fitness Coach: asking for a high-protein snack or breakfast ("high protein snack ideas", "protein breakfast?") gets three quick ideas with grams from the protein foods list, a link to the list, and a doctor-or-dietitian note, with buttons for the other meal and "How much protein do I need?".
- [x] 2026-11-10: Protein foods list: a "Back to top" link after the last group (under the dietitian note) takes phone users straight back to the Jump to row.
- [x] 2026-11-09: Protein foods list: a "Jump to" row (Meat and fish, Eggs and dairy, Plant foods, Carbs) at the top of the list on Gym basics, so phone users can skip straight to the group they want. Links to a part inside a closed answer now open that answer too.
- [x] 2026-11-08: Fitness Coach: asking which foods have protein ("what foods are high in protein?", "how do I get more protein?") gets a short answer with everyday protein foods and a link straight to the protein foods list on Gym basics, plus the calorie tool and a doctor-or-dietitian note. Other protein questions link the list too, and when the AI coach answers a protein foods question, a link to the list is always added at the end.
- [x] 2026-11-07: Protein in common foods: a new "Which foods have the most protein?" answer on Gym basics lists about 20 everyday foods (meat and fish, eggs and dairy, plant foods, everyday carbs) with a typical serving and its grams of protein, an easy sample day, and a see-a-doctor-or-dietitian note. The protein answer links to it, and the calorie tool now shows protein per meal (split over 4 meals) with a link to the list.
- [x] 2026-11-06: Couch to 5K: once all of week 9's runs are checked off (or the calendar has moved past week 9), the week bar on the Plans page shows a "You did it" card with next steps (keep 3 runs a week, add a few minutes at a time, or try the Cardio plan, with a button to it). The "Repeat a week" button steps aside once the plan is done.
- [x] 2026-11-05: Couch to 5K: when a week is being repeated, the home page's Up next card, the Your plan bar, and the Active tab on My progress say "Week 3 again" (the plan's own week), matching the Plans page, instead of the calendar week number.
- [x] 2026-11-04: Couch to 5K: a "Repeat week 3 instead" button in the week bar (from week 2 on) gives you the week before's runs again; the week shows as "Week 3 again", the plan steps up a week later, and checkmarks start fresh. Tap again (Undo) to put the plan back on schedule. The Your plan bar shows the right week too.
- [x] 2026-11-03: Log tab on My progress shows the time of day each workout was done next to its date ("Tue, Nov 3 · 6:40 pm"), from when its first exercise was saved; older logs without a saved time show just the date.
- [x] 2026-11-02: Home page Up next card: the bodyweight line also shows this week's change with an arrow and words ("▼ Down 1.5 lb a week", or "Steady this week"), the same number as the Bodyweight card, while your last weigh-in is under a week old.
- [x] 2026-11-01: My progress "This week" bodyweight tile shows the weekly change under the 7-day average with a down/up arrow and words ("▼ 1.1 lb a week", or "Steady this week"), matching the Bodyweight card's Weekly change.
- [x] 2026-10-31: My progress "This week" bodyweight tile says when you last weighed in ("Weighed in today", "yesterday", "5 days ago") with a Weigh in link after 4 or more days; if your last weigh-in is over a week old it shows how long ago instead of "Add one". Its links now go to the Bodyweight card on the same page.
- [x] 2026-10-30: Home page Up next card: once your 7-day average is within 1 lb (0.5 kg) of your goal weight, the bodyweight line says "You're at your goal weight" (holding steady is a win too) instead of showing how much is left; its link opens your weight on My progress.
- [x] 2026-10-29: Bodyweight line on the home page's Up next card, for people who already weigh in: "Weigh in today?" when it's been 4 or more days since the last weigh-in, and how much is left to lose or gain to a goal weight (from the 7-day average). A "Weigh in" link goes straight to the Bodyweight card on My progress.
- [x] 2026-10-28: Goal weight on the Bodyweight card (My progress): set an optional goal and see how much is left to lose or gain (from your 7-day average), a progress bar from your first weigh-in, and how long a safe pace takes (0.5 to 1% a week to lose, 0.25 to 0.5% to gain), plus your current pace when you're heading the right way. A goal below a healthy weight for your height (BMI under 18.5) isn't saved and points to a doctor or registered dietitian.
- [x] 2026-10-27: Bodyweight card on My progress (Overview): type today's weight and save; it shows your last weigh-in, 7-day average, weekly change, a small 30-day chart, and the same gentle caution as the Weight trend tool if you're losing fast. Saving a weigh-in (here or in the Weight trend tool) updates your bodyweight in Your starting point, so starting weights and the calorie tool (which already fills in weight and sex) use your latest weight. The "This week" bodyweight number now matches.
- [x] 2026-10-26: Log tab lists a day's exercises in the order you did them (each logged exercise now records when it was first saved; older logs follow the finished workout's order), instead of A to Z.
- [x] 2026-10-25: Lifts tab: "Now" (and the 8-week number) uses your best session of the last 3 weeks, so a light week or a tired day doesn't drop it; endurance reps use that session's working weight. "What are you training for?" starts on your goal from Your starting point (Strength for strength, Endurance for losing fat, otherwise Both) until you pick one.
- [x] 2026-10-24: Next target counts the sets you actually did: lighter warm-up sets don't count as sets done, an extra set past the plan is a bonus and no longer holds the weight back, and sets done lighter than your top weight ask you to do them all at that weight before it goes up.
- [x] 2026-10-23: "Your best lifts" on My progress: from Intermediate up, the estimated one-rep max shows only for big lifts (squat, bench, deadlift, presses, rows and similar); smaller lifts like curls and raises show the heaviest set lifted ("25 lb × 10"). Beginners already saw the heaviest set (2026-10-18).
- [x] 2026-10-22: Fitness Coach "Start this workout" lands on the day's exercises: the workout is saved in the best order, goes in as today's day of a multi-day Your plan (other days and checkmarks kept) instead of replacing it, and never opens with old checkmarks.
- [x] 2026-10-21: Your plan: Remove day happens right away (no confirm box) and shows a "Day removed" message with Undo, which puts the day, its checkmarks, and swaps back. This week's checkmarks now move with their days when one is removed.
- [x] 2026-10-20: When the plan changes an exercise (the 4-week beginner change, the weekly rotation, or Swap), the new one shows "Replaces Leg press (last 95×10)" and its first weight is worked out from what you last lifted on the old one (a little lighter while you learn it).
- [x] 2026-10-19: Swap shows a short list to pick from (same family first, then the same main muscle and equipment), each with your last weight or "New to you", plus "Put back" for the original. Every exercise with a fitting alternative gets Swap, not just ones in a rotation family.
- [x] 2026-10-18: Beginner "Your best lifts" on My progress shows the heaviest set actually lifted ("145 lb × 6") and how much heavier than the first; estimated max from Intermediate up.
- [x] 2026-10-17: Editing a day opens on Your workout and its muscle check; the full exercise list stays folded behind "+ Add exercises" (tap again to hide it).
- [x] 2026-10-16: Home page for returning users opens with "Welcome back" and an Up next card: today's day of your plan, its first exercises, and Start / Continue (also for your own plan, and when it's paused or the week is done). Your starting point stays folded once filled in.
- [x] 2026-10-14: My progress counts the same way everywhere: Overview, milestones, streaks, and Lifts count finished workouts (and logged cardio) like the Log tab; best-lift numbers use one rounding on Overview and Lifts, and gains show the unit ("+20 lb").
- [x] 2026-10-14: Heavy and light versions of the same lift keep their own targets (by rep range); starting weights a bit lighter for more sets; kg barbell and machine weights in 2.5 kg steps; strong entered lifts count toward the best-fit plan with a one-tap "Set my level"; home trainers see dumbbell starting weights.

- [x] 2026-10-14: Fixes from the second round of phone walkthroughs (beginner, intermediate split, home trainer at 58, advanced strength): progression judged by the plan each session was logged under (heavy and recover weeks no longer stall it), smaller capped weight jumps, next-dumbbell steps, lb/kg switch converts numbers, food questions go to the dietitian answer, home Coach workouts and the no-bench plan skip bench moves and your skip list, ready-made plans say "rest day" instead of swapping in another workout, the Active tab shows this week's real sets, the finish summary uses the plan card's words, checked-off cardio counts, and safer Cancel/Finish.

- [x] 2026-10-13: Light week (deload): a "Make this a light week" button in the Programs week bar halves the sets and suggests about 10% lighter weights for that week only; tap again to undo. Not shown on Couch to 5K, where repeating a week does the same job.
- [x] 2026-10-12: Pro principles deep dives: each of the six "Train like a pro" habits on the Pros page has a "How to start" guide that opens into practical beginner steps and a common mistake to avoid.
- [x] 2026-10-12: Muscle map on the Exercises page: spin the body by dragging (mouse or finger) or with Front / Side / Back buttons; point at or tap any of 21 muscles to highlight it in red and see what it does, the best exercises (with how-tos), and a beginner tip.

- [x] 2026-10-12 (owner requests): accounts code (Firebase; switches on when the owner adds the config), supplements guide, Couch to 5K / Tiered strength (GZCLP) / Muscular endurance circuit plans with source credits, Glutes & legs and Upper body focus plans, sex setting and smaller jumps on light lifts, rewards (PRs, streaks, milestones), 4-week training waves, My progress page, cardio logging, calmer page transitions, and a calmer home page.

- [x] 2026-10-12 (overnight): Build muscle plan (3-day full body); the quick start's "Build muscle" now opens it instead of the advanced Classic Physique split.
- [x] 2026-10-12 (overnight): link previews and a site icon for sharing; Gym basics answers link to the right plan, tool, or guide; "Print this week" gives a two-column gym sheet with blanks to write in sets.
- [x] 2026-10-12 (overnight): "Where to next?" row at the bottom of every page (set in `NEXT_STEPS` in script.js).
- [x] 2026-10-12 (overnight): three new plans: No gym needed (home, bodyweight, 3 days), Short on time (2 days), and Dumbbells only (3 or 4 days). Home and dumbbell plans only rotate into exercises their equipment allows. 6 new exercise guides (103 total).
- [x] 2026-10-12 (overnight): weight trend tracker on the Tools page (7-day average, weekly change, gentle caution on fast loss).
- [x] 2026-10-12 (overnight): Programs page remembers your plan, marks the day that's up next, and the home page offers "Continue".
- [x] 2026-10-12 (overnight): exercise library page with search and muscle filters; Exercises menu.
- [x] 2026-10-12 (overnight): rest timer on every exercise.
- [x] 2026-10-12 (overnight): Start page first-day guide with a gym-bag checklist, 5-minute warm-up, and gym glossary.
- [x] 2026-10-12 (overnight): workout log with next-session targets, progress chart with 8-week projection, CSV export, and "Make it yours" settings that tailor Classic Physique.
- [x] 2026-10-12 (overnight): weekly exercise rotation (accessories weekly, main lifts every 4 weeks), week navigation, and Swap.
- [x] 2026-10-12 (overnight): "How to" guide for all 97 exercises with a YouTube demo search.
- [x] 2026-10-12 (overnight): one page per menu tab, shared header and footer, new brand-style look and home page; Programs and Gym basics dropdowns list every plan and question.
- [x] 2026-10-12: New front page with a quick-start plan picker, a "Train like a pro" section with links to pro athletes' official channels, and the Classic Physique program (4 and 5 days).
- [x] 2026-10-11: Launched the site with Start here paths, the program builder, three tools, Gym basics, and the contact form.
