# Phase 12 — TutorBot & Channels: Persistent Agents in External Platforms

**Difficulty:** Senior | **Time:** ~3 hours | **Goal:** Understand how TutorBot works as a nanobot-based persistent agent, how it connects to external channels (Telegram, Discord, Slack, Matrix, etc.), and how to install, configure, and extend it.

---

## 1. What TutorBot Is — And What It Is Not

DeepTutor has two distinct ways to interact with an LLM:

**ChatOrchestrator (Phases 03–11):**
- Lives inside the HTTP/WebSocket server
- One-shot per request: user sends → orchestrator routes → capability runs → stream closes
- Has no persistent presence — it reacts to web clients
- No concept of "is online" or "is watching a channel"

**TutorBot:**
- A separate, long-running process — a *nanobot*
- Connects to an external channel (Telegram, Discord, Slack, etc.) on startup and stays connected
- Has its own session, memory, and scheduled tasks
- Receives messages from users in the channel and responds in that channel
- Is not a web endpoint — it is never called by an HTTP client

```
DeepTutor Server (HTTP/WS)              TutorBot Process (separate)
┌─────────────────────────┐             ┌────────────────────────────┐
│  WebSocket /api/v1/ws   │             │  Channel adapter           │
│  ChatOrchestrator       │             │  (Telegram / Discord / ...) │
│  Capabilities           │             │                            │
│  RAGService             │             │  TutorBot Agent            │
│  Knowledge Bases        │◄────────────│  (reads same LLM config)   │
│  LLM / Embedding config │             │                            │
└─────────────────────────┘             │  Per-bot workspace         │
                                        │  SOUL.md / TOOLS.md / ...  │
                                        │                            │
                                        │  Cron tasks (croniter)     │
                                        └────────────────────────────┘
```

Both share the same LLM and embedding configuration, but TutorBot is an independent process. Crashing TutorBot does not affect the main server and vice versa.

---

## 2. Supported Channels

| # | Channel | Extra install key | Notes |
|---|---------|-------------------|-------|
| 1 | Telegram | included in `[tutorbot]` | Bot API via python-telegram-bot |
| 2 | Discord | included in `[tutorbot]` | discord.py gateway |
| 3 | Slack | included in `[tutorbot]` | Slack Bolt SDK |
| 4 | Matrix | `[matrix]` or `[matrix-e2e]` | See Section 6 for E2EE split |
| 5 | Feishu / Lark | included in `[tutorbot]` | Feishu Open Platform webhooks |
| 6 | DingTalk | included in `[tutorbot]` | DingTalk robot API |
| 7 | QQ | included in `[tutorbot]` | QQ bot via channel adapter |
| 8 | Socket.IO | included in `[tutorbot]` | Raw Socket.IO for custom clients |

All adapters live in `deeptutor/tutorbot/channels/`. Each adapter is a Python class that implements the channel adapter interface described in Section 7.

---

## 3. How TutorBot Differs from ChatOrchestrator

| Property | ChatOrchestrator | TutorBot |
|----------|-----------------|---------|
| Lifecycle | Per-request (starts and ends with a WebSocket message) | Persistent (runs until the process is stopped) |
| Transport | HTTP / WebSocket | Channel-native (Telegram API, Discord gateway, Slack RTM, etc.) |
| Initiated by | Browser / API client | External channel event (a user sends a message in Telegram, etc.) |
| State between turns | `UnifiedContext` lives only during one handle() call | TutorBot maintains a `Session` object across all turns |
| Identity | Stateless server | Has a personality (`SOUL.md`), a toolset (`TOOLS.md`), and user context (`USER.md`) |
| Scheduling | None — purely reactive | Can run cron tasks via croniter |
| Pattern | Request/Response | Nanobot — lightweight persistent agent |

The nanobot pattern means each TutorBot is intentionally small: one channel, one personality, one set of tools. You run multiple bots for multiple channels rather than one mega-bot.

---

## 4. Per-Bot Workspace

Every TutorBot has its own workspace directory on disk. The path follows this pattern:

```
data/tutorbots/<bot-name>/
    SOUL.md      — personality and identity of the bot
    TOOLS.md     — which tools this bot is allowed to use
    USER.md      — context about the user(s) in this channel
```

These are plain Markdown files, readable and editable by hand.

