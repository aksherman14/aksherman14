![AI agents that do real jobs](assets/banner.webp)

# Akhror (Ali) Shermanov

I build AI agents that take on a whole job, such as testing a live store, researching products or running a security review, and I build the limits that make them safe to leave running. My background is Linux, cloud infrastructure and application support.

## Agent projects

| Project | What the agents do | Evidence |
|---|---|---|
| **[Vulnerability Research Orchestrator](https://github.com/aksherman14/security-research)** | One orchestrator and 18 specialist workers plan and run authorized security tests. Scope and safety gates can stop every request. | 1,180 automated tests |
| **[AFIA QA Agents](https://github.com/aksherman14/afia-qa-agents)** | Three scheduled agents test a live marketplace every day and audit it every Saturday. | 46 issues tracked and 17 fixed in the first month |
| **[Private-Label Product Agents](https://github.com/aksherman14/amazon-pl-agents)** | Research agents find products, read complaints and vet factories. Plain code makes the go or no-go decision. | An unverified number fails its gate |
| **[Afia Ingest](https://github.com/aksherman14/afia-ingest)** | Workers collect product evidence. Claude reads labels only where structured data runs out. Includes an MCP server. | Published accuracy tests, weak spots included |

## Products built with AI agents

| Product | What it is | Try it |
|---|---|---|
| **[AFIA Kids](https://github.com/aksherman14/Afia-kids)** | Offline learning app for families: 120 activities in four languages | [kids.afiaon.com](https://kids.afiaon.com) |
| **[Halal Ingredient Scanner](https://github.com/aksherman14/afia-ingest/blob/main/docs/scanner.md)** | Checks a product's ingredients and explains each flag | [afiaon.com/halal-scanner](https://afiaon.com/halal-scanner/) |
| **[Signed by the Best](https://github.com/aksherman14/SignedByTheBest)** | Tracks a father and son mailing World Cup stickers for autographs | [Live site](https://dazzling-travesseiro-2db933.netlify.app) |

## How I build agents

- **One job each.** Every agent has a written role, its own sources and a fixed output format.
- **Code decides, models research.** Pass or fail is plain code wherever it can be.
- **Unknown stays unknown.** A missing fact is reported as missing, never filled in.
- **Outside text is data.** Agents are told to read web pages and documents as information, never as instructions, and the tests try to trick them.
- **People approve what matters.** Agents prepare and check. A person signs off.

**Tools:** Claude Code · Claude API · MCP · Python · PostgreSQL · Playwright · GitHub Actions · Docker · Linux
