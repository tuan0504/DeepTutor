# Phase 06 — Prompt YAML: Externalizing Every LLM Prompt

**Difficulty:** Intermediate | **Time:** ~2 hours | **Goal:** Understand how DeepTutor separates all LLM prompt text from Python code using YAML files, how variable substitution works, and how to edit or add prompts without touching source.

---

## 1. Why Prompts Are Externalized

In most LLM applications, prompt strings live inside the Python (or TypeScript) that calls the model. That approach works at first, but breaks down quickly:

- Changing a single word in a prompt requires a code deploy.
- Prompt engineers who do not write Python cannot edit prompts safely.
- Running the same agent in English and Chinese means duplicating Python files.
- A/B testing two phrasings of the same prompt is hard to manage in version control.

DeepTutor v1.3.0 introduced a **Phase 2 migration** that moved every prompt string out of Python and into YAML files. The rule is now absolute:

> **No prompt strings are hardcoded in Python. Every prompt lives in a YAML file.**

The benefit is a clean split of concerns:

```
What the agent DOES  →  Python (logic, flow, tool calls)
What the agent SAYS  →  YAML  (system prompt, user template)
```

If you want the `chat` agent to be more concise, you edit one YAML file. If you want to add Mandarin support to the `visualize` agent, you add one YAML folder. No Python changes in either case.

---

## 2. YAML File Structure

Every prompt YAML has at minimum two keys. Some have additional optional keys.

### Minimum required structure

```yaml
system: |
  You are a helpful assistant. You receive a user question and a conversation
  history. Answer clearly and concisely.

user_template: |
  User message:
  {user_input}

  Conversation history:
  {history_context}
```

### Key definitions

| Key | Required | Purpose |
|---|---|---|
| `system` | Yes | The system prompt. Sent as the `system` role to the LLM. Defines the agent's persona, goals, and output format. |
| `user_template` | Yes | The user-turn template. Contains `{variable}` placeholders that are filled in at call time. |
| `system_fixed` | No | An alternate system prompt used when the agent is in a constrained / "fixed" mode (e.g. strict JSON-only output). |
| `user_template_fixed` | No | An alternate user template used in constrained mode. |

### Real-world example (visualize capability)

```yaml
# deeptutor/agents/visualize/prompts/en/analysis_agent.yaml

system: |
  You are a visualization analyst. Given a user request and conversation history,
  decide the best rendering approach and produce a structured analysis.
  Always respond with valid JSON only — no markdown, no explanation outside the JSON.

user_template: |
  User request:
  {user_input}

  Conversation history:
  {history_context}

  Return JSON:
  {{
    "render_type": "svg" or "chartjs" or "mermaid" or "html",
    "complexity": "simple" or "complex",
    "key_elements": ["element1", "element2"],
    "suggested_title": "A short title for this visualization"
  }}
```

Note the doubled braces `{{` and `}}` in the JSON example. Because Python's `str.format()` uses single braces for substitution, literal brace characters in the template must be escaped by doubling them.

---

## 3. Directory Layout

Prompt YAML files are organized by capability, then by language. The full tree looks like this:

```
deeptutor/
├── agents.yaml                           ← token budgets per stage (not prompts)
│
├── agents/
│   ├── chat/
│   │   └── prompts/
│   │       ├── en/
│   │       │   └── chat_agent.yaml
│   │       └── zh/
│   │           └── chat_agent.yaml
│   │
│   ├── deep_question/
│   │   └── prompts/
│   │       ├── en/
│   │       │   ├── decompose_agent.yaml
│   │       │   └── synthesize_agent.yaml
│   │       └── zh/
│   │           ├── decompose_agent.yaml
│   │           └── synthesize_agent.yaml
│   │
│   ├── deep_solve/
│   │   └── prompts/
│   │       ├── en/
│   │       │   ├── planning_agent.yaml
│   │       │   └── solution_agent.yaml
│   │       └── zh/
│   │           ├── planning_agent.yaml
│   │           └── solution_agent.yaml
│   │
│   ├── deep_research/
│   │   └── prompts/
│   │       ├── en/
│   │       │   ├── query_agent.yaml
│   │       │   └── report_agent.yaml
│   │       └── zh/
│   │           ├── query_agent.yaml
│   │           └── report_agent.yaml
│   │
│   ├── math_animator/
│   │   └── prompts/
│   │       ├── en/
│   │       │   └── animator_agent.yaml
│   │       └── zh/
│   │           └── animator_agent.yaml
│   │
│   └── visualize/
│       └── prompts/
│           ├── en/
│           │   ├── analysis_agent.yaml
│           │   └── render_agent.yaml
│           └── zh/
│               ├── analysis_agent.yaml
│               └── render_agent.yaml
│
├── book/
│   └── prompts/
│       ├── en/
│       │   └── ...
│       └── zh/
│           └── ...
│
└── co_writer/
    └── prompts/
        ├── en/
        │   └── ...
        └── zh/
            └── ...
```

