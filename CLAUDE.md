# Claude-fintech-env

A fintech / markets research environment for running Claude Code cloud agents.
This repo bundles a curated set of skills so cloud agents (including the mobile
app) have the same financial-research tooling available as the local machine.

## Purpose

Use this repo to run research and analysis tasks remotely — equity/options
analysis, earnings previews, sentiment gathering, valuation work, and startup
due diligence — without depending on locally-installed skills.

## Skills

All skills live under `.claude/skills/` and are auto-discovered. Each has a
`SKILL.md` that defines when it triggers.

### Market data & analytics
- `yfinance-data` — stock prices, financials, options chains, dividends, earnings
- `finance-sentiment` — cross-source stock sentiment (Reddit, X, news, Polymarket)
- `stock-correlation` — correlated stocks, sector peers, trading pairs
- `stock-liquidity` — bid-ask spreads, volume, market impact, turnover
- `etf-premium` — ETF premium/discount vs NAV

### Earnings & estimates
- `earnings-preview` — pre-earnings briefing and consensus expectations
- `earnings-recap` — post-earnings results and stock reaction
- `estimate-analysis` — analyst estimate revisions and trends

### Strategy & valuation
- `trade` — US-equity options trading knowledge base (plugin-sourced)
- `options-payoff` — interactive options payoff curve charts
- `sepa-strategy` — Minervini SEPA / VCP growth-stock analysis
- `saas-valuation-compression` — SaaS round-to-round valuation analysis
- `startup-analysis` — startup evaluation (VC / applicant / founder lenses)
- `hormuz-strait` — Strait of Hormuz / energy supply-chain risk

### Research readers (read-only)
- `discord-reader`, `linkedin-reader`, `telegram-reader`, `twitter-reader`
- `yc-reader` — Y Combinator company/batch data
- `jina-reader` — web content extraction and search

### Tooling
- `generative-ui` — interactive inline widgets and visualizations
- `agent-browser` — browser automation for AI agents
- `skill-creator` — create, edit, and evaluate skills

## Conventions

- Skills are committed to the repo — keep `.claude/skills/` in sync when adding
  or updating skills locally.
- Local-only state (`worktrees/`, `settings.local.json`, caches) is gitignored.
- This is a research environment: no production code or trading execution.
