# Contact Outreach Cadence

description: Manage relationship outreach schedules for founders, bankers, intermediaries, co-investors, and advisors. Tracks last contact, generates reminders at 30/60/90-day intervals, drafts personalized follow-up messages with context from prior conversations. Triggers on "outreach cadence", "follow-up schedule", "contact reminders", "relationship tracking", "who should I reach out to", or "outreach plan".

## Workflow

### Step 1: Build Contact Database

For each relationship, capture:

| Field | Description |
|-------|-------------|
| **Name** | Full name |
| **Organization** | Firm, bank, company |
| **Role** | Title and function |
| **Relationship Type** | Banker, Founder, Advisor, Co-investor, LP, Consultant, Attorney |
| **Coverage Owner** | Which partner/team member owns the relationship |
| **Sector Focus** | Industries they cover or operate in |
| **Geography** | Market focus |
| **Priority** | A (monthly), B (quarterly), C (semi-annual) |
| **Last Contact Date** | Most recent meaningful interaction |
| **Last Contact Summary** | What was discussed, any follow-ups promised |
| **Next Touch Date** | Calculated from priority cadence |
| **Preferred Channel** | Email, phone, lunch, event |
| **Notes** | Personal interests, connections, deal history |

### Step 2: Cadence Rules

| Priority | Touch Frequency | Trigger |
|----------|----------------|---------|
| **A — Strategic** | Every 30 days | Top bankers, active deal sources, key LPs |
| **B — Active** | Every 60 days | Regular deal flow sources, sector advisors |
| **C — Maintenance** | Every 90 days | Broader network, dormant but valuable relationships |
| **Event-triggered** | On occurrence | Deal close, new fund launch, personnel change, news event |

### Step 3: Generate Outreach List

On request, produce a prioritized list:

**Overdue Contacts** (past their next-touch date)
- Sorted by days overdue (most urgent first)
- Include last contact summary for context
- Flag if any recent news about their firm/deals

**Upcoming This Week**
- Contacts due for outreach in the next 7 days
- Suggested outreach type based on preferred channel

**Event-Triggered**
- Contacts where a relevant event occurred (deal announced, promotion, new fund, article published)
- Suggested talking point tied to the event

### Step 4: Draft Outreach Messages

For each contact due for outreach, draft a personalized message:

**Email Template Structure:**
1. **Opening** — Reference something specific (their recent deal, a shared connection, an industry event)
2. **Value-add** — Share a relevant article, data point, or introduction offer
3. **Ask/Bridge** — Suggest a catch-up call, coffee, or specific topic to discuss
4. **Close** — Warm sign-off referencing the relationship

**Tone Rules:**
- Never feel like a mass email — every message must reference specific context
- Match formality to the relationship (first-name basis vs. formal)
- Keep under 150 words for email, under 50 words for text
- Always offer value before asking for anything

### Step 5: Post-Contact Update

After each interaction, capture:
- Date of contact
- Channel used
- Key topics discussed
- Follow-ups promised (by us and by them)
- Updated notes or relationship insights
- Reset next-touch date based on priority

### Step 6: Outputs

1. **Weekly outreach report** (.md) — who to contact, why, draft messages
2. **Contact database** (.xlsx) — full relationship tracker with cadence dates
3. **Coverage heat map** — visual of relationship activity by sector/type
4. **Overdue dashboard** — contacts that have lapsed past their cadence

## Integration Notes

For firms using a CRM (HubSpot, Salesforce, Affinity):
- This skill generates the outreach plan and drafts
- CRM handles the actual sending, tracking, and automation
- Export contact database as CSV for CRM import
- Sync last-contact dates from CRM exports

For firms without a CRM:
- This skill serves as the lightweight relationship management system
- Maintain the contact database in Excel/Google Sheets
- Use email drafts directly from the output

## Quality Standards

- No contact should go more than 2x their cadence without a touch or explicit "pause" flag
- Outreach drafts must reference specific prior conversation topics
- Coverage heat map must show gaps (sectors/relationships with no recent activity)
- Event triggers should be checked against news sources within 48 hours
