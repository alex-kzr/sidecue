# SideCue

SideCue is a desktop assistant for live conversations on Windows and macOS. It transcribes microphone and system audio into separate streams. Select a passage to ask a question, compare two ideas or get an explanation while the conversation continues.

**[Try the demo](#try-the-demo) · [Build the desktop app](https://github.com/alex-kzr/sidecue-desktop#native-app) · [Data and privacy](PRIVACY.md)**

## How it works

Imagine someone mentions two database engines in a meeting. Select the sentence and choose the comparison action. SideCue saves the text as you saw it, even if speech recognition revises the transcript a moment later. The response opens in a separate chat where you can ask follow-up questions.

- **Live transcript.** Choose a microphone, system audio or both. Use Deepgram streaming or configure a local GigaAM or Parakeet model.
- **Terminology.** Enable relevant dictionaries during a session. You can review suggestions and manage your own terms.
- **Conversation history.** Return to a meeting, correct a transcript and inspect earlier text. Saving meeting audio is a separate choice for each session.
- **Custom actions.** Choose the prompt and how much surrounding context to send with the selection.

The current interface is in Russian. The documentation is in English.

## Repositories

| Repository | What you will find |
| --- | --- |
| [sidecue-desktop](https://github.com/alex-kzr/sidecue-desktop) | Tauri and React client, native audio capture, speech recognition and Codex CLI integration |
| [sidecue-core](https://github.com/alex-kzr/sidecue-core) | Rust library for transcript revisions, selections, chat, dictionaries and SQLite storage |
| [sidecue-dictionaries](https://github.com/alex-kzr/sidecue-dictionaries) | Terminology packs, versioned snapshots and corpus maintenance scripts |

## Try the demo

Use Git and Node.js 22.12+ or 24+. Run these commands in an empty directory. Keep the three folder names as shown so the build can resolve its local dependencies.

```sh
git clone https://github.com/alex-kzr/sidecue-dictionaries.git dictionaries
git clone https://github.com/alex-kzr/sidecue-core.git core
git clone https://github.com/alex-kzr/sidecue-desktop.git desktop
cd desktop
npm ci
npm run dev
```

Open [localhost on port 1420](http://127.0.0.1:1420). The browser demo uses synthetic transcripts and simulated answers. You can select text and try a follow-up question without credentials, audio capture or a running model.

For real conversations, follow the [native setup guide](https://github.com/alex-kzr/sidecue-desktop#native-app). Review [what leaves your device](PRIVACY.md) before starting capture.
