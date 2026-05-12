# 7. GL Reconciler

**Slug:** `gl-reconciler` · **Function area:** Fund admin & finance ops

## Official description

> Reconciles general ledger to subledger across asset classes for a trade date — finds breaks, traces root cause, and routes the exception report for sign-off. Use for daily or month-end recon runs; not for journal-entry posting (use month-end-closer for that).

Persona: *a fund-accounting controller who owns the daily GL ↔ subledger reconciliation.*

## Inputs → Artifacts produced

Input: trade date + list of asset classes.

1. **Break list** — every GL/subledger variance over threshold, with account, balances, variance, suspected cause.
2. **Root-cause trace** — transaction-level evidence and classification per break (timing, system drift, reclass, unknown).
3. **Exception report** — formatted for controller sign-off with recommended resolution per break.

## Workflow

1. **Pull balances** — GL and subledger MCPs for trade date + asset classes.
2. **Compare and isolate breaks** — dispatch a reader per asset class to identify variances over threshold.
3. **Trace root cause** — pull underlying transactions per break and classify the cause.
4. **Independent re-verify** — a critic re-checks each reported break against the trusted sources.
5. **Draft the exception report** — hand verified break set to the resolver to format for sign-off.

## Guardrails

- **Custodian and counterparty statements are untrusted.** Reader workers that open them have no MCP access and no write tools.
- **The orchestrator never writes.** Only the resolver subagent holds `Write`, and it never sees raw outsider content.
- **No ledger posting.** This agent produces a report; ledger adjustments require human approval outside the agent.

## Skills bundled

`gl-recon` · `break-trace` · `audit-xls` · `xlsx-author`

## Tools allowlist

`Read, Grep, Glob, mcp__internal-gl__*, mcp__subledger__*`

## Notable architecture

Has an explicit **critic** sub-agent that re-verifies every break against trusted sources before it reaches the exception report — a defense against hallucinated variances.
