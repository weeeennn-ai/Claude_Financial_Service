# Anthropic Enterprise Domain Agents — Tracker

A living tracker of the **domain-specific agent suites Anthropic ships for enterprises** — what each one does, how each one is architected, and where the official repos live.

Anthropic has begun releasing whole bundles of vertical agents (system prompts + skills + MCP connectors + Managed-Agent cookbooks) targeted at specific industries. They're open-source under Apache 2.0 and meant to be cloned, tuned, and deployed by firms in that vertical. This repo tracks each release as it lands.

## Tracked domains

| Domain | Released | Agents | Source | Local analysis |
|---|---|---|---|---|
| **[Financial Services](./domains/financial-services)** | 2026-05-05 | 10 | [`anthropics/financial-services`](https://github.com/anthropics/financial-services) | [analysis](./domains/financial-services/analysis) · [visualization](./domains/financial-services/visualization) |

*(More verticals will be added here as Anthropic releases them.)*

## What lives under each domain

Every tracked domain follows the same shape:

```
domains/<domain>/
  README.md                    # Domain summary: what was released, when, source repo
  analysis/
    README.md                  # Cross-agent overview, comparison table, architectural patterns
    agents/                    # One markdown file per agent — purpose, workflow, guardrails
  visualization/
    index.html                 # Self-contained interactive flow viewer for all agents
```

`analysis/` is the written breakdown; `visualization/` is a browser-openable diagram of the workflows. Both are derived from the upstream open-source repo for that domain.

## Why track this separately

The upstream repos are the source of truth for the agents themselves. This tracker exists to:

- **Compare across verticals** — spot recurring architectural patterns (untrusted-reader subagents, sole Write-holder, human sign-off gates) as Anthropic refines the playbook.
- **Watch the release cadence** — see which industries Anthropic prioritizes and how each new domain extends the pattern.
- **Stay deploy-ready** — keep curated notes on data-connector requirements, guardrails, and Managed-Agent deployment shape per vertical, separate from the upstream code.

## Adding a new domain

1. Create a branch: `claude/add-<domain>-domain`.
2. Clone the upstream repo locally (outside this tree) and read it.
3. Add `domains/<domain>/` with the standard shape above.
4. Add a row to the **Tracked domains** table in this README.
5. Open a PR into `main`.

## Sources

- Finance launch announcement: <https://www.anthropic.com/news/finance-agents>
- Anthropic on GitHub: <https://github.com/anthropics>