**SOUL.md** — defines who the bot is:
```markdown
# TutorBot: StudyHelper

You are StudyHelper, a patient tutor specializing in calculus and linear algebra.
You always explain with examples before formulas.
Your tone is friendly and encouraging.
You never give the final answer to a homework problem — always guide step by step.
```

**TOOLS.md** — declares which tools the bot may call:
```markdown
# Allowed Tools

- rag_search           (KB: calculus-kb)
- web_search           (rate-limit: 5/hour)
- memory_read
- memory_write
```

**USER.md** — channel-specific user context, updated by the bot as it learns:
```markdown
# User Context

- User is a second-year engineering student.
- Struggles with integration by parts.
- Prefers worked examples over abstract theory.
- Timezone: UTC+7
```

The per-bot workspace also has read access to the shared memory files written by the main server's memory system:

```
data/tutorbots/<bot-name>/
    SOUL.md
    TOOLS.md
    USER.md
    ── (read-only links to shared memory) ──
    SUMMARY.md    ← can read, written by main server memory skill
    PROFILE.md    ← can read, written by main server memory skill
```

This lets a TutorBot inherit long-term user knowledge accumulated by the server without duplicating storage.

---

## 5. Install — `.[tutorbot]` vs `.[server]`

### Base server install (no TutorBot):

```bash
pip install -e ".[server]"
```

Installs only what the HTTP/WebSocket server needs. Channel SDKs are not present.

### TutorBot install:

```bash
pip install -e ".[tutorbot]"
```

Adds everything in `requirements/tutorbot.txt`:

| Dependency group | Examples |
|-----------------|---------|
| Channel SDKs | python-telegram-bot, discord.py, slack-bolt, feishu-sdk |
| Scheduling | croniter |
| MCP support | mcp>=1.26.0 |
| Transport extras | socks (SOCKS5 proxy for Telegram), msgpack |
| Event bus | already included via tutorbot layer |

**What is NOT in `[tutorbot]`:**
- `loguru` — moved to the server layer in v1.3.0 (available to both)
- `json-repair` — also server layer since v1.3.0

**Install for Matrix without E2EE:**
```bash
pip install -e ".[tutorbot,matrix]"
```
Uses plain `matrix-nio` from `requirements/matrix.txt`. No E2EE.

**Install for Matrix with E2EE:**
```bash
pip install -e ".[tutorbot,matrix-e2e]"
```
See Section 6.

### Dependency layering at a glance:

```
[server]
  ├── loguru
  ├── json-repair
  ├── fastapi, uvicorn
  ├── llama-index, ...
  └── (no channel SDKs)

[tutorbot]  (adds on top of server)
  ├── python-telegram-bot
  ├── discord.py
  ├── slack-bolt
  ├── feishu / dingtalk SDKs
  ├── croniter
  ├── mcp>=1.26.0
  ├── socks, msgpack
  └── socketio

[matrix]    (adds on top of tutorbot)
  └── matrix-nio  (no E2EE)

[matrix-e2e]  (replaces [matrix])
  └── matrix-nio[e2e]  (+ python-olm, needs libolm)
```

---

## 6. Matrix E2EE Split (v1.3.10)

### Why it was split

Before v1.3.10, `[matrix]` pulled in `matrix-nio[e2e]`, which depends on `python-olm`, which requires `libolm` to compile. This build fails on:
- macOS with Python 3.14
- macOS with Apple Clang 21

Rather than block all Matrix users on a C-library build problem, v1.3.10 split Matrix into two optional extras.

### How it works now

**Standard Matrix (no E2EE):**
```bash
pip install -e ".[tutorbot,matrix]"
# uses: requirements/matrix.txt
# installs: matrix-nio  (plain, no E2EE)
```

**Matrix with E2EE:**
```bash
# 1. Install libolm first (required C library)
brew install libolm          # macOS (only works with compatible Python/Clang)
# or
apt install libolm-dev       # Debian/Ubuntu

# 2. Install the e2e extra
pip install -e ".[tutorbot,matrix-e2e]"
# uses: requirements/matrix-e2e.txt
# installs: matrix-nio[e2e]  (+ python-olm)
```

### Enabling E2EE in config

In your TutorBot config file:

```yaml
channel:
  type: matrix
  homeserver: "https://matrix.example.com"
  user_id: "@studybot:example.com"
  access_token: "syt_..."
  e2ee_enabled: true          # requires [matrix-e2e] install
```

### What happens without libolm

