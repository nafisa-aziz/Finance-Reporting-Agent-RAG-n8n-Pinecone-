# Finance Reporting Agent (RAG, n8n + Pinecone)

An agentic RAG workflow that writes a **monthly financial standing report** for leadership and emails it on the 1st of every month. It combines internal product sales performance with external industry outlooks, retrieved from a Pinecone vector database.

Built entirely in **n8n with no custom code**: no Code nodes, no scripts.

The scenario uses **NovaCart**, a fictitious consumer-technology company with a synthetic dataset. All company figures are illustrative.

---

## Why this project

Monthly finance reporting usually means pulling numbers from internal systems, reading external market reports, and stitching the two together by hand. This project tests how far a low-code RAG agent can take that work, and where it still needs a person to check it.

What it does:
- **Retrieves internal performance data** from a vector database
- **Retrieves external market context** from industry reports
- **Correlates the two** into a structured leadership report
- **Delivers it by email** on a monthly schedule

---

## Architecture

Two workflows share one Pinecone index. One fills the knowledge base; the other uses it.

### Workflow 1: Ingest knowledge base (run when source data changes)

```mermaid
flowchart LR
    T([Start ingestion]) --> A1[Find internal docs<br/>Google Drive]
    T --> B1[Find external reports<br/>Google Drive]
    T --> C1[Read Monthly_Summary<br/>Google Sheets]
    T --> D1[Read Yearly_Summary<br/>Google Sheets]

    A1 --> A2[Download] --> A3[Chunk 1500/200<br/>+ embed]
    B1 --> B2[Download] --> B3[Extract text] --> B4[Remove emails] --> B5[Chunk 1500/200<br/>+ embed]
    C1 --> C2[Row → labelled sentence<br/>+ metadata] --> C3[Embed]
    D1 --> D2[Row → labelled sentence<br/>+ metadata] --> D3[Embed]

    A3 --> P1[(company-docs<br/>11)]
    B5 --> P2[(market-research<br/>549)]
    C3 --> P3[(sales-monthly<br/>144)]
    D3 --> P4[(sales-annual<br/>15)]

    subgraph PC[Pinecone index: novacart-finance]
        P1
        P2
        P3
        P4
    end
```

### Workflow 2: Monthly finance report (1st of every month, 07:00)

```mermaid
flowchart LR
    S([Schedule: 1st of month]) --> R[Set report period<br/>Dec 2025] --> AG{{AI Agent}} --> M[Markdown → HTML] --> G[Gmail to leadership]

    AG -.-> LLM[OpenAI chat model]
    AG -.-> T1[sales_monthly<br/>filter: period]
    AG -.-> T2[sales_annual]
    AG -.-> T3[company_docs]
    AG -.-> T4[market_research]
    AG -.-> CALC[Calculator]

    T1 -.-> P3[(sales-monthly)]
    T2 -.-> P4[(sales-annual)]
    T3 -.-> P1[(company-docs)]
    T4 -.-> P2[(market-research)]
```

**How the workflows connect:** they never call each other. They share the same index, namespace names, embedding model and metadata labels. The namespace names act as the contract between them.

---

## Data sources

| Type | Source | Content |
|---|---|---|
| Internal | Weekly sales report | 4 products × 156 weeks (Jan 2023–Dec 2025): units, site visits, conversion, price, revenue |
| Internal | Annual report FY2024 | Company-wide financials, segment results, FY2025 guidance |
| Internal | Product catalog | Specs and price ranges |
| External | Deloitte – 2026 Global Semiconductor Industry Outlook | Memory price surge; 2026 smartphone/PC outlook |
| External | KPMG – Global Semiconductor Industry Outlook 2025 | Tariffs, export controls, supply chain |
| External | Deloitte – Tech Trends 2026 | AI, physical AI, wearables, infrastructure |
| External | McKinsey – Technology Trends Outlook 2025 | 13 technology trends |

The source files are **not included** in this repository. The external reports are publicly available from their publishers. See `data/` for the structure of the prepared sales data.

---

## Key design decisions

### 1. Restructure tables before embedding
Document loaders read Word tables one cell per line. After chunking, most chunks were strings of numbers with no product name or column headers, so they were impossible to find or interpret.

