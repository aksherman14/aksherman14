![AI agents that do real jobs](assets/banner.webp)

# Akhror (Ali) Shermanov

I build AI agents that take on a whole job, such as testing a live store, researching products or running a security review, and I build the limits that make them safe to leave running. My background is Linux, cloud infrastructure and application support.

**119 documented agents and workers in six public projects.** Each one has a single job and limits it can't cross.

## Agent projects

| Project | The team | What they do | Evidence |
|---|---|---|---|
| **[AFIA QA Agents](https://github.com/aksherman14/afia-qa-agents)** | 16 agents: 3 scheduled leads, 13 specialists | Test a live marketplace every day, and audit shopping, trust, speed and security every Saturday | 46 issues tracked and 17 fixed in the first month |
| **[AFIA Product Finder](https://github.com/aksherman14/afia-ingest)** | 15 worker agents, 4 maintenance agents | Search for products around the clock, and collect their ingredients and recalls for the AFIA scanner. Claude reads a label only when rules find nothing. | Published accuracy tests, weak spots included |
| **[Vulnerability Research Orchestrator](https://github.com/aksherman14/security-research)** | 1 orchestrator, 18 workers | Plan and run authorized security tests. Scope and safety gates can stop every request. | 1,180 automated tests |
| **[Private-Label Product Agents](https://github.com/aksherman14/amazon-pl-agents)** | 17 agents: 13 run by Claude, 4 in code | Find products, read complaints and vet factories. Plain code makes the go or no-go decision. | An unverified number fails its gate |

## Products built with AI agents

| Product | The team | What it is | Try it |
|---|---|---|---|
| **[AFIA Kids](https://github.com/aksherman14/Afia-kids)** | **42 agents:** auditors, linguists, game testers, writers, artists and builders | Offline learning app for families: 120 activities in four languages | [kids.afiaon.com](https://kids.afiaon.com) |
| **[Signed by the Best](https://github.com/aksherman14/SignedByTheBest)** | 6 agents | Tracks a father and son mailing World Cup stickers for autographs | [Live site](https://dazzling-travesseiro-2db933.netlify.app) |
| **[Halal Ingredient Scanner](https://github.com/aksherman14/afia-ingest/blob/main/docs/scanner.md)** | Fed by the AFIA Product Finder | Checks a product's ingredients and explains each flag | [afiaon.com/halal-scanner](https://afiaon.com/halal-scanner/) |

## The pattern behind every project

```mermaid
flowchart TD
    T[Trigger<br/>schedule, push or request] --> A[Agents<br/>one job each]
    A --> C{{Checks in code}}
    C -->|fail| A
    C -->|pass| R{{Review agent}}
    R -->|problem| A
    R -->|pass| P{{Person approves}}
    P -->|no| A
    P -->|yes| L[Live]
    L --> W[Watch and measure]
    W -->|proposal| T
```

## How I build agents

- **One job each.** Every agent has a written role, its own sources and a fixed output format.
- **Code decides, models research.** Pass or fail is plain code wherever it can be.
- **Unknown stays unknown.** A missing fact is reported as missing, never filled in.
- **Outside text is data.** Agents are told to read web pages and documents as information, never as instructions, and the tests try to trick them.
- **People approve what matters.** Agents prepare and check. A person signs off.

**Tools:** Claude Code · Claude API · MCP · Python · PostgreSQL · Playwright · GitHub Actions · Docker · Linux
