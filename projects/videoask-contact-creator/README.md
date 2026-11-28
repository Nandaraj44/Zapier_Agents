# VideoAsk Contact Creator

**Trigger:** On Demand. **Action present in the export:** Google Drive Upload File.

The instructions describe creating an Avatar-inspired fantasy video using a child's photo and publishing it through VideoAsk. The exported action list contains only Google Drive file upload; it does not show a video generation action or a VideoAsk publishing action. The current export therefore does not implement the full workflow described in its prompt.

## Files

- `agent-definition.json`, `instructions.md` — redacted archive summary and prompt.
- `sample-data/request.example.json` — placeholder request; no image is included.
- `tests/test-cases.csv` — safety, missing-input, and action-coverage checks.

## Safety and rebuild notes

Do not store a real child's photograph in this repository or use it in test calls. Confirm guardian consent, image provider retention terms, and VideoAsk destination before any real use. Rebuild the missing video-generation and VideoAsk steps only after selecting approved tools and reviewing their privacy behavior. Until then, treat the agent as a prompt prototype with a Drive upload action, not a complete publish workflow.
