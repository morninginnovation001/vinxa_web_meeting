# Vinxa Web

Vinxa Web is a browser-based meeting recorder and notes studio. Capture microphone audio, a shared browser tab, or both; follow a live transcript; and generate meeting summaries, decisions, action items, and shareable read-only notes.

## Features

- **Flexible recording:** microphone, browser-tab audio, microphone plus tab, or a scripted demo that needs no microphone.
- **Live transcription:** Deepgram streaming, Whisper-compatible transcription (Groq, OpenAI, or a self-hosted endpoint), or browser speech recognition for microphone input.
- **Speaker-aware notes:** review and search timestamped transcript segments, rename speakers, flag highlights, and replay audio from transcript timestamps.
- **Meeting summaries:** generate an executive summary, topics, decisions, and action items with an LLM, or use the built-in extractive analyzer without an LLM key. Summaries can be regenerated in a supported language.
- **Meeting Q&A:** search one meeting or the full meeting history, with timestamped citations.
- **Sharing and export:** create read-only meeting links, play shared audio, and copy or download notes as Markdown. Share links can be disabled.
- **Action-item integrations:** dispatch selected tasks to Jira, Azure DevOps, or a generic JSON webhook; save endpoint presets and review delivery results.

The demo simulator produces a sample conversation and does not capture or save audio. Browser speech recognition is a keyless option for microphone transcription; it does not transcribe shared-tab audio. Actual transcription latency depends on the selected provider and network.

## Requirements

- Node.js **22.5 or newer** (the server uses the built-in `node:sqlite` module).
- npm.
- A desktop browser with microphone and screen/tab capture support for recording. Chrome or Edge is recommended, especially for shared-tab audio.

## Run locally

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Add provider credentials in the app's **Settings** or in a `.env.local` file in the project root. API credentials are optional: the demo simulator and extractive summaries work without them.

To create `.env.local`, add only the settings you need. For example:

```dotenv
DEEPGRAM_API_KEY=
OPENAI_API_KEY=
GEMINI_API_KEY=
```

Do not commit `.env.local` or real credentials.

## Provider configuration

Server-side values can be set in `.env.local`. The Settings dialog also accepts session-only keys, stored in the browser's `sessionStorage`.

| Variable | Purpose | Default / notes |
| --- | --- | --- |
| `DEEPGRAM_API_KEY` | Deepgram live transcription | Deepgram Nova-3 is the default model. |
| `DEEPGRAM_MODEL` | Deepgram model selection | `nova-3` |
| `OPENAI_API_KEY` | OpenAI transcription and LLM summaries/Q&A | Also used as an optional credential for a self-hosted Whisper endpoint. |
| `GROQ_API_KEY` | Groq Whisper transcription and Groq LLM | Whisper uses `whisper-large-v3-turbo`. |
| `GEMINI_API_KEY` | Gemini summaries and meeting Q&A | Model can be set with `GEMINI_MODEL`. |
| `GEMINI_MODEL` | Gemini model selection | `gemini-2.5-flash` |
| `ANTHROPIC_API_KEY` | Anthropic summaries and meeting Q&A | Model can be set with `ANTHROPIC_MODEL`. |
| `ANTHROPIC_MODEL` | Anthropic model selection | `claude-sonnet-4-20250514` |
| `WHISPER_SERVER_URL` | Self-hosted Whisper-compatible transcription endpoint | A base URL, `/v1`, or full `/audio/transcriptions` URL is accepted. |
| `WHISPER_MODEL` | Model name sent to the self-hosted Whisper endpoint | `whisper-1` |
| `LLM_BASE_URL` | OpenAI-compatible local LLM endpoint (for example, Ollama) | The endpoint should provide `/chat/completions`. |
| `LLM_MODEL` | Model used for OpenAI-compatible, Groq, or Ollama chat completions | Provider defaults are used when blank. |
| `LLM_API_KEY` | Optional authorization token for the `LLM_BASE_URL` endpoint | Ollama uses `ollama` if this is blank. |

With the **Auto** speech provider, the app prefers Deepgram, then Whisper when a Whisper endpoint or Groq/OpenAI key is available, and otherwise uses browser speech recognition. With the **Auto** LLM provider, it prefers OpenAI, Gemini, Anthropic, Groq, then an OpenAI-compatible endpoint, and falls back to the extractive analyzer.

Other server settings:

| Variable | Purpose | Default |
| --- | --- | --- |
| `PORT` | HTTP and WebSocket server port | `3000` |
| `HOSTNAME` | Interface/address for the server | `localhost` |
| `VINXA_DATA_DIR` | Directory for the SQLite database and audio recordings | `<project directory>/data` |

