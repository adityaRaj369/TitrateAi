# TitrateAi

TitrateAi is an AI voice-agent platform for businesses that need phone-call based sales and customer support automation.

The product goal is simple: an organization connects a support/sales number, adds its company knowledge base, and the AI handles real customer conversations. It listens to the caller, understands the language and issue, answers from company knowledge, creates tickets when needed, classifies sales intent, schedules callbacks, and can trigger WhatsApp follow-ups.

## Product specification

The system is designed for two major use cases.

### 1. AI customer support agent

When a customer calls an organization’s support number, the AI should:

- greet naturally;
- detect whether the caller is speaking English, Hindi, Telugu, or mixed language;
- understand the customer’s issue;
- search the organization’s knowledge base;
- explain the answer conversationally;
- ask clarifying questions when required;
- create a support ticket if the issue cannot be solved immediately;
- store the call context, transcript, detected intent, and ticket state;
- optionally send a WhatsApp follow-up with the context.

Example support issues:

- payment failed;
- amount deducted but order not visible;
- delivery delay;
- refund status;
- account/login problem;
- product/service question.

### 2. AI sales qualification agent

When a lead or potential customer is called, the AI should:

- pitch the service naturally;
- ask budget, timeline, product, and feature questions;
- understand vague answers;
- classify the lead as hot, warm, or cold;
- schedule a callback from spoken time such as “tomorrow morning”;
- trigger WhatsApp follow-up while or after the call;
- save the conversation context for human follow-up.

## Current prototype status

This repository contains the working local/backend prototype:

- local HTTP backend;
- browser voice-call test page at `/browser-call`;
- API-token protected local endpoints;
- organization knowledge storage;
- support issue handling;
- ticket creation;
- transcript persistence;
- local/fallback LLM orchestration;
- Ollama-compatible LLM runtime;
- Fish Audio API TTS integration for more human voice responses;
- local Fish TTS adapter boundary;
- Exotel-style webhook boundary;
- WhatsApp dry-run boundary.

The browser page is for testing the core voice loop before phone-provider approval is ready:

```text
speech in browser → backend agent → Fish API audio response → browser plays audio
```

The product is still designed for real phone calls. Browser testing is only the temporary development/test surface.

## Architecture

```text
Caller / Browser
    ↓
Telephony or browser audio layer
    ↓
Speech-to-text
    ↓
Conversation orchestrator
    ↓
Intent + language + knowledge lookup
    ↓
LLM decision engine
    ↓
Actions
  ├─ answer caller
  ├─ create ticket
  ├─ schedule callback
  └─ send WhatsApp follow-up
    ↓
Text-to-speech
    ↓
Audio response to caller
```

## Tech stack

Backend:

- Python 3.11+
- Standard-library local HTTP server
- SQLite for local persistence
- Optional FastAPI/uvicorn dependency path
- Pydantic-compatible project structure

AI/runtime:

- Ollama-compatible local LLM runtime
- fallback deterministic agent for offline tests
- Fish Audio API for human-like TTS
- local Fish/MLX adapter boundary kept for future local TTS experiments
- faster-whisper adapter boundary for STT

Integrations:

- Exotel-style inbound webhook route
- WhatsApp adapter, dry-run by default
- ticket store for unresolved support issues

## Environment variables

Copy `.env.example` to `.env` and fill the values you need:

```bash
cp .env.example .env
```

Important values:

```env
VOICE_AGENT_API_TOKEN=change-me
TTS_PROVIDER=fish
FISH_API_KEY=your_fish_api_key
FISH_TTS_MODEL=s2.1-pro-free
VOICE_AGENT_LLM=fallback
OLLAMA_BASE_URL=http://127.0.0.1:11434
OLLAMA_MODEL=llama3.2:3b
WHATSAPP_DRY_RUN=true
EXOTEL_DRY_RUN=true
```

Never commit `.env`. It contains API keys and local credentials.

## Run tests

```bash
cd backend
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -e '.[dev]'
PYTHONPATH=src python -m unittest discover tests -v
```

## Run the local backend

```bash
cd backend
set -a
. ../.env
set +a
. .venv/bin/activate
PYTHONPATH=src python scripts/run_local_server.py
```

Then open:

```text
http://127.0.0.1:8088/browser-call
```

## Test through HTTP

Health:

```bash
curl http://127.0.0.1:8088/health
```

Add knowledge:

```bash
curl -X POST http://127.0.0.1:8088/knowledge \
  -H "X-Voice-Agent-Token: $VOICE_AGENT_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "organization_id": "demo-org",
    "text": "If payment is deducted but order is not visible, create a support ticket and ask for order ID."
  }'
```

Run one support turn:

```bash
curl -X POST http://127.0.0.1:8088/calls/turn \
  -H "X-Voice-Agent-Token: $VOICE_AGENT_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "organization_id": "demo-org",
    "caller_phone": "browser-user",
    "text": "My payment was deducted but order is not showing",
    "language": "en-IN"
  }'
```

Generate Fish API speech:

```bash
curl -X POST http://127.0.0.1:8088/tts/synthesize \
  -H "X-Voice-Agent-Token: $VOICE_AGENT_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"text":"Hello, how can I help you today?","language":"en-IN"}' \
  -o response.mp3
```

## Phone-call path

The code keeps phone support as a first-class boundary, but real Indian phone calling needs a provider account that can legally place/receive calls in India.

Planned/compatible providers:

- Exotel
- Plivo
- Twilio, if India calling and compliance are enabled
- Amazon Connect, if AWS account activation and telephony setup are completed

Required production capabilities:

- inbound call webhook;
- outbound call API;
- live audio streaming or call-control flow;
- STT integration;
- TTS playback into call;
- WhatsApp or SMS follow-up;
- logs, retry handling, and ticket handoff.

## Repository safety

This repository intentionally ignores:

- `.env`;
- local virtual environments;
- SQLite DB files;
- local model checkpoints;
- Python caches;
- build artifacts.

That keeps API keys, local test data, and large model files out of GitHub.
