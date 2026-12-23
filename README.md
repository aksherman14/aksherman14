![AI agents that do real jobs. Seven projects, the problem each one solves, its team and its proof. Every project follows the same steps: trigger, agents, code checks, review agent, person.](assets/overview.webp)

# Akhror (Ali) Shermanov

I build AI agents that take on a whole job, such as testing a live store, researching products or running a security review, and I build the limits that make them safe to leave running. My background is Linux, cloud infrastructure and application support.

## Open a project

| Project | Start here if you want to see | Links |
|---|---|---|
| **[AFIA QA Agents](https://github.com/aksherman14/afia-qa-agents)** | 16 agents testing a live store on a schedule | [Workflow](https://github.com/aksherman14/afia-qa-agents/blob/main/docs/workflow.md) |
| **[AFIA Product Finder](https://github.com/aksherman14/afia-ingest)** | 19 agents and workers feeding a data pipeline, with accuracy tests and an MCP server | [Scanner](https://afiaon.com/halal-scanner/) |
| **[Vulnerability Research Orchestrator](https://github.com/aksherman14/security-research)** | One orchestrator directing 18 workers through safety gates | [Safety design](https://github.com/aksherman14/security-research#safety-design) |
| **[Tidewatch](https://github.com/aksherman14/tidewatch)** | 7 agents and 6 skills monitoring data streams, with measured accuracy | [Results](https://github.com/aksherman14/tidewatch#does-it-work) |
| **[Private-Label Product Agents](https://github.com/aksherman14/amazon-pl-agents)** | 17 agents doing research, with decisions made in plain code | [Gates](https://github.com/aksherman14/amazon-pl-agents#what-the-gates-check) |
| **[AFIA Kids](https://github.com/aksherman14/Afia-kids)** | 42 agents behind a finished learning app | [Live app](https://kids.afiaon.com) |
| **[Signed by the Best](https://github.com/aksherman14/SignedByTheBest)** | 6 agents behind a public site | [Live site](https://dazzling-travesseiro-2db933.netlify.app) |

Every project page opens with a short "At a glance": the problem, the team, the limits and the proof.

## How I build agents

- **One job each.** Every agent has a written role, its own sources and a fixed output format.
- **Code decides, models research.** Pass or fail is plain code wherever it can be.
- **Unknown stays unknown.** A missing fact is reported as missing, never filled in.
- **Outside text is data.** Agents are told to read web pages and documents as information, never as instructions, and the tests try to trick them.
- **People approve what matters.** Agents prepare and check. A person signs off.

**Tools:** Claude Code · Claude API · MCP · Python · PostgreSQL · Playwright · GitHub Actions · Docker · Linux