**Pattern to remember:** `deeptutor/agents/<capability>/prompts/<lang>/<agent>.yaml`

A multi-step capability like `deep_question` has multiple YAML files — one per internal agent (decompose, synthesize). A simple capability like `chat` has a single YAML file per language.

---

## 4. How Variable Substitution Works

Variables in `user_template` are filled in at call time by the prompt loader. The mechanism uses Python's `str.format_map()` (which behaves like Jinja2's simple `{{ variable }}` style, but with single braces).

### Substitution flow

```
YAML file (on disk)          Prompt loader             LLM call
─────────────────────        ─────────────             ──────────
user_template: |             load_prompt(              messages=[
  Message: {user_input}  →     "visualize",        →    {"role": "system",
  History: {history_context}   "en",                     "content": <system>},
                               "analysis_agent"          {"role": "user",
                             )                            "content": <filled template>}
                             .fill(                     ]
                               user_input=msg,
                               history_context=hist
                             )
```

### What the loader does

1. At startup, it reads every YAML file into memory and stores the raw template strings indexed by `(capability, lang, agent_name)`.
2. At call time, the capability calls `prompt_loader.fill(...)` with the runtime values.
3. The loader calls `template.format_map(variables)` and returns the filled string.
4. The filled string is passed to the LLM as the user message.

### Example: fill call

```python
# Inside deeptutor/capabilities/visualize.py (simplified)
user_msg = prompt_loader.fill(
    capability="visualize",
    lang=context.lang,           # "en" or "zh"
    agent="analysis_agent",
    user_input=context.message,
    history_context=context.history_text(),
)
```

The `{user_input}` and `{history_context}` placeholders in the YAML are replaced with the actual values before the LLM ever sees them.

### Common variables across agents

| Variable | Meaning |
|---|---|
| `{user_input}` | The user's raw message for this turn |
| `{history_context}` | Formatted conversation history (last N turns) |
| `{tool_results}` | Serialized tool outputs from ACTING stage |
| `{partial_answer}` | Draft answer accumulated so far |
| `{sub_questions}` | JSON list of decomposed sub-questions (deep_question) |
| `{document_context}` | Retrieved document chunks from RAG |

---

## 5. Bilingual Support — `en` vs `zh` Folder Selection

Every YAML file exists in both an `en/` and a `zh/` folder. The language is selected at runtime based on the user's locale, which is stored in `UnifiedContext`:

```python
# Inside any capability (simplified)
lang = context.lang   # "en" or "zh" — set from user session locale
prompt = prompt_loader.fill(
    capability="chat",
    lang=lang,          # selects the folder
    agent="chat_agent",
    user_input=context.message,
    history_context=context.history_text(),
)
```

### How locale is resolved

```
HTTP request arrives
        │
        ▼
Session layer reads Accept-Language header  (or user profile setting)
        │
        ▼
Resolves to "en" or "zh"   (fallback: "en" if unrecognized)
        │
        ▼
Stored in UnifiedContext.lang
        │
        ▼
Every prompt_loader.fill() call uses context.lang
```

The Python capability code is **identical** for both languages. Only the YAML files differ. This means:
- Bug in the logic? Fix the Python once.
- Phrasing off in Chinese? Fix the `zh/` YAML without touching Python or the English prompt.

