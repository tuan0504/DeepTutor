# Phase 10 — WebSocket & Session Persistence

**Difficulty:** Intermediate | **Time:** ~3 hours | **Goal:** Understand how DeepTutor maintains a live streaming connection, survives network drops without losing tokens, and persists every conversation turn to a durable store.

---

## 1. Why One Unified WebSocket Endpoint

DeepTutor v1.3.10 exposes a single WebSocket endpoint:

```
ws://your-host/api/v1/ws
```

Earlier designs used separate HTTP endpoints per feature (one for chat, one for deep_research, one for reconnect). That approach forced the browser to manage multiple connection lifecycles and duplicate reconnect logic for each feature. The unified endpoint solves this by making all features speak the same message protocol over a single persistent socket.

Practical consequences for the client:
- One connection to open on page load, one to close on unload.
- One reconnect handler that works for every capability (chat, deep_research, deep_solve, etc.).
- One place in the browser to add auth headers, heartbeat logic, or connection-quality metrics.

---

## 2. The Four Client → Server Message Types

Every message the browser sends is a JSON object with a `"type"` field. There are exactly four types.

### 2.1 `start_turn` — Begin a New Turn

Sent when the user submits a message.

```json
{
  "type": "start_turn",
  "session_id": "sess_abc123",
  "message": "Explain the chain rule with an example.",
  "capability": "chat",
  "knowledge_base": "calculus-kb",
  "config_overrides": {
    "temperature": 0.3
  }
}
```

The server creates a new `TurnRuntimeManager`, builds a `UnifiedContext`, attaches a fresh `StreamBus`, and starts the capability pipeline. The first `StreamEvent` emitted by the bus arrives at the browser within milliseconds.

### 2.2 `subscribe_turn` — Reconnect to an In-Progress Turn

Sent by the browser after it detects a dropped connection and reconnects.

```json
{
  "type": "subscribe_turn",
  "session_id": "sess_abc123",
  "last_seq": 47
}
```

`last_seq` is the highest `seq` the browser received before the drop. The `StreamBus` replays every event whose `seq > last_seq` from its `_history` list, then switches to live delivery. The turn continues as if the drop never happened.

### 2.3 `regenerate` — Regenerate the Last Response

Sent when the user clicks "Regenerate".

```json
{
  "type": "regenerate",
  "session_id": "sess_abc123"
}
```

The server discards the last assistant turn from working memory (not from SQLite), resets the `StreamBus`, and reruns the same capability with the same `UnifiedContext`. The browser receives a fresh stream of events starting from `seq: 0` again.

### 2.4 `cancel_turn` — Cancel the Current Turn

Sent when the user clicks "Stop".

```json
{
  "type": "cancel_turn",
  "session_id": "sess_abc123"
}
```

The server raises `asyncio.CancelledError` inside the running pipeline. `TurnRuntimeManager` catches it cleanly, saves whatever partial content was captured, and closes the `StreamBus`. The browser receives a final `STATUS` event with `content: "cancelled"`.

---

## 3. StreamEvent — The Currency of the Bus

Every piece of data that flows from the server to the browser is a `StreamEvent`.

```python
# deeptutor/core/stream_bus.py
@dataclass
class StreamEvent:
    type: StreamEventType    # CONTENT, TOOL_CALL, TOOL_RESULT, STATUS, ERROR, DONE
    content: str             # token or message content
    seq: int                 # monotonically increasing sequence counter
    metadata: dict           # capability, call_id, call_kind, trace info
```

### The Six Event Types

| `type` | `content` value | Typical use |
|---|---|---|
| `CONTENT` | a streamed token or text chunk | LLM output tokens |
| `TOOL_CALL` | tool name + arguments (JSON string) | LLM is calling a tool |
| `TOOL_RESULT` | tool return value | Result injected back into context |
| `STATUS` | short label like `"thinking"`, `"searching"`, `"cancelled"` | UI spinner / status bar |
| `ERROR` | error message string | Pipeline failure |
| `DONE` | empty string | Turn is complete |

