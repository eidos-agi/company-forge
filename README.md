# company-forge

Reusable agent knowledge for managing companies as living systems: formation, compliance, evidence, banking, taxes, vendors, governance, and clean shutdown.

## What It Is

`company-forge` helps agents turn messy entity work into controlled operating files. It is built for real-world company maintenance where the state record, bank account, tax posture, registered agent, vendors, documents, and human authority are often scattered.

This forge does not provide legal, tax, or financial advice. It gives agents a disciplined workflow for organizing facts, surfacing risks, drafting communications, preserving evidence, and knowing when to escalate to a lawyer, CPA, bank, registered agent, or state agency.

## Skills

| Skill | What |
| --- | --- |
| `/company-map` | Build an entity map: ownership, state records, tax accounts, bank accounts, vendors, obligations, and evidence gaps |
| `/company-cleanup` | Run a structured cleanup for stale, messy, or neglected entities |
| `/company-close` | Wind down or close an entity with evidence-backed state, tax, bank, vendor, and confirmation checklists |
| `/company-evidence` | Create and maintain a company evidence index and folder structure |
| `/company-correspondence` | Draft precise emails, call scripts, and support requests for banks, RAs, vendors, state agencies, and tax professionals |

## Templates

- `company-file-README.md`
- `closure-plan.md`
- `task-tracker.md`
- `evidence-index.md`
- `open-questions.md`
- `registered-agent-cancellation.md`
- `bank-closure-call-notes.md`
- `ein-deactivation-letter.md`
- `vendor-cancellation.md`

## Usage

Clone this repo and copy or symlink the skills into the project where company operations are being handled:

```bash
git clone https://github.com/eidos-agi/company-forge.git
cp company-forge/.claude/skills/company-*.md .claude/skills/
```

Then invoke the relevant skill in the company file:

```text
/company-cleanup Howjadoo LLC
/company-close Howjadoo LLC
/company-evidence
```

## Guardrails

- No software. Skills and templates only.
- Evidence before action.
- No legal, tax, or financial advice impersonation.
- Confirm authority before sending, filing, closing, paying, or canceling.
- Treat company records as sensitive by default.

## License

MIT - Eidos AGI
