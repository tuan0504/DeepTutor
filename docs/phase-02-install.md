# Phase 02 — Install & First Run

**Difficulty:** Beginner | **Time:** ~3 hours | **Goal:** Run DeepTutor locally and send your first chat message.

---

## Prerequisites

| Requirement | Version | Why |
|---|---|---|
| Python | ≥ 3.11 | `match` statements + asyncio features used throughout |
| Node.js | ≥ 18 | Frontend (Next.js) |
| Git | any | Clone the repo |
| An LLM API key | any | OpenAI, Anthropic, Ollama, etc. |

---

## Option A — Local Python (Recommended for Learning)

This is the best option for learning because you can read the code while it runs.

### Step 1 — Clone

```bash
git clone https://github.com/tuan0504/DeepTutor.git
cd DeepTutor
```

### Step 2 — Create a Virtual Environment

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
```

### Step 3 — Install the Server Extras

```bash
pip install -e ".[server]"
```

**What `[server]` gives you:**
- `[cli]` — RAG (LlamaIndex), document parsing, LLM SDK bindings
- `[server]` — FastAPI, uvicorn, WebSocket support

> **Do NOT** install `.[all]` yet — it pulls in TutorBot channels, Matrix, math animator. Learn the core first.

### Step 4 — Create `.env`

Copy the example and fill in at minimum:

```bash
cp .env.example .env
```

Minimum working `.env`:

```env
# Required — pick your LLM provider
LLM_PROVIDER=openai
LLM_BASE_URL=https://api.openai.com/v1
API_KEY=sk-...

# Embedding (can use same OpenAI key)
EMBEDDING_PROVIDER=openai
EMBEDDING_HOST=https://api.openai.com/v1/embeddings
EMBEDDING_MODEL=text-embedding-3-small

# Optional — leave defaults for local dev
AUTH_ENABLED=false
ENVIRONMENT=development
```

> **Important (v1.3.0 change):** `EMBEDDING_HOST` must be the **full endpoint URL** (ending in `/embeddings`), not just the base URL.

### Step 5 — Start the Backend

```bash
deeptutor serve
# or: uvicorn deeptutor.app:app --reload
```

Backend starts at `http://localhost:8000`.

### Step 6 — Start the Frontend

```bash
cd web
npm install
npm run dev
```

Frontend starts at `http://localhost:3000`.

### Step 7 — Open the Web App

Go to `http://localhost:3000`. You should see the chat interface. Type anything and press Enter.

---

## Option B — Docker Compose (Fastest Start)

If you just want it running without touching Python:

```bash
cp .env.example .env
# edit .env with your API keys
docker compose up
```

Open `http://localhost:3000`.

**When to use:** Demo, quick evaluation, or if your Python environment is broken.
**When NOT to use:** When learning — you can't set breakpoints in a container easily.

---

## Option C — Docker (Remote Server)

For deploying to a VPS or home server:

```bash
# Single-user, no auth
AUTH_ENABLED=false docker compose -f docker-compose.ghcr.yml up -d

# Multi-user with auth
AUTH_ENABLED=true
CORS_ORIGIN=https://your-domain.com
docker compose -f docker-compose.ghcr.yml up -d
```

> **CORS rule (v1.3.10):** If `AUTH_ENABLED=false`, no CORS config needed. If `AUTH_ENABLED=true`, you **must** set `CORS_ORIGIN` or `CORS_ORIGINS`.

---

## Option D — CLI Only (No Web UI)

```bash
pip install -e ".[cli]"
deeptutor chat  # starts the REPL
```

Useful for scripting or server environments without a browser.

---

## Key Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `LLM_PROVIDER` | `openai` | Which LLM provider to use |
| `LLM_BASE_URL` | `https://api.openai.com/v1` | LLM endpoint |
| `API_KEY` | — | Your LLM API key |
| `EMBEDDING_PROVIDER` | `openai` | Embedding provider |
| `EMBEDDING_HOST` | — | Full embedding endpoint URL |
| `EMBEDDING_MODEL` | `text-embedding-3-small` | Model name |
| `AUTH_ENABLED` | `false` | Enable multi-user authentication |
| `ENVIRONMENT` | `development` | Set `production` to block unsafe flags |
| `DISABLE_SSL_VERIFY` | `false` | For self-signed LLM endpoints (dev only) |

### Using Ollama (Local, Free)

```env
LLM_PROVIDER=openai_compatible
LLM_BASE_URL=http://localhost:11434/v1
API_KEY=ollama

EMBEDDING_PROVIDER=openai_compatible
EMBEDDING_HOST=http://localhost:11434/v1/embeddings
EMBEDDING_MODEL=nomic-embed-text
```

Pull models first: `ollama pull llama3.2` and `ollama pull nomic-embed-text`.

---

## Verify Your Installation

```bash
# Check the API is up
curl http://localhost:8000/health

# Check version
deeptutor --version

# Run the test suite
pytest tests/ -x -q
```

---

## Your First Chat — What to Notice

When you send your first message, watch the terminal (backend logs). You will see:

1. **Capability selection** — which of the 6 capabilities was chosen
2. **Agentic loop steps** — think → act → observe → respond
3. **Tool calls** — if `rag_tool` or `web_search` fires
4. **StreamBus events** — tokens being sent to the frontend

This is the core flow you will study in Phases 03–05.

---

## Exercises

1. **Confirm each layer:** Can you open `http://localhost:8000/docs` (FastAPI Swagger)? Does the frontend show up at port 3000? Can you see backend logs when you send a message?

2. **Change the LLM:** Edit `.env` to point to a different provider (try Ollama if you have it). Restart the backend. Does the chat still work?

3. **Read the logs:** Send a message and paste the backend log output somewhere. Identify: (a) which capability was chosen, (b) whether any tools were called, (c) how many streaming events were sent.

4. **CLI mode:** Stop the web frontend. Run `deeptutor chat`. Ask the same question. Is the answer the same?

---

## Common Problems

| Problem | Fix |
|---|---|
| `ModuleNotFoundError: loguru` | Run `pip install -e ".[server]"` not `.[cli]` |
| `EMBEDDING_HOST` errors | Use full URL: `https://api.openai.com/v1/embeddings` |
| Port 3000 in use | `npx kill-port 3000` then retry |
| CORS errors in browser | Set `AUTH_ENABLED=false` for local dev |
| `UnicodeDecodeError` on Windows | Fixed in v1.3.0 — update your clone |

---

## What's Next

**Phase 03** — Chat + RAG: how DeepTutor retrieves passages from your documents and uses them to ground answers.

---

*Phase 02 of 14 · Option 4 Beginner→Senior Plan*