### Why `seq` Matters

`seq` is a monotonically increasing integer, starting at 0 for every new turn. The browser stores the highest `seq` it has received. If the connection drops at `seq: 47`, the browser reconnects and sends `subscribe_turn` with `last_seq: 47`. The `StreamBus` replays events 48, 49, 50… and resumes live delivery from there. Without `seq`, the browser would have to restart the turn entirely or accept a garbled partial response.

---

## 4. Reconnect / Resume — Step by Step

The zero-token-loss reconnect mechanism depends on `seq` and the `StreamBus._history` list.

```
NORMAL FLOW
───────────
Browser ──start_turn──────────────────────────────► Server
                                                        │
                                                   StreamBus created
                                                   _history = []
                                                        │
Server ──StreamEvent(seq=0, type=STATUS)──────────────► Browser  (browser stores last_seq=0)
Server ──StreamEvent(seq=1, type=CONTENT, "The ")─────► Browser  (last_seq=1)
Server ──StreamEvent(seq=2, type=CONTENT, "chain")────► Browser  (last_seq=2)
   ...
   *** NETWORK DROP ***
Server ──StreamEvent(seq=47, type=CONTENT, "rule")────►  [LOST]
Server ──StreamEvent(seq=48, type=CONTENT, " is")─────►  [LOST]
   ...

RECONNECT FLOW
──────────────
Browser ──subscribe_turn { last_seq: 46 }────────────► Server
                                                        │
                                                  StreamBus._history has all events
                                                  replay events where seq > 46:
                                                    → emit seq=47 from history
                                                    → emit seq=48 from history
                                                    → emit seq=49 from history (live)
                                                    → ... continue live
                                                        │
Server ──StreamEvent(seq=47, type=CONTENT, "rule")────► Browser  (resumes seamlessly)
Server ──StreamEvent(seq=48, type=CONTENT, " is")─────► Browser
```

Key detail: `_history` is kept in memory for the lifetime of the turn only. Once `DONE` is emitted and the `StreamBus` is closed, `_history` is garbage-collected. Long-term storage of content happens in SQLite, not in memory.

---

## 5. StreamBus Internals

`deeptutor/core/stream_bus.py`

```
StreamBus
  ├── _subscribers: list[asyncio.Queue]   ← one queue per active WebSocket subscriber
  ├── _history: list[StreamEvent]         ← full event log for this turn
  └── _closed: bool                       ← True after DONE is emitted
```

### Fan-Out Pattern

When the capability emits a token, `StreamBus.emit()` does two things:

```
emit(event)
    │
    ├── append event to _history
    │
    └── for each queue in _subscribers:
            queue.put_nowait(event)
```

Each subscriber (WebSocket handler, logger, TutorBot relay, etc.) reads from its own independent queue. The capability produces once; every subscriber receives independently. This is the fan-out pattern.

### `subscribe()` — History Replay Then Live

```python
# Simplified view of subscribe() behaviour
async def subscribe(self, last_seq: int = -1):
    # Phase 1: replay history
    for event in self._history:
        if event.seq > last_seq:
            yield event

    # Phase 2: live delivery
    queue = asyncio.Queue()
    self._subscribers.append(queue)
    while True:
        event = await queue.get()
        if event is None:          # None = sentinel sent by close()
            break
        yield event
```

### Subscriber Queue Lifecycle

1. `subscribe()` is called → a new `asyncio.Queue` is appended to `_subscribers`.
2. History events are yielded directly (no queue involved).
3. Live events arrive via `queue.get()`.
4. When `StreamBus.close()` is called (after DONE), it puts `None` into every queue.
5. Each subscriber receives `None`, exits the loop, and the queue is garbage-collected.

If a subscriber disconnects mid-turn without sending `cancel_turn`, its queue fills up but does not block `emit()` because `put_nowait()` is used. Overflow raises `QueueFull` which is caught and logged.

