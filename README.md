# Daloopa Plugin for Claude Code and Claude Cowork

A plugin for Claude Code and Claude Cowork that adds 40 financial analysis skills powered by [Daloopa](https://daloopa.com) institutional-grade financial data. Works in any project with the Daloopa MCP connection enabled.

## Prerequisites

- **Claude Code or Claude Cowork** - Install Claude Code with `npm install -g @anthropic-ai/claude-code`, or use Claude Cowork in the browser.
- **Daloopa account** - Sign up at [daloopa.com](https://daloopa.com).

## Installation

In Claude Code 2.1.275 or later, one step:

```
/plugin install daloopa --marketplace daloopa/daloopa-plugin-claude
```

On older versions:

```bash
# 1. Add the marketplace
claude plugin marketplace add daloopa/daloopa-plugin-claude

# 2. Install the plugin
claude plugin install daloopa
```

## Getting Started

```bash
# 1. Verify the connection
/daloopa:setup

# 2. Run your first analysis
/daloopa:tearsheet AAPL
```

On first use, OAuth may open a browser window for Daloopa login. No API keys are needed.

## Available Commands

| Command | Description | Example |
|---|---|---|
| `/daloopa:setup` | Verify MCP connection and show available skills | `/daloopa:setup` |

### Company and earnings

| Command | Description | Example |
|---|---|---|
| `/daloopa:tearsheet` | Quick one-page company overview | `/daloopa:tearsheet MSFT` |
| `/daloopa:earnings-review` | Full earnings analysis of the latest reported quarter | `/daloopa:earnings-review AAPL` |
| `/daloopa:earnings-prep` | Pre-earnings preparation note | `/daloopa:earnings-prep NVDA` |
| `/daloopa:earnings-flash` | Rapid first-read earnings flash | `/daloopa:earnings-flash AAPL` |
| `/daloopa:guidance-tracker` | Management guidance accuracy and the guidance-implied bar | `/daloopa:guidance-tracker NVDA` |
| `/daloopa:call-diff` | Quarter-over-quarter diff of management language and tone, checked against the numbers | `/daloopa:call-diff AAPL` |
| `/daloopa:read-across` | Read-across from a company's results to suppliers, customers and peers | `/daloopa:read-across TSM` |
| `/daloopa:expert-synthesis` | Expert call transcripts triangulated against management commentary and reported numbers | `/daloopa:expert-synthesis NVDA` |
| `/daloopa:inflection` | Largest accelerations and decelerations across P&L, segment and KPI series | `/daloopa:inflection AAPL` |
| `/daloopa:bull-bear` | Bull/bear/base scenario framework | `/daloopa:bull-bear TSLA` |
| `/daloopa:thesis-tracker` | An investment thesis as testable pillars, scored against reported KPIs each quarter | `/daloopa:thesis-tracker AMZN` |
| `/daloopa:screen` | Idea-generation screen across a universe for long and short candidates | `/daloopa:screen AAPL MSFT GOOG AMZN` |
| `/daloopa:industry` | Cross-company industry comparison | `/daloopa:industry AAPL MSFT GOOG` |

### Financial deep dives

| Command | Description | Example |
|---|---|---|
| `/daloopa:capital-allocation` | Capital deployment, buybacks, dividends and shareholder yield | `/daloopa:capital-allocation MSFT` |
| `/daloopa:unit-economics` | Bottoms-up unit economics decomposition | `/daloopa:unit-economics NFLX` |
| `/daloopa:working-capital` | Cash conversion cycle and working capital deep dive | `/daloopa:working-capital AAPL` |
| `/daloopa:credit` | Debt stack, maturity wall, leverage, coverage and refinancing risk | `/daloopa:credit T` |
| `/daloopa:forensic` | Forensic accounting review and red-flag screen | `/daloopa:forensic TSLA` |
| `/daloopa:supply-chain` | Interactive supplier and customer dependency dashboard | `/daloopa:supply-chain AAPL` |
| `/daloopa:bom` | Interactive product bill-of-materials dashboard with unit costs and margin sensitivity | `/daloopa:bom AAPL iPhone` |

### Valuation and M&A

| Command | Description | Example |
|---|---|---|
| `/daloopa:dcf` | DCF valuation with sensitivity analysis | `/daloopa:dcf AAPL` |
| `/daloopa:reverse-dcf` | The growth, margins and duration the current stock price implies | `/daloopa:reverse-dcf NVDA` |
| `/daloopa:comps` | Trading comparables with peer multiples and implied valuation | `/daloopa:comps AAPL` |
| `/daloopa:precedent-transactions` | Precedent M&A transactions with deal multiples | `/daloopa:precedent-transactions AAPL` |
| `/daloopa:sotp` | Sum-of-the-parts valuation with segment multiples and conglomerate discount | `/daloopa:sotp GOOG` |
| `/daloopa:lbo` | Leveraged buyout analysis with sponsor returns and LBO floor valuation | `/daloopa:lbo HAS` |
| `/daloopa:merger-model` | Accretion/dilution merger model for two public companies | `/daloopa:merger-model CRM NOW` |
| `/daloopa:football-field` | Valuation summary combining DCF, comps, precedents, SOTP, LBO and trading range | `/daloopa:football-field AAPL` |
| `/daloopa:buyer-universe` | Potential acquirer screen with capacity to pay, strategic fit and likelihood tiers | `/daloopa:buyer-universe ETSY` |
| `/daloopa:activism` | Activist vulnerability assessment and defense analysis | `/daloopa:activism DIS` |

### Deliverables

| Command | Description | Example |
|---|---|---|
| `/daloopa:research-note` | Professional research note (HTML) | `/daloopa:research-note AAPL` |
| `/daloopa:build-model` | Multi-tab Excel financial model | `/daloopa:build-model AAPL` |
| `/daloopa:comp-sheet` | Industry comp sheet Excel model with operating KPIs | `/daloopa:comp-sheet AAPL` |
| `/daloopa:initiate` | Coverage initiation: research note plus Excel model | `/daloopa:initiate AAPL` |
| `/daloopa:ib-deck` | Investment banking pitch deck | `/daloopa:ib-deck AAPL` |
| `/daloopa:profile` | Pitch-book company profile pages, one landscape slide per company | `/daloopa:profile AAPL MSFT` |

### Your existing models and memory

| Command | Description | Example |
|---|---|---|
| `/daloopa:port-replicate-model` | Replicate an existing Excel model or template for a new company | `/daloopa:port-replicate-model "HGV"` |
| `/daloopa:fix-debug-audit` | Diagnose and fix an existing Excel model: balance breaks, audits, targeted edits | `/daloopa:fix-debug-audit "audit the model"` |
| `/daloopa:knowledge-base` | Build or refresh a persistent markdown knowledge base for a company, industry or theme | `/daloopa:knowledge-base NVDA` |

HTML reports, Excel models and decks are saved to `reports/` when file access is available, and otherwise shown in the conversation. You can also ask Claude natural-language questions about a company; the commands are shortcuts for common analysis workflows.

## Data Sources

- **Daloopa MCP** - Institutional-grade financial data from company filings, including income statements, balance sheets, cash flow, KPIs, guidance, segment breakdowns, peer metrics on a common basis, full filing text and stock prices.
- **Expert call transcripts** - Used by skills such as `expert-synthesis` when your firm has access. Skills never block on them.
- **Market data** - Skills use Daloopa stock price data first, then whatever other tools are available in your Claude environment.
- **Consensus estimates** - Included when available; skipped or clearly labeled when unavailable.

Every Daloopa-sourced financial figure should include a citation link back to the original source.

## Privacy

The plugin sends requests to Daloopa's MCP servers under your Daloopa account. See the [Daloopa Privacy Policy](https://daloopa.com/privacy-policy) and the [privacy and data collection disclosure for MCP access](https://docs.daloopa.com/docs/daloopa-privacy-and-data-collection-disclosure-for-mcp-access).

## Related Repos

- This repo is the Claude distribution.
- The Codex and ChatGPT skills distribution lives in the sibling [`daloopa-plugin-codex`](https://github.com/daloopa/daloopa-plugin-codex) repo.
- The skills are maintained in [github.com/daloopa/investing2](https://github.com/daloopa/investing2), which also carries the optional Python infrastructure.
