# E-commerce Operations Agent

**Trigger:** On Demand. **Actions:** Google Sheets Get Many Spreadsheet Rows → Google Sheets Update Spreadsheet Row(s) → Webhooks by Zapier POST.

This agent reads checkout events after a stored timestamp, applies the severity rules in its instructions, logs an `ALERT` or `LOG`, updates state, and posts the decision to a webhook. It does not make product fixes, but the webhook can trigger downstream systems.

## Files

- `agent-definition.json`, `instructions.md` — redacted archive summary and captured prompt.
- `sample-data/state.csv` — synthetic last-processed timestamp.
- `sample-data/baselines.csv` and `sample-data/cart-events.csv` — fictional checkout telemetry.
- `sample-data/agent-output-schema.csv` — expected command fields.
- `tests/test-cases.csv` — cases for high/low rules, duplicates, and no-new-event behavior.

## Rebuild and safety

Reconnect only test sheets and a test webhook endpoint. The export's webhook URL and authorization settings were removed. Keep the endpoint in Zapier credentials/fields, never in this repo. Test duplicate filtering and the no-new-event path before enabling. Do not point the webhook at a live execution system until its receiver and authorization are reviewed.
