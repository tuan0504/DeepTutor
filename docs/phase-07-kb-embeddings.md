# Phase 07 — Knowledge Base & Embeddings

**Difficulty:** Intermediate | **Time:** ~3 hours | **Goal:** Understand how documents become searchable knowledge — from upload through chunking, embedding, versioned indexing, and retrieval.

---

## 1. What a Knowledge Base Is in DeepTutor

A Knowledge Base (KB) is not a database table. It is a directory on disk:

```
data/knowledge_bases/
  my-kb/
    raw/          ← your original uploaded files, untouched
    version-1/    ← LlamaIndex vector index built with embedding model A
    version-2/    ← LlamaIndex vector index built with embedding model B
```

Each `version-N/` subdirectory is a self-contained LlamaIndex index. Multiple versions can exist simultaneously. The version that matches the current `EMBEDDING_MODEL` is the one used at query time.

The KB name is whatever string you choose at creation time (e.g., `my-kb`, `legal-docs-2024`). It becomes both the directory name and the identifier used in every API call.

**Key source files for this phase:**

| File | Role |
|---|---|
| `deeptutor/knowledge/manager.py` | `KnowledgeBaseManager` — owns the directory, CRUD operations |
| `deeptutor/services/rag/service.py` | `RAGService` — unified entry point for all RAG operations |
| `deeptutor/services/rag/factory.py` | Builds the LlamaIndex pipeline from config |
| `deeptutor/services/rag/index_versioning.py` | Versioned index selection and creation |
| `deeptutor/services/rag/embedding_signature.py` | Tracks embedding model per index version |
| `deeptutor/services/rag/smart_retriever.py` | Retrieval logic and result ranking |
| `deeptutor/services/rag/file_routing.py` | Case-insensitive file type dispatch |

---

## 2. The Full Pipeline: Upload → Retrieve

Every document follows this path before it can be searched:

```
┌─────────────────────────────────────────────────────────────────┐
│  INGEST PHASE                                                   │
│                                                                 │
│  1. Upload                                                      │
│     POST /api/v1/knowledge/{kb_name}/upload                     │
│     └── filename sanitized + normalized                         │
│     └── file saved to  data/knowledge_bases/{kb_name}/raw/      │
│                                                                 │
│  2. Route                                                       │
│     file_routing.py dispatches by extension (case-insensitive)  │
│     └── .pdf  → PDF loader                                      │
│     └── .docx → DOCX loader                                     │
│     └── .xlsx → XLSX loader  … etc.                             │
│                                                                 │
│  3. Chunk                                                       │
│     LlamaIndex splits each document into text nodes             │
│     (chunk size + overlap from config)                          │
│                                                                 │
│  4. Embed                                                       │
│     Each chunk → embedding provider → float vector             │
│     dimensions auto-discovered from provider's first response   │
│                                                                 │
│  5. Index                                                       │
│     Vectors + text stored in LlamaIndex VectorStoreIndex        │
│     Written to  data/knowledge_bases/{kb_name}/version-N/       │
│     meta.json written: embedding_model, dimensions, status      │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  RETRIEVAL PHASE                                                │
│                                                                 │
│  6. Query arrives (from rag_tool or direct API call)            │
│                                                                 │
│  7. Version match                                               │
│     index_versioning.py finds version-N whose meta.json        │
│     matches the current EMBEDDING_MODEL                         │
│     └── no match → return needs_reindex signal (not an error)  │
│                                                                 │
│  8. Embed the query                                             │
│     same embedding provider/model used for indexing            │
│                                                                 │
│  9. Similarity search                                           │
│     smart_retriever.py: cosine similarity, top-K chunks        │
│                                                                 │
│ 10. Return                                                      │
│     [{text, score, source, page}, …]                           │
│     injected into the LLM prompt by the calling capability     │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. Versioned KB Indexes

### Why versioning exists

Before v1.3.0, changing `EMBEDDING_MODEL` silently corrupted the index: new chunks were embedded with model B but the index still contained model A vectors, making similarity scores meaningless. v1.3.0 introduced version directories to prevent this.

### Directory layout and meta.json

```
data/knowledge_bases/
  my-kb/
    raw/
      report.pdf
      slides.pptx
    version-1/
      meta.json
      docstore.json
      index_store.json
      vector_store.json
    version-2/
      meta.json
      docstore.json
      index_store.json
      vector_store.json
