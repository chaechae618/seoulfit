Engineering journey
===================

This is the decision log behind SeoulFit: what we assumed, what the data and tests showed, and how each finding changed the next step. Most of the work turned out to be about data and checks rather than the model.

| Stage | Question | Outcome | Next decision |
| --- | --- | --- | --- |
| 1 | Do existing LLM planners fail, and how? | 8 LLMs drop constraints and ignore time and distance | Define the problem as feasibility |
| 2 | What should retrieval return? | Single places lose visit order | Retrieve whole day courses |
| 3 | Is the course data clean? | Area labels, category labels and station names posing as places | Flag and filter, version the data |
| 4 | Where do opening hours come from? | Public data partial, LLM web search unreliable | Google Places structured hours |
| 5 | Why do plans miss meals? | The LLM forgets them | Choose meals in code before generation |
| 6 | How dense should a day be? | A one-day trip came back with 25 stops | Pace sets hard limits |
| 7 | Does Repair converge? | Some issues had no fix and looped | Convergence loop with rollback, unfixable issues excluded |
| 8 | Does the app survive a real phone? | Store rejection for endless loading | Production URL, timeouts, retry states |
| 9 | Is SeoulFit actually better? | v1 benchmark had a blind spot | Fair benchmark with external verification |


1. Measuring the problem before building
---------------------------------------

We started from a simple observation: AI trip plans read well and fail on the street. To check it, we wrote one request with realistic constraints (a foreigner, English only, vegetarian, a budget, K-pop and traditional culture, an unhurried pace) and gave it to 8 LLMs. The places were reasonable. The plans were not: dietary limits were dropped for some meals, days jumped across the city, nothing accounted for rest or for how long transit takes, and no model reasoned about whether a place was open that day.

A survey of international students at Hongik University gave the user side. Open answers mentioned address mismatches between the two major Korean map apps, confusing transfers and not knowing local etiquette. 90 % asked for accurate meal information and 90 % for accurate prices.

Together they moved the target from "recommend good places" to "produce a day a foreigner can actually do".


2. From places to courses
-------------------------

A standard RAG over places can tell the model which cafés are popular, but not which order people walk through Seongsu, or how a day in Jongno is usually shaped. Visit Seoul and Visit Korea publish recommended day courses written by people who know the city. We structured them as sequences (first course data: 126 courses) and retrieved whole courses that match the traveller, letting the LLM adapt a human-shaped day rather than invent one. We called this Experience RAG.


3. The course data was dirtier than it looked
--------------------------------------------

Once the Critic started checking places, the data problems surfaced one by one.

1. **Areas posing as places.** 32 entries had addresses containing "일대" or "Around", meaning a whole neighbourhood rather than a venue. Manual review showed only 4 were true areas (Seongsu-dong, Jongno, Insa-dong Culture Street, Samcheong-dong Street). They got an `is_area_type` flag so the Critic does not check opening hours for a street. One entry, a "retro café" with "specific café undecided" in its address, was a placeholder and was flagged for review.
2. **Categories posing as places.** Reviewing all 126 courses found 16 entries in 10 courses that were activity labels, such as "Karaoke" or "Jjimjilbang", not businesses. They were flagged `is_generic_activity` and later removed.
3. **Stations posing as stops.** Course starts and ends were often subway station names. They became transit markers, not stops.

Each fix produced a new data version, from v2 to v7. The current v7 keeps 90 courses: thin courses, restaurant-only courses, courses spread too widely and generic stops were removed.


4. Opening hours: three sources, one that worked
-----------------------------------------------

Visiting a palace on its closing day is the most obvious failure, so we needed closing days. We tried three sources in turn.

1. **Public tourism data.** Matching Seoul's official tourism dataset to our places gave 79 exact and 35 loose matches. 17 loose matches were wrong places and were excluded. The Korea Tourism Organization API added more, but its store-level results were noisy enough that we stopped extending it. Large attractions were covered; many smaller places were not.
2. **LLM web search.** We built `closure_check.py` to ask Gemini with search grounding whether each place was closed on the trip date, with strict rules: an allowed status value and a source URL, or the answer is rejected. Only 1 of 8 checks came back confirmed, and grounding returned no sources in 6 of 8 calls. A retry on empty grounding helped stability but not trust, and a comparison with the OpenAI API did not change the picture.
3. **Google Places structured hours.** The `regularOpeningHours` field gives weekly hours directly. Accuracy was better than anything tried before, so closing weekdays were derived from it (course data v6), and the Critic gained the `CLOSED_ON_ASSIGNED_DAY` rule.

