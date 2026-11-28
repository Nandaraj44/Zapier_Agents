# Premium Customer Retention Advisor

**Trigger:** Google Sheets New Spreadsheet Row (Team Drive). **Actions:** Gmail Send Email → Google Sheets Create Spreadsheet Row → Google Sheets Get Many Spreadsheet Rows (Advanced).

The prompt evaluates renewal dates 30–90 days away, counts spending/engagement/service signals, selects an eligible offer, logs a recommendation, and emails the assigned relationship manager. Its rules explicitly prohibit contacting customers directly. This project concerns financial-customer risk data; every included fixture is synthetic and must stay out of production decisions.

## Files

- `agent-definition.json`, `instructions.md` — redacted archive summary and captured prompt.
- `sample-data/` — fictional RM, customer, spend, experience, and offer-policy tables.
- `sample-data/recommendation-output-schema.csv` — log row fields.
- `tests/test-cases.csv` — renewal window, risk threshold, offer eligibility, and privacy cases.

## Rebuild notes

The export's sheet IDs, row values, recipient configuration, and Google/Gmail auth references were removed. Reconnect only approved test spreadsheets and a test mailbox. Verify the RM recipient is selected from the RM mapping and that no email action can reach customers. Replace the fictional offer rules with an approved policy before any operational use.