```

`meta.json` for every version:

```json
{
  "embedding_model": "text-embedding-3-small",
  "dimensions": 1536,
  "status": "ready",
  "created_at": "2024-11-10T08:22:31Z"
}
```

`status` values:

| Value | Meaning |
|---|---|
| `ready` | Index is built and searchable |
| `building` | Re-index in progress |
| `failed` | Last indexing attempt errored |

### Version selection rules

`deeptutor/services/rag/index_versioning.py` applies these rules in order:

1. Read `EMBEDDING_MODEL` from the current environment.
2. Scan all `version-N/meta.json` files in the KB directory.
3. Find the one whose `embedding_model` field matches.
4. If a matching version exists and its `status` is `ready`, use it.
5. If no match is found, return a `needs_reindex` signal to the caller.

Switching back to a previous model reuses its existing version — nothing is deleted or rebuilt unless you explicitly re-index.

---

## 4. Embedding Dimension Auto-Discovery

DeepTutor does **not** hardcode embedding dimensions (no magic number like 3072). Instead:

1. Before indexing, `embedding_signature.py` sends one probe embedding to the provider.
2. The length of the returned float array is stored as `dimensions` in `meta.json`.
3. All subsequent chunks in that version use the same dimension count.

This means you can switch from `text-embedding-3-small` (1536 dims) to `text-embedding-3-large` (3072 dims) to a custom Ollama model (768 dims) without changing any code or config files beyond the env vars.

---

## 5. EMBEDDING_HOST Must Be a Full URL

This is the most common setup mistake in v1.3.0.

### Wrong (partial path — will fail)

```bash
EMBEDDING_HOST=https://api.openai.com
```

### Correct (full endpoint URL)

```bash
EMBEDDING_HOST=https://api.openai.com/v1/embeddings
```

The v1.3.0 breaking change removed the automatic `/v1/embeddings` suffix that earlier versions appended. Every provider now requires the exact URL that accepts a POST body. If you see an error like `404 Not Found` or `Connection refused` during indexing, check `EMBEDDING_HOST` first.

---

## 6. Supported Embedding Providers

`deeptutor/services/rag/factory.py` dispatches on `EMBEDDING_PROVIDER`:

### OpenAI

```bash
EMBEDDING_PROVIDER=openai
EMBEDDING_HOST=https://api.openai.com/v1/embeddings
EMBEDDING_MODEL=text-embedding-3-small
OPENAI_API_KEY=sk-...
```

### OpenAI-compatible (any provider that speaks the OpenAI embeddings API)

```bash
EMBEDDING_PROVIDER=openai_compatible
EMBEDDING_HOST=https://your-provider.com/v1/embeddings
EMBEDDING_MODEL=your-model-name
OPENAI_API_KEY=your-api-key
```

### Ollama (local, no API key required)

```bash
EMBEDDING_PROVIDER=openai_compatible
EMBEDDING_HOST=http://localhost:11434/v1/embeddings
EMBEDDING_MODEL=nomic-embed-text
```

Note: Ollama uses the `openai_compatible` provider type, not its own type.

### Cohere

```bash
EMBEDDING_PROVIDER=cohere
EMBEDDING_HOST=https://api.cohere.ai/v1/embed
EMBEDDING_MODEL=embed-english-v3.0
COHERE_API_KEY=...
```

### Jina

```bash
EMBEDDING_PROVIDER=jina
EMBEDDING_HOST=https://api.jina.ai/v1/embeddings
EMBEDDING_MODEL=jina-embeddings-v2-base-en
JINA_API_KEY=...
```

### DashScope (Alibaba Cloud)

```bash
EMBEDDING_PROVIDER=dashscope
EMBEDDING_HOST=https://dashscope.aliyuncs.com/api/v1/services/embeddings/text-embedding/text-embedding
EMBEDDING_MODEL=text-embedding-v2
DASHSCOPE_API_KEY=...
```

### SiliconFlow

```bash
EMBEDDING_PROVIDER=siliconflow
EMBEDDING_HOST=https://api.siliconflow.cn/v1/embeddings
EMBEDDING_MODEL=BAAI/bge-large-zh-v1.5
SILICONFLOW_API_KEY=...
```

---

## 7. Re-indexing: When, Why, and How

### When re-indexing is needed

| Trigger | Why |
|---|---|
| You changed `EMBEDDING_MODEL` | New model, no matching version yet |
| You added documents to an existing KB | New files not in current index |
| An indexing attempt previously failed | `status: failed` in meta.json |
| You want to update chunks after config changes | Chunk size or overlap changed |

### The `needs_reindex` signal

When `rag_tool` calls `RAGService.search()` and no ready version matches the current embedding model, the service does **not** raise an exception. It returns:

```python
{
    "needs_reindex": True,
    "kb_name": "my-kb",
    "reason": "No index version found for model 'nomic-embed-text'"
}
```

The calling capability can relay this to the user: "This knowledge base needs to be re-indexed before it can be searched." No silent failure, no corrupted results.

### How to trigger re-indexing

**HTTP API:**

```bash
POST /api/v1/knowledge/{kb_name}/reindex
```

Re-indexing runs in the background. Progress streams via the task channel (same WebSocket task log you see for other long operations). The response is:

```json
{ "task_id": "reindex-my-kb-1699622400", "status": "started" }
```

**CLI:**

```bash
deeptutor kb reindex my-kb
```

Add `--follow` to stream logs in the terminal:

```bash
deeptutor kb reindex my-kb --follow
```

### What happens during re-index

```
POST /reindex received
      │
      ▼