---

## 6. Session Persistence

`deeptutor/services/session/`

### The Protocol Interface

```python
# deeptutor/services/session/protocol.py
class SessionStoreProtocol:
    async def get_session(self, session_id: str) -> Session | None: ...
    async def create_session(self, session_id: str, user_id: str) -> Session: ...
    async def append_message(self, session_id: str, role: str, content: str) -> None: ...
    async def get_history(self, session_id: str) -> list[dict]: ...
```

`SessionStoreProtocol` is a duck-typed interface (no `ABC` inheritance required). Any class that implements these four methods is a valid store. This means you can swap SQLite for PocketBase, a remote Postgres, or a test in-memory store without changing `TurnRuntimeManager` or any capability code.

### SQLite Store — Default Backend

`deeptutor/services/session/sqlite_store.py`

```
File: data/chat_history.db

Table: messages
  session_id  TEXT         — which conversation
  role        TEXT         — "user" or "assistant"
  content     TEXT         — full message text
  created_at  TIMESTAMP    — UTC timestamp
```

The CLI and the Web UI use the same `sqlite_store.py`. There is no separate CLI store. If you chat from the CLI and then open the Web UI with the same `session_id`, you see the full history. This is intentional — CLI and Web share a single source of truth.

### PocketBase Store — Optional Sidecar

`deeptutor/services/session/pocketbase_store.py`

> **WARNING: single-user ONLY.** The PocketBase schema has no `role` field on the messages collection and no per-user access rules. All messages from all users are visible to all users. Do not use PocketBase as a session store in any multi-user deployment. It exists for solo developer setups where a local PocketBase sidecar is already running for other reasons.

### Choosing a Backend

Set `SESSION_STORE` in your environment:

```
SESSION_STORE=sqlite        # default — always safe
SESSION_STORE=pocketbase    # solo dev only — see warning above
```

`unified_session_manager.py` reads this variable at startup and instantiates the appropriate class. The rest of the system never imports the store directly.

---

## 7. TurnRuntimeManager

`deeptutor/services/session/turn_runtime.py`

`TurnRuntimeManager` is the coordinator that bridges the WebSocket message, the capability pipeline, and the session store. Its work happens in three phases.

```
WebSocket receives start_turn
         │
         ▼
┌────────────────────────────────────────────┐
│         BEFORE TURN                        │
│  1. Resolve session (create if needed)     │
│  2. Load chat history from SQLite          │
│  3. Build UnifiedContext                   │
│  4. Create fresh StreamBus                 │
└──────────────────┬─────────────────────────┘
                   │
                   ▼
┌────────────────────────────────────────────┐
│         DURING TURN                        │
│  capability.run(context) → AsyncIterator   │
│  for each StreamEvent:                     │
│    - emit to StreamBus                     │
│    - if CONTENT: capture token             │
│      (_should_capture_assistant_content)   │
└──────────────────┬─────────────────────────┘
                   │
         ┌─────────┴──────────┐
    DONE emitted         CancelledError raised
         │                    │
         ▼                    ▼
┌──────────────────┐  ┌─────────────────────┐
│  AFTER TURN      │  │  ON CANCEL          │
│  save assistant  │  │  save partial       │
│  content to      │  │  content (if any)   │
│  SQLite          │  │  close StreamBus    │
│  trigger memory  │  │  emit STATUS cancel │
│  auto-update     │  └─────────────────────┘
└──────────────────┘
```

### `_should_capture_assistant_content()`

Not every `StreamEvent` of type `CONTENT` should be saved. Tool call outputs, intermediate thinking tokens, and status messages must be filtered out. This private method returns `True` only when the event represents a final-answer token that belongs in the conversation history. The exact logic checks `event.metadata["capability"]` and `event.metadata.get("call_kind")` against an allowlist.

### Memory Auto-Update

