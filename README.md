# RoboCup@Home 2027 Simulation Leaderboard

Ranks SHAPE's code versions by their simulated score in the Pick and Place Challenge.

## How it works

Each evaluation (`sim/eval.sh` of 2027_at_home_picknplace) adds one JSON file to `results/`. A push to `main` runs [the workflow](.github/workflows/pages.yml), which merges the files into `results.json` and deploys `site/` to GitHub Pages.

- **Score:** the `total` of the attempt, averaged over the attempts. `sim/judge.py` of 2027_at_home_picknplace calculates it by rule 3.5.3: a penalty only reduces points earned after it, so the rows of the score sheet can add up to a different number.
- **Time:** simulation time. An attempt ends after 7:00 minutes and is scored on what was achieved until then. Time only ranks versions with equal scores.
- **Ranking:** the 10 best versions.
- **Recent Evaluations:** the 5 latest result files, each with its own score, whatever its rank.
- **Version:** evaluations with the same commits of all three repositories share one row of the ranking.

An evaluation has 10 attempts, one for each of the layouts 1–10 of `sim/scenario.py`.

## Result file

`results/<date>-<run_by>.json`, for example `results/20261230T120000Z-octocat.json`:

```json
{
  "branch": "feat/example",
  "commits": {"2027_at_home_picknplace": "<sha>", "2027_at_home_sim": "<sha>", "2027_at_home_robot": "<sha>"},
  "run_by": "octocat",
  "date": "2026-12-30T12:00:00Z",
  "attempts": [
    {"scenario": 1, "time_s": 420, "counts": {"recognize": 9, "pick": 5, "dropped_floor": 1}, "total": 310},
    ...
  ]
}
```

`counts` holds how often each action of the score sheet happened. The keys are listed in `SHEET` in [site/index.html](site/index.html); a missing key counts as 0.

## Local preview

```bash
find results -name '*.json' -exec cat {} + | jq -s . > site/results.json
python3 -m http.server -d site 8000   # http://localhost:8000
```
