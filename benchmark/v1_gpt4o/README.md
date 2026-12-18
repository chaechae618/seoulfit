Benchmark v1: SeoulFit against GPT-4o
=====================================

The first comparison between SeoulFit and a single GPT-4o call, run in September 2026. It is kept here because its weaknesses shaped the final benchmark in `backend/evals/`.

| File | Contents |
| --- | --- |
| `scenarios.md` | The 7 trip requests (1 to 5 days, single and multi-area, vegetarian, family) |
| `gpt_results/`, `seoulfit_results/` | The itineraries each system produced |
| `benchmark_evaluate.py` | Scoring: 13 metrics grouped into F, ECS and FG |
| `final_results.json` | Per-scenario scores and violations |

Run with `python benchmark_evaluate.py --no_api` for the offline metrics, or without the flag to include Google Places lookups for opening hours and constraint checks.

Results (mean over 7 scenarios)
-------------------------------

| Metric | SeoulFit | GPT-4o |
| --- | --- | --- |
| Overall | 0.772 | 0.705 |
| F, feasibility | 0.690 | 0.542 |
| MC, meal coverage | 0.619 | 0.390 |
| TF, transport feasibility | 0.950 | 0.737 |
| OH, opening hours | 0.500 | 0.500 |
| ECS, experience consistency | 0.934 | 0.878 |
| CP, cluster preservation | 0.971 | 0.899 |
| FS, activity flow | 0.834 | 0.722 |
| FG, foreigner fit | 0.692 | 0.697 |
| LA, language access | 0.500 | 0.500 |

Why it was replaced
-------------------

1. **OH and LA measured nothing.** Both were exactly 0.5 for both systems because the default for "unknown" is 0.5 and almost every place was unknown. Opening hours are the core feasibility check, so this was the biggest gap.
2. **Two losses.** SeoulFit scored lower on F in scenarios 6 and 7 (0.49 against 0.59), long multi-area days where meals landed outside meal windows. That fed the later change to choose each meal for the stops around it.
3. **Unequal verification.** SeoulFit's places were partly scored with SeoulFit's own data. The final benchmark verifies every place from both systems through the same Google Places path, with blind review labelling, and tests the difference with a paired test over personas.
