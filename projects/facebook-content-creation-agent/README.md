# Facebook Content Creation Agent

**Trigger:** Schedule by Zapier, every day. **Action:** Facebook Pages Create Page Post.

The prompt requests daily English-language, family-friendly humor and cultural observations for a Tamil-interested/general audience. It also permits light satire. The configured action creates a Page post, so the workflow can publish to a public audience when enabled.

## Files

- `agent-definition.json`, `instructions.md` — redacted configuration summary and prompt.
- `sample-data/weekly-posts.csv` — seven fictional, review-only sample posts.
- `tests/test-cases.csv` — content-safety and publishing checks.

## Rebuild notes

Reconnect the intended Facebook Page privately. Keep the workflow disabled while reviewing copy and audience settings. The sample posts are drafts and must not be sent through the live action during testing. Avoid sensitive political claims, personal data, or unverified claims about real people.
