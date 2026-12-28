# Anaya — Voice of Bharat

**[Demo docs](docs/progress/2026-11-04-demo-script.md)** · **Try locally:** [3-minute setup](#running-locally) (no hosted demo yet)

Anaya is a voice-first AI health-access companion that lets callers speak naturally in 10+ Indian languages. She gathers symptoms through a short clarifying conversation, shares general guidance, escalates emergencies, and hands off to a clinic when needed.

## Stack

- **LiveKit** — real-time audio transport and agent runtime (`livekit-agents`)
- **Deepgram** — speech-to-text (Nova)
- **Google Gemini** — conversational LLM
- **Murf AI (Falcon)** — low-latency text-to-speech
- **Frontend** — Next.js with the LiveKit Agents UI
- **Backend** — Python voice agent managed with `uv`

## Project layout

- `backend/` — Python voice agent (`src/agent.py`), pipeline, prompt, env template, tests
- `frontend/` — Next.js voice session UI, LiveKit token endpoint, `app-config.ts`
- `call_analytics_dashboard/` — call analytics
- `docs/` — design and progress notes

## Running locally

### Prerequisites

- Python 3.10+ and [uv](https://docs.astral.sh/uv/)
- Node.js 18+ and pnpm
- A [LiveKit](https://cloud.livekit.io/) project (or `livekit-server --dev` locally)
- API keys for Murf, Deepgram, and Google AI Studio

### 1. Configure environment

Copy `.env.example` to `.env.local` in both `backend/` and `frontend/`, then set:

| Variable | Where to get it |
| --- | --- |
| `LIVEKIT_URL` | LiveKit Cloud dashboard |
| `LIVEKIT_API_KEY` | LiveKit Cloud dashboard |
| `LIVEKIT_API_SECRET` | LiveKit Cloud dashboard |
| `MURF_API_KEY` | [murf.ai/api/dashboard](https://murf.ai/api/dashboard) |
| `DEEPGRAM_API_KEY` | [console.deepgram.com](https://console.deepgram.com/) |
| `GOOGLE_API_KEY` | [aistudio.google.com](https://aistudio.google.com/apikey) |

### 2. Install dependencies and download models

```bash
cd backend
uv sync
uv run python src/agent.py download-files
```

```bash
cd ../frontend
pnpm install
```

### 3. Start the services

In separate terminals:

```bash
livekit-server --dev
```

```bash
cd backend && uv run python src/agent.py dev
```

```bash
cd frontend && pnpm dev
```

Open http://localhost:3000 and click **Talk to Anaya**.

See [backend/README.md](./backend/README.md) and [frontend/README.md](./frontend/README.md) for configuration and deployment details.
