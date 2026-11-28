# Rebuild and reconnect guide

These folders are a versioned reference for reconstructing the Zapier Agents. Zapier's account export is archival data, not an agent import package.

## Rebuild checklist

1. Create a disabled/draft agent in Zapier and paste the matching project's `instructions.md` after reviewing its redaction placeholders.
2. Recreate the trigger shown in `agent-definition.json` and the project README.
3. Add the listed actions in order. Map fields using the action field names recorded in `agent-definition.json`; confirm the selected app account and target resources in the Zapier UI.
4. Reattach approved knowledge sources privately. Do not commit credentials, customer data, resumes, email content, or reference photos.
5. Test with the synthetic CSV/Markdown fixtures and verify outputs without enabling public posting, email sending, or webhooks.
6. Review all recipients, sheet/page IDs, webhook destinations, schedules, privacy controls, and permissions.
7. Publish/enable only after an owner approves the destination and side effects.

## Important side effects

- Facebook Content Creation Agent: daily trigger and Page post action; can publish publicly.
- LinkedIn Content Posting Agent: creates a share update; can publish content to a professional audience.
- Premium Customer Retention Advisor: writes recommendations and sends an email to an RM; do not contact customers directly and do not use real credit-card/customer data in test fixtures.
- E-commerce Operations Agent: POSTs a decision to a webhook; validate the receiving endpoint before enabling it.
- Email Summary Agent: creates a Gmail draft, not a send action.
- E-commerce Review Responder: writes review response text back to a sheet.
- VideoAsk Contact Creator: designed around child imagery. Do not use or store a real child's photo in this repository; verify guardian consent and the receiving service before any real use.
