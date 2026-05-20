# Phase 13 — Failure Modes & Debugging: When Things Break

**Difficulty:** Senior | **Time:** ~4 hours | **Goal:** Know every common failure mode in DeepTutor v1.3.10, understand root causes, and use the right debugging tool to diagnose and fix each one quickly.

---

## 1. The Debugging Mindset

Most DeepTutor bugs are not random — they fall into a small set of repeating patterns:
- **Config/env mismatch:** the system runs but with the wrong settings
- **Dependency skew:** index built with model A, query uses model B
- **Missing extras:** a Python optional dependency was not installed
- **Silent failures:** background tasks die but the UI shows nothing
- **Protocol edge cases:** CORS, SSL, WebSocket replay, encoding

This phase walks through each known failure mode, then gives you the debugging tools and hands-on exercises to reproduce and fix them.

---

## 2. Known Failure Modes

### 2.1 RAG Returns Wrong Answers / Hallucinations

**Symptom:** The assistant confidently answers questions that are not in your documents, or gives answers that contradict your documents.

**Root causes:**

| Cause | What happens |
|---|---|
| Embedding model mismatch | Index was built with model A. Query runs with model B. The embedding spaces differ, so cosine similarity finds wrong chunks. |
| No ready version for current model | No index version matches the current `EMBEDDING_MODEL`. `rag_tool` returns `needs_reindex` instead of real results. |
| Chunk size too large | Chunks contain multiple unrelated topics. Top-K retrieval returns low-quality passages that dilute the prompt. |

**Diagnosis:**

```bash
# Check the meta.json for every KB version
cat data/knowledge_bases/<kb-name>/version-*/meta.json
```

A healthy `meta.json` looks like:

```json
{
  "embedding_model": "text-embedding-3-small",
  "embedding_dim": 1536,
  "status": "ready",
  "created_at": "2025-11-01T09:00:00Z"
}
```

If `status` is `"indexing"` or `"failed"`, or if `embedding_model` does not match your current `EMBEDDING_MODEL` env var, the index is stale.

**Fix:**

1. Confirm the mismatch:
   ```bash
   grep EMBEDDING_MODEL .env
   # compare with meta.json embedding_model field
   ```
2. Delete the stale version directory and trigger a reindex via the KB API:
   ```bash
   curl -X POST http://localhost:8000/api/v1/kb/<kb-name>/reindex
   ```
3. Watch the task log (see section 4) until `status` becomes `"ready"`.

**Key file:** `deeptutor/services/rag/embedding_signature.py` — produces the signature string that names each version.

---

### 2.2 CORS Errors in the Browser

**Symptom:** The backend returns HTTP 200. The browser console shows:

```
Access to fetch at 'http://localhost:8000/...' from origin 'https://your-domain.com'
has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present.
```

**Root cause:** `AUTH_ENABLED=true` activates stricter middleware. When `CORS_ORIGIN` is not set, the server uses a restrictive default that blocks cross-origin requests. The server processes the request successfully — the block happens in the browser after it reads the response headers.

**Diagnosis:**

Open the browser DevTools → Network tab. Find the failing request. Click it. Under **Response Headers**, check for `Access-Control-Allow-Origin`. If missing or wrong, the env var is the problem.

You can also confirm with curl:

```bash
curl -I -H "Origin: https://your-domain.com" http://localhost:8000/api/v1/health
# Look for: Access-Control-Allow-Origin in the output
```

**Fix:**

```bash
# In .env:
CORS_ORIGIN=https://your-domain.com
```

Restart the server. If you need to allow multiple origins, check whether the config accepts a comma-separated list — see `deeptutor/api/middleware/cors.py`.

**Important:** do not set `CORS_ORIGIN=*` in production when `AUTH_ENABLED=true`. The session cookie will not be sent with wildcard origins in modern browsers.

---

### 2.3 WebSocket Disconnects / Partial Responses

**Symptom:** The assistant's response stops mid-sentence. No error message. The spinner may keep spinning.

**Root cause:** A network drop between the browser and the server interrupts the streaming WebSocket connection. The backend continues generating but the client has disconnected and missed events.

**How DeepTutor handles this:**

Every `StreamEvent` has a monotonically increasing `seq` counter. The `StreamBus` keeps event history for the current turn in memory. When the browser reconnects, it sends `subscribe_turn` with the last `seq` it received:

