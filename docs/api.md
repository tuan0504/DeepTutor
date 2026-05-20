# API Reference

DeepTutor exposes two interfaces: a **WebSocket endpoint** for streaming chat responses and a **REST API** for resource management.

Base URL (default): `http://localhost:8001`

---

## Authentication

When `AUTH_ENABLED=true`, all endpoints require a JWT Bearer token.

### `POST /api/v1/auth/login`

```json
{
  "username": "admin",
  "password": "yourpassword"
}
```

Response:

```json
{
  "access_token": "eyJ...",
  "token_type": "bearer"
}
```

Pass the token in subsequent requests:

```
Authorization: Bearer eyJ...
```

### `POST /api/v1/auth/logout`

Invalidates the current token.

### `POST /api/v1/auth/register` (multi-user mode only)

```json
{
  "username": "newuser",
  "password": "password123"
}
```

---

## WebSocket: Streaming Chat

### `WS /api/v1/ws`

All chat interactions go through this WebSocket endpoint. Connect once per session and send/receive JSON messages.

#### Connect

```js
const ws = new WebSocket("ws://localhost:8001/api/v1/ws");
```

With auth:

```js
const ws = new WebSocket("ws://localhost:8001/api/v1/ws?token=eyJ...");
```

#### Send a message

```json
{
  "type": "chat",
  "session_id": "sess_abc123",
  "capability": "chat",
  "message": "Explain backpropagation",
  "kb": "my_knowledge_base",
  "tools": ["rag_tool", "web_search"],
  "lang": "en"
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `type` | string | Yes | Always `"chat"` |
| `session_id` | string | No | Resume existing session; omit to create new |
| `capability` | string | No | Capability name (default: `"chat"`) |
| `message` | string | Yes | User message |
| `kb` | string | No | Knowledge base name to attach |
| `tools` | array | No | Tool names to enable for this turn |
| `lang` | string | No | Response language code (e.g. `"en"`, `"zh"`) |

#### Receive events (streaming)

The server streams `StreamEvent` objects as JSON lines:

```json
{ "type": "stage_start", "stage": "plan", "capability": "deep_solve" }
{ "type": "chunk", "content": "To prove this, we first..." }
{ "type": "chunk", "content": " need to establish..." }
{ "type": "tool_call", "tool": "rag_tool", "query": "backpropagation" }
{ "type": "tool_result", "tool": "rag_tool", "refs": [...] }
{ "type": "stage_end", "stage": "plan" }
{ "type": "result", "content": "...", "refs": [...], "turn_id": "turn_xyz" }
```

| Event type | Fields | Description |
|---|---|---|
| `stage_start` | `stage`, `capability` | Capability pipeline stage began |
| `stage_end` | `stage` | Capability pipeline stage ended |
| `chunk` | `content` | Streaming text token |
| `tool_call` | `tool`, `query` | Tool was invoked |
| `tool_result` | `tool`, `refs` | Tool returned results |
| `result` | `content`, `refs`, `turn_id` | Final response |
| `error` | `message`, `code` | Error occurred |

---

## REST API

### Sessions

#### `GET /api/v1/sessions`

List all sessions.

```json
[
  { "id": "sess_abc123", "name": "My first chat", "created_at": "2026-05-01T10:00:00Z", "turn_count": 14 }
]
```

#### `GET /api/v1/sessions/{session_id}`

Get session details and conversation history.

#### `POST /api/v1/sessions`

Create a new session.

```json
{ "name": "Optional name" }
```

#### `PATCH /api/v1/sessions/{session_id}`

Rename a session.

```json
{ "name": "New name" }
```

#### `DELETE /api/v1/sessions/{session_id}`

Delete a session and its history.

---

### Knowledge Bases

#### `GET /api/v1/kb`

List all knowledge bases.

#### `POST /api/v1/kb`

Create a knowledge base.

```json
{ "name": "my_docs", "embedding_model": "text-embedding-3-small" }
```

#### `POST /api/v1/kb/{kb_name}/documents`

Upload a document (multipart/form-data).

```
POST /api/v1/kb/my_docs/documents
Content-Type: multipart/form-data

file=@report.pdf
```

Supported formats: `.pdf`, `.docx`, `.xlsx`, `.pptx`, `.md`, `.txt`, and code files.

#### `GET /api/v1/kb/{kb_name}/search`

Semantic search within a KB.

```
GET /api/v1/kb/my_docs/search?q=gradient+descent&top_k=5
```

#### `POST /api/v1/kb/{kb_name}/reindex`

Trigger a full re-index of the KB.

#### `DELETE /api/v1/kb/{kb_name}`

Delete a knowledge base.

---

### Memory

#### `GET /api/v1/memory`

Retrieve the user's persistent memory profile.

```json
{
  "summary": "...",
  "profile": "..."
}
```

#### `DELETE /api/v1/memory`

Clear all persistent memory.

---

### Skills

#### `GET /api/v1/skills`

List all registered Tools and Capabilities.

```json
{
  "tools": ["rag_tool", "web_search", "code_executor", "reason", "brainstorm", "paper_search"],
  "capabilities": ["chat", "deep_solve", "deep_question", "deep_research", "math_animator", "visualize"]
}
```

---

### System

#### `GET /api/v1/health`

Health check.

```json
{ "status": "ok", "version": "1.3.10" }
```

#### `GET /api/v1/system/config`

Returns resolved server configuration (providers, ports, features enabled).

#### `GET /api/v1/system/providers`

List configured LLM and embedding providers.

---

## Admin API (Multi-User Mode)

Available when PocketBase integration is enabled.

#### `GET /api/v1/admin/users`

List all users.

#### `POST /api/v1/admin/users/{user_id}/grants`

Assign resources to a user.

```json
{
  "models": ["gpt-4o", "claude-opus-4-7"],
  "knowledge_bases": ["shared_docs"],
  "capabilities": ["chat", "deep_solve"]
}
```

#### `DELETE /api/v1/admin/users/{user_id}`

Remove a user and their workspace.

---

## Error Format

All errors follow this structure:

```json
{
  "error": {
    "code": "KB_NOT_FOUND",
    "message": "Knowledge base 'my_docs' does not exist."
  }
}
```

Common error codes:

| Code | HTTP Status | Description |
|---|---|---|
| `UNAUTHORIZED` | 401 | Missing or invalid token |
| `FORBIDDEN` | 403 | Token valid but insufficient permissions |
| `KB_NOT_FOUND` | 404 | Knowledge base does not exist |
| `SESSION_NOT_FOUND` | 404 | Session does not exist |
| `UPLOAD_TOO_LARGE` | 413 | File exceeds size limit |
| `UNSUPPORTED_FORMAT` | 415 | File format not supported |
| `PROVIDER_ERROR` | 502 | LLM provider returned an error |
