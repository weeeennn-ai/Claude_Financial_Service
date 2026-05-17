# 6. Valuation Reviewer

**Slug:** `valuation-reviewer` · **Function area:** Fund admin & finance ops (private equity)

## Official description

> Ingests GP valuation packages for a fund, runs them through the valuation template, and stages LP reporting. Use for quarter-end portfolio valuation review — not for deal-time underwriting (use model-builder for that).

Persona: *a fund-accounting lead who reviews portfolio-company valuations and stages LP reporting.*

## Inputs → Artifacts produced

Input: fund + as-of date.

1. **Valuation summary** — each portfolio company's reported value, methodology, key inputs, reviewer flags.
2. **Waterfall** — fund-level NAV, carried interest, LP allocations.
3. **LP reporting pack** — staged for IR review before distribution.

## Workflow

1. **Ingest GP packages** — a package-reader worker extracts each portco's valuation inputs. GP packages are *untrusted*.
2. **Run the valuation template** — invoke `returns-analysis` and `portfolio-monitoring` to compare reported marks vs. policy.
3. **Run the waterfall** — compute NAV and allocations.
4. **Stage LP reporting** — hand to the publisher to format the LP pack.

## Guardrails

- **GP-provided packages are untrusted.** The package-reader has `Read`/`Grep` only and no MCP access.
- **No external distribution.** LP reports require IR and CCO sign-off outside this agent.

## Skills bundled

`returns-analysis` · `portfolio-monitoring` · `ic-memo` · `xlsx-author`

## Tools allowlist

`Read, Grep, Glob, mcp__portfolio__*`