```json
{ "type": "subscribe_turn", "turn_id": "abc123", "last_seq": 47 }
```

The `StreamBus` replays all events from `seq=48` onward. The browser receives the full response.

**Diagnosis:** Open DevTools → Network → WS tab. Click the WebSocket connection. The Messages panel shows every raw frame. Look for:
- A clean close frame (code 1000 = normal, code 1001 = server going away)
- An abnormal close (code 1006 = no close frame received — network drop)
- The `subscribe_turn` replay frame on reconnect

**Fix for persistent disconnects:**
- Check server-side keep-alive settings in `deeptutor/api/ws/handler.py`
- If running behind a reverse proxy (nginx), increase `proxy_read_timeout` and enable `proxy_buffering off`
- For flaky networks, reduce `STREAM_HISTORY_MAX_EVENTS` to lower memory overhead while still allowing replay

---

### 2.4 Embedding Dimension Errors

**Symptom:** Server logs show something like:

```
ValueError: embedding dimension mismatch: index expects 1536, got 768
```

Or the index fails silently and `meta.json` shows `"status": "failed"`.

**Root causes:**

| Cause | Detail |
|---|---|
| `EMBEDDING_HOST` set to base URL | e.g. `http://localhost:11434` instead of `http://localhost:11434/api/embeddings`. The client hits the wrong endpoint and gets back a response the parser cannot decode as a proper embedding vector. |
| Hardcoded dimension mismatch | A custom adapter hardcodes `dim=1536` but the actual provider returns 768-dimensional vectors. |

**Diagnosis:**

```bash
# Test your embedding endpoint directly
curl -X POST http://localhost:11434/api/embeddings \
  -H "Content-Type: application/json" \
  -d '{"model":"nomic-embed-text","prompt":"test"}'
# Count the elements in the returned embedding array
```

Check the dimension auto-discovery path in `deeptutor/services/rag/embedding_signature.py`. If `EMBEDDING_DIM` is not set in `.env`, DeepTutor probes the endpoint on startup to detect the dimension automatically. If the probe fails (wrong URL), it falls back to a default that may be wrong.

**Fix:**

```bash
# In .env — use the full endpoint path, not just the host
EMBEDDING_HOST=http://localhost:11434/api/embeddings

# Optionally pin the dimension explicitly to skip auto-discovery
EMBEDDING_DIM=768
```

---

### 2.5 ModuleNotFoundError at Startup

**Symptom:** Server fails to start with:

```
ModuleNotFoundError: No module named 'loguru'
# or
ModuleNotFoundError: No module named 'json_repair'
# or
ModuleNotFoundError: No module named 'nio'   (Matrix)
```

**Root cause:** DeepTutor uses optional dependency groups in `pyproject.toml`. The base install (`pip install deeptutor`) omits server-only, TutorBot, and Matrix dependencies.

**Dependency group map:**

| Missing module | Required extras group | Install command |
|---|---|---|
| `loguru`, `json_repair`, `uvicorn` | `server` | `pip install ".[server]"` |
| TutorBot channel modules | `tutorbot` | `pip install ".[tutorbot]"` |
| `nio` (Matrix) | `matrix-e2e` | `pip install ".[matrix-e2e]"` |
| `libolm` (Matrix E2EE) | system package | `apt install libolm-dev` or brew equivalent |

**Fix:**

```bash
# Install all extras at once for a full server deployment
pip install ".[server,tutorbot,matrix-e2e]"

# Or install only what you need
pip install ".[server]"
```

If `libolm` is missing specifically, it is a native library — pip cannot install it:

```bash
# macOS
brew install libolm

# Debian/Ubuntu
sudo apt install libolm-dev
```

After installing `libolm`, reinstall the Python bindings: `pip install ".[matrix-e2e]"`.

---

### 2.6 LLM Provider SSL Errors

**Symptom:**

```
httpx.ConnectError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate
```

**Root cause:** A local or air-gapped LLM endpoint (e.g. Ollama on an internal server, a corporate LLM proxy) uses a self-signed TLS certificate. Python's `httpx` / `requests` reject it by default.

**Fix:**

```bash
# In .env
DISABLE_SSL_VERIFY=true
```

**Hard constraint:** This env var is blocked when `ENVIRONMENT=production`. The code in `deeptutor/core/http_client.py` checks:

```python
if settings.disable_ssl_verify and settings.environment == "production":
    raise ConfigError("DISABLE_SSL_VERIFY is not allowed in production")
```

This is intentional. If you need to run against an internal endpoint in production, install the CA certificate on the host instead:

```bash
# Add your internal CA to the system trust store
# Linux
sudo cp my-internal-ca.crt /usr/local/share/ca-certificates/
sudo update-ca-certificates

# Then point httpx at the system store (default behavior)
```

---

### 2.7 KB Upload Silently Does Nothing

**Symptom:** You upload documents to a KB. The UI shows "Upload complete." But when you ask questions, the KB has no content. No error is visible.

**Root cause:** The document ingestion runs as a background task. Before v1.3.0, if the task failed (e.g., a corrupt PDF, a disk quota error, an embedding API timeout), the failure was swallowed. The UI only tracked upload completion, not ingestion completion.

**Fix (v1.3.0+):** Task logs now stream failure details including the full stack trace. Check them:

```bash
# Via curl — list tasks for a KB
curl http://localhost:8000/api/v1/kb/<kb-name>/tasks

# Stream the log for a specific task
curl http://localhost:8000/api/v1/kb/<kb-name>/tasks/<task-id>/log
```

Or watch in the Web UI: KB detail page → Tasks tab → click a task row to expand its log.

**Common causes of silent ingestion failure:**

- Corrupt or password-protected PDF
- Embedding API rate limit hit mid-batch
- Disk quota exceeded while writing the vector index
- Timeout contacting `EMBEDDING_HOST`

Each of these will now appear in the task log with the Python traceback.

---

### 2.8 Code Block Citation Links Broken

**Symptom:** The assistant's response contains code like `values[0]`. In the rendered output, `[0]` becomes a citation link, breaking the code.

**Example (broken):**

```
values[0]   →   values<a href="#citation-0">[0]</a>
```

**Root cause:** The markdown post-processor runs a citation linkifier regex over the entire response, including inside fenced code blocks. Array index syntax (`[0]`, `[1]`) matches the citation pattern `\[(\d+)\]`.

**Fix (v1.3.10):** Code blocks are now masked before citation rewriting. The pipeline in `deeptutor/formatting/citation_linkifier.py`:

1. Find all fenced code blocks (`` ``` `` ... `` ``` ``) and inline code spans (`` ` `` ... `` ` ``)
2. Replace their content with a placeholder token
3. Run the citation regex on the masked string
4. Restore the original code content

**If you see this bug on an older version:** upgrade to v1.3.10, or apply the masking patch to `deeptutor/formatting/citation_linkifier.py` manually.

---

### 2.9 Windows UnicodeDecodeError on Startup

**Symptom (Windows only):**

```
UnicodeDecodeError: 'gbk' codec can't decode byte 0xef in position 0: illegal multibyte sequence
```

This appears when running `python scripts/start_web.py` on a Windows machine with a GBK or CP936 system locale.

**Root cause:** `scripts/start_web.py` spawns a subprocess and reads its stdout. Before v1.3.0, the read used the system default encoding (GBK on Chinese Windows locales). The subprocess outputs UTF-8 (including the DeepTutor ASCII banner), which is invalid GBK.

**Fix (v1.3.0+):** `scripts/start_web.py` now opens the subprocess pipe with explicit UTF-8 encoding and error replacement:

```python
proc = subprocess.Popen(
    cmd,
    stdout=subprocess.PIPE,
    stderr=subprocess.STDOUT,
    encoding="utf-8",
    errors="replace",   # replace undecodable bytes instead of crashing
)
```

**If you are on an older version:** set the environment variable `PYTHONIOENCODING=utf-8` before running the script, or apply the fix above manually.

---

### 2.10 Book Engine Compilation Stalls

**Symptom:** A Book generation job starts but never completes. No error appears. The progress indicator stops updating.

**Root causes:**

| Cause | Detail |
|---|---|
| KB unhealthy (`needs_reindex`) | The Book Engine tries to run RAG during compilation. If the KB has no ready index version, the RAG call returns `needs_reindex`. The engine waits on a resource that will never become ready. |
| LLM timeout on a specific block type | A `code`, `diagram`, or `deep_solve` block type requires a long LLM generation. If the LLM provider has a lower timeout than expected, that block errors silently and the job stalls. |

**Diagnosis:**