Background task spawned
      │
      ▼
index_versioning.py: determine next version number
      │
      ▼
factory.py: build fresh LlamaIndex pipeline
      │
      ▼
For each file in raw/:
  file_routing.py → loader → chunks → embed → add to index
      │
      ▼
Write version-N/index files
Write version-N/meta.json  { status: "ready" }
      │
      ▼
Task channel: stream completion event
```

The new version directory appears only after indexing completes successfully. If the task fails mid-way, `meta.json` is written with `"status": "failed"` so the bad state is visible.

---

## 8. File Type Support and Filename Sanitization

### Supported file types

`deeptutor/services/rag/file_routing.py` routes by extension, **case-insensitively**:

| Extension(s) | Loader |
|---|---|
| `.pdf` | PDF loader (text + embedded images) |
| `.docx` | DOCX loader |
| `.xlsx` | XLSX loader (all sheets) |
| `.pptx` | PPTX loader (slide text) |
| `.md` | Markdown loader |
| `.txt` | Plain text loader |
| `.png`, `.jpg`, `.jpeg`, `.gif`, `.webp` | Image loader (vision-capable) |

Examples of extensions that all route to the same loader: `.PDF`, `.Pdf`, `.pdf` — all treated identically.

### Filename sanitization

On upload, `KnowledgeBaseManager` in `deeptutor/knowledge/manager.py` applies these transforms before saving to `raw/`:

1. Strip leading/trailing whitespace.
2. Replace spaces with underscores.
3. Normalize Unicode (NFC normalization).
4. Remove characters that are unsafe in file paths (`/`, `\`, `:`, `*`, `?`, `"`, `<`, `>`, `|`).

The sanitized name is what appears in `raw/` and in the `source` field of retrieval results.

### Path-traversal safety

Serving raw files (e.g., `GET /api/v1/knowledge/{kb_name}/files/{filename}`) resolves the full path and confirms it falls strictly under `raw/` before reading. A request for `../../etc/passwd` is rejected with `400 Bad Request`.

---

## 9. KB API Endpoints and CLI Commands

### HTTP API

| Method | Path | Action |
|---|---|---|
| `POST` | `/api/v1/knowledge/{kb_name}` | Create a new KB |
| `GET` | `/api/v1/knowledge` | List all KBs |
| `GET` | `/api/v1/knowledge/{kb_name}` | Get KB info (versions, status) |
| `DELETE` | `/api/v1/knowledge/{kb_name}` | Delete KB and all versions |
| `POST` | `/api/v1/knowledge/{kb_name}/upload` | Upload one or more files |
| `GET` | `/api/v1/knowledge/{kb_name}/files` | List files in raw/ |
| `GET` | `/api/v1/knowledge/{kb_name}/files/{filename}` | Download a raw file |
| `DELETE` | `/api/v1/knowledge/{kb_name}/files/{filename}` | Remove a raw file |
| `POST` | `/api/v1/knowledge/{kb_name}/reindex` | Trigger background re-index |
| `GET` | `/api/v1/knowledge/{kb_name}/versions` | List all versions and their meta.json |

