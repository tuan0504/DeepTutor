# Installation

## Requirements

- Python 3.11+
- Node.js 22+ (for web frontend)
- Git

Optional (for specific features):
- Docker & Docker Compose (Option C)
- LaTeX + ffmpeg + Cairo (Math Animator capability)

---

## Option A: Setup Tour (Recommended)

The interactive wizard installs dependencies and creates your `.env` file.

```bash
git clone https://github.com/tuan0504/DeepTutor.git
cd DeepTutor

python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

pip install --upgrade pip
python scripts/start_tour.py
```

The wizard walks you through choosing a profile:

| Profile | Includes |
|---|---|
| Web | Chat + all 6 modes + Co-Writer + Book Engine |
| Web + TutorBot | Above + autonomous TutorBot agent |
| Web + TutorBot + Matrix | Above + Matrix channel support |
| Web + TutorBot + Math Animator | Above + Manim animation (requires LaTeX/ffmpeg) |

After the wizard finishes:

```bash
python scripts/start_web.py
# Opens http://localhost:3782
```

---

## Option B: Manual Install

### 1. Clone & create virtualenv

```bash
git clone https://github.com/tuan0504/DeepTutor.git
cd DeepTutor
python3 -m venv .venv
source .venv/bin/activate
```

### 2. Install Python dependencies

```bash
# CLI + RAG + Web/API (most common)
pip install -e ".[server]"

# CLI only (no frontend)
pip install -e ".[cli]"

# With TutorBot support
pip install -e ".[tutorbot]"

# With Math Animator (requires system LaTeX + ffmpeg)
pip install -e ".[math-animator]"

# Development tools
pip install -e ".[dev]"
```

### 3. Install frontend dependencies

```bash
cd web
npm install
cd ..
```

### 4. Configure environment

```bash
cp .env.example .env
```

Edit `.env` and set at minimum:

```env
LLM_BINDING=openai          # openai | anthropic | deepseek | ollama | lm_studio
LLM_MODEL=gpt-4o
LLM_API_KEY=sk-...

EMBEDDING_BINDING=openai
EMBEDDING_MODEL=text-embedding-3-small
EMBEDDING_API_KEY=sk-...
```

### 5. Start the app

Open two terminals:

```bash
# Terminal 1 — Backend
python -m deeptutor.api.run_server
# Runs on http://localhost:8001

# Terminal 2 — Frontend
cd web
npm run dev -- -p 3782
# Opens http://localhost:3782
```

---

## Option C: Docker

```bash
git clone https://github.com/tuan0504/DeepTutor.git
cd DeepTutor
cp .env.example .env   # Edit with your API keys
docker compose up -d
# Open http://localhost:3782
```

To use the pre-built image from GHCR:

```bash
docker compose -f docker-compose.ghcr.yml up -d
```

For local development with hot-reload:

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml up
```

---

## Option D: CLI Only

No frontend or Docker required.

```bash
pip install -e ".[cli]"
cp .env.example .env   # Set LLM_BINDING, LLM_MODEL, LLM_API_KEY
deeptutor chat
```

---

## Environment Variables

### LLM

| Variable | Default | Description |
|---|---|---|
| `LLM_BINDING` | `openai` | Provider: `openai`, `anthropic`, `deepseek`, `ollama`, `lm_studio`, `vllm` |
| `LLM_MODEL` | — | Model name (e.g. `gpt-4o`, `claude-opus-4-7`, `deepseek-chat`) |
| `LLM_API_KEY` | — | API key for the chosen provider |
| `LLM_HOST` | — | Base URL for local providers (Ollama, LM Studio) |

### Embedding

| Variable | Default | Description |
|---|---|---|
| `EMBEDDING_BINDING` | `openai` | Provider for embeddings |
| `EMBEDDING_MODEL` | — | Embedding model name |
| `EMBEDDING_API_KEY` | — | API key |
| `EMBEDDING_HOST` | — | Base URL for local embedding servers |
| `EMBEDDING_DIMENSION` | — | Vector dimension (required for local models) |

### Search

| Variable | Default | Description |
|---|---|---|
| `SEARCH_PROVIDER` | — | `brave`, `tavily`, `serper`, `jina`, `searxng`, `duckduckgo` |
| `SEARCH_API_KEY` | — | API key for the chosen search provider |
| `SEARCH_BASE_URL` | — | Base URL (required for SearXNG) |

### Ports

| Variable | Default | Description |
|---|---|---|
| `BACKEND_PORT` | `8001` | FastAPI server port |
| `FRONTEND_PORT` | `3782` | Next.js dev server port |
| `POCKETBASE_PORT` | `8090` | PocketBase sidecar port (multi-user) |

### Auth

| Variable | Default | Description |
|---|---|---|
| `AUTH_ENABLED` | `false` | Enable single-user password protection |
| `AUTH_SECRET` | — | JWT signing secret |
| `AUTH_USERNAME` | — | Login username |
| `AUTH_PASSWORD_HASH` | — | bcrypt hash of the login password |

### Multi-User (Optional)

| Variable | Default | Description |
|---|---|---|
| `POCKETBASE_URL` | — | URL of PocketBase sidecar for OAuth/social login |

### CORS

| Variable | Default | Description |
|---|---|---|
| `CORS_ORIGIN` | — | Allowed origin (single) |
| `CORS_ORIGINS` | — | Comma-separated list of allowed origins |

---

## Verify Installation

```bash
python scripts/check_install.py
```

This script checks:
- Python version
- All required packages installed
- `.env` file present and valid
- LLM provider reachable
- Frontend build (if applicable)

---

## Running Tests

```bash
pip install -e ".[dev]"
pytest tests/
```

For async tests only:

```bash
pytest tests/ -m asyncio
```
