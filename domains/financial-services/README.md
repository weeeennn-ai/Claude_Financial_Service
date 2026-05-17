# Financial Services

| | |
|---|---|
| **Announced** | 2026-05-05 |
| **Announcement** | [Agents for financial services](https://www.anthropic.com/news/finance-agents) |
| **Upstream repo** | [`anthropics/financial-services`](https://github.com/anthropics/financial-services) |
| **License** | Apache 2.0 |
| **Agents** | 10 |

## What's inside

- [`analysis/`](./analysis) — written breakdown of every agent plus cross-cutting architectural patterns.
- [`visualization/`](./visualization) — interactive single-file HTML viewer (`index.html`) showing each agent's workflow, skills, MCP connectors, guardrails, and Managed-Agent subagent tiers.

## The 10 agents at a glance

| # | Agent | Function area | Purpose |
|---|---|---|---|
| 1 | [Pitch Agent](./analysis/agents/pitch-agent.md) | Coverage & advisory (IB) | Comps + precedents + LBO + DCF → branded pitch deck |
| 2 | [Meeting Prep Agent](./analysis/agents/meeting-prep-agent.md) | Coverage & advisory (Wealth) | Briefing pack + talking points before every client meeting |
| 3 | [Market Researcher](./analysis/agents/market-researcher.md) | Research & modeling | Sector/theme primer with peer comps and idea shortlist |
| 4 | [Earnings Reviewer](./analysis/agents/earnings-reviewer.md) | Research & modeling | Earnings call + filings → model update → note draft |
| 5 | [Model Builder](./analysis/agents/model-builder.md) | Research & modeling | DCF, LBO, 3-statement, comps — live in Excel from scratch |
| 6 | [Valuation Reviewer](./analysis/agents/valuation-reviewer.md) | Fund admin & finance ops | PE quarter-end valuation review and LP reporting |
| 7 | [GL Reconciler](./analysis/agents/gl-reconciler.md) | Fund admin & finance ops | GL ↔ subledger break list with root-cause trace |
| 8 | [Month-End Closer](./analysis/agents/month-end-closer.md) | Fund admin & finance ops | Accruals, roll-forwards, variance commentary |
| 9 | [Statement Auditor](./analysis/agents/statement-auditor.md) | Fund admin & finance ops | LP statement tie-out before distribution |
| 10 | [KYC Screener](./analysis/agents/kyc-screener.md) | Operations & onboarding | Onboarding doc parse + sanctions/PEP screen |

See [`analysis/README.md`](./analysis/README.md) for the full overview, the dual-form deployment model (Cowork plugin vs. Managed Agent cookbook), and the shared security patterns (untrusted-reader subagents, sole Write-holder, mandatory human sign-off gates).
