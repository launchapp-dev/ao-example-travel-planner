# Travel Planner

AI-powered travel itinerary planner with budget-aware rework loops — six specialized agents collaborate to research, plan, validate, and finalize a complete trip package.

## Workflow Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                        plan-trip workflow                            │
└─────────────────────────────────────────────────────────────────────┘

  [parse-request]          destination-researcher (Haiku)
       │                   Reads trip request → structured preferences
       ▼
  [research-destination]   destination-researcher (Haiku)
       │                   Destination intel, visa, safety, activities list
       ▼
  [plan-itinerary] ◄──────────────────────────────────────────────────┐
       │           ◄────────────────────────────────────────────┐     │
       │                   itinerary-planner (Sonnet)           │     │
       │                   Day-by-day schedule, activity costs   │     │
       ▼                                                         │     │
  [find-accommodations]    accommodation-finder (Haiku)         │     │
       │                   Lodging options ranked by value       │     │
       ▼                                                         │     │
  [estimate-budget]        budget-analyst (Sonnet)              │     │
       │                   Full cost breakdown + verdict         │     │
       │                                                         │     │
       ├── within-budget ──────────────────────────────────┐    │     │
       │                                                   │    │     │
       ├── over-budget  ───── rework ──────────────────────┼────┘     │
       │                      (swap activities)            │          │
       │                                                   │          │
       └── way-over  ──────── rework ──────────────────────┼──────────┘
                               (find cheaper destination)  │
                                                           ▼
                                                    [review-trip]
                                                    trip-reviewer (Opus)
                                                    Quality gate
                                                           │
                                        ┌──────────────────┤
                                        │                  │
                                     approve             rework → plan-itinerary
                                        │               fail   → research-destination
                                        ▼
                                  [finalize-trip]      concierge (Sonnet)
                                        │              Packing list, emergency info,
                                        │              phrases, apps, insider tips
                                        ▼
                                  [compile-output]     bash script
                                                       Assembles trip-package.md
```

## Quick Start

```bash
# Clone or navigate to this example
cd examples/travel-planner

# Start the AO daemon
ao daemon start --autonomous

# Run the default workflow (uses requests/sample-trip.yaml — Tokyo, 7 days, $3000)
ao workflow run plan-trip

# Watch it run
ao daemon stream --pretty

# Or run the quick version (no budget/review/concierge phases)
ao workflow run quick-plan
```

**Custom trip:** Edit `requests/sample-trip.yaml` (or copy `config/preferences.yaml` to a new file in `requests/`) before running.

## Agents

| Agent | Model | Role |
|---|---|---|
| **destination-researcher** | `claude-haiku-4-5` | Parses trip requests and gathers destination intelligence (weather, visa, safety, neighborhoods, top activities) |
| **itinerary-planner** | `claude-sonnet-4-6` | Builds optimized day-by-day schedule — groups activities geographically, balances pacing, fits budget |
| **accommodation-finder** | `claude-haiku-4-5` | Researches lodging near the itinerary's activity zones, ranked by value and location |
| **budget-analyst** | `claude-sonnet-4-6` | Costs out the full trip and returns a budget verdict that routes the pipeline |
| **trip-reviewer** | `claude-opus-4-6` | Quality gate — checks pacing, logistics feasibility, budget accuracy, and interest fit |
| **concierge** | `claude-sonnet-4-6` | Final touches: packing list, emergency contacts, useful phrases, app recommendations, insider tips |

## How Budget Routing Works

The `estimate-budget` phase returns one of three verdicts, each routing differently:

| Verdict | Condition | Next Phase |
|---|---|---|
| `within-budget` | Total ≤ budget (within 5%) | `review-trip` |
| `over-budget` | Exceeds budget by 5–30% | `plan-itinerary` (swap expensive activities) |
| `way-over` | Exceeds budget by >30% | `research-destination` (find cheaper alternative) |

**Max 3 rework attempts** — prevents infinite loops on impossible budgets.

Similarly, `review-trip` (Opus) can send the pipeline back to fix specific issues or restart
destination research for fundamental problems.

## Sample Trip Request

The included `requests/sample-trip.yaml` is a ready-to-run example:

```yaml
destination: Tokyo, Japan
origin_city: San Francisco, CA
dates:
  start: "2025-10-10"
  end: "2025-10-17"
  nights: 7
budget:
  total: 3000
  currency: USD
interests:
  - street food and ramen
  - anime and pop culture
  - temples and traditional culture
  - day hikes (Mt. Fuji day trip if feasible)
```

## Output Format

After a successful run, `output/trip-package.md` contains:

- **Trip Overview** — structured preferences summary
- **Day-by-Day Itinerary** — each day's morning/afternoon/evening activities with costs and transit
- **Accommodation Options** — recommended + budget + splurge picks with costs
- **Budget Breakdown** — itemized: flights, lodging, food, activities, transport, contingency
- **Concierge Guide** — packing list, emergency info, useful phrases, app recommendations, insider tips

Machine-readable: `output/itinerary.json` and `output/budget.json` for downstream integration.

## AO Features Demonstrated

| Feature | Where |
|---|---|
| **Multi-agent pipeline** | 6 agents across 8 phases, each specialized |
| **Multi-model routing** | Haiku for fast data gathering, Sonnet for planning, Opus for quality gate |
| **Decision contracts** | Budget verdict (3-way) and review verdict (3-way) |
| **Phase rework loops** | Budget gate routes back to different phases depending on severity |
| **Output contracts** | Structured JSON from itinerary-planner and budget-analyst |
| **Sequential-thinking MCP** | Itinerary optimization and review structure |
| **Filesystem MCP** | All inter-agent communication via shared output files |
| **Command phase** | `compile-output` assembles the final package with a bash script |
| **Two workflows** | `plan-trip` (full) and `quick-plan` (abbreviated) |

## Requirements

- **AO daemon** — `ao daemon start --autonomous`
- **No external API keys required** — agents use their built-in knowledge for research
- **Node.js** — for MCP server packages (`@modelcontextprotocol/server-filesystem`, `@modelcontextprotocol/server-sequential-thinking`)

To install MCP dependencies:
```bash
npx -y @modelcontextprotocol/server-filesystem .
npx -y @modelcontextprotocol/server-sequential-thinking
```
