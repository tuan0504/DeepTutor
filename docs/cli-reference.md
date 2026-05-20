# CLI Reference

The `deeptutor` CLI is built with [Typer](https://typer.tiangolo.com/) and outputs JSON by default for agent integration.

## Installation

```bash
pip install -e ".[cli]"
```

---

## Top-Level Commands

```
deeptutor [OPTIONS] COMMAND [ARGS]...
```

| Command | Description |
|---|---|
| `chat` | Start an interactive REPL session |
| `run` | Run a single prompt non-interactively |
| `kb` | Manage knowledge bases |
| `bot` | Manage TutorBots |
| `session` | Manage chat sessions |
| `notebook` | Manage notebooks |
| `memory` | View or clear persistent memory |
| `plugin` | Manage plugins |
| `config` | Show current configuration |
| `provider` | Manage LLM provider credentials |

---

## `deeptutor chat`

Start an interactive REPL.

```bash
deeptutor chat [OPTIONS]
```

| Option | Description |
|---|---|
| `--session TEXT` | Resume an existing session by ID or name |
| `--kb TEXT` | Attach a knowledge base by name |
| `--cap TEXT` | Set the active capability (`chat`, `deep_solve`, etc.) |
| `--lang TEXT` | Response language (e.g. `en`, `zh`, `ja`) |

### REPL Commands

Once inside the REPL, use slash commands:

| Command | Description |
|---|---|
| `/cap <name>` | Switch active capability |
| `/tool <name>` | Toggle a tool on/off |
| `/kb <name>` | Switch or attach knowledge base |
| `/config` | Show current session config |
| `/history` | Show conversation history |
| `/refs` | Show retrieved references from last turn |
| `/clear` | Clear conversation history |
| `/exit` | Exit the REPL |

---

## `deeptutor run`

Run a single prompt and exit (pipeline-friendly).

```bash
deeptutor run <capability> <prompt> [OPTIONS]
```

```bash
# Examples
deeptutor run chat "What is gradient descent?"
deeptutor run deep_solve "Prove that sqrt(2) is irrational"
deeptutor run deep_research "Latest advances in transformer architectures"
deeptutor run quiz "Generate 5 questions about the French Revolution"
deeptutor run visualize "Draw a bar chart of monthly sales data"
```

| Option | Description |
|---|---|
| `--kb TEXT` | Attach a knowledge base |
| `--lang TEXT` | Response language |
| `--json` | Force JSON output format |
| `--session TEXT` | Save turn to an existing session |

---

## `deeptutor kb`

Manage knowledge bases.

### `deeptutor kb create`

```bash
deeptutor kb create <name> [OPTIONS]
```

| Option | Description |
|---|---|
| `--doc PATH` | Add document(s) at creation time (repeatable) |
| `--embedding TEXT` | Override embedding model |

### `deeptutor kb list`

```bash
deeptutor kb list
```

Lists all knowledge bases with document count and index status.

### `deeptutor kb add`

```bash
deeptutor kb add <name> --doc <path>
```

Add a document to an existing KB. Supported formats: PDF, DOCX, XLSX, PPTX, Markdown, plain text, code files.

### `deeptutor kb search`

```bash
deeptutor kb search <name> <query> [--top-k N]
```

Run a similarity search against the KB.

### `deeptutor kb reindex`

```bash
deeptutor kb reindex <name>
```

Re-embed and re-index all documents in the KB.

### `deeptutor kb delete`

```bash
deeptutor kb delete <name>
```

Delete a knowledge base and all its data.

---

## `deeptutor bot`

Manage autonomous TutorBots.

### `deeptutor bot create`

```bash
deeptutor bot create <name> [OPTIONS]
```

| Option | Description |
|---|---|
| `--soul PATH` | Path to soul/personality YAML file |
| `--kb TEXT` | Attach a knowledge base |
| `--channel TEXT` | Communication channel (`telegram`, `slack`, `discord`, etc.) |

### `deeptutor bot start`

```bash
deeptutor bot start <name>
```

Start a TutorBot (runs in background).

### `deeptutor bot stop`

```bash
deeptutor bot stop <name>
```

Stop a running TutorBot.

### `deeptutor bot list`

```bash
deeptutor bot list
```

List all TutorBots with their status.

---

## `deeptutor session`

Manage chat sessions.

| Subcommand | Description |
|---|---|
| `deeptutor session list` | List all sessions |
| `deeptutor session open <id>` | Open a session in the REPL |
| `deeptutor session rename <id> <name>` | Rename a session |
| `deeptutor session delete <id>` | Delete a session |

---

## `deeptutor notebook`

Manage notebooks (saved conversation exports).

| Subcommand | Description |
|---|---|
| `deeptutor notebook list` | List all notebooks |
| `deeptutor notebook export <id> --format md` | Export to Markdown |
| `deeptutor notebook import <path>` | Import a Markdown file as a notebook |
| `deeptutor notebook delete <id>` | Delete a notebook |

---

## `deeptutor memory`

Manage persistent learning profile and memory.

| Subcommand | Description |
|---|---|
| `deeptutor memory show` | Display current memory (SUMMARY.md + PROFILE.md) |
| `deeptutor memory clear` | Clear all persistent memory |

---

## `deeptutor plugin`

Manage custom plugins (Tools and Capabilities).

| Subcommand | Description |
|---|---|
| `deeptutor plugin list` | List installed plugins |
| `deeptutor plugin install <path>` | Install a plugin from a local directory |
| `deeptutor plugin remove <name>` | Remove a plugin |

---

## `deeptutor config`

Show the current resolved configuration.

```bash
deeptutor config
```

Displays active LLM provider, embedding provider, search provider, ports, auth status, and all registered tools/capabilities.

---

## `deeptutor provider`

Manage OAuth credentials for supported providers.

```bash
deeptutor provider login github-copilot
deeptutor provider login openai-codex
```

---

## Global Options

| Option | Description |
|---|---|
| `--help` | Show help for any command |
| `--version` | Show DeepTutor version |

---

## JSON Output Mode

All commands support structured JSON output for agent pipelines:

```bash
deeptutor run chat "Explain backpropagation" --json
```

Output format:

```json
{
  "capability": "chat",
  "content": "...",
  "refs": [...],
  "tools_used": [...],
  "session_id": "...",
  "turn_id": "..."
}
```
