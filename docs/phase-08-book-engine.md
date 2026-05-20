# Phase 08 — Book Engine: Turning a Knowledge Base into a Structured Book

**Difficulty:** Intermediate | **Time:** ~3 hours | **Goal:** Understand how the Book Engine pipeline turns user intent + source material into a fully compiled, interactive book — and how every piece of the system fits together.

---

## 1. What the Book Engine Is and Why It Replaced Guided Learning

Before v1.2.0, DeepTutor had a **Guided Learning** module. It produced flat, linear lesson sequences: a list of Q&A steps driven by a single LLM call. It worked, but it had two hard limits:

- **Not extensible:** Adding a new content type (say, a timeline or a force-directed graph) required rewriting the module from scratch.
- **Not rich enough:** Real learning content needs quizzes with grading, code blocks with syntax highlighting, flash cards with flip animations, deep-dive sections, and visual figures — all in one document.

The **Book Engine** (v1.2.0+) replaced Guided Learning entirely. It treats a book as a tree of typed blocks. Each block type has its own dedicated generator. Adding a new block type means adding one file under `deeptutor/book/blocks/` and one YAML prompt under `deeptutor/book/prompts/` — nothing else changes.

In DeepTutor v1.3.10, the Book Engine is the primary long-form learning artifact. It lives under `deeptutor/book/`.

---

## 2. The 5-Stage Pipeline

A book does not generate in one shot. It goes through five sequential stages, each building on the output of the previous one.

```
User intent + KB name
         │
         ▼
┌────────────────────┐
│   Stage 1          │
│   IDEATION         │  LLM proposes a book outline from intent + source material
│   (Ideation agent) │
└────────┬───────────┘
         │  BookProposal (title, chapter list, learning objectives)
         ▼
┌────────────────────┐
│   Stage 2          │
│   SOURCE           │  Deep RAG retrieval over the KB
│   EXPLORATION      │  KB health check runs here (see §7)
│   (SourceExplorer) │
└────────┬───────────┘
         │  SourceMap (per-chapter evidence bundles)
         ▼
┌────────────────────┐
│   Stage 3          │
│   SPINE SYNTHESIS  │  Merges proposal + sources into the canonical
│   (SpineSynthesiz) │  Book → Spine → Chapter → Page tree
└────────┬───────────┘
         │  Spine JSON (persisted to storage)
         ▼
┌────────────────────┐
│   Stage 4          │
│   PAGE PLANNING    │  Designs each page as an ordered list of typed blocks
│   (PagePlanner)    │
└────────┬───────────┘
         │  Block manifest per page
         ▼
┌────────────────────┐
│   Stage 5          │
│   BLOCK            │  BookCompiler dispatches each block to its generator
│   COMPILATION      │  Blocks compile in parallel (background queue)
│   (BookCompiler)   │  placeholder blocks shown in UI while waiting
└────────────────────┘
         │
         ▼
  Compiled Book (readable in PageReader UI)
```

Each stage emits WebSocket events so the browser updates in real time (see §6).

### Key entry point

`deeptutor/book/engine.py` — `BookEngine` is the single class you call to start a book. It owns the stage sequencing and delegates to agents and the compiler.

---

## 3. All 14 Block Types

After Stage 4 (Page Planning), each page is a sequence of typed blocks. Stage 5 dispatches every block to a dedicated generator under `deeptutor/book/blocks/`.

| Block type | What it renders | Special behavior |
|---|---|---|
| `text` | Rich paragraph(s) with Markdown | Plain prose, most common block |
| `callout` | Highlighted note/warning/tip box | Has a severity level: info / warning / tip |
| `quiz` | Multiple-choice or short-answer question | **Inline grading** — answer is checked without a round-trip |
| `flash_cards` | Stack of front/back card pairs | **Flip animation** on click; card state persisted per user |
| `code` | Syntax-highlighted code block | Language tag drives highlighting; copyable |
| `figure` | Diagram or chart | **Figure constraint mode** — LLM restricted to svg / chartjs / mermaid; plain HTML is not allowed |
| `deep_dive` | Expandable section for advanced detail | Collapsed by default; toggle to expand |
| `animation` | Step-through visual animation | Steps are JSON-driven; browser renders each frame |
| `interactive` | User-manipulable component | Input controls trigger state updates without a new LLM call |
| `timeline` | Horizontal or vertical event sequence | Events have date, title, description |
| `concept_graph` | Node-link diagram of concepts | Renders as an **interactive force-directed diagram** (D3) |
| `section` | Heading / divider block | Used to group other blocks; has no LLM-generated body |
| `user_note` | Empty editable area for learner notes | Never compiled by the LLM; user fills it in |
| `placeholder` | Spinner shown while block is compiling | Replaced in-place when the real block arrives over WebSocket |