If you set `e2ee_enabled: true` but installed only `[matrix]` (no E2EE), TutorBot raises an actionable error at startup — it does not silently fail:

```
TutorBotStartupError: Matrix E2EE is enabled in config but matrix-nio[e2e]
is not installed. Either:
  (a) disable E2EE:  set e2ee_enabled: false
  (b) install E2EE:  pip install -e ".[tutorbot,matrix-e2e]"
                     (requires libolm — see docs/phase-12-tutorbot.md §6)
```

---

## 7. Channel Adapter Pattern

All channel adapters implement the same interface. The relevant directory is `deeptutor/tutorbot/channels/`.

### Directory structure:

```
deeptutor/tutorbot/channels/
    __init__.py
    base.py             ← BaseChannelAdapter (abstract interface)
    telegram.py
    discord.py
    slack.py
    matrix.py
    feishu.py
    dingtalk.py
    qq.py
    socketio.py
```

### The interface (`deeptutor/tutorbot/channels/base.py`):

```python
# Simplified — actual file: deeptutor/tutorbot/channels/base.py
class BaseChannelAdapter(ABC):

    @abstractmethod
    async def connect(self) -> None:
        """Open connection to the channel. Called once at bot startup."""
        ...

    @abstractmethod
    async def disconnect(self) -> None:
        """Close connection. Called on graceful shutdown."""
        ...

    @abstractmethod
    async def send_message(self, chat_id: str, text: str) -> None:
        """Send a text message to a specific chat/channel/room."""
        ...

    @abstractmethod
    async def on_message(self, handler: Callable[[ChannelMessage], Awaitable[None]]) -> None:
        """Register the callback that fires when a user sends a message."""
        ...
```

### How a new channel adapter is added:

1. Create `deeptutor/tutorbot/channels/<new_channel>.py`
2. Subclass `BaseChannelAdapter` and implement the four methods above
3. Add any channel-specific SDK to `requirements/tutorbot.txt`
4. Register the adapter in `deeptutor/tutorbot/channels/__init__.py` under a string key (e.g., `"mattermost"`)
5. The TutorBot agent runtime (`deeptutor/tutorbot/agent/`) discovers adapters by key — no other changes needed

### Message flow through the adapter:

```
External channel (e.g., Telegram)
         │
         │  user sends a message
         ▼
TelegramChannelAdapter.on_message() fires
         │
         │  wraps into ChannelMessage dataclass
         ▼
TutorBot Agent runtime
         │
         ├── looks up session (deeptutor/tutorbot/session/)
         ├── loads SOUL.md / TOOLS.md / USER.md from workspace
         ├── calls LLM via providers layer
         ├── may call tools (RAG, web search, etc.)
         │
         ▼
adapter.send_message(chat_id, response_text)
         │
         ▼
External channel (response appears in Telegram/Discord/etc.)
```

---

## 8. Cron / Scheduled Tasks

TutorBot bots can run scheduled tasks independently of user messages. The scheduler lives in `deeptutor/tutorbot/cron/` and is backed by `croniter`.

### Declaring a cron task in config:

```yaml
# tutorbot config file for your bot
cron_tasks:
  - name: daily_summary
    schedule: "0 9 * * *"         # 9:00 AM every day (croniter syntax)
    skill: send_daily_summary
    kwargs:
      channel_id: "-1001234567890"

  - name: hourly_keepalive
    schedule: "0 * * * *"         # every hour
    skill: heartbeat_check
```

### How the cron runtime works:

```
deeptutor/tutorbot/cron/scheduler.py
         │
         │  on startup: reads cron_tasks from bot config
         │  builds croniter objects for each task
         │
         ▼
CronScheduler.run() loop
         │
         ├── checks next fire time for all tasks
         ├── sleeps until next fire
         │
         ▼
task fires → TutorBot.run_skill(skill_name, kwargs)
         │
         ▼
skill executes (e.g., generates summary, sends to channel)
```

The `deeptutor/tutorbot/heartbeat/` sub-module provides a simple keepalive that pings the channel adapter to detect dropped connections and reconnect automatically.

---

## 9. MCP (Model Context Protocol) Support

TutorBot supports MCP servers as external tool providers. This is part of the `[tutorbot]` layer:

```
requirements/tutorbot.txt
  ...
  mcp>=1.26.0
  ...
```

### What MCP enables:

A TutorBot can connect to an external MCP server and expose its tools just like built-in tools. This lets you run specialized tooling (a database MCP server, a file-system MCP server, a custom API MCP server) without modifying TutorBot's Python source.

