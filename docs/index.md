# DeepTutor Documentation

DeepTutor is an **agent-native intelligent learning companion** built on a two-layer plugin architecture (Tools + Capabilities). It supports multiple entry points — CLI, WebSocket API, and Python SDK — and provides autonomous TutorBot support for personalized, multi-agent learning experiences.

## Key Features

- **Unified Chat Workspace** — 6 learning modes: Chat, Deep Solve, Quiz Generation, Deep Research, Math Animator, Visualize
- **AI Co-Writer** — Multi-document Markdown editor with AI assistance
- **Book Engine** — Interactive "living books" with 13 block types (text, quiz, flashcard, animation, etc.)
- **Knowledge Management** — RAG-ready knowledge base with document upload (PDF, DOCX, XLSX, PPTX, Markdown)
- **Persistent Memory** — Learning profile and progress tracking across sessions
- **Personal TutorBots** — Autonomous tutors powered by the nanobot agent framework
- **Multi-User Support** — Optional per-user workspace isolation with admin grant management
- **CLI-First Design** — JSON output for seamless agent integration

## Documentation Sections

| Document | Description |
|---|---|
| [Architecture](architecture.md) | System design, two-layer plugin model, core components |
| [Installation](installation.md) | Setup options: Tour wizard, manual, Docker, CLI-only |
| [CLI Reference](cli-reference.md) | All `deeptutor` commands and flags |
| [API Reference](api.md) | WebSocket and REST API endpoints |
| [Plugin Guide](plugins.md) | How to build custom Tools and Capabilities |

## Quick Start

```bash
# Clone and enter the project
git clone https://github.com/tuan0504/DeepTutor.git
cd DeepTutor

# Create virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Run the interactive setup wizard
python scripts/start_tour.py

# Launch the app (after wizard completes)
python scripts/start_web.py
# Open http://localhost:3782
```

For Docker:

```bash
cp .env.example .env   # Fill in your API keys
docker compose up -d
# Open http://localhost:3782
```

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python 3.11+, FastAPI, LlamaIndex |
| Frontend | Next.js 16, React 19, Tailwind CSS |
| Auth | JWT + bcrypt, optional PocketBase |
| LLM Providers | OpenAI, Anthropic, DeepSeek, Ollama, LM Studio, vLLM |
| Embedding | Multi-provider (OpenAI, local) |
| Search | Brave, Tavily, Serper, Jina, DuckDuckGo, SearXNG |
| Deployment | Docker (multi-stage), GitHub Actions CI/CD |

## Supported Languages (UI)

English, 中文, 日本語, Español, Français, العربية, Русский, हिन्दी, Português, ภาษาไทย, Polski
