# Data and privacy

[SideCue](README.md) lets you choose speech recognition, audio retention and AI actions separately. Review those choices with everyone involved before recording or sharing a conversation.

| Feature | Data flow |
| --- | --- |
| Browser demo | Synthetic conversations and settings use browser storage. Answers are simulated. |
| Local speech recognition | The desktop app runs a local backend with a separately installed model. Model downloads may require a network connection. |
| Deepgram streaming | Enabled audio channels and configured recognition hints go to Deepgram. This can incur charges even when local audio retention is off. |
| AI actions | The desktop client invokes Codex CLI with the action prompt, selected text and configured context. Follow-ups can include chat history and attachments. |
| Meeting archive | Transcript and chat history use local SQLite storage. Keeping meeting audio requires a separate choice at the start of each session. |

## Before you start

1. Confirm that everyone agrees to the proposed recording and processing.
2. Check the input devices, provider and dictionary selection. System audio can include sounds from other apps.
3. Review the prompt and context settings before sending a selection. Local transcription does not make a subsequent AI request local.
4. For a synthetic walkthrough, use the browser demo. The desktop fixture can still invoke a real AI agent.

## Keeping data out of bug reports

Use a synthetic example and include your operating system, app revision and reproduction steps. Remove personal file paths, screenshots of conversations, credentials and account details. Keep recordings, local databases, model files and provider logs out of issues and pull requests.
