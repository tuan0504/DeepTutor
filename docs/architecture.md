# Architecture

## Overview

DeepTutor is built around a **two-layer plugin architecture** that cleanly separates single-function tools from multi-step capability pipelines. All components communicate through a unified async event stream, making every feature composable and agent-friendly.

```
┌─────────────────────────────────────────────────────┐
│                   Entry Points                      │
│   CLI (Typer)  │  WebSocket API  │  Python SDK      │
└────────────────────────┬────────────────────────────┘
                         │
              ┌──────────▼──────────┐
              │   ChatOrchestrator  │  (deeptutor/runtime/orchestrator.py)
              │  Routes to Caps/    │
              │  Tools via Context  │
              └──────┬──────────────┘
          ┌──────────┴──────────┐
          │                     │
   ┌──────▼──────┐      ┌───────▼──────┐
   │ Capabilities │      │    Tools     │
   │  (Layer 2)  │      │  (Layer 1)   │
   └──────┬──────┘      └───────┬──────┘
          │                     │
          └──────────┬──────────┘
                     │
          ┌──────────▼──────────┐
          │     StreamBus       │  Async fan-out of StreamEvents
          └──────────┬──────────┘
                     │
          ┌──────────▼──────────┐
          │   WebSocket / CLI   │  Real-time output to client
          └─────────────────────┘
```

---

## Layer 1: Tools

Tools are **single-function, LLM-callable** units. The language model decides at runtime which tools to invoke based on the conversation context.

| Tool | Module | Description |
|---|---|---|
| `rag_tool` | `deeptutor/tools/rag_tool.py` | Knowledge base retrieval via LlamaIndex + reranking |
| `web_search` | `deeptutor/tools/web_search.py` | Web search (Brave/Tavily/Serper/Jina/DuckDuckGo) |
| `code_executor` | `deeptutor/tools/code_executor.py` | Sandboxed Python execution via RestrictedPython |
| `reason` | `deeptutor/tools/reason.py` | Deep-reasoning calls (DeepSeek/OpenAI o-series) |
| `brainstorm` | `deeptutor/tools/brainstorm.py` | Breadth-first idea exploration |
| `paper_search` | `deeptutor/tools/paper_search_tool.py` | arXiv academic paper search |
| `vision` | `deeptutor/tools/vision/` | Image parsing, GeoGebra analysis |

All tools implement `BaseTool` from `deeptutor/core/tool_protocol.py`.

---

## Layer 2: Capabilities

Capabilities are **multi-step agent pipelines** that orchestrate tools across defined stages. They are selected explicitly by the user (e.g., switching to Deep Solve mode).

| Capability | Module | Stages |
|---|---|---|
| `chat` | `deeptutor/capabilities/chat.py` | Tool-augmented conversation |
| `deep_solve` | `deeptutor/capabilities/deep_solve.py` | Plan → Reason → Write → Verify |
| `deep_question` | `deeptutor/capabilities/deep_question.py` | Ideate → Evaluate → Generate → Validate |
| `deep_research` | `deeptutor/capabilities/deep_research.py` | Decompose → Parallel Search → Synthesize |
| `math_animator` | `deeptutor/capabilities/math_animator.py` | Generate Manim animation scripts |
| `visualize` | `deeptutor/capabilities/visualize.py` | SVG / Chart.js / Mermaid / HTML generation |

All capabilities implement `BaseCapability` from `deeptutor/core/capability_protocol.py`.

---

## Core Protocols

### `UnifiedContext` (`deeptutor/core/context.py`)

A single dataclass shared across all capabilities and tools. Contains:

- Conversation history
- Knowledge base references
- Persistent memory
- Tool & capability configuration
- Language/locale settings

### `StreamEvent` (`deeptutor/core/stream.py`)

Async events emitted during processing:

- `chunk` — Streaming text token
- `stage_start` / `stage_end` — Capability stage lifecycle
- `result` — Final structured output
- `error` — Error with traceback

### `StreamBus` (`deeptutor/core/stream_bus.py`)

