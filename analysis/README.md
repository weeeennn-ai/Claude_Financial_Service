# Anthropic Finance Agents — Analysis

Analysis of the 10 agent templates released by Anthropic on **May 5, 2026** in the open-source repo [`anthropics/financial-services`](https://github.com/anthropics/financial-services), accompanying the post [Agents for financial services](https://www.anthropic.com/news/finance-agents).

## What was released

Anthropic shipped ten ready-to-run, named workflow agents covering investment banking, equity research, private equity / fund administration, wealth management, and operations. Each agent ships **two ways from one source**:

1. As a **Claude Cowork / Claude Code plugin** under `plugins/agent-plugins/<slug>/`.
2. As a **Claude Managed Agents cookbook** under `managed-agent-cookbooks/<slug>/` (deployed via `POST /v1/agents` and `scripts/deploy-managed-agent.sh`).

Same system prompt, same skills — the deployment surface is the only thing that changes.

Adjacent releases announced the same day:
- **Claude Opus 4.7** — most capable model for financial work yet.
- **Full Microsoft 365 integration** (Excel, PowerPoint, Word, Outlook) via the M365 add-in (`claude-for-msft-365-install/` in the repo).
- **Moody's data partnership** (added to the MCP connector list alongside CapIQ, Daloopa, FactSet, S&P Global, LSEG, PitchBook, etc.).

## Architectural pattern (common to all 10)

Each agent is a reference architecture composed of three layers:

| Layer | What it is | Where it lives |
|---|---|---|
| **Skills** | Domain expertise and step-by-step methods (e.g., `dcf-model`, `comps-analysis`, `audit-xls`). Auto-fires when relevant. | `plugins/vertical-plugins/<vertical>/skills/` (source); bundled copy in each agent. |
| **Connectors** | [MCP servers](https://modelcontextprotocol.io/) wiring Claude to data providers (CapIQ, Daloopa, FactSet, Morningstar, Moody's, LSEG, PitchBook, etc.) and internal systems (GL, subledger, NAV, CRM, screening). | `plugins/vertical-plugins/financial-analysis/.mcp.json` |
| **Subagents** | Specialized leaf Claude models the orchestrator dispatches for parallel sub-tasks (e.g., a `researcher`, a `modeler`, a `deck-writer`). Managed Agents only — preview capability. | `managed-agent-cookbooks/<slug>/subagents/` |

Two recurring **security patterns** show up across the cookbooks:

1. **Untrusted reader workers** — any sub-agent that opens outsider content (filings, transcripts, custodian statements, GP packages, onboarding PDFs, LP statements) gets `Read`/`Grep` only and **no MCP access and no Write**. Prompt-injection inside those documents can't reach data sources or write the artifact.
2. **Single Write-holder** — exactly one leaf worker per agent holds `Write` (`deck-writer`, `resolver`, `poster`, `escalator`, …). The orchestrator itself usually doesn't write.

Every agent ends with a **stage-for-human-sign-off** step. None of them post to a ledger, send to a client, publish research, or approve onboarding autonomously.

## The 10 agents at a glance

| # | Agent | Function area | One-line purpose | Primary MCPs |
|---|---|---|---|---|
| 1 | **[pitch-agent](./agents/pitch-agent.md)** | Coverage & advisory (IB) | Comps + precedents + LBO + DCF → branded pitch deck, end to end | CapIQ, Daloopa |
| 2 | **[meeting-prep-agent](./agents/meeting-prep-agent.md)** | Coverage & advisory (Wealth) | Briefing pack + talking points before every client meeting | CRM, CapIQ |
| 3 | **[market-researcher](./agents/market-researcher.md)** | Research & modeling | Sector/theme → industry overview, landscape, peer comps, ideas shortlist | CapIQ, FactSet |
| 4 | **[earnings-reviewer](./agents/earnings-reviewer.md)** | Research & modeling | Earnings call + filings → coverage model update → note draft | FactSet, Daloopa |
| 5 | **[model-builder](./agents/model-builder.md)** | Research & modeling | DCF, LBO, 3-statement, comps — live in Excel from scratch | CapIQ, Daloopa |
| 6 | **[valuation-reviewer](./agents/valuation-reviewer.md)** | Fund admin & finance ops | Ingest GP packages → valuation template → stage LP reporting | Portfolio |
| 7 | **[gl-reconciler](./agents/gl-reconciler.md)** | Fund admin & finance ops | GL ↔ subledger break list with root-cause trace and exception report | Internal-GL, Subledger |
| 8 | **[month-end-closer](./agents/month-end-closer.md)** | Fund admin & finance ops | Accruals, roll-forwards, variance commentary → close package | Internal-GL |
| 9 | **[statement-auditor](./agents/statement-auditor.md)** | Fund admin & finance ops | Tie out LP capital-account statements to fund NAV pack before distribution | NAV |
| 10 | **[kyc-screener](./agents/kyc-screener.md)** | Operations & onboarding | Parse onboarding docs, run KYC/AML rules, sanctions/PEP screen, flag gaps | Screening |

Per-agent breakdowns live under [`agents/`](./agents/) — each file captures: official description, produced artifacts, workflow steps, guardrails, skills used, and Managed-Agent leaf-worker layout.

## Cross-agent observations

- **Excel + PowerPoint are first-class outputs.** Seven of the ten emit `.xlsx` and/or `.pptx` artifacts. The repo ships `xlsx-author` and `pptx-author` as headless authoring skills used in Managed Agent mode (when there's no UI to author through).
- **Modeling skills are heavily shared.** `audit-xls` appears in 6 of 10 agents; `comps-analysis` in 3; `dcf-model` / `lbo-model` / `3-statement-model` each in 2 (pitch-agent and model-builder). Skills are authored once under `plugins/vertical-plugins/<vertical>/skills/` and synced to each agent that bundles them (`scripts/sync-agent-skills.py`).
- **Two clear agent archetypes:**
  - **Data-heavy / external sources** (pitch, market-researcher, earnings-reviewer, model-builder, meeting-prep) — read filings, transcripts, third-party data; write Excel/PPT.
  - **Internal-systems controls** (gl-reconciler, month-end-closer, statement-auditor, valuation-reviewer, kyc-screener) — read internal ledgers/NAV/CRM; produce exception reports and packages for human sign-off; never post.
- **Slash commands** for individual skills are exposed on top of the agents (`/comps`, `/dcf`, `/earnings`, `/ic-memo`, `/morning-note`, …) so analysts can invoke a single capability without dispatching the whole agent.
- **Partner-built plugins** (LSEG, S&P Global) sit in `plugins/partner-built/` and complement the core skills with provider-specific workflows (bond RV, swap curves, FX carry, tear sheets, earnings previews).

## How to deploy

```bash
# Cowork / Claude Code (interactive)
claude plugin marketplace add anthropics/claude-for-financial-services
claude plugin install financial-analysis@claude-for-financial-services        # core skills + connectors
claude plugin install pitch-agent@claude-for-financial-services               # one of the 10
```

```bash
# Claude Managed Agents (headless)
export ANTHROPIC_API_KEY=sk-ant-...
scripts/deploy-managed-agent.sh gl-reconciler
```

The deploy script resolves file references, uploads skills, creates leaf-worker subagents, and POSTs the orchestrator to `/v1/agents`. `scripts/orchestrate.py` is the reference event loop that routes `handoff_request` events between agents.

## Important constraint (from the upstream README)

> Nothing in this repository constitutes investment, legal, tax, or accounting advice. These agents draft analyst work product — models, memos, research notes, reconciliations — for review by a qualified professional. They do not make investment recommendations, execute transactions, bind risk, post to a ledger, or approve onboarding; every output is staged for human sign-off.

## Sources

- Upstream repo: <https://github.com/anthropics/financial-services>
- Announcement: <https://www.anthropic.com/news/finance-agents>
- Plugins marketplace: also mirrored at <https://github.com/anthropics/financial-services-plugins>

Analysis generated from commit `853f755` (`feat(claude-in-office): add disabled_features manifest param (#154)`).
