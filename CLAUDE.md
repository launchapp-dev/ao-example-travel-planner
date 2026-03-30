# Travel Planner — Agent Context

## What This Repo Does

This is an AO workflow example that builds complete, personalized travel itineraries using a
multi-agent pipeline. Six specialized agents collaborate to research destinations, plan day-by-day
schedules, find accommodations, validate budgets, review quality, and add finishing touches.

## Directory Structure

```
travel-planner/
├── .ao/workflows/       # AO workflow definitions
├── config/
│   └── preferences.yaml # Trip preference template
├── requests/
│   └── sample-trip.yaml # Ready-to-run Tokyo trip request
├── output/              # Generated trip outputs (written by agents)
│   ├── trip-preferences.json
│   ├── trip-brief.md
│   ├── itinerary.md / itinerary.json
│   ├── accommodations.md
│   ├── budget.md / budget.json
│   ├── review.md
│   ├── concierge-guide.md
│   └── trip-package.md  # Final compiled package
├── research/            # Destination research notes (written by agents)
│   ├── destination-intel.md
│   └── activities.md
└── scripts/
    └── compile-output.sh
```

## Agent Responsibilities

- **destination-researcher** (Haiku): Reads trip requests, gathers destination intel,
  researches activities. Runs twice: once to parse preferences, once for full research.
- **itinerary-planner** (Sonnet): Builds the day-by-day schedule optimized for geography
  and budget. May be re-invoked if budget is over or review finds issues.
- **accommodation-finder** (Haiku): Finds lodging options near the itinerary's activity zones.
- **budget-analyst** (Sonnet): Costs everything out and returns a budget verdict that routes
  the pipeline forward, backward one step (over-budget), or backward two steps (way-over).
- **trip-reviewer** (Opus): Quality gate — checks pacing, logistics, budget accuracy,
  and interest fit. Can approve, request rework, or fail the plan.
- **concierge** (Sonnet): Final phase — packing list, emergency info, local tips, phrases, apps.

## Key Files to Read

When working in this repo, always start by reading:
1. `requests/sample-trip.yaml` — the current trip request
2. `output/trip-preferences.json` — structured preferences extracted from the request
3. `output/trip-brief.md` — human-readable trip summary

## How the Budget Rework Loop Works

The `estimate-budget` phase returns one of three verdicts:
- `within-budget` → proceed to `review-trip`
- `over-budget` → go back to `plan-itinerary` with instruction to swap expensive activities
- `way-over` → go back to `research-destination` to find a cheaper alternative destination

Maximum 3 rework attempts before the workflow fails.

## Output Files Expected by Each Agent

Agents read from `output/` and `research/` directories. These files are created progressively:
- Phase 1 (parse-request) → writes `output/trip-preferences.json`, `output/trip-brief.md`
- Phase 2 (research-destination) → writes `research/destination-intel.md`, `research/activities.md`
- Phase 3 (plan-itinerary) → writes `output/itinerary.md`, `output/itinerary.json`
- Phase 4 (find-accommodations) → writes `output/accommodations.md`
- Phase 5 (estimate-budget) → writes `output/budget.md`, `output/budget.json`
- Phase 6 (review-trip) → writes `output/review.md`
- Phase 7 (finalize-trip) → writes `output/concierge-guide.md`
- Phase 8 (compile-output) → writes `output/trip-package.md`

## Running a Custom Trip

1. Copy `config/preferences.yaml` to `requests/my-trip.yaml`
2. Fill in your destination, dates, budget, and interests
3. Run: `ao workflow run plan-trip`
4. Watch outputs appear in `output/` as each phase completes
5. Final package: `output/trip-package.md`