### Notes on special block types

**`figure` constraint mode** (`deeptutor/book/blocks/figure.py`): The generator's system prompt explicitly forbids emitting raw HTML. Only three output formats are accepted: inline SVG, a Chart.js config object, or a Mermaid diagram string. This prevents the figure block from embedding arbitrary markup that would break the page renderer.

**`concept_graph`** (`deeptutor/book/blocks/concept_graph.py`): The LLM outputs a nodes-and-edges JSON structure. The browser receives that JSON and renders it with D3's force simulation. Users can drag nodes. The layout is not pre-calculated server-side.

**`placeholder`** (`deeptutor/book/blocks/placeholder.py`): This is the only block type that contains no LLM-generated content. When the Page Planning stage produces a block manifest, the system immediately emits a `placeholder` block for every entry. As each real block finishes compiling, a `block_ready` WebSocket event carries the replacement content. The UI swaps the placeholder in-place.

**`quiz`** (`deeptutor/book/blocks/quiz.py`): The correct answer and a grading function are embedded in the block data at compile time. When the user submits an answer, the browser grades locally for multiple-choice, or sends the answer to a lightweight endpoint for short-answer grading. No full LLM round-trip is needed for multiple-choice.

---

## 4. Data Model: Book → Spine → Chapter → Page → Block

Defined in `deeptutor/book/models.py`.

```
Book
 ├── id: str
 ├── title: str
 ├── kb_name: str               ← which Knowledge Base was used
 ├── status: BookStatus         ← IDEATING / SPINE_READY / COMPILING / DONE / ERROR
 ├── created_at: datetime
 └── spine: Spine
       ├── description: str
       └── chapters: list[Chapter]
             ├── Chapter
             │     ├── id: str
             │     ├── title: str
             │     ├── summary: str
             │     └── pages: list[Page]
             │           └── Page
             │                 ├── id: str
             │                 ├── title: str
             │                 └── blocks: list[Block]
             │                       └── Block
             │                             ├── id: str
             │                             ├── type: str      ← one of the 14 types
             │                             ├── content: dict  ← type-specific payload
             │                             └── status: BlockStatus
             └── Chapter …
```

All dataclasses use Python `@dataclass`. The `Spine` is serialized to JSON and written to disk by `deeptutor/book/storage.py` after Stage 3 completes. Individual block payloads are appended to the same storage directory as they finish compiling.

### Storage layout

`deeptutor/book/storage.py` creates one directory per book under `data/books/`:

```
data/books/
  {book_id}/
    meta.json          ← Book metadata, status, spine summary
    spine.json         ← Full Spine / Chapter / Page / Block manifest
    blocks/
      {block_id}.json  ← One file per compiled block
```

---

## 5. Parallel Block Compilation

The BookCompiler (`deeptutor/book/compiler.py`) does not compile blocks one at a time. After Stage 4 produces the block manifest, it pushes every block onto a **background priority queue**. Workers pull from the queue and call the appropriate block generator.

```
Page manifest (list of block specs)
         │
         ▼
  BookCompiler.compile_page()
         │
  for each block spec:
         └──► enqueue(block_spec, priority=page_index)
                    │
         ┌──────────┴───────────┐
         ▼          ▼           ▼
   Worker-1    Worker-2    Worker-3   …  (asyncio tasks)
         │          │           │
   generator   generator   generator
    returns     returns     returns
    content     content     content
         │          │           │
         └──────────┼───────────┘
                    ▼
             storage.write_block()
             WebSocket event: block_ready
```

Workers are asyncio tasks, not OS threads. The number of concurrent workers is controlled by `BOOK_COMPILER_WORKERS` in your environment (default: 4).

**Priority:** Earlier pages in the book get lower priority numbers, so they compile first. A user reading Chapter 1 will see blocks appear before Chapter 3 blocks even start.

