# Murmur

Murmur is a voice dictation and meeting notes app for the Mac. Everything runs on your own machine. You hold a key, talk, let go, and clean text appears in whatever app you are typing in. The speech recognition and the text cleanup both run locally, so your audio and your words are not sent to a cloud AI.

This is a personal project. The code is public, but Murmur is not released as a download and I do not take outside contributions.

## What it can do

- **Push to talk.** Hold Right Option (the default key), speak, then release. Murmur turns your speech into text with Whisper, takes out the "um"s and stutters, fixes the punctuation, and pastes the result into the app you are in.
- **Different style for each app.** Email, messages and code each get their own style. In an editor or terminal, saying "camel case user id" gives you `userId`, and "dash dash help" gives you `--help`.
- **Dictionary, snippets and memory.** Teach it names and special words. Save short phrases that expand into longer text. Keep small facts it can use when it cleans up your text.
- **Rewrite and Instruct mode.** Select some text and rewrite it with a saved instruction, or hold a key and describe what you want written. Murmur only writes a draft. It never sends anything for you.
- **Meeting notes.** The Notetaker records your mic and the sound from your Mac, writes the transcript on your machine, and makes a summary, a task list and notes you can search. You can also ask questions across your old meetings.
- **Scratchpad, history and insights.** A window for free writing, a searchable list of everything you dictated, and daily counts of words and time saved.
- **Connectors (optional).** Google Calendar, Outlook calendar, Gmail, Slack, Notion, Linear, GitHub, Zoom and Fireflies can add context to your meetings. They are off until you set them up with your own OAuth app.
- **Local MCP server (optional).** It is off by default. If you turn it on, AI apps on the same Mac can read your meeting notes.
- **Privacy controls.** Choose how long things are kept, export or delete by category, or switch on strict local mode, which blocks all network use.

## Where it stands

Early stage. All of the features above are built and covered by about 2,800 automated tests. But so far almost nobody except me has tried them in the real app, so expect rough edges. The connectors have never been signed in to a real account yet.

## Run it

What you need:

- A Mac with Apple silicon, on macOS 13 or newer
- Node.js 22 or newer (with npm)
- Xcode or the Swift toolchain, to build the helper
- About 4 GB of free disk space for the speech and cleanup models

Then:

```bash
git clone https://github.com/tirthfx/murmur.git
cd murmur
npm install
npm run build:helper     # builds the Swift helper (hotkeys, audio, speech)
npm run model:download   # downloads the models and checks each one with SHA-256
npm run dev              # starts Murmur
```

The first `npm run dev` also downloads Electron, so it takes a bit longer. On first launch a setup window asks for three permissions: Microphone, Accessibility and Input Monitoring. After that you can try a dictation in a test box. If you skip the model download in the terminal, you can start it from this setup window instead.

To make a normal app instead, run `npm run build:helper`, then `npm run package`. The app ends up in `apps/desktop/out/`.

## Checks

```bash
npm run lint && npm run format:check && npm run typecheck && npm test
```

These work on any computer. The tests for the Swift helper only run on a Mac: `npm run test:helper`.

## How it is put together

| Folder | What is in it |
| --- | --- |
| `apps/desktop` | The Electron app (Electron Forge, Vite, TypeScript, React) |
| `native/helper-mac` | The Swift helper: hotkeys, reading text context, pasting, recording audio, speech |
| `packages/shared` | Types and the message format shared by the app and the helper |
| `docs/` | One short doc for each feature |
| `scripts/` | Model download, smoke test and speed tests for the local models |

The Electron app starts the Swift helper as a child process and they talk to each other with one JSON message per line. Your data is stored in a local SQLite database on your Mac.

## Project rules

[CLAUDE.md](CLAUDE.md) has the project rules, the architecture, how I work and what "done" means.
