# Internal Knowledge Management

description: Preserve institutional knowledge by indexing prior deals, memos, models, and lessons learned. Enable secure search across historical transactions, create reusable templates, and build a precedent library. Triggers on "knowledge base", "find precedent", "prior deal", "search our files", "template library", "lessons learned", or "institutional knowledge".

## Workflow

### Step 1: Document Inventory

Catalog all firm documents by type:

| Category | Examples | Typical Location |
|----------|----------|-----------------|
| **IC Memos** | Investment committee memos, screening memos | Deal folders |
| **Diligence Reports** | QoE, market studies, tech assessments | Data rooms |
| **Financial Models** | LBO, DCF, 3-statement, comps | Model folders |
| **Legal Documents** | Purchase agreements, NDAs, side letters | Legal folders |
| **Board Materials** | Board decks, minutes, resolutions | Portfolio folders |
| **LP Materials** | Quarterly reports, DDQs, fundraising decks | IR folders |
| **Post-Mortems** | Deal reviews, lessons learned, pass memos | Internal folders |
| **Templates** | Model templates, memo templates, checklist templates | Shared drive |

### Step 2: Indexing & Tagging

For each document, extract and tag:

| Field | Description |
|-------|-------------|
| **Title** | Document name |
| **Type** | IC memo, model, PA, board deck, etc. |
| **Deal / Company** | Associated transaction |
| **Sector** | Industry classification |
| **Date** | Created/finalized date |
| **Author** | Who created it |
| **Stage** | Screening, diligence, IC, closing, monitoring, exit |
| **Key Topics** | Specific themes (e.g., "roll-up strategy", "SaaS metrics", "healthcare regulatory") |
| **Outcome** | Passed, invested, exited, in portfolio |
| **Confidentiality** | Fund I only, all funds, management team only |
| **Reusability** | High (template-worthy), Medium, Low (deal-specific) |

### Step 3: Precedent Library

Build searchable precedent categories:

**Deal Structures**
- Rollover structures used (and how they worked out)
- Earnout mechanics (calculation methods, dispute resolution)
- Management incentive plans (vesting, hurdles, participation)
- Seller note terms (rate, maturity, subordination)

**Diligence Findings**
- Common red flags by sector
- QoE adjustment patterns
- Customer concentration playbook
- Working capital dispute outcomes

**Valuation References**
- Entry multiples by sector and vintage
- Exit multiples achieved
- Valuation methodology selections (and auditor feedback)

**Legal Precedents**
- Indemnity cap/basket structures
- Rep & warranty insurance terms
- Non-compete/non-solicit enforceability
- MAC clause negotiations

**Operational Playbooks**
- 100-day plans that worked (and didn't)
- Technology integration lessons
- Management transition approaches
- Add-on acquisition integration

### Step 4: Search & Retrieval

Enable natural language queries:
- "Show me all IC memos for healthcare services deals over $50M"
- "What earnout structures have we used in software deals?"
- "Find the QoE adjustments we saw in our last manufacturing deal"
- "What did our 100-day plan look like for [portfolio company]?"

**Search approach:**
1. Parse the query for document type, sector, deal stage, and topic
2. Match against tagged document index
3. Return relevant documents ranked by relevance
4. Provide summary snippets with links to full documents

### Step 5: Template Bank

Maintain reusable templates:

| Template | Description | Last Updated |
|----------|-------------|-------------|
| IC Memo | Standard format with required sections | |
| Screening Memo | Quick-screen format for initial review | |
| DD Checklist | Comprehensive by-category checklist | |
| LBO Model | Standardized operating model + returns | |
| Board Deck | Quarterly board package format | |
| 100-Day Plan | Post-close value creation template | |
| LP Quarterly | Standard LP reporting format | |

### Step 6: Outputs

1. **Document index** (.xlsx) — full catalog with tags and metadata
2. **Precedent search results** (.md) — ranked results with summaries
3. **Template library** (.xlsx) — index of all templates with descriptions and links
4. **Lessons learned digest** (.md) — periodic summary of key insights from recent deals
5. **Knowledge gap report** — areas where documentation is thin

### Step 7: Implementation Notes

**For firms with SharePoint/Google Drive/Box:**
- This skill generates the index and search layer
- Documents remain in existing storage
- Index includes file paths/links for retrieval
- Periodic re-index as new documents are added

**For advanced implementation (RAG/vector search):**
- Index documents into a vector database (Pinecone, Weaviate, ChromaDB)
- Enable semantic search across document contents
- Requires: document ingestion pipeline, embedding model, retrieval API
- This skill provides the schema and query logic; infrastructure is separate

**Access Control:**
- Tag each document with fund/entity permissions
- Enforce Chinese walls between fund vintages if required by LPA
- Log all searches for compliance audit trail

## Quality Standards

- Every completed deal must have its key documents indexed within 30 days of close
- Templates must be reviewed and updated annually
- Precedent library must be searchable by any team member
- Access controls must be enforced — no cross-fund leakage
- Lessons learned should be captured in a post-mortem within 60 days of deal close/pass
