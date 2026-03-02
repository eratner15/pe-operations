# P&L Preparation

description: Prepare a preliminary Profit & Loss statement from categorized expenses, revenue data, and supporting documentation. Organize an auditor-ready package with supporting schedules, contracts, and invoices. Triggers on "prepare P&L", "preliminary P&L", "income statement draft", "auditor package", or "P&L for accountant".

## Workflow

### Step 1: Gather Inputs

- **Expense tracker output** (from expense-tracker skill or manual file)
- **Revenue data:** Management fees received, transaction fees, monitoring fees, carried interest
- **Bank statements** for the reporting period
- **Prior period P&L** (for comparison and formatting consistency)
- **Chart of accounts** (if the firm has a standard one)
- **Entity:** Management company, Fund I, Fund II, or consolidated

### Step 2: Revenue Schedule

Organize revenue by source:

| Line Item | Description | Amount |
|-----------|-------------|--------|
| Management fees — Fund I | 2% of committed capital | |
| Management fees — Fund II | 2% of committed capital | |
| Transaction fees | Deal-related advisory fees | |
| Monitoring fees | Portfolio company monitoring | |
| Other income | Interest, reimbursements | |
| **Total Revenue** | | |

Note management fee offsets (transaction fees reducing management fees) per fund LPA.

### Step 3: Expense Schedule

Organize by standard categories:

**Compensation & Benefits**
- Salaries & wages
- Bonuses (discretionary and formulaic)
- Benefits (health, retirement, etc.)
- Payroll taxes

**Professional Services**
- Legal fees (fund-level, deal-level, corporate)
- Accounting & audit
- Tax preparation
- Consulting & advisory

**Occupancy & Office**
- Rent / lease payments
- Utilities, maintenance
- Office supplies, equipment

**Technology & Data**
- Software subscriptions
- Data providers (PitchBook, CapIQ, Bloomberg)
- IT infrastructure, cybersecurity

**Travel & Entertainment**
- Deal-related travel
- Investor relations travel
- Business development
- Meals & entertainment

**Insurance**
- D&O, E&O, cyber, general liability

**Other Operating Expenses**
- Marketing, conferences
- Charitable contributions
- Miscellaneous

### Step 4: Build Preliminary P&L

Format:

```
[Entity Name]
Preliminary Profit & Loss Statement
For the Period [Start Date] to [End Date]

                                    Current Period    Prior Period    Variance    Var %
Revenue
  Management fees                   $xxx,xxx          $xxx,xxx       $xx,xxx     x.x%
  Transaction fees                  $xxx,xxx          $xxx,xxx       $xx,xxx     x.x%
  Monitoring fees                   $xxx,xxx          $xxx,xxx       $xx,xxx     x.x%
  Other income                      $xxx,xxx          $xxx,xxx       $xx,xxx     x.x%
Total Revenue                       $xxx,xxx          $xxx,xxx       $xx,xxx     x.x%

Expenses
  Compensation & benefits           $xxx,xxx          $xxx,xxx       $xx,xxx     x.x%
  Professional services             $xxx,xxx          $xxx,xxx       $xx,xxx     x.x%
  [... each category ...]
Total Expenses                      $xxx,xxx          $xxx,xxx       $xx,xxx     x.x%

Net Income Before Tax               $xxx,xxx          $xxx,xxx       $xx,xxx     x.x%
  Income tax provision              $xxx,xxx          $xxx,xxx       $xx,xxx     x.x%
Net Income                          $xxx,xxx          $xxx,xxx       $xx,xxx     x.x%
```

### Step 5: Auditor Package

Assemble supporting documentation:

**Package Contents:**
1. Preliminary P&L (formatted per Step 4)
2. Revenue detail schedule with fee calculation support
3. Expense detail by category with vendor-level breakout
4. Bank reconciliation summary
5. Significant variance explanations (>10% or >$10K vs. prior period)
6. List of accrued but unpaid expenses
7. Related-party transaction schedule
8. Management fee offset calculation
9. Supporting contracts and invoices (indexed by expense line)

**File Organization:**
```
auditor-package/
├── 01-preliminary-pnl.xlsx
├── 02-revenue-schedule.xlsx
├── 03-expense-detail.xlsx
├── 04-bank-reconciliation.xlsx
├── 05-variance-analysis.md
├── 06-accruals-schedule.xlsx
├── 07-related-party.xlsx
├── 08-fee-offset-calc.xlsx
└── 09-supporting-docs/
    ├── invoices/
    └── contracts/
```

### Step 6: Output

1. **P&L workbook** (.xlsx) with formatted statement + supporting schedules
2. **Variance memo** (.md) explaining significant changes
3. **Auditor package index** (.md) listing all documents with descriptions
4. **Open items list** — missing invoices, unreconciled amounts, questions for management

## Quality Standards

- All amounts must tie to supporting detail (no unexplained rounding)
- Revenue calculations must reference LPA terms
- Expenses must match expense tracker totals
- Prior period comparisons must use consistent categories
- Clearly mark estimates vs. actual amounts
- Flag any unusual or one-time items for auditor attention