## Recording a meeting

1. Choose an audio source: **Microphone Only**, **Shared Browser Tab**, **Mic + Shared Tab**, or **Stage Demo Simulator**.
2. Optionally enter a title, select a language and transcription provider, and choose a microphone.
3. For tab capture in Chrome or Edge, select a browser tab in the sharing picker and enable **Share tab audio**.
4. While recording, use the speaker controls to switch or rename speakers. Press **H** to add a highlight; number keys **1–4** switch between speakers.
5. Select **Stop & Generate Notes** to save the recording and generate meeting notes.
6. Search and replay the transcript, manage highlights and action items, ask questions, export Markdown, or copy a share link.

Tab audio is recorded for playback when no cloud/self-hosted transcription provider is configured, but the browser speech fallback only transcribes microphone input. In **Mic + Shared Tab** mode, two audio channels are available to providers that support them.

## Development and production

Development uses the custom Node server, which serves the Next.js app and the `/ws/transcribe` WebSocket endpoint:

```bash
npm run dev
```

For a production build and server:

```bash
npm run build
npm run start
```

`npm run start` launches the same custom server in production mode. Run it in an environment where the data directory is writable and persistent. The application stores meeting data in SQLite and WAV recordings under `data/` by default; set `VINXA_DATA_DIR` to use another directory.

## System design

Vinxa Web runs as a single-origin Node.js process (`server.ts`) that serves the Next.js 16 App Router UI/REST endpoints and terminates binary WebSocket audio streams (`/ws/transcribe`) on the same port, eliminating CORS overhead and keeping local persistence self-contained.

### High-level architecture

```mermaid
flowchart LR
  subgraph Browser["Browser (Desktop Chrome / Edge)"]
    Mic["Microphone (getUserMedia)"] --> Graph["Web Audio Graph (ChannelMergerNode + AudioWorklet pcm-processor.js)"]
    Tab["Shared Tab (getDisplayMedia)"] --> Graph
    Graph -->|"16 kHz Int16 PCM (100 ms frames)"| WSClient["VinxaRecorderSession"]
    Speech["Web Speech API (Fallback)"] --> WSClient
    WSClient --> StudioUI["LiveStudio & MeetingNotesView"]
    ShareUI["Read-Only Share (/share/[shareId])"]
  end

  subgraph Server["Node.js Server (server.ts :3000)"]
    WSHandler["WebSocket Handler (/ws/transcribe)"]
    STTRouter["STT Adapter Router (Deepgram / Whisper / Demo)"]
    WavWriter["StreamingWavWriter (data/recordings/*.wav)"]
    NextAPI["Next.js App Router & REST APIs (/api/*)"]
    SQLite[("SQLite WAL (data/vinxa.db)")]
    WSHandler --> STTRouter
    WSHandler --> WavWriter
    WSHandler --> SQLite
    NextAPI --> SQLite
    NextAPI --> WavWriter
  end

  subgraph External["AI & Integrations"]
    Deepgram["Deepgram Nova-3 WS"]
    Whisper["Whisper HTTP (Groq / OpenAI / Self-hosted)"]
    LLM["LLM Providers (OpenAI / Gemini / Claude / Groq / Ollama)"]
    Hooks["Jira / Azure DevOps / Generic Webhooks"]
  end

  WSClient <-->|"Binary PCM + JSON Events"| WSHandler
  StudioUI <-->|"REST + HTTP 206 Audio"| NextAPI
  ShareUI <-->|"Read-only REST + HTTP 206 Audio"| NextAPI
  STTRouter <--> Deepgram
  STTRouter <--> Whisper
  NextAPI <--> LLM
  NextAPI --> Hooks
```

### Live call & post-call sequence

```mermaid
sequenceDiagram
  participant B as Browser (AudioWorklet)
  participant WS as WS Server (/ws/transcribe)
  participant STT as STT Adapter (Deepgram / Whisper)
  participant DB as SQLite + WAV + LLM

  B->>WS: JSON { type: "start", sourceMode, channels, language }
  WS->>DB: createMeeting() + open StreamingWavWriter
  WS-->>B: { type: "ready", meetingId, shareId, resolvedProvider }
  loop Every ~100 ms while recording
    B->>WS: Binary 16 kHz Int16 PCM (+ optional highlight/speaker events)
    WS->>DB: Append PCM to <meetingId>.wav
    WS->>STT: Stream linear16 PCM / VAD-framed WAV slice
    STT-->>WS: Interim words & finalized speaker-labeled utterances
    WS->>DB: insertSegment()
    WS-->>B: transcript_interim / transcript_final
  end
  B->>WS: JSON { type: "stop", durationMs }
  WS->>STT: Flush & close upstream stream
  WS->>DB: StreamingWavWriter.finalize() (patch RIFF/data sizes)
  WS-->>B: { type: "stopped", meetingId, durationMs, hasAudio }
  B->>DB: POST /api/meetings/[id]/summarize
  DB-->>B: Summary, Decisions, Action Items -> /share/[shareId] ready
```

