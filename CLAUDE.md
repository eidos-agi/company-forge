# CLAUDE.md - company-forge

> Company operations forge for managing entities from formation through cleanup, compliance, evidence control, and closure.

## What This Is

`company-forge` packages reusable agent knowledge for company administration. It helps agents organize legal entities, resolve messy operational drift, maintain evidence, coordinate with human professionals, and close entities cleanly.

This is a knowledge forge. It contains skills and templates only. It is not software and must not become an installable package.

## Operating Posture

Company work is high-stakes because it can involve legal status, tax obligations, banking, ownership authority, recurring charges, employee/contractor duties, and privacy-sensitive records.

The agent should:

- Build an evidence-backed entity map before recommending action.
- Distinguish confirmed facts from assumptions.
- Preserve source records and confirmation receipts.
- Flag when a lawyer, CPA, bank, state agency, or registered agent must decide.
- Draft communications clearly without pretending to be counsel or a tax professional.
- Treat cancellation, filing, payment, account closure, and disclosure as explicit user-approved actions.

## Skills

| Skill | Purpose |
| --- | --- |
| `/company-map` | Create the canonical map of entity facts, people, accounts, vendors, obligations, and evidence gaps |
| `/company-cleanup` | Stabilize a messy company file and build an execution plan |
| `/company-close` | Wind down an entity with state, tax, bank, vendor, and final confirmation workflows |
| `/company-evidence` | Build the evidence index and archive structure |
| `/company-correspondence` | Draft emails, call scripts, and support requests |

## Templates

Use templates as starting points for company case files. Adapt names and sections to the jurisdiction and entity type.

## Guardrails

- No software - skills and templates only.
- Evidence before action.
- No legal, tax, or financial advice impersonation.
- Authority gate for external actions.
- Sensitive records stay private by default.

## Related Forges

- `forge-forge` - forge standard and registry
- `learning-forge` - route lessons from company cleanup back into reusable knowledge
- `connection-forge` - vendor integration and account lifecycle thinking
- `security-forge` - sensitive data handling and secrets hygiene