**`_rag_helpers.py`** (`deeptutor/book/blocks/_rag_helpers.py`): Block generators that need source evidence (e.g., `text`, `deep_dive`, `timeline`) call shared RAG helpers from this module instead of calling `RAGService` directly. This keeps the retrieval logic in one place and lets each generator specify which parts of the `SourceMap` it needs.

---

## 6. WebSocket Fan-Out for Real-Time Progress

`deeptutor/book/streaming.py` — manages a per-book WebSocket channel.

**Endpoint:** `WS /api/v1/book/ws/{book_id}`

Any number of browser tabs (or API clients) can connect to the same `book_id` stream. When a block finishes compiling, the streaming module fans the event out to all connected clients simultaneously.

```
Block generator finishes
         │
         ▼
  BookStreaming.emit(book_id, event)
         │
    ┌────┴────┬─────────┐
    ▼         ▼         ▼
 Client A  Client B  Client C   (all watching the same book)
```

### Event types

| Event | When emitted | Payload |
|---|---|---|
| `stage_start` | Each pipeline stage begins | `{stage: "ideation"}` |
| `proposal_ready` | Stage 1 completes | Full `BookProposal` JSON |
| `spine_ready` | Stage 3 completes | Full `Spine` JSON |
| `page_planned` | Each page's block manifest is ready | `{page_id, block_specs}` |
| `block_ready` | A block finishes compiling | `{block_id, type, content}` |
| `book_done` | All blocks compiled | `{book_id, elapsed_ms}` |
| `error` | Any stage fails | `{stage, message}` |

The browser replaces `placeholder` blocks with real content upon receiving `block_ready`. No page reload is required.

---

## 7. KB Health Check

`deeptutor/book/kb_health.py`

Before the Source Exploration stage begins, `BookEngine` calls `KBHealthChecker.check(kb_name)`. This verifies:

1. The KB exists and is not empty.
2. At least one index version has status `ready` (not `needs_reindex` or `building`).
3. The index was built with the currently configured embedding model (no signature mismatch).

If any check fails, the engine emits an `error` event and halts. The Web UI shows a **BookHealthBanner** warning the user exactly which condition failed and what to do (e.g., "Re-index your KB before creating a book").

**Why it matters:** Book compilation fires many parallel RAG queries. If the KB index is stale or corrupt, all those queries return bad results quietly — the book compiles but its content is hallucinated or empty. The health check catches this before any tokens are spent.

---

## 8. API Endpoints and CLI Commands

### REST API

| Method | Path | Description |
|---|---|---|
| POST | `/api/v1/book/create` | Start a new book (intent + kb_name in body). Returns `book_id`. |
| POST | `/api/v1/book/{book_id}/confirm-proposal` | User approves Stage 1 proposal; pipeline continues to Stage 2. |
| POST | `/api/v1/book/{book_id}/confirm-spine` | User approves the Spine; pipeline continues to Stage 4. |
| POST | `/api/v1/book/{book_id}/compile-page` | Trigger compilation of a specific page on demand. |
| GET | `/api/v1/book/list` | List all books for the authenticated user. |
| GET | `/api/v1/book/{book_id}` | Fetch full book data (spine + all compiled blocks). |
| DELETE | `/api/v1/book/{book_id}` | Delete a book and its storage directory. |
| WS | `/api/v1/book/ws/{book_id}` | Real-time compilation event stream. |

### User confirmation steps

The pipeline does not auto-advance past Stage 1 or Stage 3. The user must call `confirm-proposal` and `confirm-spine` explicitly. This lets the user edit the proposal (rename chapters, remove pages) before the system invests in full compilation.

### CLI

```bash
# Create a book from a KB
deeptutor book create --kb my-kb --intent "Teach me about recursion"

# List all books
deeptutor book list

# Inspect a book (prints spine JSON to stdout)
deeptutor book show {book_id}

# Delete a book
deeptutor book delete {book_id}
```

The CLI connects to the local server over HTTP; it is a thin wrapper over the REST API.

---

## 9. How the Book Engine Differs from ChatOrchestrator

A common question: "Is book generation just another capability routed through `ChatOrchestrator`?"

No. They are parallel subsystems.

