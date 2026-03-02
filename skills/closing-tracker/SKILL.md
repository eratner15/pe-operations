# Purchase Agreement & Closing Tracker

description: Track purchase agreement markups, disclosure schedules, closing conditions, and workstreams through signing and close. Maintains a synchronized view of legal, financial, and operational closing items. Triggers on "closing tracker", "purchase agreement status", "closing checklist", "track markups", "closing issues", or "signing checklist".

## Workflow

### Step 1: Initialize Closing Tracker

Capture deal context:
- **Deal name / code name**
- **Transaction type:** Stock purchase, asset purchase, merger, carve-out
- **Parties:** Buyer, seller, target (if different from seller)
- **Expected signing date**
- **Expected closing date**
- **Key advisors:** Buyer's counsel, seller's counsel, lender's counsel, accountants

### Step 2: Purchase Agreement Issue Tracking

Track each open issue from the PA markup process:

| Field | Description |
|-------|-------------|
| **Issue #** | Sequential identifier |
| **Section** | PA section reference (e.g., "Section 5.2 — Indemnification") |
| **Issue Description** | What the dispute/open item is |
| **Buyer Position** | What buyer wants |
| **Seller Position** | What seller wants |
| **Status** | Open, Proposed, Agreed, Deferred to Closing |
| **Priority** | Deal-breaker, Material, Standard, Minor |
| **Owner** | Who is responsible for resolving |
| **Last Updated** | Date of most recent markup/discussion |
| **Resolution** | Final agreed language or outcome |

### Step 3: Disclosure Schedules Cross-Check

For each disclosure schedule:
- **Schedule reference** (e.g., "Schedule 3.12 — Material Contracts")
- **Diligence source** that supports/contradicts the disclosure
- **Completeness flag** — are all known items disclosed?
- **Issues identified** — mismatches between diligence and disclosure
- **Counsel review status** — reviewed, flagged, cleared

### Step 4: Closing Conditions Checklist

Track all conditions to closing:

**Regulatory & Third-Party Approvals**
- [ ] HSR filing / antitrust clearance
- [ ] Industry-specific regulatory approvals
- [ ] Landlord consents
- [ ] Customer/vendor consent (if change-of-control triggered)
- [ ] Lender consents

**Financial Conditions**
- [ ] Debt commitment papers executed
- [ ] Equity commitment confirmed
- [ ] Working capital methodology agreed
- [ ] Estimated closing statement prepared
- [ ] Funds flow memo circulated

**Legal Conditions**
- [ ] Reps and warranties accurate as of closing
- [ ] No material adverse effect
- [ ] Required officer certificates prepared
- [ ] Good standing certificates obtained
- [ ] FIRPTA certificate (if applicable)
- [ ] Non-compete/non-solicit agreements executed

**Operational Conditions**
- [ ] Key employee agreements signed
- [ ] Transition services agreement finalized
- [ ] IT separation plan confirmed
- [ ] Insurance policies bound
- [ ] Bank account setup / cash management transition

### Step 5: Responsibility Matrix

Assign each closing item to an owner:

| Workstream | Buyer Team | Seller Team | Outside Counsel | Lender | Target Date |
|-----------|-----------|------------|----------------|--------|-------------|
| PA markup | Deal lead | Seller counsel | Buyer counsel | — | [date] |
| Disclosure schedules | Associate | Seller counsel | Buyer counsel | — | [date] |
| Debt commitment | CFO/VP | — | — | Lead arranger | [date] |
| HSR filing | Counsel | Counsel | Antitrust counsel | — | [date] |
| Working capital | Accountant | Accountant | — | — | [date] |
| Funds flow | Deal lead | Seller counsel | Buyer counsel | Agent | [date] |

### Step 6: Status Reporting

Generate on demand:
- **Daily status email** — what moved, what's stuck, what's at risk
- **Weekly closing call agenda** — open items sorted by priority and deadline
- **Risk dashboard** — items that could delay closing, with proposed mitigants
- **Markup summary** — changes from last draft, organized by issue

### Step 7: Output Format

**Excel workbook** with tabs:
1. Issue Tracker (PA markups)
2. Disclosure Cross-Check
3. Closing Conditions
4. Responsibility Matrix
5. Timeline / Gantt
6. Risk Dashboard

**Markdown reports** for email:
- Closing status summary
- Weekly call prep memo

## Quality Standards

- Every issue must have an owner and a target resolution date
- Status must be updated after every markup exchange or call
- Closing conditions must trace to specific PA sections
- No item should be "pending" for more than 5 business days without escalation
- Disclosure cross-check must reference specific diligence documents
