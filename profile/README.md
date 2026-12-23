## CricketLogic

**We turn cricket's raw ball-by-ball data into software, analytics, and play.**

Cricket produces one of the richest structured datasets in sport — every delivery, its outcome, who bowled it and who faced it. Most of that signal is locked in raw [Cricsheet](https://cricsheet.org) YAML that nobody queries. We build the open-source engine that unlocks it, the stat pages that surface it, and the games that make it fun.

```bash
pip install cricketlogic
```

---

### The stack

| Project | What it is | Link |
|:--|:--|:--|
| **CricketLogic** | Open-source Python library. Ingests Cricsheet ball-by-ball YAML into a **DuckDB** cricket data warehouse, ships analytical views, and answers natural-language questions via query agents. The engine everything else runs on. | [github.com/cricketlogic/cricketlogic](https://github.com/cricketlogic/cricketlogic) · [cricketlogic.net](https://cricketlogic.net) |
| **IPLTracker** | The IPL companion. Answer-first pages for champions, records, teams, players, seasons, and head-to-head — every number **computed first-party** by the CricketLogic engine. | [ipltracker.com](https://ipltracker.com) |
| **Crichit** | Arcade cricket games built in **Unity**. Pick up, play, land the shot. | [crichit.xyz](https://crichit.xyz) · [Cric-hit_unity](https://github.com/cricketlogic/Cric-hit_unity) |

---

### What we build

**An engine, not a scraper.** CricketLogic parses Cricsheet YAML into DuckDB, then exposes analytical views — career batting and bowling, strike rate and economy, head-to-head, venue splits — plus NL query agents so you can ask questions in plain English instead of writing SQL.

**A companion that owns its numbers.** IPLTracker doesn't republish someone else's stats. Every page renders from a first-party export the CricketLogic engine computes from ball-by-ball data — which means the strike rates, records, and h2h matrices are ours to stand behind.

**Games on top of the same love of the sport.** Crichit takes cricket off the spreadsheet and into arcade play — Unity builds you can just pick up.

---

### Proof points

The CricketLogic engine has ingested the complete IPL history from Cricsheet:

![Seasons](https://img.shields.io/badge/IPL_seasons-19_(2008--2026)-1558ff) ![Matches](https://img.shields.io/badge/matches-1%2C243-1558ff) ![Ball by ball](https://img.shields.io/badge/granularity-ball--by--ball-12d6a0) ![First party](https://img.shields.io/badge/stats-first--party_computed-12d6a0)

- **19 IPL seasons** ingested end to end — 2008 through 2026, all **1,243 matches**.
- **Ball-by-ball granularity** — every delivery, not match summaries.
- **714 batters** and **493 bowlers** with full computed careers; team names normalised across rebrands (Kings XI Punjab → Punjab Kings).
- Every published stat carries the line *"computed by the CricketLogic engine from Cricsheet ball-by-ball data."*

---

### Get started

```bash
# Install the engine
pip install cricketlogic

# Explore IPL stats
open https://ipltracker.com

# Play
open https://crichit.xyz
```

### Pick a track

New here? Pick a track, choose an issue and comment on it to claim it. [How to contribute](https://github.com/cricketlogic/.github/blob/main/CONTRIBUTING.md).

- [Python core and tests](https://github.com/search?q=org%3Acricketlogic+is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22&type=issues)
- [No code: docs, data licence notes and write-ups](https://github.com/search?q=org%3Acricketlogic+is%3Aissue+is%3Aopen+label%3Adocumentation&type=issues)
- [Integrations: packaging and connecting the engine to other tools](https://github.com/search?q=org%3Acricketlogic+is%3Aissue+is%3Aopen+label%3Aintegration&type=issues)
- [Bigger pieces, after your first merge](https://github.com/search?q=org%3Acricketlogic+is%3Aissue+is%3Aopen+label%3A%22help+wanted%22&type=issues)

---

**[cricketlogic.net](https://cricketlogic.net)**