**Fix:** the weekly data moved to a Google Sheet (one table, with Product and SKU columns), and monthly and yearly summary tabs were built with spreadsheet formulas. Only the summaries are embedded.

### 2. Pre-calculate figures; don't let the model do arithmetic
Totals, conversion rates and period-on-period changes are calculated in the sheet. The agent retrieves one row per product per period. A Calculator tool handles any other arithmetic.

### 3. Compare months on a weekly-adjusted basis
Months contain either 4 or 5 week-starts, so raw monthly totals produce false ±25% swings.
Example: January → February 2023, raw revenue fell **16%**, but average weekly revenue rose **5%**. Month-on-month and year-on-year changes therefore use average weekly revenue.

### 4. One self-describing sentence per row, plus metadata
Each sheet row becomes a labelled sentence for embedding:
```
Monthly online sales | NovaPhone X1 (NPX1) | Dec 2025 | Units sold: 41,316 | Revenue: $36,980,888.56 | Conversion rate: 2.88% | Revenue change vs previous month (weekly-adjusted): 13.92% | ...
```
`product`, `period` and `period_type` are stored as **metadata**. The sentence supports search by meaning; the metadata supports exact filtering (like a `WHERE` clause).

### 5. Separate namespaces per source
| Namespace | Records | Content |
|---|---|---|
| `company-docs` | 11 | Annual report, catalog, sales narrative |
| `market-research` | 549 | External reports |
| `sales-monthly` | 144 | Monthly product rows |
| `sales-annual` | 15 | Yearly product and total rows |

Each namespace has its own agent tool, so numbers are searched only among numbers and market trends only among market reports.

### 6. Filter the month exactly
The 144 monthly rows differ mainly by month, and similarity search couldn't reliably tell "Dec 2025" from "Dec 2024". The `sales_monthly` tool filters on `period`, which comes from the report-period node, so retrieval returns exactly the right four rows.

### 7. Remove personal data before embedding
Two external reports contain author email addresses, which the embedding API gateway rejected. The external branch extracts the text and replaces email addresses before embedding.

### 8. Explicit source-of-truth rules
The agent prompt separates online-channel figures (sales data) from company-wide figures and guidance (annual report), requires source names for every market statement, and tells the agent to say "not evident from available data" rather than guess a cause.

---

## Tech stack

| Layer | Tool |
|---|---|
| Orchestration | n8n (AI Agent, Pinecone, Google Drive/Sheets, Gmail, Markdown nodes) |
| Vector database | Pinecone (serverless, free tier) |
| Models | OpenAI: `text-embedding-3-small` for embeddings, a GPT chat model for the agent |
| Data preparation | Google Sheets (formulas only) |
| Delivery | Gmail |

**Running cost:** embedding the full knowledge base (~720 records) and generating one report costs a few cents in OpenAI usage. Pinecone usage fits within the free tier.

## Configuration

| Item | Setting |
|---|---|
| Vector store | Pinecone serverless, classic vector index, 1536 dimensions, cosine |
| Embeddings | OpenAI `text-embedding-3-small` (same model for ingestion and retrieval) |
| Chunking (documents) | Recursive character splitter, 1500 / 200 |
| Chunking (sales rows) | None (one row = one record) |
| Ingestion | Clear Namespace on; Embedding Batch Size 1000; one Pinecone node per namespace |
| Agent | Temperature 0.2; Max Iterations 30 |
| Tool limits | sales_monthly 20 · sales_annual 15 · company_docs 6 · market_research 12 |
| Output | Markdown → HTML (tables on) → Gmail |

**Pinecone note:** the current console creates document-schema indexes by default, and n8n can't write to those. A classic vector index can be created by defining a single field named `_values` (dense vector, 1536, cosine) and nothing else.

---

## Results

December 2025 report, checked against figures calculated independently from the source data:

| Product | Revenue (USD) | Units | Conversion | MoM | YoY |
|---|---|---|---|---|---|
| NovaPhone X1 | 36,980,888.56 | 41,316 | 2.88% | +13.92% | +2.45% |
| NovaHome SmartHub Pro | 8,127,448.19 | 37,174 | 3.22% | −5.21% | +0.62% |
| NovaFit Active Watch | 11,432,486.76 | 38,166 | 2.99% | −1.88% | −1.49% |
| NovaCart Essentials | 491,504.58 | 38,688 | 2.99% | +10.69% | +2.90% |

