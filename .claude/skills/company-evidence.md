# company-evidence - Build the Evidence Index

Create and maintain a document archive for company work.

## Trigger

Use when the user needs to gather, organize, index, preserve, export, or review company evidence.

## Folder Standard

Use this structure unless the repo already has a better one:

```text
evidence/
├── 01_state_records/
├── 02_registered_agent/
├── 03_bank/
├── 04_tax/
├── 05_vendors/
├── 06_correspondence/
└── 07_final_confirmations/
```

## Evidence Index Columns

Use:

- date
- source
- item
- location
- status
- notes
- sensitivity
- follow-up

## Evidence Quality Labels

- `Primary` - direct source record, official notice, bank statement, filed return, written confirmation.
- `Secondary` - email summary, forwarded notice, accountant note, support chat transcript.
- `Derived` - agent summary, checklist, working note.
- `Missing` - needed but not yet found.

## Workflow

1. Inventory existing files and emails.
2. Name documents consistently.
3. Record each item in the index.
4. Mark missing evidence.
5. Link evidence to tasks.
6. Preserve final confirmations separately.

## Naming Convention

Prefer:

```text
YYYY-MM-DD_source_entity_short-description.ext
```

Example:

```text
2026-03-11_gmail_howjadoo_sosid-cancellation-instructions.pdf
```

## Guardrails

- Do not expose sensitive records in public repos.
- Do not paste full tax IDs, bank numbers, or personal identifiers into normal summaries.
- Preserve originals; summaries do not replace source evidence.
