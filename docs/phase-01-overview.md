# Phase 01 — What Is DeepTutor?

**Difficulty:** Beginner | **Time:** ~2 hours | **Goal:** Build a mental map before touching any code.

---

## 1. The One-Line Pitch

DeepTutor is an **agent-native intelligent learning companion** — it uses LLMs and RAG to answer questions about your own documents, teach you new topics, and run multi-step reasoning tasks, all through a unified chat interface.

> Think of it as "ChatGPT + your files + a customizable teaching agent" running fully on your own server.

---

## 2. Why Does It Exist?

Most LLM apps are chat wrappers. DeepTutor is designed around three problems they don't solve well:

| Problem | DeepTutor's Answer |
|---|---|
| LLMs hallucinate facts | RAG grounds answers in your documents |
| One-shot Q&A is shallow | Multi-step Capabilities (deep solve, research, etc.) |
| Teaching style is fixed | Skills system lets you author a custom persona |

---

## 3. The Three Entry Points

Users can interact with DeepTutor in three ways:

```
Web App (browser)  ──┐
CLI (terminal)     ──┤──► Same backend, same features
Python SDK         ──┘
```

This matters because: **everything you learn about the backend applies to all three entry points.**

---

## 4. Two-Layer Plugin Architecture

This is the most important mental model for the whole codebase:

```
Layer 2: Capabilities   (multi-step pipelines, e.g. deep_research)
              ↓  calls
Layer 1: Tools          (single LLM-callable functions, e.g. rag_tool, web_search)
```

- **Tools** = atomic actions. The LLM decides when to call them. Each tool does exactly one thing.
- **Capabilities** = workflows. A capability orchestrates tools across multiple thinking→acting steps.

You cannot understand the code without this distinction. Return to it often.

---

## 5. The 6 Built-In Capabilities

| Capability | What It Does |
|---|---|
| `chat` | Standard conversational Q&A with optional RAG |
| `deep_question` | Socratic decomposition of a complex question |
| `deep_solve` | Step-by-step problem solving with tool use |
| `deep_research` | Multi-source research with a final report |
| `math_animator` | Generates animated math visualizations |
| `visualize` | Produces SVG / ChartJS / Mermaid / HTML diagrams |

All six share the same entry point: `ChatOrchestrator`.

---

## 6. The 6 Built-In Tools

| Tool | What It Does |
|---|---|
| `rag_tool` | Retrieves passages from your Knowledge Base |
| `web_search` | Searches the web (Tavily / SearXNG / Exa / etc.) |
| `code_executor` | Runs Python code in a sandbox |
| `reason` | Forces the LLM to think step-by-step |
| `brainstorm` | Generates structured idea lists |
| `paper_search` | Searches academic papers (Semantic Scholar, etc.) |

---

## 7. Data Flow: One Chat Turn

```
User message
    │
    ▼
ChatOrchestrator  ── picks capability ──►  Capability
                                               │
                                    ┌──────────┘
                                    │  Agentic loop:
                                    │  think → act → observe → respond
                                    │           │
                                    │      calls Tools
                                    │           │
                                    │     (rag_tool, web_search…)
                                    └──────────►│
                                               response
                                                │
                                    StreamBus (async fan-out)
                                                │
                                    WebSocket → Browser
```

**StreamBus** is the async event bus that sends partial results to the browser in real time.

---

## 8. What Powers It

| Layer | Technology |
|---|---|
| LLM providers | OpenAI, Anthropic, Ollama, DeepSeek, Gemini, Azure + 25 more |
| Embeddings | OpenAI, Cohere, Jina, Ollama, DashScope, SiliconFlow + custom |
| Vector store | LlamaIndex (local), with versioned KB indexes |
| Database | SQLite (default) or PostgreSQL |
| Web server | FastAPI + uvicorn |
| Frontend | Next.js (React) |
| Realtime | WebSocket (unified `/api/v1/ws` endpoint) |

---

## 9. Key Numbers (v1.3.10)

- **~200,000 lines** of Python + TypeScript
- **20,000+ GitHub stars**
- **30+ LLM provider bindings**
- **6 capabilities, 6 tools** (extensible via plugin)
- **14 block types** in the Book Engine
- Apache 2.0 license — free for commercial use

---

## 10. Exercises

1. **Draw from memory:** Reproduce the two-layer diagram (Capabilities → Tools) without looking. Label all 6 capabilities and 6 tools.
2. **Predict the path:** For each query below, which capability would handle it?
   - "Explain recursion to me step by step" → ?
   - "Search recent papers on RAG + reasoning" → ?
   - "Make a bar chart of GDP by country" → ?
3. **Map your mental model:** What questions do you still have after reading this? Write them down — they are your reading guide for the next 13 phases.

---

## 11. What's Next

**Phase 02** — Install DeepTutor locally and run your first chat. You will see the entry points in action.

---

*Phase 01 of 14 · Option 4 Beginner→Senior Plan*
