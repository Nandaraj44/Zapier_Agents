# Validation and privacy report

## Source archive

The supplied Zapier account export contains seven agent records. All seven were marked disabled in the captured workflow export. The repository includes only a redacted instruction/configuration summary for those agents.

## Static checks performed

- Parsed the seven agent records from the archive JSON.
- Confirmed each record has a workflow name, trigger, instructions, and the listed actions.
- Confirmed each imported workflow's `enabled` flag is false.
- Rebuilt the trigger/action summaries from display names, descriptions, types, authentication-required flags, and input field names.
- Removed workflow/agent/account IDs, owner metadata, auth references, and configured action values from the shareable summaries.
- Replaced identified email strings and user profile/location/employer details in copied instructions with placeholders.
- Added synthetic test data and checked that expected CSV headers and rows are present.

## Archive entries not copied

The account ZIP also contained chatbots, chatbot messages/sessions, MCP server/execution/usage data, task-history download URLs, and Zap exports. These are outside the requested agent package and are not included. Chat/message history and MCP execution contents can contain sensitive payloads.

## Personal knowledge source omitted

The export lists one uploaded PDF knowledge source whose filename identifies the account owner and whose content is a resume. The PDF and signed download URL were not copied. `email-summary-agent/sample-data/resume.example.md` is a fictional placeholder. Attach the real resume privately inside Zapier if that agent needs it.

## Limitations

- The account export documents instructions and basic agent/action metadata. These summaries are not an executable or one-click import format.
- App action values, live spreadsheet/file/page IDs, authentication records, and credentials were removed. Recreate/reconnect these in Zapier using the project guides.
- The archive included a knowledge-source metadata record for the resume only. Other agent data sources appear to be connected apps such as Google Sheets, Gmail, Facebook Pages, LinkedIn, Google Drive, and Webhooks; their live contents are not part of this repo.
- No agent was run, edited, published, or re-enabled during this work.

## Additional implementation findings

- **VideoAsk Contact Creator:** Its instructions promise generation and VideoAsk publication, but only Google Drive Upload File appears in the exported actions. The workflow is incomplete relative to its prompt.
- **Facebook and LinkedIn:** Their actions create external posts. Neither export shows an approval gate before those actions.
- **Premium Customer Retention Advisor:** It triggers on a new Sheet row but instructs the agent to read all customer data and identify all renewals in the window. This may duplicate prior recommendations on subsequent triggers; add a processed-customer/run key or limit processing to the triggering record.
- **E-commerce Operations Agent:** A webhook POST may activate downstream systems. Validate the receiver, authentication, and duplicate handling before enabling.
- **Email Summary Agent:** Its prompt refers to a resume knowledge source, but the only uploaded file in the archive is the user's resume. That PDF and its expiring download URL were excluded; a fictional placeholder is supplied.
