# PE Operations Plugin

Private equity firm operations toolkit for Claude Code and Claude Cowork. 9 AI-powered skills covering deal closing, relationship management, financial operations, team management, and knowledge systems.

Part of the [PE AI Workflows](https://cafecito-ai.com/pe/) platform (45 skills across 5 plugins).

## Skills

| Skill | Command | What it does |
|-------|---------|-------------|
| **Intro Presentation** | `/pe-operations:intro-presentation` | Build tailored slide decks for new introductions (founders, bankers, co-investors) |
| **Expense Tracker** | `/pe-operations:expense-tracker` | Extract, categorize, and track firm expenses from invoices and receipts |
| **P&L Preparation** | `/pe-operations:pl-preparation` | Prepare preliminary P&L statements and auditor-ready packages |
| **Closing Tracker** | `/pe-operations:closing-tracker` | Track PA markups, disclosure schedules, and closing conditions through signing |
| **Contact Cadence** | `/pe-operations:contact-cadence` | Manage 30/60/90-day outreach schedules for bankers, founders, and advisors |
| **Banker Coverage** | `/pe-operations:banker-coverage` | Score intermediary deal flow quality; generate coverage heat maps |
| **Analyst Workload** | `/pe-operations:analyst-workload` | Track team utilization across deals; flag bottlenecks; balance staffing |
| **Knowledge Base** | `/pe-operations:knowledge-base` | Index prior deals, memos, and models; enable natural language precedent search |
| **Company Website** | `/pe-operations:company-website` | Build professional firm or portfolio company websites |

## Install

### Claude Code (CLI)

```bash
# From the marketplace
claude plugin marketplace add eratner15/pe-operations
claude plugin install pe-operations
```

Or clone and install locally:

```bash
git clone https://github.com/eratner15/pe-operations.git
cd pe-operations
claude plugin install .
```

### Claude Cowork (Web IDE)

1. Open the **Cowork** tab
2. Click **Customize with Plugins** > **Personal**
3. Click **+** and enter `eratner15/pe-operations`

## Usage

Each skill is invoked as a slash command:

```
/pe-operations:expense-tracker quarterly-invoices.pdf
/pe-operations:closing-tracker "Acme Corp Acquisition"
/pe-operations:intro-presentation "Jane Smith, CEO of TargetCo"
/pe-operations:contact-cadence
/pe-operations:banker-coverage
/pe-operations:analyst-workload
/pe-operations:knowledge-base "earnout structures in healthcare"
/pe-operations:pl-preparation "Fund II, Q4 2025"
/pe-operations:company-website "Meridian Capital Partners"
```

## Full Platform

This plugin is one of 5 in the PE AI Workflows platform:

| Plugin | Skills | Focus |
|--------|--------|-------|
| **financial-analysis** | 9 | LBO, DCF, comps, 3-statements, competitive analysis |
| **private-equity** | 9 | Deal screening, IC memos, returns, diligence, sourcing |
| **investment-banking** | 9 | Teasers, CIMs, buyer lists, process letters, deal tracking |
| **equity-research** | 9 | Sector analysis, earnings, catalysts, initiation reports |
| **pe-operations** | 9 | Firm ops, closing, contacts, expenses, knowledge mgmt |

**45 skills total** covering 24 end-to-end PE workflows.

See the interactive dashboard: [cafecito-ai.com/pe/](https://cafecito-ai.com/pe/)

## Agents

5 role-based AI agents that execute SOP steps across 6 workflows. Each agent maps to specific owner tags from the SOPs and chains together for end-to-end automation.

| Agent | Role | Steps Owned | Workflows |
|-------|------|-------------|-----------|
| **pe-analyst** | Data capture & maintenance | 7 | #7, #8, #23, #24 |
| **pe-associate** | Deal execution & coordination | 5 | #7, #8, #17, #24 |
| **pe-dealmaker** | Decisions, approvals & strategy | 7 | All 6 |
| **pe-ops** | Firm infrastructure & admin | 4 | #9, #23, #24 |
| **pe-system** | Autonomous AI processing | 15 | All 6 |

See [`agents/README.md`](agents/README.md) for full architecture: owner tag mapping, chain diagrams, escalation hierarchy, and invocation details.

## Structure

```
pe-operations/
  .claude-plugin/
    plugin.json          # Plugin manifest
  agents/
    pe-analyst.md        # Analyst agent (data capture)
    pe-associate.md      # Associate agent (deal execution)
    pe-dealmaker.md      # Dealmaker agent (decisions)
    pe-ops.md            # Operations agent (infrastructure)
    pe-system.md         # System agent (AI processing)
    README.md            # Agent architecture docs
  commands/
    *.md                 # 9 command definitions
  skills/
    */SKILL.md           # 9 skill implementations
  hooks/                 # Event hooks (extensible)
```

## Author

Built by [Cafecito AI](https://cafecito-ai.com)

## License

MIT
