SeoulFit
========

SeoulFit is a Seoul trip planner for foreign visitors that produces itineraries people can actually follow. A traveller describes the trip in a chat. SeoulFit retrieves real day courses that human travellers have walked, has an LLM write a plan on top of them, and then a Critic checks every day against opening hours, travel time, meal times and the traveller's constraints, and a Repair step fixes what fails. It ships as a Flutter app (released on ONE store) backed by FastAPI and LangGraph.

In a blind benchmark against a single GPT call on 9 traveller personas, SeoulFit scored **0.864 against 0.786** and won all 9 (p = 0.004). The gain comes from feasibility (**0.927 against 0.775**), and GPT's plans contained **7 permanently closed venues where SeoulFit's contained none**. The project placed **4th overall at the 2026 Creative Capstone Design Competition**.

| | |
| --- | --- |
| Context | Hongik University, Industrial Data Engineering, team of three, March to September 2026 |
| My role | Problem definition and user research, 8-LLM comparison, course and place data (opening hours, closures, contamination cleanup), meal slots, Critic and Repair fixes, the first evaluation framework and benchmark, Android release |
| Team | [kdlee02](https://github.com/kdlee02), [zzhynny](https://github.com/zzhynny) |
| Stack | Flutter, FastAPI, LangGraph, Gemini 2.5 Flash, Google Places API, ODsay transit API, Python |
| Result | Android app on ONE store, competition 4th place, reproducible benchmark |

Why this project
----------------

LLM trip planners are good at sounding right. Ask one for "three days in Seoul, vegetarian, K-pop, not too packed" and it returns a confident list of famous places. Following that list is another matter: a palace on its closing day, a restaurant that shut down last year, lunch at 3 p.m., two districts an hour apart back to back.

We checked this before building anything. We gave the same constrained request (nationality, English only, vegetarian, budget, K-pop, traditional culture, a relaxed pace) to **8 different LLMs**. The places were plausible, but constraints were dropped, and no model reasoned about travel time, rest or how dense a day was. In parallel, a survey of international students at Hongik University asked what they actually needed on a trip: cultural and etiquette norms, places nearby while moving, accurate prices and meal information, and local events. Price and meal accuracy were each asked for by 90 % of respondents.

So we defined the problem as **feasibility**, not recommendation quality. The question is not "are these good places?" but "can a foreign visitor who does not read Korean actually do this day, in this order, on this date?"

Design decisions
----------------

| Decision | Alternative we rejected | Why |
| --- | --- | --- |
| Retrieve whole day courses (Experience RAG) | Retrieve individual places (POI RAG) | Place retrieval knows what is good, not what order people visit things in. Real course sequences from Visit Seoul and Visit Korea carry walking order and day shape for free |
| Code decides questions that have a right answer; the LLM decides taste | Let the LLM check its own plan | "Is Gyeongbokgung open on Tuesday?" is a data lookup. Asking a model to self-check produced confident wrong answers |
| Generate, then Critic, then Repair, then optionally Replan | One-shot generation | A single generation exposes hallucinated places, closed-day visits and impossible routes directly to the user |
| Deterministic Repair, LLM Replanner only as a last resort, accepted only if the score does not drop | Let the LLM regenerate on every issue | Rule-based fixes are predictable and testable. The LLM retry can make things worse, so it must earn its place |
| Opening hours from the Google Places structured field | LLM web search for closures | Web-search grounding confirmed only 1 of 8 checks and returned no sources 6 times out of 8 |
| Meals fixed before the LLM writes the day | Ask the LLM to include meals | The LLM forgot meals or put them at odd times. Lunch and dinner are now chosen first, from 180 Michelin Seoul restaurants, then Google Places |
| Pace sets a hard number of stops per day | Let the model decide density | A one-day trip once came back with 25 stops |

The full record of what failed along the way is in [docs/JOURNEY.md](docs/JOURNEY.md). The detailed architecture (Korean) is in [docs/ARCHITECTURE.ko.md](docs/ARCHITECTURE.ko.md).

How it works
------------

```mermaid
flowchart LR
    U[Traveller chat] --> C[Collect and confirm trip details]
    C --> R[Retrieve one real course per day]
    R --> P[Planner: meals first, then Gemini writes each day]
    P --> CR[Critic, Repair, Replanner]
    CR --> A[App: itinerary, map, transit, swap]
    DB[(90 day courses)] --> R
    M[(180 Michelin restaurants)] --> P
    PF[(Place facts: hours, closures, review labels)] --> R
    PF --> CR
    G([Google Places]) --> P
    G --> CR
```

1. **Collect.** The chat asks one question at a time (dates, areas, interests, diet, pace) and fills a typed `TravelState`.
2. **Retrieve.** For each day, only courses that touch the requested area are candidates. The top three by embedding similarity go to an LLM judge, which picks one or returns `null` when nothing fits, because similarity alone cannot say "no match". Days without a matching course are built by a small ReAct agent with place search and opening-hour tools.
3. **Plan.** Lunch and dinner are fixed first. Gemini then writes each day in parallel, only from the supplied place list. A validator deletes any place not on the list, enforces requested areas, inserts the meals, trims to the pace limit and computes transit legs.
4. **Critic and Repair.** The Critic scores the plan and lists issues such as `CLOSED_ON_ASSIGNED_DAY`, `REQUESTED_AREA_UNDER_COVERED`, `NO_MEAL_SLOT` and `DAY_RUNS_LATE`. Repair fixes them in a fixed order without an LLM: cover areas, swap closed places, fill meals, fill thin days, remove duplicates, then move stops to open hours and refit the day to its end time. If a high-severity issue survives, the Replanner rewrites that day once and the result is kept only if the Critic score does not fall.

Installation and usage
----------------------

The back end needs Python 3.11+ and a `.env` file in `backend/` with `GEMINI_API_KEY` and `GOOGLE_API_KEY`. `ODSAY_API_KEY` (transit) and `EGEN_API_KEY` (emergency rooms, Korea Tourism events) are optional. See [backend/README.md](backend/README.md) for every endpoint and key.

    cd backend
    python3 -m venv venv && source venv/bin/activate
    pip install -r requirements.txt
    uvicorn api:app --reload --port 8000 --no-proxy-headers

The app needs Flutter 3. In debug builds the Android emulator reaches the back end at `10.0.2.2:8000` and other platforms at `localhost:8000`.

    flutter pub get
    flutter run

Release builds must always be given the deployed back end with `--dart-define=API_BASE_URL=https://...`. Forgetting this is exactly what got the first store submission rejected (see below).

Evaluation
----------

### What to measure

The metrics extend TripTailor (Wang et al., ACL 2025) from inter-city trips to foreign tourism inside one city. Three groups are scored from 0 to 1.

| Group | Components | Question it answers |
| --- | --- | --- |
| F, feasibility | Meal slots at real meal times (MC), enough time between stops (TF), visits inside opening hours (OH) | Can this day physically be done? |
| ECS, experience consistency | Route distance (RD), visit duration (VD), sequence similarity to human courses (SS), cluster preservation (CP), activity flow (FS) | Does it flow like a day a person would plan? |
| FG, foreigner fit | Language access (LA), mobility complexity (MB), constraint compliance such as diet (CC), reservation and cash barriers flagged (AB), cultural friction flagged (CF) | Can someone who does not speak Korean manage it? |

`Score = (F + ECS + FG) / 3`. Metric definitions are in [backend/evals/README.md](backend/evals/README.md).

### Fair benchmark (final)

Both systems receive the same 9 personas (25 trip days in total): first-time culture visitor, vegan foodie, halal family, family with children, K-pop fans, shopping and beauty, night culture, a five-day mixed trip and seniors with little English. The baseline is a single GPT call with no quality instructions. Every visited place from **both** systems is verified through the same path: Google Places lookup for hours and business status, then review labels by Gemini, which does not know which system the place came from. SeoulFit's internal database is not used for scoring.

| Metric | SeoulFit | GPT | Difference | 95 % CI | Win / loss / tie | p |
| --- | --- | --- | --- | --- | --- | --- |
| F | **0.927** | 0.775 | +0.152 | [+0.100, +0.215] | 9 / 0 / 0 | 0.004 |
| ECS | **0.886** | 0.821 | +0.065 | [+0.034, +0.098] | 8 / 0 / 1 | 0.008 |
| FG | 0.779 | 0.763 | +0.016 | [−0.006, +0.040] | 5 / 4 / 0 | 1.000 |
| **Score** | **0.864** | 0.786 | **+0.078** | [+0.058, +0.102] | 9 / 0 / 0 | 0.004 |

The advantage is in feasibility and flow, exactly where the Critic and Repair loop works. The biggest gaps were the vegan (+0.138) and night culture (+0.121) personas, where GPT picked closed restaurants or missed meal times. Foreigner fit shows no significant difference, which is an honest result: SeoulFit adds notes for cash-only or reservation-required places, but it does not yet choose places for language access.

### Earlier benchmark (v1) and what it changed

The first benchmark, in [benchmark/v1_gpt4o](benchmark/v1_gpt4o/README.md), compared SeoulFit with GPT-4o on 7 scenarios using 13 metrics.

| | SeoulFit | GPT-4o |
| --- | --- | --- |
| Overall | **0.772** | 0.705 |
| F, feasibility | **0.690** | 0.542 |
| Meal coverage (MC) | **0.619** | 0.390 |
| Transport feasibility (TF) | **0.950** | 0.737 |
| ECS | **0.934** | 0.878 |
| FG | 0.692 | 0.697 |

It showed the direction, but it had three problems that shaped the final benchmark. Opening hours (OH) and language access (LA) were 0.5 for both systems in every scenario because most places were "unknown", so the most important feasibility check measured nothing. SeoulFit lost on feasibility in two of the seven scenarios, which pointed to meal placement and long multi-area days. And scoring used SeoulFit's own data for its own places. The final benchmark fixed all three by verifying every place from both systems through the same external source.

### Limitations

- Each persona ran once, so run-to-run variance is not measured.
- Trip purpose fit (did the K-pop fan get K-pop?) is not a metric yet.
- SeoulFit builds its place facts with the same Google pipeline used for verification, which favours it on OH, AB and CF. This is stated rather than hidden.

What came next
--------------

**App release.** The Android build was submitted to ONE store and rejected: "long loading in every feature". The release APK had been built without a production URL, so it fell back to the emulator address `10.0.2.2`, and several HTTP calls had no timeout. On a real phone every request therefore waited forever. We rebuilt with the deployed URL, added timeouts to every network call, and added error states with retry buttons to the screens that used to hang, then resubmitted.

**Competition.** SeoulFit placed 4th overall at the 2026 Creative Capstone Design Competition.

**Features after the competition.** A CRAG-style judge decides per day whether the retrieved course is enough, a ReAct agent builds days no course fits, and Seoul Lens narrates a landmark with grounded audio.

**Roadmap.**

1. Run each persona several times and report variance, then add a trip-purpose metric.
2. Make foreigner fit an optimisation target, not only a note: prefer places with confirmed English support for travellers who ask for it.
3. Write up the evaluation framework, TripTailor extended to intra-city foreign tourism with blind external verification, as a short paper.
4. Deploy the back end publicly and collect check-in data from real trips to replace synthetic personas.

Repository layout
-----------------

| Path | Contents |
| --- | --- |
| `lib/` | Flutter app |
| `backend/` | FastAPI and LangGraph pipeline: `graph.py`, `planner.py`, `critic_repair.py`, `meal_slots.py`, `retrieval.py` |
| `backend/dataset/` | Course data versions, Michelin restaurants, place facts |
| `backend/evals/` | Final benchmark, sensitivity and judge evaluations |
| `benchmark/v1_gpt4o/` | First benchmark against GPT-4o |
| `docs/ARCHITECTURE.ko.md` | Detailed architecture and evaluation (Korean) |
| `docs/JOURNEY.md` | Decision log |
| `docs/related-work.md` | Related work on LLM itinerary generation and repair |

What I learned
--------------

The model was never the bottleneck. Most of the quality came from data work nobody sees: removing "Karaoke" entries that were categories rather than places, finding which source actually knows when a palace closes, deciding that lunch is chosen before the model writes a word. The other lesson was about evaluation. Our first benchmark looked good, and it was still wrong in a way that mattered, because a metric stuck at 0.5 for both systems is not a tie, it is a missing measurement.