Watch the per-book WebSocket channel. Every book job streams events:

```json
{ "type": "block_event", "block_id": "ch2-p4", "status": "ERROR", "error": "LLM timeout after 60s" }
```

Open DevTools → Network → WS and filter on the book's WebSocket URL. Look for any frame with `"status": "ERROR"`.

For the KB health issue, the `BookHealthBanner` component in the Web UI should display a warning before compilation starts. If it does not appear, check that the KB's `meta.json` has `"status": "ready"` — see section 2.1 above.

**Fix:**

1. If the KB needs reindexing: reindex first (section 2.1), then restart the book job.
2. If the LLM is timing out: increase `LLM_TIMEOUT_SECONDS` in `.env` or switch to a faster provider for compilation.

---

## 3. Debugging Tools Reference

| Tool | What to use it for | How to access |
|---|---|---|
| **Uvicorn logs** | Per-turn log lines, request errors, startup config | Terminal running the server |
| **Task logs** | KB ingestion failures, Book compilation errors | `GET /api/v1/kb/<name>/tasks/<id>/log` |
| **Browser DevTools → Network → WS** | Raw WebSocket frames, reconnect events, `seq` counters | F12 → Network → filter "WS" |
| **Browser DevTools → Console** | CORS errors, JS exceptions, failed fetch calls | F12 → Console |
| **FastAPI /docs** | Test any API endpoint directly without a client | http://localhost:8000/docs |
| **SQLite CLI** | Read `chat_history.db` directly, inspect raw rows | `sqlite3 data/chat_history.db` |
| **`/api/v1/config` endpoint** | Confirm what settings the running server actually sees | `curl http://localhost:8000/api/v1/config` |
| **pytest** | Run integration tests against real DB | `pytest tests/ -x -q` |
| **`deeptutor --debug`** | Verbose CLI output (if flag is supported by your version) | `deeptutor --debug` |

---

## 4. Reading Backend Logs

The backend uses structured logging via `loguru`. Each line is either plain text or JSON, depending on the `LOG_FORMAT` setting. Here is what a **normal turn** looks like:

```
INFO  | orchestrator:handle:42 - turn_start session=abc123 capability=chat
INFO  | rag_tool:search:88   - rag_search kb=my-kb query="what is recursion" top_k=5
INFO  | rag_tool:search:104  - rag_results count=5 top_score=0.91
INFO  | llm_client:stream:67 - llm_start model=gpt-4o tokens_in=1240
INFO  | llm_client:stream:89 - llm_end tokens_out=312 latency_ms=2140
INFO  | orchestrator:handle:61 - turn_end session=abc123 seq_end=47
```

**What to look for in a failing turn:**

```
INFO  | orchestrator:handle:42 - turn_start session=abc123 capability=chat
INFO  | rag_tool:search:88   - rag_search kb=my-kb query="what is recursion" top_k=5
WARNING | rag_service:search:201 - needs_reindex kb=my-kb reason=embedding_model_mismatch
ERROR | capability:chat:134  - rag returned no results, falling back to LLM-only
```

Or for an embedding error:

```
ERROR | embedding_client:embed:45 - request failed: ConnectionRefused http://localhost:11434
ERROR | rag_service:index:88   - index build failed kb=my-kb
```

Key signals:
- `needs_reindex` → go to section 2.1
- `ConnectionRefused` or `SSL` in embedding/LLM lines → sections 2.4 or 2.6
- `task_id` in the log → retrieve full task log via the API (section 2.7)
- `seq_end` not appearing → turn never completed (WebSocket or capability hung)

---

## 5. Using FastAPI /docs for Endpoint Testing

When a UI feature breaks, go to the source: test the endpoint directly.

1. Open http://localhost:8000/docs in the browser.
2. Find the endpoint (e.g., `POST /api/v1/kb/{kb_name}/reindex`).
3. Click "Try it out".
4. Fill in parameters and click "Execute".
5. Read the response body and status code.

This removes the browser client, the JavaScript, and the WebSocket from the picture. If the endpoint returns the right data here but the UI shows nothing, the bug is in the frontend. If the endpoint errors here, the bug is in the backend.

Useful endpoints to know during debugging:

| Endpoint | Use |
|---|---|
| `GET /api/v1/health` | Server alive check |
| `GET /api/v1/config` | What env vars the server loaded |
| `GET /api/v1/kb` | List all KBs and their status |
| `GET /api/v1/kb/{name}/versions` | List index versions + `meta.json` content |
| `POST /api/v1/kb/{name}/reindex` | Trigger reindex |
| `GET /api/v1/kb/{name}/tasks` | List background task history |
| `GET /api/v1/kb/{name}/tasks/{id}/log` | Stream task log |

---

## 6. Reading the SQLite Database Directly

All chat history is stored in `data/chat_history.db`. You can inspect it without any API:

```bash
sqlite3 data/chat_history.db
```

Useful queries:

```sql
-- List all sessions
SELECT session_id, created_at, user_id FROM sessions ORDER BY created_at DESC LIMIT 20;

-- Show the last 5 turns in a session
SELECT seq, role, content, capability FROM turns
WHERE session_id = 'abc123'
ORDER BY seq DESC LIMIT 5;

-- Find turns where RAG was used
SELECT session_id, seq, content FROM turns
WHERE metadata LIKE '%rag_search%'
ORDER BY created_at DESC LIMIT 10;

-- Check for error turns
SELECT session_id, seq, error, created_at FROM turns
WHERE error IS NOT NULL
ORDER BY created_at DESC LIMIT 20;
```

The `metadata` column stores a JSON blob with tool call records, RAG results, token counts, and timing. You can inspect it:

```sql
SELECT json_extract(metadata, '$.rag_results[0].score') AS top_score
FROM turns WHERE session_id = 'abc123' ORDER BY seq DESC LIMIT 1;
```

**When is direct DB access useful?**
- The API is unreachable (server crashed)
- Investigating data integrity after a failed migration
- Checking whether a turn was saved at all (vs. the UI dropping the frame)
- Comparing what was stored vs. what the client received

---

## 7. Watching WebSocket Frames in DevTools

1. Open the browser, go to the DeepTutor Web UI.
2. Open DevTools (F12) → Network tab.
3. Filter by "WS" (WebSocket).
4. Reload the page or start a new chat turn.
5. Click the WebSocket connection row.
6. Click the "Messages" sub-tab.

Each row is one frame. Green arrows = sent from browser. Red arrows = received from server.

**Frame types to recognize:**

| Type field | Meaning |
|---|---|
| `turn_start` | Server acknowledged the new turn |
| `token` | One streamed token chunk |
| `tool_call` | Capability is calling a tool |
| `tool_result` | Tool returned a result |
| `turn_end` | Turn complete, final `seq` included |
| `error` | Something went wrong; read the `message` field |
| `subscribe_turn` | Browser requesting replay from a `seq` |

**To inspect a frame:** click its row. The bottom panel shows the full JSON payload.

**To diagnose a stall:** look at the last frame received before the spinner froze. If it is `tool_call` with no following `tool_result`, the tool is hanging. If it is `token` with no `turn_end`, the LLM stream was cut.

---

## 8. The No-Mocks Testing Principle

DeepTutor's integration tests use a real SQLite database. There are no mock database layers.

**Why no mocks?**

An earlier incident demonstrated the cost: a database migration introduced a subtle column type change. The mocked test layer replicated the old schema in memory. All tests passed. The migration went to production and broke queries that the real database engine handled differently. The bug was invisible until users hit it.

The no-mocks rule means:
- Tests run against a real (temporary) SQLite file, created fresh for each test session
- Migrations are applied to the real file before tests run
- If a migration is broken, the test suite fails immediately — not after deploy
- Test data reflects real constraints (column types, foreign keys, indexes)

**What the tests cover:**

| Area | What is tested |
|---|---|
| KB naming | Valid names, invalid characters, duplicates |
| Index version allocation | New version created on model change, existing version reused on match |
| Embedding dimension | Auto-discovery, explicit override, mismatch detection |
| Provider adapters | OpenAI, Ollama, and custom adapters return correct shape |
| CORS | Headers present/absent based on env config |
| Citation linkifier | Array indexes inside code blocks are not rewritten |
| Matrix dependency split | Matrix modules importable only when `.[matrix-e2e]` is installed |

---

## 9. Running the Test Suite

```bash
# Run all tests, stop on first failure, quiet output
pytest tests/ -x -q

# Run a specific test file
pytest tests/test_rag_versioning.py -x -q

# Run with verbose output (see each test name)
pytest tests/ -v

# Run only tests matching a keyword
pytest tests/ -k "embedding" -v

# Run and show local variables on failure (useful for DB state)
pytest tests/ -x --tb=long -l
```