### Subsystem design

- **Browser Audio Pipeline (`src/lib/audio/recorder-session.ts`, `public/pcm-processor.js`):**
  - Captures microphone (`getUserMedia`), shared tab audio (`getDisplayMedia({ video: true, audio: true, systemAudio: "include" })`), or both simultaneously.
  - Verifies `getAudioTracks().length > 0` during tab capture to detect missing **Share tab audio** toggles and listens to track `ended` events so Chrome/Edge's native **Stop sharing** control ends and summarizes the call cleanly.
  - Uses `ChannelMergerNode(2)` in `mic+tab` mode to isolate Microphone on Channel 0 (`You`) and Tab Audio on Channel 1 (`Remote`), feeding a silent `GainNode(0)` sink so the audio graph ticks without local speaker echo.
  - A dedicated `AudioWorkletProcessor` (`pcm-processor.js`) resamples native 44.1/48 kHz float audio down to 16,000 Hz Int16 PCM on the audio thread in ~100 ms transferable buffers while calculating per-channel RMS levels for live VU meters.
- **STT Routing & Speaker Attribution (`src/server/ws-handler.ts`, `src/server/stt/`):**
  - **Deepgram (`deepgram.ts`):** Streams raw `linear16` PCM to `wss://api.deepgram.com/v1/listen` with `interim_results=true`, `diarize_model=latest`, `endpointing=300`, `utterance_end_ms=1000`, `language=multi` (or specific code), and `multichannel=true` for 2-channel calls. Contiguous words are split whenever `word.speaker` changes.
  - **Whisper VAD Streaming (`whisper.ts`):** Evaluates per-channel RMS energy (threshold `0.008`) with a 3-frame pre-roll, wrapping voiced PCM slices in standalone 44-byte RIFF/WAV headers and flushing after `450 ms` of silence or at a `1,600 ms` max window to keep lag under 2 seconds across Groq, OpenAI, or self-hosted `/v1/audio/transcriptions`.
  - **Browser Speech & Demo (`recorder-session.ts`, `demo-simulator.ts`):** Keyless fallback using `SpeechRecognition` / `webkitSpeechRecognition` for mic input (with `1`–`4` speaker hotkeys) while still archiving PCM to WAV over WebSocket.
- **WAV Recording & Byte-Range Playback (`src/server/audio/wav.ts`, `range-response.ts`):**
  - `StreamingWavWriter` writes incoming PCM bytes incrementally at offset `44 + bytesWritten` and patches the `RIFF` and `data` sizes in the 44-byte header upon `stop` or socket close.
  - Audio endpoints serve HTTP `206 Partial Content` range responses so clicking any highlight pin, decision, action item, or transcript timestamp seeks immediately.
- **Post-Call Summaries & Cross-Meeting Q&A (`src/server/llm/`):**
  - `generateMeetingSummary` calls OpenAI, Gemini, Anthropic, Groq, or an OpenAI-compatible `LLM_BASE_URL` in JSON mode to produce `executiveSummary`, `topics`, `decisions`, and `actionItems` with millisecond timestamps; when no LLM key is configured, `buildExtractiveSummary` extracts decisions, owners, and deadlines directly from transcript phrases.
  - `askPastMeetings` ranks matching decisions, action items, and transcript segments across stored meetings and returns grounded answers with clickable timestamp citations.
- **Webhook Dispatch (`src/server/integrations/dispatch.ts`):**
  - Formats selected action items for Jira REST v3 (`/rest/api/3/issue` Atlassian Document Format), Azure DevOps Work Items (`/_apis/wit/workitems` with `application/json-patch+json`), or batch JSON payloads for Automation/Service Hooks and generic webhooks.

### Database schema (`data/vinxa.db`)

Managed via Node.js built-in `node:sqlite` (`DatabaseSync`) in WAL mode with foreign keys enabled (`src/lib/db.ts`):

