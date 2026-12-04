# Vinxa Web — AI-Powered Meeting Intelligence

Vinxa Web is a browser-based meeting assistant that captures meeting audio, converts speech into text, and turns conversations into structured meeting information. It helps users review what was discussed, identify decisions and action items, and search across saved meetings.

The application combines browser audio APIs, real-time WebSocket communication, speech-to-text providers, language-model integrations, and a lightweight file-based storage layer.

> **Project status:** This repository contains a working application with local file-based persistence and optional third-party AI services. Authentication, multi-user authorization, and production-grade cloud storage are not currently implemented.

## Features

- **Multiple recording modes:** microphone, shared browser-tab audio, or dual-source capture.
- **Audio processing:** uses browser media APIs and the Web Audio API to capture and combine audio streams.
- **Live transcription:** streams audio through a WebSocket connection to the selected speech-recognition engine.
- **Multiple transcription options:** Deepgram Nova-2, OpenAI Whisper, Groq Whisper, and browser speech recognition.
- **Transcript details:** displays transcript segments with timestamps, speaker/channel information, language, and interim/final status.
- **Pinned moments:** mark transcript segments as highlights, decisions, quotes, or risks.
- **AI meeting notes:** generate a summary, topics, decisions, and action items from a transcript.
- **Local NLP fallback:** provides basic meeting-note extraction and keyword-based meeting search when cloud LLM services are unavailable.
- **Meeting archive:** save, open, update, and delete meeting dossiers.
- **Cross-meeting Q&A:** ask questions about saved meetings and receive answers with transcript-based citations.
- **Audio playback:** save WebM recordings and retrieve them through an audio API that supports HTTP Range requests.
- **Shareable meeting view:** open a meeting dossier through its share route.
- **Webhook dispatch:** send action items to Jira, Azure DevOps, or a custom webhook endpoint.
- **Rehearsal/sample content:** use seeded sample meetings to explore the archive and meeting dossier experience.

## Technology Stack

| Area | Technologies |
|---|---|
| Frontend | React 19, Next.js 15, TypeScript |
| Server | Node.js, Next.js API routes |
| Real-time communication | WebSocket (`ws`) |
| Browser audio | MediaDevices API, MediaRecorder API, Web Audio API, browser Speech Recognition |
| Speech-to-text | Deepgram Nova-2, OpenAI Whisper, Groq Whisper |
| LLM integrations | Gemini 2.0 Flash, Groq chat completions, OpenAI chat completions |
| Persistence | JSON file storage and local WebM audio files |
| Icons | Lucide React |

## Architecture

```mermaid
flowchart TD
    A[Browser UI - React / Next.js] --> B[Audio Capture]
    B --> C[Web Audio API / MediaRecorder]
    C --> D[WebSocket: /ws/transcribe]
    D --> E[Custom Node.js Server]
    E --> F[Speech-to-Text Provider]
    F --> E
    E --> A
    A --> G[Next.js API Routes]
    G --> H[LLM Analysis]
    H --> I[Meeting Summary / Decisions / Action Items]
    G --> J[File Storage]
    J --> K[meetings.json]
    J --> L[WebM Audio Files]
    G --> M[Webhook Dispatcher]
    M --> N[Jira / Azure DevOps / Custom Endpoint]
```

### Recording and transcription flow

1. The user chooses microphone, tab, or dual-source recording.
2. The browser requests the required media permissions and captures the selected audio streams.
3. The Web Audio API can combine audio sources; MediaRecorder records the session.
4. The frontend opens a WebSocket connection to `/ws/transcribe` on the custom Node.js server.
5. The server forwards streaming audio to Deepgram when configured, or handles Whisper audio chunks according to the selected engine. Browser Speech Recognition is also available as a transcription option.
6. Transcript events are sent back to the browser and displayed as the meeting progresses.
7. When the meeting ends, the transcript can be sent to the summarization API and the meeting dossier can be saved.

### Meeting analysis flow

1. The frontend sends transcript segments to `POST /api/summarize`.
2. The server-side LLM module formats the transcript and requests structured meeting notes from an available provider.
3. The response is parsed into a meeting summary, topics, decisions, and action items.
4. If cloud LLM processing is unavailable or fails, the local NLP fallback can generate basic notes using text-processing rules.

### Historical meeting Q&A