**Interpreting failures:**

```
FAILED tests/test_rag_versioning.py::test_reindex_on_model_change - AssertionError: expected status='ready', got 'failed'
```

Read the full traceback. The last few lines before `AssertionError` show what the code was doing. Common patterns:

- `AssertionError` on a status field → check the task log output printed in the test
- `sqlite3.OperationalError: no such column` → a migration was not applied; check `alembic upgrade head`
- `httpx.ConnectError` → a test requires a live embedding/LLM endpoint that is not running; check if test is marked `@pytest.mark.integration` and whether you need to set `EMBEDDING_HOST`
- `ImportError` → a test module requires an extras group; install it (section 2.5)

---

## 10. Exercises

These exercises involve deliberately breaking the system. Use a development environment, not production data.

### Exercise A — Trigger and Fix a CORS Error

**Goal:** reproduce the CORS block and fix it.

1. Make sure the server is running with `AUTH_ENABLED=true`.
2. In `.env`, remove or comment out `CORS_ORIGIN`.
3. Restart the server.
4. Open the Web UI from a different origin (or use `curl` with an explicit `Origin` header):
   ```bash
   curl -I -H "Origin: https://test.example.com" http://localhost:8000/api/v1/health
   ```
5. Confirm `Access-Control-Allow-Origin` is missing from the response headers.
6. Open browser DevTools → Console. Confirm the CORS error message.
7. Fix it: add `CORS_ORIGIN=https://test.example.com` to `.env` and restart.
8. Repeat the curl check. Confirm the header is now present.

**Check your understanding:** Why does the server return HTTP 200 even when CORS is broken? Who enforces the CORS policy?

---

### Exercise B — Trigger and Fix an Embedding Model Mismatch

**Goal:** corrupt an index by switching embedding models, observe `needs_reindex`, then recover.

1. Create a test KB with a small document:
   ```bash
   curl -X POST http://localhost:8000/api/v1/kb \
     -H "Content-Type: application/json" \
     -d '{"name": "test-mismatch-kb"}'
   # upload a document via /docs UI
   ```
2. Wait for indexing to complete. Verify `meta.json`:
   ```bash
   cat data/knowledge_bases/test-mismatch-kb/version-1/meta.json
   ```
3. Change the embedding model in `.env`:
   ```bash
   # If it was text-embedding-3-small, change to text-embedding-ada-002 (or vice versa)
   EMBEDDING_MODEL=text-embedding-ada-002
   ```
4. Restart the server. Ask a question against `test-mismatch-kb`.
5. Check the backend log. You should see `needs_reindex reason=embedding_model_mismatch`.
6. Trigger reindex:
   ```bash
   curl -X POST http://localhost:8000/api/v1/kb/test-mismatch-kb/reindex
   ```
7. Watch the task log until `status` is `ready`. Ask the question again.

**Check your understanding:** After reindexing, how many version directories exist under `data/knowledge_bases/test-mismatch-kb/`? Why is the old version kept?

---

### Exercise C — Trigger and Fix a Missing Module Error

**Goal:** reproduce a `ModuleNotFoundError` and fix it with the correct extras group.

1. Create a fresh virtual environment:
   ```bash
   python -m venv /tmp/dt-test-venv
   source /tmp/dt-test-venv/bin/activate
   ```
2. Install only the base package (no extras):
   ```bash
   pip install deeptutor
   ```
3. Try to start the server:
   ```bash
   deeptutor serve
   ```
4. Observe the `ModuleNotFoundError`. Note which module is missing.
5. Install the correct extras group based on the error (section 2.5):
   ```bash
   pip install "deeptutor[server]"
   ```
6. Try to start the server again. Confirm it starts.
7. Deactivate and remove the test venv:
   ```bash
   deactivate
   rm -rf /tmp/dt-test-venv
   ```

**Bonus:** repeat with `.[tutorbot]` omitted to see the TutorBot channel `ImportError`.

---

## 11. What's Next

**Phase 14** — Production Deployment & Scaling: containerization with Docker, reverse proxy configuration, multi-worker uvicorn, persistent storage strategies, and monitoring in production.

---

*Phase 13 of 14 · Option 4 Beginner→Senior Plan*
