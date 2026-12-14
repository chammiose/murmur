# Murmur

Murmur is a voice dictation and meeting-notes app for the Mac that runs entirely on your machine. Hold a key, speak, let go, and clean text lands in whatever app you are typing in. Speech recognition and text cleanup run locally, so no audio or transcript is sent to a cloud AI.

It is a personal project: the source is public, but Murmur is not published as a downloadable app and does not take outside contributions.

<!-- Screenshot: add a picture of the Hub or the Bar here, for example ![The Murmur Hub](docs/images/hub.png) -->

## What it does

- **Push-to-talk dictation.** Hold Right Option (by default), speak, release. Murmur transcribes on-device with Whisper large-v3 turbo, removes fillers and stutters, fixes punctuation with a small local language model, and pastes the result into the focused app.
- **Styles per app.** Dictation adapts to the app in front: email, work and personal messages, or code. In editors and terminals, spoken syntax such as "camel case user id" or "dash dash help" becomes `userId` and `--help`.
- **Dictionary, snippets and memory.** Teach it names and terms, save phrases that expand into longer text, and store short facts the cleanup model can use.
- **Rewrites and Instruct Mode.** Reshape selected text with saved instructions, or hold a key and describe what you want written to get a draft. Murmur only drafts; it never sends anything for you.
- **Meeting notes.** The Notetaker records your microphone and the Mac's audio, transcribes the meeting locally, and builds a summary, tasks and searchable notes. You can ask questions across past meetings.
- **Scratchpad, history and insights.** A notes window for free writing, a searchable history of dictations, and daily counts of words and time saved.
- **Optional connectors.** Google Calendar, Outlook calendar, Gmail, Slack, Notion, Linear, GitHub, Zoom and Fireflies can feed meeting context. They need your own OAuth app and are off until you set them up.
- **Local MCP server.** Off by default. When turned on, AI apps on the same Mac can read your meeting notes.
- **Privacy controls.** Retention settings, export and delete by category, and a strict local mode that blocks all network use.

## Status

Pre-alpha. The features above are built and covered by about 2,800 automated tests, but much of it has not been tried by anyone other than the owner. Expect rough edges.

## Run it

### Requirements

- A Mac with Apple silicon, running macOS 13 or later
- Node.js 22.18 or later, with npm
- Xcode or the Swift toolchain, to build the native helper
- About 4 GB of free disk space for the speech and cleanup models

### Steps

```bash
git clone https://github.com/tirthfx/murmur.git
cd murmur
npm install
npm run build:helper     # build the Swift helper (hotkeys, audio, speech)
npm run model:download   # download the speech and cleanup models (checked by SHA-256)
npm run dev              # start Murmur
```

The first `npm run dev` also downloads the Electron binary. On first launch, the setup window asks for Microphone, Accessibility and Input Monitoring permissions, then lets you try a dictation in a test box. You can skip the model download in the terminal and start it from that setup window instead.

To build a standalone app instead, run `npm run build:helper` and then `npm run package`. The app is written to `apps/desktop/out/`.

### Checks

```bash
npm run lint && npm run format:check && npm run typecheck && npm test
```

These run on any platform. The Swift helper's own tests need a Mac: `npm run test:helper`.

## How it is built

| Path                | Purpose                                                                 |
| ------------------- | ----------------------------------------------------------------------- |
| `apps/desktop`      | Electron app (Electron Forge, Vite, TypeScript, React)                  |
| `native/helper-mac` | Swift helper for hotkeys, text context, paste, audio capture and speech |
| `packages/shared`   | Shared types and the protocol between the app and the helper            |
| `docs/`             | Technical documentation, one file per feature                           |
| `scripts/`          | Model download, smoke test and benchmarks for the local models          |

The Electron app starts the Swift helper as a child process and talks to it with newline-delimited JSON. Data is kept in a local SQLite database.

## Project rules

[CLAUDE.md](CLAUDE.md) holds the project rules, architecture, workflow and definition of done.