### CLI

```bash
# Create
deeptutor kb create my-kb

# Upload files (one or many)
deeptutor kb upload my-kb report.pdf slides.pptx

# List KBs
deeptutor kb list

# Show versions and status
deeptutor kb info my-kb

# Re-index (background)
deeptutor kb reindex my-kb

# Re-index and follow logs
deeptutor kb reindex my-kb --follow

# Delete
deeptutor kb delete my-kb
```

---

## 10. Exercises

### Exercise 1 — Create a KB and upload two PDFs

```bash
# 1. Create the KB
deeptutor kb create test-kb

# 2. Upload two PDF files
deeptutor kb upload test-kb /path/to/doc1.pdf /path/to/doc2.pdf

# 3. Confirm the raw files are there
ls data/knowledge_bases/test-kb/raw/

# 4. Confirm version-1 was created and is ready
deeptutor kb info test-kb
cat data/knowledge_bases/test-kb/version-1/meta.json
```

Expected `meta.json` output:
```json
{
  "embedding_model": "text-embedding-3-small",
  "dimensions": 1536,
  "status": "ready",
  "created_at": "..."
}
```

### Exercise 2 — Change embedding model and trigger re-index

```bash
# 1. Stop DeepTutor (or change env in .env file)
# Edit .env:
#   EMBEDDING_MODEL=text-embedding-3-large

# 2. Restart DeepTutor

# 3. Try asking a question via the Web UI or CLI
#    The RAG service should return needs_reindex, and the UI should warn you.

# 4. Trigger re-index
deeptutor kb reindex test-kb --follow

# 5. Confirm version-2 appeared
ls data/knowledge_bases/test-kb/
# Expected: raw/  version-1/  version-2/

cat data/knowledge_bases/test-kb/version-2/meta.json
# embedding_model should now be text-embedding-3-large
# dimensions should now be 3072
```

### Exercise 3 — Switch back and observe version reuse

```bash
# 1. Change .env back to:
#   EMBEDDING_MODEL=text-embedding-3-small

# 2. Restart DeepTutor

# 3. Try a question — it should work immediately without re-indexing.
#    version-1 already exists with that model. No new version is created.

# 4. Confirm no version-3 appeared:
ls data/knowledge_bases/test-kb/
# Should still be: raw/  version-1/  version-2/
```

### Exercise 4 — Try an Ollama embedding model locally

```bash
# 1. Pull the model in Ollama:
ollama pull nomic-embed-text

# 2. Set env vars in .env:
#   EMBEDDING_PROVIDER=openai_compatible
#   EMBEDDING_HOST=http://localhost:11434/v1/embeddings
#   EMBEDDING_MODEL=nomic-embed-text

# 3. Re-index your KB:
deeptutor kb reindex test-kb --follow

# 4. Check meta.json — dimensions will likely be 768 (Ollama nomic-embed-text)
cat data/knowledge_bases/test-kb/version-3/meta.json
```

### Exercise 5 — Read the source

Open these files and answer the question listed:

1. `deeptutor/services/rag/index_versioning.py` — Where is the version match decision made? What happens when no match is found?
2. `deeptutor/services/rag/embedding_signature.py` — How does auto-discovery work? What happens on the first call?
3. `deeptutor/services/rag/file_routing.py` — How is case-insensitivity handled for file extensions?
4. `deeptutor/knowledge/manager.py` — Find the sanitization logic. Which characters are stripped?

---

## What's Next

**Phase 08** — The Retrieval Layer: `smart_retriever.py` in depth — hybrid search, re-ranking, score thresholds, and how retrieval results are merged before being injected into the LLM prompt.

---

*Phase 07 of 14 · Option 4 Beginner→Senior Plan*
