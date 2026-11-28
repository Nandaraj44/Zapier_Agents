# LinkedIn Content Posting Agent

**Trigger:** On Demand. **Action:** LinkedIn Create Share Update.

The instructions ask for professional, first-person thought-leadership drafts about product/project delivery, collaboration, career growth, and software development. The configured action creates a LinkedIn share update; depending on the Zapier action behavior, running the agent may publish externally. The source prompt asks for review/publishing, but the export itself does not show a separate approval gate.

## Files

- `agent-definition.json`, `instructions.md` — redacted export summary and instructions; personal profile details are replaced with placeholders.
- `sample-data/post-briefs.csv` — fictional content briefs and draft-only examples.
- `tests/test-cases.csv` — factuality and public-posting checks.

## Rebuild notes

Keep the LinkedIn action disconnected or use a draft/test destination until a human approves exact copy and audience. Reconnect account credentials privately. Do not include actual work history, employer details, confidential projects, or invented achievements in samples.
