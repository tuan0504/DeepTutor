# Phase 03 — Chat + RAG: How Answers Work

**Difficulty:** Beginner | **Time:** ~3 hours | **Goal:** Understand how a user message becomes an answer — and how your documents are used.

---

## 1. The Journey of a Message

Every user message goes through this path:

```
User sends message
       │
       ▼
  WebSocket  (/api/v1/ws)
       │
       ▼
 ChatOrchestrator.handle()
       │
       ├── reads context.active_capability
       │   (or defaults to "chat")
       │
       ▼
  Capability.run(context)
       │
       ▼
  Agentic loop (think → act → observe → respond)
       │
       ├── may call rag_tool.rag_search()
       │          └── RAGService.search()
       │                 └── LlamaIndex pipeline
       │                        └── vector similarity search
       │
       ▼
  StreamBus → WebSocket → Browser
```

---

## 2. UnifiedContext: The Single Dataclass

Every function in DeepTutor receives the same object: `UnifiedContext`.

```python
# deeptutor/core/context.py (simplified)
@dataclass
class UnifiedContext:
    message: str              # the user's raw message
    session_id: str           # which conversation
    active_capability: str    # which capability to use
    knowledge_base: str       # which KB to search
    config_overrides: dict    # per-turn settings
    history: list             # chat history
    attachments: list         # uploaded files
    user_id: str              # for multi-user mode
```

**Why one dataclass?** Every tool and capability receives the same object. No parameter soup. If you add a field to `UnifiedContext`, every part of the system can use it immediately.

---

## 3. ChatOrchestrator: The Router

`deeptutor/runtime/orchestrator.py`

The orchestrator does three things:
1. Resolves `context.active_capability` (defaults to `"chat"`)
2. Fetches the capability from the registry
3. Yields `StreamEvent` objects as the capability produces them

```python
# Simplified — actual file: deeptutor/runtime/orchestrator.py
class ChatOrchestrator:
    async def handle(self, context: UnifiedContext) -> AsyncIterator[StreamEvent]:
        cap_name = context.active_capability or "chat"
        capability = self._cap_registry.get(cap_name)
        async for event in capability.run(context):
            yield event
```

Notice: the orchestrator does **not** know about RAG, tools, or LLMs. It only routes.

---

## 4. The Chat Capability

`deeptutor/capabilities/chat.py` → delegates to `deeptutor/agents/chat/`

The `chat` capability is the simplest one. Its agentic loop:

```
Stage 1: THINKING
  └── LLM reads the message + history and decides what to do

Stage 2: ACTING (if tools needed)
  └── Calls tools (rag_tool, web_search, etc.)

Stage 3: OBSERVING
  └── Reads tool results

Stage 4: RESPONDING
  └── Generates the final answer, streams it to StreamBus
```

The stages and their token budgets are configured in `agents.yaml`. You do not hardcode limits in Python.

---

## 5. Answer Now Fast-Path

Every capability has a bypass. When the user presses "Answer Now":

```
Normal path:   think → act → observe → respond  (~3-10s)
Answer Now:    → respond immediately             (~1s)
```

The orchestrator checks `context.config_overrides["answer_now_context"]`. If set, the capability jumps straight to the RESPONDING stage. The fast-path is capability-specific — `deep_solve` jumps to writing, `deep_question` jumps to generation, etc.

---

## 6. How RAG Works

RAG = Retrieval-Augmented Generation. Instead of relying on the LLM's training data, DeepTutor retrieves real passages from your documents and puts them in the LLM prompt.

### The RAG Pipeline (Step by Step)

```
1. You upload documents → KB is created
                          └── documents are chunked + embedded
                          └── vector index stored in data/knowledge_bases/

2. User asks a question
                          └── question is embedded (same model)
                          └── cosine similarity search finds top-K chunks
                          └── chunks injected into LLM prompt
                          └── LLM answers based on those chunks
```

### The Key Files

| File | Role |
|---|---|
| `deeptutor/tools/rag_tool.py` | Tool wrapper — thin interface for capabilities to call |
| `deeptutor/services/rag/service.py` | `RAGService` — unified entry point |
| `deeptutor/services/rag/factory.py` | Creates the LlamaIndex pipeline |
| `deeptutor/services/rag/smart_retriever.py` | Handles retrieval logic |
| `deeptutor/services/rag/index_versioning.py` | Versioned KB indexes (v1.3.0) |
| `deeptutor/services/rag/embedding_signature.py` | Tracks which embedding model built each index |

### What `rag_search()` Returns

```python
{
    "results": [
        {
            "text": "...the relevant passage...",
            "score": 0.87,
            "source": "my-document.pdf",
            "page": 12
        },
        ...
    ],
    "kb_name": "my-kb",
    "query": "what is recursion"
}
```

The capability injects these passages into the LLM prompt before generating the answer.

---

## 7. Versioned KB Indexes (v1.3.0)

Before v1.3.0, switching embedding models would corrupt your index. Now, each index is versioned by its embedding signature:

```
data/knowledge_bases/
  my-kb/
    raw/                    ← your original documents
    version-1/
      meta.json             ← embedding model, dimensions, status
      index files…
    version-2/
      meta.json             ← different embedding model
      index files…
```

When you change `EMBEDDING_MODEL`, DeepTutor creates a new version instead of overwriting. If you switch back, it reuses the existing version. If no ready version matches, `rag_tool` returns `needs_reindex` instead of failing silently.

---

## 8. StreamBus: Real-Time Streaming

`deeptutor/core/stream_bus.py`

```
Capability produces tokens
         │
         ▼
    StreamBus (async fan-out)
         │
    ┌────┴────┐
    │         │
    ▼         ▼
WebSocket   Any other subscriber
```

**Why fan-out?** The same capability output can feed the WebSocket (browser), a TutorBot channel, and a logging subscriber simultaneously, without the capability knowing about any of them.

Each `StreamEvent` has a `seq` counter. If the WebSocket drops, the browser reconnects and resumes from the last `seq` it received — no tokens are lost.

---

## 9. Reading the Source: Where to Start

For Phase 03, read these files in order:

1. `deeptutor/core/context.py` — understand `UnifiedContext`
2. `deeptutor/runtime/orchestrator.py` — understand routing
3. `deeptutor/capabilities/chat.py` — simplest capability
4. `deeptutor/tools/rag_tool.py` — the tool interface
5. `deeptutor/services/rag/service.py` — actual retrieval logic

Do not try to understand the entire RAG service yet. Focus on the public `search()` method and what it returns.

---

## 10. Exercises

1. **Trace a message manually:** Open `deeptutor/runtime/orchestrator.py`. Find the line where the capability is fetched. Add a `print()` statement (or a breakpoint) and send a message. Confirm the capability name printed matches what you expect.

2. **Upload a document and ask about it:**
   - Go to the Web UI → Knowledge Base → Create KB → Upload a PDF
   - Ask a question whose answer is in the PDF
   - Watch the backend logs — can you see `rag_tool` fire?

3. **Read the `rag_search` return value:** Add a temporary `print(result)` in `rag_tool.py` after `rag_search` returns. What does the result look like for a real query?

4. **Trigger Answer Now:** Find the condition in `orchestrator.py` that checks for `answer_now_context`. How does the capability receive this signal?

---

## What's Next

**Phase 04** — The Tools Layer: how each tool is defined, registered, and called by the LLM.

---

*Phase 03 of 14 · Option 4 Beginner→Senior Plan*