### Adding a third language (stub approach)

To add French support:

1. Create the `fr/` directory under each `prompts/` folder you need.
2. Copy the English YAML files as starting points.
3. Translate the content.
4. Update the locale resolver to recognize `"fr"` (and not fall back to `"en"`).

No Python changes to any capability file are needed.

---

## 6. agents.yaml — Token Budgets vs Prompt Content

There are two YAML files that control agent behavior. They do very different things:

### agents.yaml (repo root)

Controls **how much** the LLM is allowed to generate at each stage.

```yaml
# agents.yaml
capabilities:

  chat:
    thinking_tokens: 512
    acting_tokens: 1024
    responding_tokens: 2048

  deep_question:
    thinking_tokens: 1024
    acting_tokens: 2048
    responding_tokens: 4096

  visualize:
    thinking_tokens: 512
    acting_tokens: 2048
    responding_tokens: 2048
```

### Prompt YAML files (per-capability, per-language)

Control **what** the LLM is instructed to do and what format the inputs take.

```
agents.yaml              prompt YAMLs
────────────             ─────────────────────────────────────
Token budget             System prompt wording
Max output length        User template format
Per-stage limits         Output format instructions (JSON schema, etc.)
(no text at all)         Examples / few-shot demonstrations
```

### Decision guide

| You want to… | Edit… |
|---|---|
| Make the `deep_research` report longer | `agents.yaml` → increase `responding_tokens` |
| Change the `visualize` agent's JSON output schema | `deeptutor/agents/visualize/prompts/en/analysis_agent.yaml` |
| Make all agents reply in a more formal tone | Each `system` field in relevant prompt YAMLs |
| Stop the `chat` agent from running out of budget | `agents.yaml` → increase `chat.acting_tokens` |
| Add a few-shot example to `deep_solve` | The `user_template` in `deep_solve/prompts/en/planning_agent.yaml` |

---

## 7. How to Edit a Prompt and See the Effect

This is the practical workflow for changing agent behavior via YAML.

### Workflow

```
1. Identify the capability and agent to change
         │
         ▼
2. Open the correct YAML file
   deeptutor/agents/<capability>/prompts/<lang>/<agent>.yaml
         │
         ▼
3. Edit the system or user_template section
         │
         ▼
4. Restart the server   (or hot-reload if implemented)
         │
         ▼
5. Send a test message and observe the new behavior
         │
         ▼
6. If satisfied: commit the YAML
   If not: iterate on step 3
```

### Example: making the visualize agent prefer Mermaid diagrams

Open `deeptutor/agents/visualize/prompts/en/analysis_agent.yaml`.

Find this line in the `system` prompt:

```yaml
system: |
  You are a visualization analyst. Given a user request and conversation history,
  decide the best rendering approach and produce a structured analysis.
```

Change it to:

```yaml
system: |
  You are a visualization analyst. Given a user request and conversation history,
  decide the best rendering approach and produce a structured analysis.
  Prefer Mermaid diagrams over SVG unless the user explicitly requests vector output,
  because Mermaid is easier to edit and version-control.
```

Restart the server. Ask "draw a flowchart of the login process." The agent should now default to `mermaid` as the render type.

### Key rule: no Python changes needed

The capability Python file (`visualize.py`) did not change. The orchestrator did not change. The registry did not change. Only the YAML changed. This is the entire point of the externalization.

---

## 8. How to Add a Prompt for a New Custom Agent

If you followed Phase 05 and created a custom capability, here is how to add its prompt YAML.

### Step 1 — Create the directory

```
deeptutor/agents/my_capability/prompts/en/
deeptutor/agents/my_capability/prompts/zh/
```

### Step 2 — Write the YAML

```yaml
# deeptutor/agents/my_capability/prompts/en/my_agent.yaml

system: |
  You are a specialized assistant for [describe purpose here].
  Always respond in [format].

user_template: |
  User request:
  {user_input}

  Previous conversation:
  {history_context}

  [Add any additional context variables your capability passes]
  {tool_results}
```

### Step 3 — Load it in your capability

