---
name: setup
description: "Verify the Daloopa MCP connection and show the available Daloopa analysis skills. Use when the user asks to set up, test or troubleshoot Daloopa, or asks what the Daloopa plugin can do. Don't use for running an analysis or answering a finance question; use the matching analysis skill instead."
---

Walk the user through verifying their Daloopa plugin setup. Be conversational and helpful.

## Step 1: Verify Claude Code
Confirm Claude Code is running (if the user is seeing this, it is — tell them they're good).

## Step 2: Verify MCP Connection
This plugin connects to one Daloopa MCP server:
- **daloopa** (`mcp.daloopa.com/server/mcp`) — Financial data (fundamentals, KPIs, filings, stock prices, expert call transcripts)

Run a quick test by calling `discover_companies` with a well-known ticker like "AAPL" to confirm the data MCP server is connected and responding. Show the user the result.

If this fails:
- Check that the `.mcp.json` file is properly configured
- The user may need to restart Claude Code after plugin installation
- On first use, OAuth will open a browser window for Daloopa login

## Step 3: Quick Tour
Tell the user about the available slash commands, all prefixed with `/daloopa:`. Do not read out the whole list: name the groups, give two or three examples from each, and offer the full list on request.

**Company and earnings**
- `/daloopa:tearsheet` — Quick one-page company overview
- `/daloopa:earnings-review` — Full earnings analysis of the latest reported quarter
- `/daloopa:earnings-prep` — Pre-earnings preparation note
- `/daloopa:earnings-flash` — Rapid first-read earnings flash
- `/daloopa:guidance-tracker` — Management guidance accuracy and the guidance-implied bar
- `/daloopa:call-diff` — Quarter-over-quarter diff of management language and tone, checked against the numbers
- `/daloopa:read-across` — Read-across from a company's results to suppliers, customers and peers
- `/daloopa:expert-synthesis` — Expert call transcripts triangulated against management commentary and reported numbers
- `/daloopa:inflection` — Largest accelerations and decelerations across P&L, segment and KPI series
- `/daloopa:bull-bear` — Bull/bear/base scenario framework
- `/daloopa:thesis-tracker` — An investment thesis as testable pillars, scored against reported KPIs each quarter
- `/daloopa:screen` — Idea-generation screen across a universe for long and short candidates
- `/daloopa:industry` — Cross-company industry comparison

**Financial deep dives**
- `/daloopa:capital-allocation` — Capital deployment, buybacks, dividends and shareholder yield
- `/daloopa:unit-economics` — Bottoms-up unit economics decomposition
- `/daloopa:working-capital` — Cash conversion cycle and working capital deep dive
- `/daloopa:credit` — Debt stack, maturity wall, leverage, coverage and refinancing risk
- `/daloopa:forensic` — Forensic accounting review and red-flag screen
- `/daloopa:supply-chain` — Interactive supplier and customer dependency dashboard
- `/daloopa:bom` — Interactive product bill-of-materials dashboard with unit costs and margin sensitivity

**Valuation and M&A**
- `/daloopa:dcf` — DCF valuation with sensitivity analysis
- `/daloopa:reverse-dcf` — The growth, margins and duration the current stock price implies
- `/daloopa:comps` — Trading comparables with peer multiples and implied valuation
- `/daloopa:precedent-transactions` — Precedent M&A transactions with deal multiples
- `/daloopa:sotp` — Sum-of-the-parts valuation with segment multiples and conglomerate discount
- `/daloopa:lbo` — Leveraged buyout analysis with sponsor returns and LBO floor valuation
- `/daloopa:merger-model` — Accretion/dilution merger model for two public companies
- `/daloopa:football-field` — Valuation summary combining DCF, comps, precedents, SOTP, LBO and trading range
- `/daloopa:buyer-universe` — Potential acquirer screen with capacity to pay, strategic fit and likelihood tiers
- `/daloopa:activism` — Activist vulnerability assessment and defense analysis

**Deliverables**
- `/daloopa:research-note` — Professional research note (HTML)
- `/daloopa:build-model` — Multi-tab Excel financial model
- `/daloopa:comp-sheet` — Industry comp sheet Excel model with operating KPIs
- `/daloopa:initiate` — Coverage initiation: research note plus Excel model
- `/daloopa:ib-deck` — Investment banking pitch deck
- `/daloopa:profile` — Pitch-book company profile pages, one landscape slide per company

**Your existing models and memory**
- `/daloopa:port-replicate-model` — Replicate an existing Excel model or template for a new company
- `/daloopa:fix-debug-audit` — Diagnose and fix an existing Excel model: balance breaks, audits, targeted edits
- `/daloopa:knowledge-base` — Build or refresh a persistent markdown knowledge base for a company, industry or theme

Each skill generates a styled HTML report, Excel model or deck, saved to the `reports/` directory when file access is available.

Suggest they try `/daloopa:tearsheet AAPL` as a quick first test.

## Step 4: Note on Enhanced Features
The skills are maintained in the full project repo at [github.com/daloopa/investing2](https://github.com/daloopa/investing2), which adds optional Python infrastructure for Word documents, PDF decks and scripted Excel builds.