Fan-out broadcaster: multiple consumers (WebSocket client, CLI renderer) subscribe to a single stream of `StreamEvent` objects.

---

## Runtime & Registry

### `ChatOrchestrator` (`deeptutor/runtime/orchestrator.py`)

Main entry point. Responsibilities:

1. Receive a user message and `UnifiedContext`
2. Route to the active Capability
3. Manage tool selection within the capability
4. Emit events via `StreamBus`

### Registries (`deeptutor/runtime/registry/`)

- **`ToolRegistry`** — Auto-discovers all `BaseTool` subclasses at startup
- **`CapabilityRegistry`** — Auto-discovers all `BaseCapability` subclasses and plugins declared in `manifest.yaml`

---

## Services Layer

### LLM Provider Abstraction (`deeptutor/services/llm/`)

| Module | Role |
|---|---|
| `client.py` | Unified `LLMClient` handling provider differences |
| `cloud_provider.py` | Adapters for OpenAI, Anthropic, DeepSeek, etc. |
| `local_provider.py` | Ollama, LM Studio, vLLM runners |
| `config.py` | Provider configuration & context window lookup |
| `error_mapping.py` | Provider-specific error normalisation |
| `multimodal.py` | Vision model integration |

### Knowledge Base (`deeptutor/knowledge/`)

- LlamaIndex-based RAG pipeline
- Parses PDF, DOCX, XLSX, PPTX, Markdown, text, code
- Multi-provider embedding management
- Index versioning with drift detection & re-indexing

### Multi-User (`deeptutor/multi_user/`)

- Per-user workspace isolation under `multi-user/<uid>/`
- bcrypt-hashed credential storage
- Admin grant system (models, KBs, skills per user)
- Audit logging to `usage.jsonl`
- Optional PocketBase sidecar for OAuth/social login

---

## Frontend Architecture (`web/`)

Built with **Next.js 16 (App Router)** and **React 19**.

```
web/
├── app/
│   ├── (auth)/         # /login, /register
│   ├── (admin)/        # /admin/users, /admin/settings
│   ├── (workspace)/    # /chat, /co-writer, /book, /space
│   └── (utility)/      # /settings, /about
├── components/         # Feature UI components
├── hooks/              # WebSocket, streaming, upload hooks
├── lib/                # API clients (api.ts, book-api.ts, admin-api.ts)
├── context/            # React Context providers
├── i18n/               # next-i18next configuration
└── locales/            # Translation files (10+ languages)
```

Communication with the backend uses:

- **WebSocket** `/api/v1/ws` — Streaming chat responses
- **REST** — Session CRUD, KB management, auth, admin

---

## Data Flow: Single Chat Turn

```
User types message
        │
        ▼
WebSocket /api/v1/ws  (deeptutor/api/routers/unified_ws.py)
        │
        ▼
ChatOrchestrator.run(context)
        │
        ├─► active Capability selected (e.g. deep_solve)
        │         │
        │         ├─ Stage 1: plan()  ──► LLMClient ──► StreamEvent(chunk)
        │         ├─ Stage 2: reason() ─► Tool calls (rag_tool, web_search)
        │         ├─ Stage 3: write()  ─► LLMClient ──► StreamEvent(chunk)
        │         └─ Stage 4: verify() ─► StreamEvent(result)
        │
        ▼
StreamBus.broadcast(event)
        │
        ▼
WebSocket → React UI (streaming tokens rendered in real time)
```

---

## Deployment

### Docker (Production)

Multi-stage build:

1. **Node.js 22** — Builds Next.js frontend (standalone output)
2. **Python 3.11** — Installs backend, copies built frontend

```yaml
# docker-compose.yml services
deeptutor:    # All-in-one backend + frontend
pocketbase:   # Optional auth sidecar
```

### Volumes

| Container Path | Host Path | Contents |
|---|---|---|
| `/app/data/user/` | `./data/user/` | Settings, workspace, sessions |
| `/app/data/memory/` | `./data/memory/` | SUMMARY.md, PROFILE.md |
| `/app/data/knowledge_bases/` | `./data/knowledge_bases/` | Documents & indices |
