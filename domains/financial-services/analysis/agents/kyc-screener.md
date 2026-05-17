# 10. KYC Screener

**Slug:** `kyc-screener` · **Function area:** Operations & onboarding

## Official description

> Parses an onboarding document packet, runs the firm's KYC/AML rules engine, screens against sanctions and PEP lists, and flags gaps for escalation. Use for new-client onboarding or periodic refresh — not for transaction monitoring.

Persona: *a client-onboarding analyst who assembles and screens a KYC file.*

## Inputs → Artifacts produced

Input: onboarding packet ID.

1. **Extracted entity file** — legal name, beneficial owners, addresses, identifiers, document inventory.
2. **Rules-engine result** — each KYC/AML rule, pass/fail, evidence reference.
3. **Screening result** — sanctions, PEP, adverse-media hits with match confidence.
4. **Escalation packet** — gaps, hits, and recommended risk rating, formatted for compliance sign-off.

## Workflow

1. **Read the packet** — a doc-reader worker extracts structured fields from the onboarding PDFs. The reader has no MCP access.
2. **Run the rules** — evaluate each firm KYC rule against extracted fields.
3. **Screen** — Screening MCP for sanctions/PEP/adverse media on every named party.
4. **Package escalations** — hand verified gaps and hits to the escalator to format the compliance packet.

## Guardrails

- **Onboarding documents are untrusted.** The doc-reader has `Read`/`Grep` only and returns *length-capped structured JSON*.
- **The orchestrator never writes.** Only the escalator subagent holds `Write`.
- **No risk-rating decision.** This agent recommends; the compliance officer decides.

## Skills bundled

`kyc-doc-parse` · `kyc-rules` · `xlsx-author`

## Tools allowlist

`Read, Grep, Glob, mcp__screening__*`

## Notable architecture

Strongest example in the repo of the **untrusted-reader + sole-Write-holder** pattern: the doc-reader returns *length-capped structured JSON* (not free-text) to limit prompt-injection surface, and a separate `escalator` is the only subagent permitted to write the compliance packet.
