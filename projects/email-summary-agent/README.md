# Email Summary Agent

**Trigger:** On Demand. **Actions:** Gmail Find Email → Google Sheets Create Spreadsheet Row → Gmail Create Draft Reply.

The prompt asks the agent to inspect job-related email, compare a job description against a resume knowledge source, write an overview and ATS terms to a sheet, and create a reply draft when the stated score threshold is exceeded. The last step creates a draft; it does not send the email.

## Files

- `agent-definition.json` and `instructions.md` — redacted archive summary and instruction text.
- `knowledge-base/resume.example.md` — fictional placeholder only; the actual resume PDF reference in the export was omitted.
- `sample-data/incoming-emails.csv` — synthetic job and non-job email samples.
- `sample-data/sheet-output-schema.csv` — example output fields.
- `tests/test-cases.csv` — expected behaviors to check after rebuild.

## Rebuild notes

Attach a private, current resume in Zapier rather than committing it here. Reconnect Gmail and the target Google Sheet. Confirm whether writing email sender and mobile fields is necessary; minimize personal data. The 88% threshold is the prompt's rule, not a validated employment assessment.
