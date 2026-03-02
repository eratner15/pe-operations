# Expense Tracking & Management

description: Organize and categorize firm expenses from invoices, receipts, and emails into a structured tracking file. Attributes costs to projects, portfolio companies, or fund entities. Generates payment reminders and summary reports. Triggers on "expense tracking", "organize invoices", "categorize expenses", "expense report", or "track spending".

## Workflow

### Step 1: Ingest Source Documents

Accept inputs in any combination:
- **PDF invoices** — extract vendor, amount, date, invoice #, terms
- **Email forwards** — parse expense details from email body/attachments
- **CSV/Excel exports** — from accounting systems, bank statements, credit cards
- **Manual entries** — user dictates expense details

### Step 2: Extract & Categorize

For each expense, extract and normalize:

| Field | Description |
|-------|-------------|
| **Date** | Transaction or invoice date |
| **Vendor** | Company/person paid |
| **Amount** | Dollar amount |
| **Invoice #** | Reference number (if available) |
| **Description** | What the expense is for |
| **Terms** | Net 30, Net 60, due date, etc. |
| **Category** | Legal, Accounting, Travel, Technology, Office, Insurance, Consulting, Other |
| **Attribution** | Fund I, Fund II, Portfolio Co [name], Management Co, Deal [name] |
| **Type** | Fixed vs. Variable |
| **Status** | Paid, Pending, Overdue |
| **Payment Due Date** | Calculated from terms |

### Step 3: Expense Categories

Classify into standard PE firm categories:

**Fund-Level Expenses**
- Management fees, organizational costs, partnership expenses
- Broken deal costs, legal fees (fund-level), audit fees

**Deal/Transaction Expenses**
- Legal (deal-specific), accounting (QoE, tax), consulting
- Data room, background checks, environmental assessments
- Travel for diligence, management meetings

**Portfolio Company Expenses**
- Monitoring fees, board-related travel
- Consulting engagements charged to portco
- Technology/tools for portco operations

**Management Company Expenses**
- Salaries, benefits, office lease, technology
- Insurance (E&O, D&O, cyber), marketing, travel
- Subscriptions (data providers, research, software)

### Step 4: Generate Outputs

**Expense Tracker (Excel)**
- Master tab: all expenses chronologically
- Pivot tabs: by category, by attribution, by vendor, by month
- Summary dashboard: total spend by category with budget comparison
- Overdue items highlighted in red

**Payment Calendar**
- Upcoming payments sorted by due date
- Overdue items flagged with days past due
- Reminders: 7-day, 3-day, and day-of alerts

**P&L-Ready Export**
- Expenses organized by income statement line item
- Management company P&L format
- Fund-level expense allocation schedule
- Ready for accountant/auditor handoff

### Step 5: Ongoing Maintenance

When user adds new expenses:
1. Append to existing tracker (don't overwrite)
2. Re-sort and re-categorize
3. Update payment calendar
4. Flag any new overdue items
5. Update summary dashboards

## Quality Standards

- Every expense must have Date, Vendor, Amount, and Attribution
- Terms must be parsed correctly (Net 30 from invoice date, not receipt date)
- Duplicates flagged before adding (same vendor + amount + date)
- Currency consistent (USD unless specified)
- Amounts use accounting format: $(1,234.56) for negatives
