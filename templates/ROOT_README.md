# <Product> — <one-line description>

<Two or three sentences: what the product does, for whom, platforms, languages.>

> The front page of the project: every document we discuss is linked here, so nobody has to browse folders. The PO updates this file in the same PR as any new document or decision.

## Start here

| # | Document | What it covers | Time |
|---|---|---|---|
| 1 | [Project guide](docs/guide/README.md) | What the product is, who it is for, how the repository is organised, glossary | 10 min |
| 2 | [User journey and milestones](docs/guide/user-journey.md) | From install to purchase: per milestone — what the user wants, what we want, what counts as success, which event shows it | 25 min |
| 3 | [Analytics plan](docs/guide/analytics.md) | Data flow diagram, events, consent, costs and limits with sources | 30 min |
| 4 | [How to follow the work](docs/guide/how-to-follow-work.md) | Where to see what is done and in progress, how to check it is what you asked for | 15 min |

## How the product works

| Document | What it covers |
|---|---|
| [Mechanics in plain language](docs/MECHANICS.md) | Every mechanic, free vs paid |
| [Screen flow](docs/flow/) | All screens on one diagram |
| [Contract](docs/01_CONTRACT.md) | Screen IDs and mandatory rules |

## Decisions, money, legal

| Document | What it covers |
|---|---|
| [Decisions (ADR)](docs/decisions/) | What was decided and why |
| [Finance and market](docs/analytics/) | Model, prices, metrics |
| [Legal drafts](docs/legal/) | Privacy policy, terms |

## What is happening now

| Document | What it covers |
|---|---|
| [Project state](docs/reports/po-state.md) | Done, in progress, next |
| [Questions for the owner](docs/reports/owner-queue.md) | Decisions waiting |
| [Backlog](docs/backlog/) | Tasks with acceptance criteria |
| [Pull requests](../../pulls?q=is%3Apr) | Every change with what was done and how it was checked |

### Release <x.y> — status on <date>

```mermaid
flowchart LR
    A["Reviews"] --> B["Fixes"] --> C["Content approval"] --> D["Final QA"] --> E["Tag and store"]
```

| Stage | Status |
|---|---|
| <stage> | ✅ done / ⏳ waiting for … |

### Open questions

| Question | Who decides |
|---|---|
| <question with the recommended option> | owner / partner / lawyer |

<sub>For the AI team: working rules are in CLAUDE.md and docs/00_README.md.</sub>
