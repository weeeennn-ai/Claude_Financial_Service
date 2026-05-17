# 5. Model Builder

**Slug:** `model-builder` · **Function area:** Research & modeling

## Official description

> Builds DCF, LBO, three-statement, and trading-comps models live in Excel from a ticker and assumption set. Use when you need a clean model from scratch — not for updating an existing coverage model (use earnings-reviewer for that).

Persona: *a financial modeling specialist who builds institutional-quality valuation models from scratch.*

## Inputs → Artifacts produced

Input: ticker + model type + assumption set.

Fully linked Excel workbook:

1. **DCF** — projection period, terminal value, WACC build, sensitivity tables.
2. **LBO** — sources & uses, debt schedule, returns waterfall, IRR/MOIC sensitivities.
3. **Three-statement** — integrated IS/BS/CF with working-capital and debt schedules.
4. **Comps** — trading multiples with summary statistics.

## Workflow

1. **Pull inputs** — CapIQ/Daloopa MCP for historicals, consensus, filings.
2. **Build the model** — invoke matching skill (`dcf-model`, `lbo-model`, `3-statement-model`, `comps-analysis`). Blue/black/green coding; no hardcodes in calc cells.
3. **Audit** — invoke `audit-xls` (balance checks, intentional circulars only, every output traces to an input).
4. **Sensitize** — build standard sensitivity tables for the model type.
5. **Surface for review** — stop after build; user reviews before downstream use.

## Guardrails

- **Every output is a formula.** No typed numbers in calculation cells.
- **Cite every input.** Hardcoded assumptions labeled with source or marked `[ASSUMPTION]`.
- **Stop and surface** after build and again after audit. User approves before sensitivities.

## Skills bundled

`dcf-model` · `lbo-model` · `3-statement-model` · `comps-analysis` · `audit-xls` · `xlsx-author`

## Tools allowlist

`Read, Write, Edit, mcp__capiq__*, mcp__daloopa__*`