- All figures matched the source exactly, and were identical across repeated runs.
- Annual view: 2025 online revenue $703.0M, −0.8% YoY, against 15–18% FY2025 guidance.
- Market context correctly surfaced the expected 2026 decline in smartphone/PC sales caused by rising memory prices.

A full sample report is in `docs/sample-report-dec-2025.md`.

---

## Screenshots

**Ingestion workflow:** four branches, one namespace each (see the diagram above for a readable view)
![Ingestion workflow](docs/screenshots/ingestion-workflow.png)

**Report workflow:** agent with four retrieval tools and a calculator
![Report workflow](docs/screenshots/report-workflow.png)

**Knowledge base:** namespace record counts checked against expected values
![Pinecone namespaces](docs/screenshots/pinecone-namespaces.png)

**Prepared sales data:** monthly summary with weekly-adjusted changes
![Monthly summary sheet](docs/screenshots/monthly-summary-sheet.png)

**Output:** the report as delivered by email
![Report email](docs/screenshots/report-email.pdf)

---

## What went wrong, and what it taught me

| Issue | Cause | Fix |
|---|---|---|
| Table chunks were meaningless | Word tables extracted one cell per line | Restructured into labelled sheet rows |
| Pinecone insert failed: "document schema not supported" | Console default index type | Classic index via a `_values` field |
| Embedding requests blocked by a content filter | Author emails in the PDFs | Extract text and remove emails before embedding |
| Annual figures reported as monthly | One tool searched monthly and annual rows together | Separate namespaces and tools |
| Requested month "unavailable" | Similarity search couldn't pick the exact month | Metadata filter on `period` |
| **Knowledge base silently incomplete** | Clear Namespace ran on every insert batch, wiping earlier batches; every node still showed green | Larger batch size, one insert node per namespace, and checking record counts against expected counts |

**The main lesson:** a RAG pipeline can fail silently. Every node succeeded while a third of the knowledge base was missing. Comparing record counts with expected counts was the only check that caught it.

---

## Known limitations

- **Figures are reliable; commentary is not.** The numbers are consistent run to run, but the narrative varies and sometimes adds causes the data doesn't support. Commentary should be reviewed before distribution.
- Some market citations are loose matches for the claims they support.
- The sales data covers the online channel only.
- Ingestion is a full reload each run.
- The reporting period is set in one node and is fixed to the last month of the sample data.

## Next steps

- Calculate the reporting period from the run date: `{{ $now.minus({months:1}).toFormat('MMM yyyy') }}`
- Run ingestion on a schedule before the report, or trigger the report when ingestion finishes
- Incremental updates with stable record IDs instead of full reloads
- Limit commentary to what the figures show, and validate the agent's figures against the sheet before sending
- Connect a live sales source instead of a sheet

---

## Repository contents

```
├── README.md
├── workflows/
│   ├── ingest-knowledge-base.json      n8n export (credentials and IDs removed)
│   └── monthly-finance-report.json     n8n export (credentials and IDs removed)
├── prompts/
│   └── agent-system-message.md         Agent system prompt
├── data/
│   └── sales-sheet-structure.md        Sheet tabs, columns, formulas, sample rows
└── docs/
    ├── sample-report-dec-2025.md       Example output
    └── screenshots/                    Workflow and Pinecone screenshots
```

## Setup

1. Import both workflow JSON files into n8n.
2. Create credentials for Google Drive, Google Sheets, Gmail, Pinecone and OpenAI, and assign them to the nodes.
3. Create the Pinecone index (see Configuration).
4. Prepare the Google Sheet as described in `data/sales-sheet-structure.md`, and put the documents in two Drive folders (internal and external).
5. Replace the placeholder folder IDs, sheet ID and email address in the workflows.
6. Run the ingestion workflow and check the namespace record counts.
7. Run the report workflow manually, then activate it.

---

## Disclaimer

NovaCart is a fictitious company. All company data is synthetic and for demonstration only. The external industry reports referenced here belong to their publishers and are not included in this repository.
