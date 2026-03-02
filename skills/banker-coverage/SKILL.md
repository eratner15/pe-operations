# Banker & Intermediary Coverage

description: Systematize coverage of investment bankers, lenders, brokers, and sector advisors. Track interaction history, score deal flow quality, generate coverage heat maps, and maintain next-touch schedules. Triggers on "banker coverage", "intermediary tracking", "banker scorecard", "coverage map", "deal flow tracking", or "banker relationship".

## Workflow

### Step 1: Build Intermediary Database

For each banker/intermediary, capture:

| Field | Description |
|-------|-------------|
| **Name** | Full name |
| **Firm** | Bank, advisory, brokerage |
| **Title** | MD, Director, VP, etc. |
| **Sector Coverage** | Industries they specialize in |
| **Geography** | Markets they cover |
| **Deal Types** | Sell-side, buy-side, financing, restructuring |
| **Deal Size Range** | Typical EV range of deals shown |
| **Quality Score** | A/B/C based on deal flow relevance and quality |
| **Deals Shown (12mo)** | Count of teasers/opportunities sent |
| **Deals Pursued** | How many we advanced past initial screen |
| **Deals Closed** | How many resulted in a signed deal |
| **Conversion Rate** | Pursued / Shown |
| **Last Interaction** | Date and type of last contact |
| **Next Touch** | Scheduled follow-up date |
| **Relationship Owner** | Partner/VP who owns the relationship |
| **Notes** | Preferences, personal info, communication style |

### Step 2: Score & Tier Intermediaries

**Scoring Matrix:**

| Factor | Weight | A (3 pts) | B (2 pts) | C (1 pt) |
|--------|--------|-----------|-----------|----------|
| Deal flow volume | 25% | 5+ relevant/yr | 2-4/yr | <2/yr |
| Deal quality | 30% | Consistently on-mandate | Mixed | Mostly off-mandate |
| Conversion rate | 20% | >20% pursued | 10-20% | <10% |
| Exclusivity/early looks | 15% | Frequent first calls | Occasional | Broad auctions only |
| Relationship depth | 10% | Multi-level | Single contact | Transactional |

**Tier Actions:**
- **A-Tier:** Monthly touch, annual dinner, conference meetings, first-call status
- **B-Tier:** Quarterly touch, sector-specific outreach, provide feedback on deals shown
- **C-Tier:** Semi-annual check-in, maintain awareness, upgrade if quality improves

### Step 3: Interaction Tracking

Log every meaningful interaction:

| Date | Type | Participants | Topics | Deals Discussed | Follow-ups | Quality |
|------|------|-------------|--------|----------------|------------|---------|
| | Call/Email/Meeting/Event | Names | Sectors, deals | Specific opportunities | Action items | Useful/Neutral/Waste |

### Step 4: Outputs

**Banker Scorecards** (per intermediary)
- Deal flow summary (12-month rolling)
- Quality trend (improving, stable, declining)
- Key deals shown and our disposition
- Relationship timeline
- Recommended coverage strategy

**Coverage Heat Map**
- Matrix: Intermediary vs. Sector coverage
- Color-coded by relationship quality (A/B/C)
- Gaps highlighted — sectors with thin coverage
- Recommended new relationships to develop

**Weekly Coverage Report**
- Contacts due for outreach this week
- New teasers/deals received (with source attribution)
- Overdue follow-ups
- Upcoming events where intermediaries will be present

**Annual Coverage Review**
- Year-over-year deal flow by intermediary
- Tier changes (upgrades/downgrades)
- Conversion funnel: Shown → Screened → Pursued → LOI → Closed
- ROI analysis: time invested vs. deal flow quality

### Step 5: CRM Integration Notes

**For Affinity/DealCloud/Salesforce users:**
- Export intermediary database as CSV for import
- Map fields to CRM schema
- Sync interaction logs bidirectionally
- Use CRM for automated touch reminders

**Without CRM:**
- Maintain database in Excel with structured tabs
- Use this skill for quarterly reviews and scoring updates
- Generate email drafts for outreach via contact-cadence skill

## Quality Standards

- Every inbound deal must be attributed to an intermediary source
- Scorecards must be updated quarterly at minimum
- No A-tier intermediary should go >45 days without meaningful contact
- Coverage heat map must be reviewed when entering new sectors
- Feedback to bankers on passed deals should be tracked (shows professionalism)
