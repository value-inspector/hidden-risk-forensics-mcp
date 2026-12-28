[![Listed on Glama MCP](https://img.shields.io/badge/Glama_MCP-Grade_A-brightgreen)](https://glama.ai/mcp/connectors/dev.workers.armandoexcels.hidden-risk-forensics/hidden-risk-forensics)
[![x402 Protocol](https://img.shields.io/badge/x402_v2-USDC_on_Base-blue)](https://hidden-risk-forensics.armandoexcels.workers.dev/)
[![mcptry](https://mcptry.com/badge/io.github.value-inspector/hidden-risk-forensics-mcp)](https://mcptry.com/servers/io.github.value-inspector/hidden-risk-forensics-mcp)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-value-inspector-hidden-risk-forensics-mcp-79322edf/badge.svg)](https://www.tensorblock.co/mcp/servers/github-value-inspector-hidden-risk-forensics-mcp-79322edf)


Hidden Risk Forensics

Human-Audited Financial Intelligence for Autonomous AI Agents | MCP + x402

An emerging-markets forensic financial intelligence server that transforms complex financial statements, accounting footnotes, debt agreements, regulatory disclosures, and corporate filings into structured, analyst-reviewed intelligence.

Initially focused on Argentina's BYMA-listed equities, Hidden Risk Forensics goes beyond conventional financial data APIs by identifying hidden financial exposures, accounting distortions, contractual obligations, regulatory dependencies, and interconnected risks that are often overlooked by automated data extraction.

Don't Just Retrieve Financial Numbers. Understand the Financial Risks Behind Them.

- **Server Endpoint (HTTP POST / JSON-RPC 2.0):** `https://hidden-risk-forensics.armandoexcels.workers.dev`
- **Payment Protocol:** x402 v2 — Instant USDC micropayments on Base Mainnet (`eip155:8453`)
- **Coverage:** Emerging Markets & Latin American Equities — Initially anchored in BYMA, Argentina.

Why Hidden Risk Forensics?

Conventional financial APIs provide reported numbers. Automated extraction tools retrieve financial statements. But neither necessarily explains the underlying relationships, contractual restrictions, accounting choices, and regulatory conditions that determine the actual quality and sustainability of a company's financial performance.

Hidden Risk Forensics delivers that missing analytical layer.

Instead of making an AI agent retrieve hundreds of pages of financial PDFs, interpret complex footnotes, cross-reference subsidiary disclosures, and reconstruct contractual exposures, it provides pre-researched, human-reviewed financial intelligence ready for autonomous analysis.

What Makes This Different?

1. Forensic Accounting & Earnings Quality

Identifies accounting choices and financial reporting distortions that can materially affect reported profitability, including accelerated depreciation, non-cash impairments, monetary adjustments (RECPAM), non-operating gains, and consolidation effects.

Distinguishes reported accounting performance from underlying operating performance, explaining the origin and implications of material differences.

2. Interconnected Financial & Counterparty Risk

Goes beyond isolated financial ratios to identify relationships between receivables, payment counterparties, financing structures, subsidiaries, and institutional dependencies.

For example, identifies USD-denominated receivables whose collection remains dependent on state-managed payment execution or wholesale market administrators such as CAMMESA.

3. Debt Covenants, Guarantees & Collateral Exposure

Surfaces contractual financial obligations that conventional debt metrics often fail to capture:

DSCR covenant thresholds and compliance requirements.
Senior debt structures and financing restrictions.
First-priority asset pledges and collateral arrangements.
Guarantees and contingent liabilities.
Subsidiary-level indebtedness and contractual dependencies.

4. Regulatory, Tariff & Geographic Intelligence

Connects corporate financial performance with the regulatory and economic frameworks affecting individual businesses and subsidiaries.

Identifies exposure to:

Special geographic tax regimes, including Tierra del Fuego.
Investment promotion frameworks such as RIGI.
Electricity and natural gas tariff resolutions (ENRE, ENARGAS).
State-managed wholesale markets and regulated payment mechanisms.
Hydroelectric and infrastructure concession agreements, including contractual amortization and regulatory oversight.

5. Cross-Referenced Official Disclosures

Connects information across financial statements, explanatory notes, debt disclosures, subsidiary reporting, regulatory publications, and contractual documentation.

The objective is not merely to extract what a company reports, but to understand how different disclosures interact and what their combined implications mean for financial risk.

6. Human-Reviewed Intelligence, Ready for AI

Financial interpretation and forensic observations are reviewed by a human financial analyst before being structured for agent consumption.

AI agents receive the resulting analysis, relevant financial figures, identified risks, and explanatory context without having to independently reproduce the underlying research process.

Audit Methodology & Data Freshness

Every covered issuer undergoes a structured, human-led financial research and verification workflow.

1. Primary Financial Statement Review

Direct examination of official quarterly and annual financial statements, including balance sheets, income statements, cash flow statements, and explanatory footnotes.

2. Cross-Document Forensic Research

Connects material information across accounting notes, subsidiary disclosures, financing arrangements, debt agreements, guarantees, and other relevant corporate documentation.

3. Regulatory & Contractual Verification

Cross-references relevant financial exposures against official regulatory publications, tariff resolutions, concession terms, financing conditions, and disclosed contractual obligations.

4. Financial Standardization & Analytical Structuring

Normalizes financial information into structured fields, combining standardized financial metrics with qualitative forensic intelligence.

Separates recurring operating performance from non-cash accounting effects, monetary distortions, financing structures, and regulatory dependencies.

5. Human Review & Data Freshness

Material financial observations undergo human review before inclusion in the audited dataset.

Reporting period: 2026-09-30
Last verified update: 2026-12-08
Expansion: New issuers and regional exchanges based on live agent demand.
Available MCP Tools & Pricing (USDC on Base)

Tool Name	Price	Description
search_tickers	Free	Discovery tool. Lists all audited companies with basic metadata (ticker, company_name, exchange, currency, period_end_date, period_type, book_value_per_share, last_updated) and accounting_risk_score.

get_clean_financials	$0.10 USDC	Tier 1 — Standardized Financial Intelligence: Returns all standardized, noise-cleaned financial metrics for a single ticker (Income Statement, Balance Sheet, Debt, and sector-specific metrics), excluding qualitative forensic notes. Free if ticker is not yet audited (logs priority audit request).

get_forensic_analysis	$0.45 USDC	Tier 2 — Full Forensic Intelligence: Returns the complete audited record for a single ticker, unlocking all analyst-reviewed qualitative intelligence (red_flags, critical_considerations, regulatory_factors, and forensic_alert_flag). Free if ticker is not yet audited.
get_market_forensic_matrix	$50.00 USDC	Institutional Bulk Pack: Full dataset download of all audited companies across all covered markets and sectors, including complete standardized financial metrics and qualitative forensic notes.


Example: What Your AI Agent Actually Receives

User Query:

"Analyze the hidden financial and contractual risks of CEPU."

Agent Action:

Calls get_forensic_analysis(ticker="CEPU") through MCP and completes the payment through x402.

Illustrative Forensic Intelligence:

High counterparty and tariff exposure to state-managed wholesale market administrator CAMMESA. USD-denominated CVO receivables remain subject to sovereign payment execution. Wind subsidiaries carry senior USD debt with IFC/IDB, subject to strict DSCR covenants and first-priority asset pledges. Newly acquired hydroelectric concessions introduce additional regulatory oversight over concession terms and amortization.

What the Agent Gains:

Counterparty and sovereign payment exposure.
USD receivables and collection structure.
Subsidiary-level debt and financing restrictions.
DSCR covenant requirements.
Collateral and asset pledge exposure.
Regulatory and concession-related considerations.

Illustrative analytical example.

Quick Connection (MCP Client Configuration)

Add **Hidden Risk Forensics** to any MCP-compatible client supporting HTTP POST (JSON-RPC 2.0) transport and x402 v2 payments.

```json
{
  "mcpServers": {
    "hidden-risk-forensics": {
      "url": "https://hidden-risk-forensics.armandoexcels.workers.dev"
    }
  }
}
```

- **Payment:** USDC on Base Mainnet (`eip155:8453`) via **x402 v2**.
- **Discovery:** Start with `search_tickers` to inspect currently available issuers, reporting periods, and `accounting_risk_score`.


Demand-Driven Market Expansion

Hidden Risk Forensics is designed to expand beyond its initial BYMA coverage.

When an agent queries an issuer that is not yet included in the audited dataset, the request is automatically recorded in the priority research queue at no cost.

This allows coverage expansion to follow actual agent demand and emerging-market research needs.

Disclaimer

Hidden Risk Forensics provides informational financial research and human-reviewed forensic accounting analysis. It does not provide investment recommendations, personalized financial advice, or guarantees regarding the future financial performance of any issuer.
