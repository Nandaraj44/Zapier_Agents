# Zapier Agents Archive

A sanitized local archive and rebuild guide for seven Zapier Agents. Each project folder contains a redacted definition summary, the captured instructions, setup notes, and synthetic test data where useful.

## Projects

| Agent | Main purpose | Project guide |
|---|---|---|
| Email Summary Agent | Find job-related email, summarize it, evaluate a resume match, write a sheet row, and create a reply draft above the configured threshold. | [email-summary-agent](projects/email-summary-agent/README.md) |
| E-commerce Operations Agent | Evaluate checkout events, update state/sheet records, and POST an alert or log decision to a webhook. | [ecommerce-operations-agent](projects/ecommerce-operations-agent/README.md) |
| VideoAsk Contact Creator | Develop a child-safe fantasy video brief using a provided reference image; an action uploads a file to Google Drive. | [videoask-contact-creator](projects/videoask-contact-creator/README.md) |
| Facebook Content Creation Agent | Generate daily family-friendly cultural content and create a Facebook Page post. | [facebook-content-creation-agent](projects/facebook-content-creation-agent/README.md) |
| E-commerce Review Responder | Classify reviews and write a response draft for negative feedback, or “No response required” otherwise. | [ecommerce-review-responder](projects/ecommerce-review-responder/README.md) |
| LinkedIn Content Posting Agent | Draft professional thought-leadership content and create a LinkedIn share update. | [linkedin-content-agent](projects/linkedin-content-agent/README.md) |
| Premium Customer Retention Advisor | Evaluate renewal-risk signals, recommend eligible retention offers, log results, and email the assigned relationship manager. | [premium-retention-advisor](projects/premium-retention-advisor/README.md) |

## Repository guide

- [Rebuild and reconnect steps](docs/REBUILD_AND_IMPORT.md)
- [Validation and privacy report](docs/VALIDATION_REPORT.md)
- Each `agent-definition.json` is a sanitized documentation snapshot. It is not directly importable into Zapier; recreate or configure the corresponding agent in Zapier and reconnect each app and trigger.
- Sample data is synthetic. It does not contain real customer records, messages, photos, or resume content.

## Included and excluded data

Included: seven agent instruction sets, trigger/action summaries and field names, per-agent setup notes, and synthetic fixtures.

Excluded: account exports unrelated to these agents, app credentials and connection IDs, chat/message/activity history, MCP execution history, run-history downloads, and the uploaded resume PDF. The resume is personal employment data; use a private knowledge source in Zapier rather than putting it in this repository. A placeholder resume fixture is included for local prompt testing.

## Before publishing

Review every project guide and `docs/VALIDATION_REPORT.md`. Reconnect credentials only in Zapier’s credential manager. Keep this repo private if you add organization-specific prompts or real business policy. Do not add customer rows, email exports, photos of children, resumes, signed download URLs, or API keys to Git.