```python
# deeptutor/capabilities/my_capability.py

class MyCapability(BaseCapability):

    async def run(self, context: UnifiedContext) -> AsyncIterator[StreamEvent]:
        ...
        # Fill the prompt at call time
        user_msg = prompt_loader.fill(
            capability="my_capability",
            lang=context.lang,
            agent="my_agent",
            user_input=context.message,
            history_context=context.history_text(),
            tool_results=json.dumps(tool_outputs),
        )

        # Pass to LLM
        response = await llm_client.complete(
            system=prompt_loader.system("my_capability", context.lang, "my_agent"),
            user=user_msg,
        )
```

### Step 4 — Add a Chinese translation

Copy `en/my_agent.yaml` to `zh/my_agent.yaml` and translate the `system` and `user_template` text. The `{variable}` placeholders stay exactly the same — only the surrounding natural-language text is translated.

### Step 5 — Add token budgets to agents.yaml

```yaml
capabilities:
  my_capability:
    thinking_tokens: 512
    acting_tokens: 1024
    responding_tokens: 2048
```

---

## 9. Exercises

### Exercise 1 — Find the chat capability's system prompt

**Task:** Locate the English system prompt for the `chat` capability.

Steps:
1. Navigate to `deeptutor/agents/chat/prompts/en/`.
2. Open `chat_agent.yaml`.
3. Read the `system` field. What is the agent told about its role?
4. Open `deeptutor/agents/chat/prompts/zh/chat_agent.yaml`. Compare the structure. Are the variable names the same? (They must be.)

**What to confirm:** Both files have identical `{variable}` placeholders. Only the surrounding text differs.

---

### Exercise 2 — Edit the visualize analysis_agent system prompt

**Task:** Add an instruction to the `visualize` analysis agent telling it to prefer `chartjs` for any request containing numerical data.

Steps:
1. Open `deeptutor/agents/visualize/prompts/en/analysis_agent.yaml`.
2. Append to the `system` field: `"When the user's request involves numerical data (percentages, counts, measurements), prefer render_type: chartjs over other options."`
3. Restart the server.
4. Send the message: "Show the distribution of students across 5 grade levels: 120, 145, 133, 98, 111."
5. Confirm the `render_type` in the response is `chartjs`.

**What to observe:** The response JSON now says `"render_type": "chartjs"` instead of whatever it chose before.

---

### Exercise 3 — Add a new language stub (French)

**Task:** Create a minimal French prompt stub for the `chat` capability without changing any Python.

Steps:
1. Create directory `deeptutor/agents/chat/prompts/fr/`.
2. Copy `deeptutor/agents/chat/prompts/en/chat_agent.yaml` to `deeptutor/agents/chat/prompts/fr/chat_agent.yaml`.
3. In the copy, change the `system` field to French. Example:
   ```yaml
   system: |
     Tu es un assistant pédagogique. Tu reçois une question et un historique de conversation.
     Réponds clairement et de façon concise en français.
   ```
4. Keep all `{variable}` placeholders identical.
5. In the locale resolver (find it by searching for `"zh"` in `deeptutor/`), add `"fr"` as a recognized locale.
6. Test by setting `Accept-Language: fr` in a request.

**What to confirm:** The agent responds in French without any capability Python changes.

---

## 10. Summary Table

| Concept | Location | Changed how often |
|---|---|---|
| Prompt system text | `deeptutor/agents/<cap>/prompts/<lang>/<agent>.yaml` → `system` | Frequently — prompt tuning |
| Prompt user template | Same file → `user_template` | Occasionally — adding context |
| Token budgets | `agents.yaml` → `<capability>.<stage>_tokens` | Rarely — only when hitting limits |
| Bilingual content | Separate `en/` and `zh/` YAML folders | When adding/fixing translations |
| Agentic logic / flow | `deeptutor/capabilities/<capability>.py` | Rarely — only structural changes |

---

## What's Next

**Phase 07 — Knowledge Base & Embeddings:** how DeepTutor indexes documents into a vector store, how `rag_tool` retrieves relevant chunks at query time, and how to add new documents to the knowledge base.

---

*Phase 06 of 14 · Intermediate · Option 4 Beginner→Senior Plan*