The archive Q&A endpoint loads saved meeting records and passes them to the meeting-question handler. The implementation supports local keyword-based retrieval and optional LLM-assisted answers with citations to relevant meeting excerpts. This is transcript-based retrieval; the current project does **not** include an embeddings/vector-database RAG pipeline.

## Getting Started

### Prerequisites

- Node.js (Node.js 20 LTS or a compatible newer release is recommended)
- npm
- A modern browser with media capture support (Chrome or Edge is recommended for browser speech recognition)
- Optional API keys for cloud transcription and LLM features

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd escapeVelociy2.0
```

Replace `<your-repository-url>` with the Git URL for your repository.

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env.local` file in the project root. You can use `.env.example` as a template:

```env
# Optional speech-to-text provider
DEEPGRAM_API_KEY=

# Optional LLM providers (configure at least one for cloud-generated notes and Q&A)
GEMINI_API_KEY=
OPENAI_API_KEY=
GROQ_API_KEY=

# Optional default webhook destinations
JIRA_WEBHOOK_URL=
AZURE_DEVOPS_WEBHOOK_URL=
```

Keep API keys private. Do not commit `.env.local` or other files containing secrets.

#### Provider configuration

| Variable | Used for |
|---|---|
| `DEEPGRAM_API_KEY` | Deepgram Nova-2 streaming transcription |
| `GEMINI_API_KEY` | Gemini-powered meeting notes and meeting Q&A |
| `OPENAI_API_KEY` | OpenAI Whisper transcription and GPT-based meeting analysis |
| `GROQ_API_KEY` | Groq Whisper transcription and Groq LLM analysis |
| `JIRA_WEBHOOK_URL` | Optional default Jira-compatible webhook destination |
| `AZURE_DEVOPS_WEBHOOK_URL` | Optional default Azure DevOps webhook destination |

Cloud API keys are optional for exploring the local application. The project includes browser speech recognition and a local NLP fallback, but cloud-provider features require valid credentials. Actual transcription capabilities depend on the selected engine and browser support.

### 4. Start the development server

```bash
npm run dev
```

Open the URL printed in the terminal. The default address is:

```text
http://localhost:3000
```

The custom server runs the Next.js application and the WebSocket transcription endpoint. If the default port is already in use, the server attempts subsequent ports.

### 5. Production build

```bash
npm run build
npm start
```

### 6. Type-check the project

```bash
npm run typecheck
```

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Starts the custom Node.js server in development mode |
| `npm run build` | Creates a Next.js production build |
| `npm start` | Starts the custom server in production mode |
| `npm run typecheck` | Runs the TypeScript compiler without emitting files |

## Project Structure

```text
escapeVelociy2.0/
├── data/
│   ├── audio/                 # Saved meeting audio (created at runtime)
│   └── meetings.json          # Saved meeting dossiers (created at runtime)
├── src/
│   ├── app/
│   │   ├── api/
│   │   │   ├── ask/           # Questions about saved meetings
│   │   │   ├── health/        # Health-check endpoint
│   │   │   ├── meetings/      # Meeting and audio APIs
│   │   │   ├── summarize/     # AI meeting-note generation
│   │   │   └── webhooks/      # Webhook dispatch and test receiver
│   │   ├── archive/           # Meeting archive page
│   │   ├── s/[id]/            # Shareable meeting dossier route
│   │   ├── page.tsx           # Main application page
│   │   ├── layout.tsx         # Root layout
│   │   └── globals.css        # Global styles
│   ├── components/
│   │   ├── ArchiveQA.tsx
│   │   ├── AudioConsoleMeter.tsx
│   │   ├── DossierView.tsx
│   │   ├── SettingsDrawer.tsx
│   │   ├── StudioWorkspace.tsx
│   │   ├── TranscriptFeed.tsx
│   │   └── WebhookModal.tsx
│   └── lib/
│       ├── audio-utils.ts     # Audio-related helpers
│       ├── llm.ts             # LLM provider integration and Q&A
│       ├── nlp-fallback.ts    # Local note extraction and search
│       ├── storage.ts         # File-based meeting/audio persistence
│       └── types.ts           # Shared TypeScript data models
├── server.mjs                # Next.js HTTP server and WebSocket server
├── package.json
├── .env.example
└── README.md
```

## API Reference

