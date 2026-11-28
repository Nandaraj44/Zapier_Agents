# E-commerce Review Responder

**Trigger:** On Demand. **Actions:** Google Sheets Get Many Spreadsheet Rows → Google Sheets Update Spreadsheet Row(s).

The agent reads rows where the `Mail Draft` cell is empty, classifies the review, and writes a grounded response draft for negative reviews. Positive or neutral reviews receive the exact phrase `No response required`. The export does not include a customer-facing send action.

## Files

- `agent-definition.json`, `instructions.md` — redacted export summary and prompt.
- `sample-data/reviews.csv` — fictional review rows and current draft state.
- `tests/test-cases.csv` — expected classification and no-hallucination checks.

## Rebuild notes

Reconnect only a test sheet. Preserve the row filter so previously processed drafts are not overwritten. Test empty reviews and existing draft cells. Keep any actual customer reviews out of this repository.
