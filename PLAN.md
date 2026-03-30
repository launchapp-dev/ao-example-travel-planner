# Travel Planner — Example Plan

## Overview

An AI-powered travel itinerary planner that takes traveler preferences (destination, dates, budget, interests) and produces a complete, day-by-day itinerary with accommodations research, activity recommendations, budget breakdown, packing list, and emergency info.

This example showcases AO as a **planning and optimization system** — multiple agents collaborate to research, plan, and validate a trip, with budget-based rework loops ensuring the final itinerary is both exciting and affordable.

---

## Agents

| Agent | Model | Role |
|---|---|---|
| **destination-researcher** | `claude-haiku-4-5` | Fast web researcher — pulls destination info, weather, visa requirements, safety advisories |
| **itinerary-planner** | `claude-sonnet-4-6` | Core planner — builds day-by-day itinerary with activities, timing, transit |
| **accommodation-finder** | `claude-haiku-4-5` | Searches for lodging options — hotels, hostels, Airbnb-style stays, sorted by value |
| **budget-analyst** | `claude-sonnet-4-6` | Costs everything out — flights estimate, lodging, food, activities, transport, contingency |
| **trip-reviewer** | `claude-opus-4-6` | Senior reviewer — validates itinerary quality, pacing, budget fit, completeness |
| **concierge** | `claude-sonnet-4-6` | Final touches — packing list, emergency contacts, local tips, phrasebook, cultural notes |

**Models used:** 3 different models — Haiku for fast data gathering, Sonnet for planning and analysis, Opus for final quality review.

---

## Phase Pipeline

```
1. parse-request        (agent)     — destination-researcher reads trip request, extracts
                                      structured preferences (dates, budget, interests, constraints)
2. research-destination (agent)     — destination-researcher gathers destination intel:
                                      weather, visa, safety, local transport, best neighborhoods
3. plan-itinerary       (agent)     — itinerary-planner builds day-by-day schedule with
                                      morning/afternoon/evening activities, transit between spots
4. find-accommodations  (agent)     — accommodation-finder researches lodging near itinerary
                                      hotspots, ranked by value and location convenience
5. estimate-budget      (agent)     — budget-analyst costs everything: lodging, food, activities,
                                      local transport, tips, contingency buffer
                                      Decision contract: { verdict: within-budget|over-budget|way-over, total, breakdown }
   on_verdict:
     within-budget → review-trip
     over-budget   → plan-itinerary (rework — planner swaps expensive activities for cheaper ones)
     way-over      → research-destination (rework — researcher finds cheaper destination alternatives)
6. review-trip          (agent)     — trip-reviewer validates overall quality:
                                      pacing, logistics feasibility, budget accuracy, completeness
                                      Decision contract: { verdict: approve|rework|fail, issues[] }
   on_verdict:
     approve → finalize-trip
     rework  → plan-itinerary (fix identified issues)
     fail    → research-destination (fundamental destination/timing issues)
7. finalize-trip        (agent)     — concierge generates packing list, emergency info,
                                      cultural tips, useful phrases, app recommendations
8. compile-output       (command)   — Assembles all outputs into final trip package (markdown + JSON)
```

### Key Routing

- **Budget gate** — the budget-analyst can send the pipeline backward two different ways:
  - `over-budget` → back to itinerary planner (swap expensive activities)
  - `way-over` → all the way back to destination research (need cheaper alternatives)
- **Quality review** — trip-reviewer can rework the itinerary or fail the whole plan
- **Max rework attempts: 3** — prevents infinite loops on impossible budgets
- **Concierge only runs after approval** — no wasted work on packing lists for rejected trips

---

## Workflows

### `plan-trip` (default)
Full pipeline: parse → research → plan → accommodations → budget → review → finalize → compile

### `quick-plan`
Abbreviated: parse → research → plan → compile
Skips accommodations, budget analysis, review, and concierge — produces a rough itinerary fast.

---

## MCP Servers

- **filesystem** — read/write trip requests, itineraries, research notes, final outputs
- **sequential-thinking** — used by itinerary-planner for optimizing day-by-day routing and by trip-reviewer for structured quality assessment

---

## Supporting Files

```
examples/travel-planner/
├── .ao/workflows/
│   ├── agents.yaml
│   ├── phases.yaml
│   ├── workflows.yaml
│   └── mcp-servers.yaml
├── config/
│   └── preferences.yaml         # Default trip preferences template
├── requests/
│   └── sample-trip.yaml          # Sample trip request (Tokyo, 7 days, $3000 budget)
├── output/                       # Generated trip packages (gitignored except .gitkeep)
├── research/                     # Destination research notes (gitignored except .gitkeep)
├── scripts/
│   └── compile-output.sh         # Assembles final trip package from phase outputs
├── PLAN.md
├── CLAUDE.md
└── README.md
```

---

## AO Features Demonstrated

1. **Web search MCP** — destination research, accommodation search, activity discovery
2. **Multi-agent pipeline** — 6 specialized agents (researcher, planner, accommodation finder, budget analyst, reviewer, concierge)
3. **Output contracts** — structured itinerary JSON, budget breakdown, accommodation rankings
4. **Phase routing with rework loops** — budget overrun sends pipeline back to different phases depending on severity
5. **Decision contracts** — budget verdict (within/over/way-over) and review verdict (approve/rework/fail)
6. **Sequential-thinking MCP** — structured reasoning for itinerary optimization and quality review
7. **Multi-model routing** — Haiku for data gathering, Sonnet for planning, Opus for quality gates
8. **Command phases** — shell script to compile final output package

---

## README Outline

1. One-liner: "AI-powered travel itinerary planner with budget-aware rework loops"
2. Workflow diagram (ASCII showing phase flow with budget and review decision branches)
3. Quick start: `cd examples/travel-planner && ao daemon start`
4. Agent roster table
5. How budget routing works (within → over → way-over, different rework targets)
6. Sample trip request format
7. Output format (day-by-day itinerary + budget + packing list + emergency info)
8. AO features demonstrated
9. Requirements (no API keys needed — uses web search for real destination data)

---

## Design Decisions

- **Budget as a two-tier gate** — unlike simple pass/fail, the budget check routes to different phases based on severity. Small overruns adjust activities; large overruns rethink the destination. This showcases AO's flexible phase routing.
- **Opus only for review** — the most expensive model is reserved for the quality gate where nuanced judgment matters most. Haiku handles fast lookups; Sonnet does the heavy planning.
- **Separate accommodation finder** — decoupled from itinerary planning so accommodations can be researched in the context of the final itinerary, not guessed upfront.
- **Concierge as final phase** — packing lists, emergency info, and cultural tips only generate after the trip is fully approved, avoiding wasted computation on rejected plans.
- **Sample trip request included** — a ready-to-run Tokyo trip request so the example works immediately without user configuration.