After saving the assistant turn, `TurnRuntimeManager` fires an async background task that re-reads the updated history and passes it to the memory service. This is what keeps the long-term memory current without blocking the next user message.

---

## 8. Full Data Flow — From Browser to SQLite

```
Browser
  │  (WebSocket frame)
  │  { type: "start_turn", session_id, message, capability, ... }
  │
  ▼
WebSocket handler  (deeptutor/api/ws_handler.py)
  │  dispatches by message["type"]
  │
  ▼
TurnRuntimeManager.run_turn(payload)
  │
  ├── unified_session_manager: resolve / create session
  ├── sqlite_store: load history → list[dict]
  ├── context_builder: build UnifiedContext
  │       └── attaches history, message, capability, KB, user_id, overrides
  ├── StreamBus()  ← new instance per turn
  │
  ▼
ChatOrchestrator.handle(context)
  │
  ▼
capability.run(context) → AsyncIterator[StreamEvent]
  │
  ├── for each event:
  │     StreamBus.emit(event)  → subscriber queues → WebSocket → Browser
  │     if CONTENT: accumulate in assistant_buffer
  │
  ▼
DONE event
  │
  ├── sqlite_store.append_message(session_id, "assistant", assistant_buffer)
  ├── memory_service.update_async(session_id)
  └── StreamBus.close()
```

The user message is saved to SQLite inside `context_builder.py` before the capability runs, so even if the turn crashes the user's message is not lost.

---

## 9. PocketBase Warning — Full Detail

The PocketBase store is mentioned in several config examples and in the README. It is easy to enable by accident. Understand exactly what it lacks before using it anywhere near real users.

| Property | SQLite | PocketBase |
|---|---|---|
| `role` field in messages | YES | NO — messages have no `user`/`assistant` label |
| Per-user access control | YES (path-based) | NO — all records globally readable |
| Multi-user safe | YES | NO |
| Requires sidecar process | NO | YES — PocketBase binary must be running |
| Suitable for production | YES | NO |
| Suitable for solo dev/demo | YES | YES (with caution) |

If you run DeepTutor with `SESSION_STORE=pocketbase` in a multi-user environment, every user can read every other user's chat history, and message roles will be missing, causing the history injection into LLM prompts to malfunction silently.

---

## 10. Exercises

**Exercise 1 — Watch raw WebSocket frames in DevTools**

1. Open the Web UI in Chrome or Firefox.
2. Open DevTools → Network → WS tab (Chrome) or Network → filter by WS (Firefox).
3. Click the `ws` connection entry.
4. Send a chat message.
5. Watch the Frames panel. Identify:
   - The outgoing `start_turn` frame.
   - Incoming `CONTENT` frames with incrementing `seq` values.
   - The final `DONE` frame.

**Exercise 2 — Disconnect mid-stream and reconnect**

1. Start a chat with a long response (ask "explain the history of calculus in detail").
2. While tokens are still streaming, open DevTools → Application → Service Workers (or simply toggle airplane mode on your machine for 2 seconds).
3. Re-enable the connection. Watch the browser reconnect.
4. Confirm the response resumes from where it stopped rather than restarting.
5. In the server logs, find the `subscribe_turn` log line and note the `last_seq` value.

**Exercise 3 — Cancel a `deep_research` turn**

1. Start a `deep_research` turn (a question that triggers web search + synthesis).
2. Click "Stop" before it finishes.
3. In `deeptutor/services/session/turn_runtime.py`, find the `except asyncio.CancelledError` block.
4. Check SQLite (`data/chat_history.db`) with any SQLite viewer. Confirm that a partial assistant message was saved, not an empty one.

---

## What's Next

**Phase 11** — Multi-User Architecture: how `user_id` propagates through `UnifiedContext`, how the path resolver separates each user's knowledge bases and SQLite files, and what the role-based access layer checks before a capability runs.

---

*Phase 10 of 14 · Option 4 Beginner→Senior Plan*