The lesson: when a question has a structured answer somewhere, fetch the structure instead of asking a model to search for it.


5. Meals cannot be left to the model
------------------------------------

Generated days often had no lunch, or lunch at 3 p.m. Asking the LLM more firmly did not fix it reliably, so meals moved into code.

The first source was the 180 Michelin Seoul restaurants. Measured across areas and dietary constraints, 43.8 % of meal slots found no candidate, and failures split cleanly by area: some areas 100 %, others 0 %. The search radius was the cause. At 1.5 km the failure rate fell to 10.7 %, with 0 % for travellers without dietary limits. Checking area centre points showed some were badly placed for restaurants, so meals got their own centre points. The remaining 64 failures were all in three areas (DMC, Wangsimni, Yeouido) for travellers avoiding Korean food. A second layer, Google Places, fills those slots.

Later the rule changed again: instead of searching around a fixed area point, each meal is chosen for the stops before and after it, within 1 km, and diet-aware. Lunch and dinner are fixed before Gemini writes the day, and the model is told not to add restaurants itself.


6. A one-day trip with 25 stops
-------------------------------

Testing a single-day trip produced one day with 25 places. There was a lower bound on stops per day but no upper bound, so everything retrieved survived. We made pace the single source of truth for density (`_pace_bounds`), and added a trim step that removes the lowest-priority stops beyond the limit. Later, relaxed pace was redefined as fewer places, not an earlier night.


7. Making Repair converge
-------------------------

A static review of the whole pipeline found several real bugs rather than prompt issues.

1. Replacement candidates for a closed place could themselves be closed on that day. Candidates now exclude places closed on the assigned weekday.
2. The Critic used its own list of 19 areas while the geo module had more, so some requested areas could never count as covered. Both now use one area taxonomy.
3. Duplicate removal ran last, so removing a duplicate could leave a day under the minimum after it had been checked. It now runs before the fill steps.

We then turned Critic and Repair into a loop: score, repair, rescore, and roll back if the score drops. Two issue types, scattered routes and high foreigner friction, had no Repair action, so they kept the loop alive forever. They were excluded from the convergence test and reported as notes instead. The Replanner, an LLM rewrite of a single day, runs only when a high-severity issue survives, and its output is accepted only if the Critic score does not fall.

When the swap feature (replace one stop) returned no candidates at all, the cause was the same pattern: it only reused the existing candidate pool. A Google Places fallback fixed it.


8. The store said "it never loads"
---------------------------------

The first ONE store submission was rejected because every feature loaded forever. The release build had no production URL and fell back to the Android emulator address, and some requests had no timeout, so on a real device nothing failed and nothing finished. The fix was a production URL at build time, timeouts on every network call, and visible error states with retry buttons, including on the very first greeting call, which had no error handling at all.


9. The benchmark that measured nothing
-------------------------------------

The first benchmark compared SeoulFit with GPT-4o on 7 scenarios and 13 metrics adapted from TripTailor. SeoulFit won overall (0.772 against 0.705), mostly on meal coverage and transport feasibility. Looking at the details changed how we read it.

1. Opening hours and language access were 0.5 for both systems in every scenario, the neutral score for "unknown". The most important feasibility check was not being measured.
2. SeoulFit lost on feasibility in two long multi-area scenarios.
3. SeoulFit's places were partly scored with SeoulFit's own data.

The final benchmark answered all three. Every place from both systems goes through the same external path (Google Places for hours and status, review labels by a model that does not know the source), 9 personas cover diets, families, seniors and night trips, and the difference is tested per persona. SeoulFit won 9 of 9 with a score of 0.864 against 0.786 (p = 0.004), and the plans from the baseline contained 7 closed venues against none. Foreigner fit showed no significant difference, and that is now the clearest next target.
