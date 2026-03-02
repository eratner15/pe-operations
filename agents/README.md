# PE Agents — Role-Based AI Architecture

5 role-based AI agents that map to the 22 unique SOP owner tags across 6 PE operations workflows. Each agent owns specific SOP steps and chains together for end-to-end workflow automation.

## The 5 Agents

| Agent | File | Role | Owner Tags Absorbed |
|-------|------|------|-------------------|
| **pe-analyst** | `pe-analyst.md` | Data capture & maintenance | Analyst, All Team Members, System + Analyst |
| **pe-associate** | `pe-associate.md` | Deal execution & coordination | Associate, Associate / Counsel, Deal Team, Deal Team / IR Associate |
| **pe-dealmaker** | `pe-dealmaker.md` | Decisions, approvals & strategy | VP / Principal, Partner / VP, Partner / Counsel, Principal / Partner, Deal Lead + Legal Counsel, Deal Origination Lead / VP, Principal / COO, Principal / Legal |
| **pe-ops** | `pe-ops.md` | Firm infrastructure & admin | Operations, Operations / Marketing Lead, Operations / Knowledge Manager, COO / Compliance, Chief of Staff, Chief of Staff / Staffer / Principal |
| **pe-system** | `pe-system.md` | Autonomous AI processing | System (all `ai:true` steps) |

## Owner Tag Mapping (All 22)

| SOP Owner Tag | Agent |
|---------------|-------|
| Analyst | pe-analyst |
| All Team Members | pe-analyst |
| System + Analyst | pe-analyst |
| Associate | pe-associate |
| Associate / Counsel | pe-associate |
| Deal Team | pe-associate |
| Deal Team / IR Associate | pe-associate |
| VP / Principal | pe-dealmaker |
| Partner / VP | pe-dealmaker |
| Partner / Counsel | pe-dealmaker |
| Principal / Partner | pe-dealmaker |
| Deal Lead + Legal Counsel | pe-dealmaker |
| Deal Origination Lead / VP | pe-dealmaker |
| Principal / COO | pe-dealmaker |
| Principal / Legal | pe-dealmaker |
| Operations | pe-ops |
| Operations / Marketing Lead | pe-ops |
| Operations / Knowledge Manager | pe-ops |
| COO / Compliance | pe-ops |
| Chief of Staff | pe-ops |
| Chief of Staff / Staffer / Principal | pe-ops |
| System | pe-system |

## Agent Chain Diagrams (6 SOP Workflows)

### Workflow #7 — Contact Cadence
```
pe-analyst → pe-associate → pe-system → pe-dealmaker → pe-analyst
   (1)          (2)          (3,4)        (5)           (6)
Maintain DB   Assign Tiers  Cadence+Draft Review&Send   Post-Update
```

### Workflow #8 — Banker Coverage
```
pe-analyst → pe-system → pe-dealmaker → pe-associate
  (1,2)       (3,4)        (5)           (6)
Log Deals   Score+Heat   Review Tiers   Execute Strategy
```

### Workflow #9 — Company Website
```
pe-dealmaker → pe-ops → pe-system → pe-dealmaker → pe-ops
    (1)          (2)      (3,4)        (5)          (6)
  Scope       Gather    Generate     Review       Deploy
```

### Workflow #17 — Closing Tracker
```
pe-associate → pe-system → pe-dealmaker
   (1,2)        (3,4,5)       (6)
Init+Markups  Cross-Check   Resolve
              +Monitor+Status
```

### Workflow #23 — Analyst Workload
```
pe-ops → pe-analyst → pe-system → pe-dealmaker → pe-analyst + pe-system
  (1)       (2)        (3,4)        (5)              (6)
Roster    Log Tasks   Capacity    Rebalance      Status Reports
                     +Alerts
```

### Workflow #24 — Knowledge Base
```
pe-analyst → pe-system → pe-dealmaker → pe-system → pe-ops
   (1)        (2,3)         (4)           (5)        (6)
Index Docs  Extract+Tag  Access Ctrl    Search    Maintenance
```

## Step Ownership Summary

| Agent | Total Steps | Workflows |
|-------|-------------|-----------|
| pe-analyst | 7 | #7, #8, #23, #24 |
| pe-associate | 5 | #7, #8, #17, #24 |
| pe-dealmaker | 7 | #7, #8, #9, #17, #23, #24 |
| pe-ops | 4 | #9, #23, #24 |
| pe-system | 15 | #7, #8, #9, #17, #23, #24 |

## Invocation

Agents are defined as Claude Code agent files (YAML frontmatter + markdown). They can be invoked:

1. **Directly** — Claude Code routes to the appropriate agent based on task context
2. **Via skills** — Each agent references specific `/pe-operations:*` skills for execution
3. **In chains** — Agents hand off to each other following the workflow diagrams above

## Escalation Hierarchy

```
pe-analyst → pe-associate → pe-dealmaker
pe-ops → pe-dealmaker
pe-system → (routes to appropriate human agent)
```

pe-dealmaker is the final decision authority. pe-system always routes outputs to a human agent for review.