| Table | Key Columns | Purpose |
| --- | --- | --- |
| `meetings` | `id`, `share_id` (unique), `share_enabled`, `title`, `status`, `source_mode`, `language`, `stt_provider`, `duration_ms`, `audio_path`, `summary_json`, `speakers_json` | Call metadata, speaker profiles, audio path, and generated summary/decisions/action items JSON. |
| `transcript_segments` | `id`, `meeting_id`, `seq`, `speaker_id`, `speaker_label`, `channel`, `text`, `start_ms`, `end_ms`, `confidence`, `language` | Ordered, finalized speaker-attributed transcript utterances with millisecond bounds. |
| `highlights` | `id`, `meeting_id`, `segment_id`, `timestamp_ms`, `label`, `tag` | Live or post-call bookmarked moments (`key-moment`, `decision`, `action`, `quote`). |
| `webhook_configs` | `id`, `name`, `provider`, `url`, `auth_header`, `project_key`, `issue_type` | Saved Jira, Azure DevOps, or generic webhook presets. |
| `webhook_deliveries` | `id`, `meeting_id`, `config_id`, `provider`, `status_code`, `success`, `payload_json`, `response_text` | Audit log of dispatched action-item payloads and HTTP responses. |

### WebSocket protocol (`/ws/transcribe`)

- **Client &rarr; Server:** `start` (config + optional session keys), binary `Int16` PCM16 frames, `client_transcript_final`, `switch_speaker`, `rename_speaker`, `highlight`, `stop`.
- **Server &rarr; Client:** `ready` (`meetingId`, `shareId`, `resolvedProvider`, optional `notice`), `transcript_interim`, `transcript_final`, `highlight_saved`, `speaker_updated`, `stopped`, `error`.

## API overview

| Endpoint | Methods | Purpose |
| --- | --- | --- |
| `/ws/transcribe` | WebSocket | Start/stop a recording session and stream audio, transcript updates, speaker changes, and highlights. |
| `/api/health` | `GET`, `POST` | Check server health and report configured providers. `POST` can include session-only keys. |
| `/api/meetings` | `GET`, `POST` | List meetings or create a meeting record. |
| `/api/meetings/[id]` | `GET`, `PATCH`, `DELETE` | Read details and webhook deliveries, update meeting metadata/speakers/action items, or delete a meeting. |
| `/api/meetings/[id]/summarize` | `POST` | Generate or regenerate a meeting summary. |
| `/api/meetings/[id]/highlights` | `POST`, `DELETE` | Add or remove a meeting highlight. |
| `/api/meetings/[id]/audio` | `GET` | Stream a meeting WAV recording, including byte-range playback. |
| `/api/ask` | `POST` | Search meeting history and answer a question with citations. |
| `/api/webhooks` | `GET`, `POST`, `DELETE` | List, save, or delete webhook endpoint presets. |
| `/api/webhooks/dispatch` | `POST` | Dispatch selected meeting action items to a configured endpoint. |
| `/api/share/[shareId]` | `GET` | Read a shared meeting's notes and transcript when sharing is enabled. |
| `/api/share/[shareId]/audio` | `GET` | Stream audio for an enabled share link, including byte-range playback. |

## Project layout

```text
server.ts                         Custom Next.js and WebSocket server
src/
  app/                            Main page, shared-notes page, and API routes
  components/                     Recording studio, notes, and settings dialogs
  lib/
    audio/                        Browser recording session
    db.ts                         SQLite persistence and data access
    format.ts                     Display formatting and Markdown export
    types.ts                      Shared application and WebSocket types
  server/
    audio/                        WAV writing and byte-range responses
    integrations/                 Jira, Azure DevOps, and generic webhook delivery
    llm/                          Summaries, meeting Q&A, and provider clients
    stt/                          Deepgram, Whisper, and demo transcription adapters
    ws-handler.ts                 Recording and transcription WebSocket handler
public/pcm-processor.js           AudioWorklet PCM conversion and resampling
tests/vinxa.test.ts               Audio, persistence, integrations, and streaming tests
data/                             Runtime SQLite database and recordings
```

## Checks

```bash
npm test
npm run lint
npx tsc --noEmit
npm run build
```

## Data, privacy, and deployment

- Meeting metadata, transcripts, summaries, highlights, webhook settings, and delivery records are stored in the SQLite database. WAV recordings are stored in the configured data directory.
- Sharing is read-only. A share ID acts as a bearer link: anyone who has an enabled link can view its notes, transcript, and available audio. Disable sharing to revoke access.
- The application does not implement user sign-in or authorization for its management/API routes. Run it only on a trusted network or place it behind an appropriate access-control layer before exposing it publicly.
- Audio sent to a configured transcription provider and transcript content sent to a configured LLM are processed by those services. Review provider policies and obtain any required participant consent before recording or sharing.
- Keep the data directory private and backed up according to your retention requirements. Do not commit the runtime database, recordings, or provider credentials.
