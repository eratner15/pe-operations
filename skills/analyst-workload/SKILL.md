# Analyst & Associate Workload Management

description: Track team workload across active deals, diligence workstreams, portfolio monitoring, and firm operations. Balance staffing, flag bottlenecks, and manage deadlines. Triggers on "workload management", "staffing plan", "team capacity", "who's working on what", "deadline tracker", or "workload dashboard".

## Workflow

### Step 1: Team Roster

Capture team information:

| Field | Description |
|-------|-------------|
| **Name** | Team member |
| **Role** | Partner, Principal, VP, Associate, Analyst |
| **Sector Expertise** | Primary and secondary sectors |
| **Current Deals** | Active deal assignments |
| **Utilization** | Estimated % capacity used |
| **Availability** | Upcoming PTO, conflicts, constraints |

### Step 2: Task & Deal Assignment Tracking

For each active workstream:

| Field | Description |
|-------|-------------|
| **Deal / Project** | Deal name or operational project |
| **Workstream** | Financial modeling, diligence, IC prep, portfolio, etc. |
| **Assigned To** | Primary and backup |
| **Priority** | Critical (IC deadline), High (active diligence), Normal, Low |
| **Start Date** | When work began |
| **Deadline** | Hard deadline |
| **Estimated Hours** | Total effort estimate |
| **Hours Logged** | Actual time spent |
| **Status** | Not started, In progress, Blocked, Under review, Complete |
| **Blockers** | What's preventing progress |
| **Dependencies** | What this task feeds into |

### Step 3: Capacity Planning

**Weekly Capacity View:**

```
Team Member    | Capacity | Deal A | Deal B | Portfolio | Firm Ops | Available
Associate 1    | 50 hrs   | 25 hrs | 15 hrs | 5 hrs     | 0 hrs    | 5 hrs (10%)
Associate 2    | 50 hrs   | 0 hrs  | 30 hrs | 10 hrs    | 5 hrs    | 5 hrs (10%)
Analyst 1      | 55 hrs   | 40 hrs | 0 hrs  | 5 hrs     | 5 hrs    | 5 hrs (9%)
```

**Flags:**
- **Red:** >90% utilized with hard deadlines approaching
- **Yellow:** 75-90% utilized or single points of failure
- **Green:** <75% utilized, available for new assignments

### Step 4: Deadline Management

**Deadline Calendar:**
- Sort all deadlines chronologically
- Color-code by priority and owner
- Show dependencies (what must complete before what)
- Flag conflicts (same person, overlapping deadlines)

**Escalation Rules:**
- Deadline <3 days away + task not started → escalate to Principal/VP
- Two critical deadlines same week for same person → rebalance
- Blocked task >2 days → escalate to deal lead
- Utilization >100% for >1 week → staffing conversation required

### Step 5: Outputs

**Weekly Workload Dashboard** (.xlsx or .md)
- Team utilization summary
- Active deals with stage and staffing
- Upcoming deadlines (next 2 weeks)
- Overdue items
- Bottleneck analysis

**Staffing Recommendation**
- Which deals need more resources
- Who has capacity to take on new work
- Recommended task reassignments
- Hiring/intern needs if chronic over-capacity

**Individual Status Reports**
- Per-person task list with deadlines
- Time allocation breakdown
- Accomplishments this week
- Priorities for next week

### Step 6: Integration Notes

**For Asana/Monday/Notion users:**
- Export task structure as CSV for import
- Map priority/status fields to tool schema
- Use PM tool for daily updates, this skill for weekly analysis

**Without PM tool:**
- Maintain in shared Excel/Google Sheets
- This skill generates the analysis layer
- Use for weekly team meetings and staffing discussions

## Quality Standards

- Every active deal must have at least one assigned analyst/associate
- No deadline should exist without an owner
- Utilization must be updated weekly at minimum
- Staffing conflicts must be surfaced before they become crises
- Historical time data should improve future effort estimates