The main application API routes are listed below.

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/health` | Returns application health information |
| `GET` | `/api/meetings` | Lists saved meetings |
| `POST` | `/api/meetings` | Creates or saves a meeting dossier |
| `GET` | `/api/meetings/:id` | Retrieves a meeting by ID |
| `PATCH` | `/api/meetings/:id` | Updates a meeting dossier |
| `DELETE` | `/api/meetings/:id` | Deletes a meeting |
| `POST` | `/api/meetings/:id/audio` | Saves a meeting audio recording |
| `GET` | `/api/meetings/:id/audio` | Retrieves meeting audio; supports byte ranges |
| `POST` | `/api/summarize` | Generates meeting notes from transcript data |
| `POST` | `/api/ask` | Answers a question using saved meeting context |
| `POST` | `/api/webhooks/dispatch` | Dispatches meeting action items to a webhook target |
| `POST` | `/api/webhooks/test-receiver` | Test endpoint for webhook delivery |
| WebSocket | `/ws/transcribe` | Real-time audio/transcription communication |

## Data and Storage

The current implementation uses the local filesystem rather than an external database:

- Meeting dossiers and transcript metadata are stored in `data/meetings.json`.
- Audio recordings are stored under `data/audio/` as WebM files.
- The storage helpers are implemented in `src/lib/storage.ts`.
- The TypeScript data contracts are defined in `src/lib/types.ts`.

The `data/` directory is ignored by Git. Back up this directory if you need to preserve locally recorded meetings. Local file storage is suitable for development and demos, but a deployed multi-instance application should use a shared database and object storage.

## Webhook Integrations

The webhook dispatcher can send action-item payloads to:

- Jira-compatible webhook endpoints
- Azure DevOps webhook endpoints
- Custom HTTP webhook endpoints

Configure default destinations with `JIRA_WEBHOOK_URL` and `AZURE_DEVOPS_WEBHOOK_URL`, or use the application's webhook configuration for a custom destination. The receiver must accept the payload format sent by the application. This project provides webhook dispatch; it does not implement a complete Jira or Azure DevOps OAuth application.

## Browser Permissions and Troubleshooting

- **Microphone capture:** Allow microphone access when prompted by the browser.
- **Tab audio capture:** Choose a browser tab and enable its audio-sharing option in the browser's sharing dialog.
- **Secure context:** Browser media-capture APIs generally require `localhost` or a secure HTTPS origin.
- **No live cloud transcription:** Check that the selected transcription engine has a valid API key and that the provider is reachable.
- **Browser speech recognition unavailable:** Use a supported browser such as Chrome or Edge, or configure a cloud transcription provider.
- **No AI-generated summary:** Configure at least one LLM API key. Without one, the local NLP fallback can provide basic results.
- **Port already in use:** The custom server attempts to start on the next available port; check the terminal for the actual URL.

## Security Notes

This project is intended as a development/demo application and should be reviewed before public production deployment.

- Do not commit API keys, `.env.local`, recordings, or private meeting data.
- Add authentication and per-user authorization before storing confidential meetings.
- Protect shared meeting routes and audio endpoints where meeting privacy is required.
- Validate and restrict webhook destination URLs. Arbitrary outbound webhook URLs can introduce server-side request forgery (SSRF) risks.
- Add request validation, upload-size limits, rate limiting, and secure secret management before production use.
- Use managed database and object-storage services with appropriate access controls for a multi-user deployment.

## Future Enhancements

Potential next steps include:

- Database-backed persistence (PostgreSQL or MongoDB).
- User authentication, workspaces, and meeting-level permissions.
- Cloud object storage for audio recordings.
- Embedding-based semantic search and a vector database for richer retrieval.
- More robust speaker identity management.
- Authenticated, provider-specific Jira and Azure DevOps integrations.
- Scalable background processing and WebSocket infrastructure.

## Contributing

Contributions and suggestions are welcome. For a change:

1. Fork the repository.
2. Create a feature branch.
3. Make and test your changes.
4. Run `npm run typecheck` and `npm run build` where possible.
5. Open a pull request with a clear description of the change.

## License

No license is specified in the project files. Add a `LICENSE` file before distributing or reusing this project under an open-source license.

---

**Vinxa Web** — turning meeting conversations into searchable, actionable knowledge.