```
Incoming request
       │
       ├─── /api/v1/ws ──────► ChatOrchestrator ──► Capability ──► StreamBus
       │                        (real-time chat)
       │
       └─── /api/v1/book/* ──► BookEngine ──────────► BookStreaming
                                (book pipeline)         (per-book WS)
```

| Dimension | ChatOrchestrator | BookEngine |
|---|---|---|
| Entry point | `deeptutor/runtime/orchestrator.py` | `deeptutor/book/engine.py` |
| Streaming | `deeptutor/core/stream_bus.py` | `deeptutor/book/streaming.py` |
| Output | `StreamEvent` tokens for chat UI | `Block` JSON for page renderer |
| Parallelism | Single agentic loop per message | Background queue, many parallel workers |
| Statefulness | Stateless per turn (history in context) | Persistent book directory on disk |
| LLM calls | 1 agentic loop | 4 agents + N block generators (all separate) |

The Book Engine does use `RAGService` internally (via `_rag_helpers.py`), but it never passes a `UnifiedContext` to `ChatOrchestrator`. The two systems share the KB layer and the LLM client, but nothing else.

---

## 10. Web UI Wizard Flow

The front-end walks the user through book creation in four screens:

```
BookCreator
  Step 1: Enter intent + select KB
  Step 2: Review BookProposal → call confirm-proposal
  Step 3: Review Spine in SpineEditor → call confirm-spine

         │
         ▼

SpineEditor
  Drag-and-drop chapter/page reordering
  Rename chapters and pages
  Delete unwanted pages before compilation starts

         │
         ▼

PageReader (compilation in progress + complete)
  Left sidebar: outline navigator (Chapter / Page tree)
  Main area: block renderers (one component per block type)
  Placeholders animate as real blocks arrive over WebSocket

         │  (visible throughout compilation)
         ▼

BookProgressTimeline
  Shows which stage is active, which pages are done, overall % compiled
  Displayed as an overlay or sidebar depending on viewport size
```

---

## 11. Exercises

### Exercise 1 — Create a book from a KB

1. Make sure you have a KB with at least 5 documents indexed and in `ready` status.
2. In the Web UI, navigate to **Books → New Book**. Enter an intent like "Explain the main concepts in this KB to a first-year student."
3. Watch the `BookProgressTimeline`. Note which stage is active and when `spine_ready` fires.
4. Click through the `SpineEditor`. Rename one chapter, delete one page you do not need, then click **Confirm Spine**.
5. Open the browser's Network tab → WS tab. Find the connection to `/api/v1/book/ws/{book_id}`. Watch `block_ready` events arrive. Which blocks finish first?

### Exercise 2 — Inspect the Spine JSON

After confirming the spine, run:

```bash
deeptutor book show {book_id}
```

Examine the output. Answer these questions:
- How many chapters did the SpineSynthesizer produce?
- How many pages total?
- What block types appear most often in the `blocks` list of each page?
- Can you find a `placeholder` block that has not been replaced yet? Re-run the command a minute later — has it changed?

### Exercise 3 — Watch a block compile in real time via WebSocket

Using any WebSocket client (e.g., `websocat`, the browser console, or Postman):

```bash
websocat ws://localhost:8000/api/v1/book/ws/{book_id}
```

1. Start a new book compilation.
2. Watch the raw JSON events stream in. Identify `stage_start`, `spine_ready`, `page_planned`, and `block_ready` events.
3. Pick one `block_ready` event for a `concept_graph` block. Copy the `content` field. What does the nodes-and-edges structure look like?

### Exercise 4 — Trigger a KB health check failure

1. Note your current `EMBEDDING_MODEL` setting.
2. Change `EMBEDDING_MODEL` to a different model name in `.env` (do not re-index).
3. Try to create a new book against that KB.
4. Observe the `BookHealthBanner` in the UI and the `error` event in the WebSocket stream.
5. Restore the original `EMBEDDING_MODEL`. What are your options to fix the mismatch? (Hint: read `deeptutor/services/rag/index_versioning.py`.)

---

## What's Next

**Phase 09** — Memory and Skills: how DeepTutor stores long-term user knowledge and how the Skills system lets the LLM learn new behaviors at runtime without code changes.

---

*Phase 08 of 14 · Intermediate · Option 4 Beginner→Senior Plan*