### Configuring an MCP server for a bot:

```yaml
# tutorbot config
mcp_servers:
  - name: my_db_tools
    transport: stdio
    command: ["python", "-m", "my_mcp_server"]

  - name: remote_api
    transport: sse
    url: "http://localhost:8765/sse"
```

Once declared, the tools offered by the MCP server appear in `TOOLS.md` under an `mcp:` prefix:

```markdown
# Allowed Tools

- rag_search
- mcp:my_db_tools/query_records
- mcp:remote_api/lookup_student
```

The MCP integration code lives in `deeptutor/tutorbot/providers/` alongside the LLM and embedding provider adapters.

---

## 10. Key Directories — Full Map

```
deeptutor/tutorbot/
    __init__.py
    agent/
        runtime.py          ← TutorBot main agent loop
        skills.py           ← skill dispatcher
        memory.py           ← reads/writes per-bot workspace files
    channels/
        base.py             ← BaseChannelAdapter interface
        telegram.py
        discord.py
        slack.py
        matrix.py
        feishu.py
        dingtalk.py
        qq.py
        socketio.py
    bus/
        event_bus.py        ← internal async event bus (fan-out)
    cron/
        scheduler.py        ← croniter-backed task scheduler
    heartbeat/
        keepalive.py        ← connection health + reconnect logic
    providers/
        llm.py              ← LLM access (shared config with main server)
        embedding.py        ← embedding access
        mcp.py              ← MCP client integration
    session/
        session.py          ← per-bot session state
        store.py            ← persistence layer for sessions
    skills/
        memory/             ← built-in memory read/write skills
        skill-creator/      ← dynamic skill creation at runtime
    templates/
        *.jinja2            ← message templates (e.g. daily summary format)
```

---

## 11. Exercises

### Exercise 1 — Start a Telegram TutorBot

1. Create a Telegram bot via @BotFather and get a token.

2. Create a bot config file at `data/tutorbots/study-helper/config.yaml`:
   ```yaml
   name: study-helper
   channel:
     type: telegram
     token: "YOUR_TELEGRAM_BOT_TOKEN"
   workspace: data/tutorbots/study-helper
   llm:
     inherit_from_server: true    # use main server's LLM config
   ```

3. Install TutorBot dependencies:
   ```bash
   pip install -e ".[tutorbot]"
   ```

4. Start the TutorBot process:
   ```bash
   python -m deeptutor.tutorbot.agent.runtime --config data/tutorbots/study-helper/config.yaml
   ```

5. Open Telegram, find your bot, and send `/start`. The bot should reply.

### Exercise 2 — Inspect the Per-Bot Workspace

After sending a few messages:

```bash
ls data/tutorbots/study-helper/
# Expected output:
# config.yaml   SOUL.md   TOOLS.md   USER.md
```

Read each file:
- Does `SOUL.md` reflect a default personality? Edit it — change the name or tone — then restart the bot. Verify the response style changes.
- Check `USER.md` after several messages. Does it contain anything the bot learned about you?

### Exercise 3 — Send a Message and Trace the Path

1. Open `deeptutor/tutorbot/agent/runtime.py`.
2. Find where the agent calls `adapter.send_message()`.
3. Add a temporary `print(f"[TRACE] sending: {text[:80]}")` before the send call.
4. Send a message in Telegram. Confirm the trace appears in your terminal.
5. Remove the `print()` when done.

### Exercise 4 — Add a Cron Task

1. Edit `data/tutorbots/study-helper/config.yaml` and add:
   ```yaml
   cron_tasks:
     - name: test_reminder
       schedule: "* * * * *"      # every minute (for testing only)
       skill: send_message
       kwargs:
         text: "Reminder: time to study!"
   ```

2. Restart the TutorBot. After one minute, you should receive the reminder message in Telegram.

3. Change the schedule to something sensible (e.g., `"0 18 * * *"` for 6 PM daily). Restart.

4. Verify the next scheduled fire time appears in the startup logs from `deeptutor/tutorbot/cron/scheduler.py`.

---

## What's Next

**Phase 13** — Production Deployment: reverse proxy configuration (Nginx/Caddy), Docker Compose layout, environment variable management, SSL/TLS, health checks, and rolling restarts for both the main server and TutorBot processes.

---

*Phase 12 of 14 · Option 4 Beginner→Senior Plan*
