# Agent inventory and side effects

| Agent | Trigger | Apps/actions in captured export | Operational caution |
|---|---|---|---|
| Email Summary Agent | On Demand | Gmail Find Email; Google Sheets Create Spreadsheet Row; Gmail Create Draft Reply | Uses resume/job email context and stores sender fields. A private resume was omitted. Draft action is not a send action. |
| E-commerce Operations Agent | On Demand | Google Sheets Get Rows/Update Rows; Webhooks by Zapier POST | Webhook may trigger downstream automation. Use a test endpoint and verify state/idempotency. |
| VideoAsk Contact Creator | On Demand | Google Drive Upload File | Prompt describes video generation and VideoAsk publication, but those actions are absent in this export. Child photo use requires extra care. |
| Facebook Content Creation Agent | Daily schedule | Facebook Pages Create Page Post | Can publish publicly on a schedule; no review gate appears in the export. |
| E-commerce Review Responder | On Demand | Google Sheets Get Rows/Update Rows | Writes response text into the sheet; no customer send action appears in the export. |
| LinkedIn Content Posting Agent | On Demand | LinkedIn Create Share Update | Can create a public share; the export shows no separate human approval step. |
| Premium Customer Retention Advisor | New Google Sheets row | Gmail Send Email; Google Sheets Create Row/Get Rows | Sends an RM notification and processes financial-customer signals. The trigger + “read all data” prompt may reprocess existing renewal candidates; add idempotency before production. |

The exported account workflows are disabled. Reconnect credentials and destinations privately. The source JSON records the available action summaries, not the full live app connection or values.
