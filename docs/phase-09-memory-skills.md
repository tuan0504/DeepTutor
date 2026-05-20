# Phase 09 — Memory & Skills: Persistent Context and Teaching Personas

**Difficulty:** Intermediate | **Time:** ~2 hours | **Goal:** Understand DeepTutor's two-layer persistent context system — the shared Memory files that follow the user everywhere, and the Skills files that reshape the teaching persona on demand.

---

## 1. Why Persistent Context Matters

Every LLM call is stateless. Without persistence, DeepTutor forgets who you are, what you have already learned, and how you prefer to be taught the moment the session ends. The Memory system solves the first problem; the Skills system solves the second.

```
Problem                           Solution
──────────────────────────────    ──────────────────────────────────────────
LLM forgets you between sessions  Memory: SUMMARY.md + PROFILE.md injected
                                           into every system prompt
LLM default persona feels generic Skills: SKILL.md body injected verbatim into
                                           the system prompt to reshape behavior
```

Both layers are plain Markdown files that you can read, edit, and version-control yourself. Neither requires a database.

---

## 2. The Two-File Memory System

Memory lives in two files per user:

```
data/user/memory/
├── SUMMARY.md    ← running summary of the learning journey
└── PROFILE.md    ← user identity, preferences, knowledge levels
```

Service file: `deeptutor/services/memory/service.py`

### 2.1 SUMMARY.md — The Learning Journal

`SUMMARY.md` holds a rolling narrative of what the user has studied, discovered, and accomplished. Think of it as an ever-updating study log written by the LLM on your behalf.

**Typical contents:**
- Topics covered in recent sessions
- Key questions the user asked and how they were resolved
- Concepts the user seems to be struggling with
- Breakthroughs and "aha" moments
- Current learning thread (what the user is working toward)

**Example snippet:**

```markdown
## Session 2025-05-19
- Deep-dived into RAG pipeline architecture; user understood chunking but
  struggled with embedding model selection.
- Completed Phase 07 knowledge-base exercise; all embeddings stored correctly.
- Next focus: Book Engine (Phase 08) and how it differs from chat retrieval.
```

### 2.2 PROFILE.md — The User Identity File

`PROFILE.md` holds stable facts about the user: their background, goals, preferred teaching style, and self-assessed knowledge levels per domain.

**Typical contents:**
- Name / role / team context
- Programming languages known
- Knowledge level per domain (e.g., Python: advanced, ML: intermediate)
- Preferred explanation style (verbose vs. concise, analogies vs. theory)
- Timezone / language preferences

**Example snippet:**

```markdown
## Identity
- Name: Tuan
- Role: Backend engineer transitioning to AI/ML
- Primary language: Python (advanced), Kotlin (intermediate)

## Knowledge Levels
- RAG pipelines: intermediate
- LLM APIs: beginner→intermediate
- Embeddings: beginner

## Teaching Preferences
- Prefer code examples before theory
- Use ASCII diagrams for architecture
- Short answers first; offer to expand
```

---

## 3. Memory Auto-Update Flow

After every session, the Memory service calls `llm_stream()` asking the LLM to update both files. The flow is:

```
Session ends (or periodic trigger)
        │
        ▼
MemoryService.update_summary()          MemoryService.update_profile()
        │                                          │
        ▼                                          ▼
llm_stream(system_prompt, session_log)  llm_stream(system_prompt, session_log)
        │                                          │
        ▼                                          ▼
LLM response == "NO_CHANGE"?            LLM response == "NO_CHANGE"?
        │                                          │
   YES  │  NO                                YES   │  NO
        │   │                                      │   │
   skip ┘   ▼                               skip  ┘   ▼
       write SUMMARY.md                      write PROFILE.md
```

**The NO_CHANGE optimization:** The LLM is instructed to reply with the literal string `NO_CHANGE` if the session contained nothing that warrants updating the file. This prevents unnecessary disk writes and keeps the files stable when the session was trivial (e.g., a single greeting). The service checks for this exact string before calling any file I/O.

```python
# Pseudocode from deeptutor/services/memory/service.py
async def _update_file(self, path: Path, prompt: str) -> None:
    response = await llm_stream(prompt)
    if response.strip() == "NO_CHANGE":
        return          # smart diff: no write
    path.write_text(response)
```

---

## 4. MemorySnapshot Dataclass

The service exposes both files together as a single dataclass:

```python
# deeptutor/services/memory/service.py
@dataclass
class MemorySnapshot:
    summary: str              # full text of SUMMARY.md
    profile: str              # full text of PROFILE.md
    summary_updated_at: datetime
    profile_updated_at: datetime
```

Any feature that needs the user's persistent context calls `MemoryService.snapshot()` and receives both files plus their timestamps. The snapshot is injected into the system prompt before the LLM sees the user's message.

---

## 5. Where Memory Files Live and How to Edit Them

### File paths (runtime)

```
data/
└── user/
    └── memory/
        ├── SUMMARY.md
        └── PROFILE.md
```

### API routes

| Method | Route | Action |
|--------|-------|--------|
| GET | `/api/v1/memory/summary` | Read SUMMARY.md |
| PUT | `/api/v1/memory/summary` | Write SUMMARY.md |
| GET | `/api/v1/memory/profile` | Read PROFILE.md |
| PUT | `/api/v1/memory/profile` | Write PROFILE.md |

### Space Hub UI

Navigate to `/space` (redirects to `/space/notebooks`). Open the **Memory** section in the sidebar. You will find:
- A toggle between **Edit mode** (raw Markdown textarea) and **Preview mode** (rendered HTML)
- A **Save** button for manual edits
- A **Refresh from session** button that triggers a new LLM update pass on demand

You can also edit the files directly on disk — they are plain Markdown.

---

## 6. Memory Is Shared Across Features

The same `SUMMARY.md` and `PROFILE.md` are injected into the system prompt for every feature that has an LLM call:

| Feature | Reads memory? |
|---------|--------------|
| Chat (all capabilities) | Yes |
| TutorBot channels | Yes |
| Book Engine | Yes |
| Co-Writer | Yes |
| Skills (when active) | Yes — memory + skill body both injected |

This means if you tell the chat "I prefer concise answers," that preference propagates to your TutorBot sessions, Book Engine summaries, and Co-Writer drafts — no configuration needed, because the LLM reads PROFILE.md before generating any response.

---

## 7. Per-Bot Memory vs Shared Memory

This is a common point of confusion. There are **two distinct memory scopes**:

```
Shared Memory (this phase)
──────────────────────────────────────────────────────────
data/user/memory/
├── SUMMARY.md    ← spans all features, all bots
└── PROFILE.md    ← spans all features, all bots

Per-Bot Memory (TutorBot workspace — Phase 12)
──────────────────────────────────────────────────────────
data/user/workspace/<bot-name>/
├── SOUL.md       ← the bot's identity / persona description
├── TOOLS.md      ← tools this bot is allowed to use
└── USER.md       ← bot-specific notes about the user
```

| Attribute | SUMMARY + PROFILE | SOUL / TOOLS / USER |
|-----------|------------------|---------------------|
| Scope | All features | One TutorBot only |
| Written by | LLM (auto) + user (manual) | User (manual) + LLM (per-bot) |
| Location | `data/user/memory/` | `data/user/workspace/<bot>/` |
| Edited in | Space Hub → Memory | Space Hub → TutorBot workspace |
| Phase covered | This phase (09) | Phase 12 |

**Rule of thumb:** If you want a preference to apply everywhere, put it in `PROFILE.md`. If you want a preference to apply only when talking to a specific bot, put it in that bot's `USER.md`.

---

## 8. Skills System Overview

Skills are user-authored Markdown files that inject custom instructions into the LLM system prompt. They are the "agent-native interface" for reshaping DeepTutor's teaching persona.

Service file: `deeptutor/services/skill/service.py`

### File layout

```
data/user/workspace/skills/
├── .tags.json                     ← canonical tag vocabulary
├── socratic-teacher/
│   └── SKILL.md
├── code-first/
│   └── SKILL.md
└── exam-mode/
    └── SKILL.md
```

Each skill lives in its own subdirectory. The directory name is the skill's internal identifier. The only required file is `SKILL.md`.

---

## 9. SKILL.md Format

Every `SKILL.md` has two parts: a YAML frontmatter block and a Markdown body.

```markdown
---
name: Socratic Teacher
description: Makes DeepTutor answer every question with a leading question first, forcing the user to reason before receiving the answer.
triggers:
  - "teach me"
  - "explain"
  - "how does"
tags:
  - pedagogy
  - active-learning
---

## Socratic Teaching Mode

You are operating in Socratic teaching mode. Follow these rules strictly:

1. NEVER give the answer directly on the first response.
2. Always respond to a question with a simpler, guiding question that helps
   the user arrive at the answer themselves.
3. After the user attempts an answer, provide targeted feedback — correct
   what is wrong, reinforce what is right.
4. Only reveal the full answer after at least one exchange, or if the user
   explicitly asks you to "just tell me."

Example interaction:
- User: "How does RAG retrieval work?"
- You: "What do you think happens when a search engine tries to find the
   most relevant document for a query? What does 'relevant' even mean
   to a machine?"
```

### Frontmatter fields

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Human-readable display name shown in Space Hub |
| `description` | Yes | One-sentence summary of what the skill does |
| `triggers` | No | Substring list — skill auto-activates when a message contains any trigger |
| `tags` | No | Tag names from `.tags.json`; used for filtering in Space Hub |

### Body

The body is plain Markdown. It is injected **verbatim** into the system prompt as an additional section. The LLM reads it as authoritative instructions and follows them for the duration of the session. There is no parsing, templating, or transformation — what you write is exactly what the LLM sees.

---

## 10. How a Skill Modifies the System Prompt

When a skill is active, the system prompt assembly looks like this:

```
System prompt (assembled before each LLM call)
═══════════════════════════════════════════════════════════
[1] Base system prompt (from prompt YAML — Phase 06)
[2] Memory injection:
      --- USER PROFILE ---
      <contents of PROFILE.md>
      --- LEARNING SUMMARY ---
      <contents of SUMMARY.md>
[3] Active skill injection:
      --- ACTIVE SKILL: Socratic Teacher ---
      <verbatim body of SKILL.md>
[4] Tool descriptions (if tools are enabled)
[5] User's message
═══════════════════════════════════════════════════════════
```

The skill body appears after the memory injection and before the tool descriptions, so it takes precedence over the base prompt but can be overridden by tool-specific instructions. If no skill is active, section [3] is omitted entirely.

**Practical impact:** A Socratic Teacher skill overrides the LLM's default tendency to explain immediately. A "Code First" skill overrides the tendency to give theory before examples. Because the body is injected verbatim, you control exactly what instruction language the LLM receives.

---

## 11. Tags and .tags.json

Tags are a first-class concept. They live in a vocabulary file separate from the skills themselves, so you can rename or delete a tag without editing every skill file.

### .tags.json structure

```json
{
  "tags": [
    { "id": "pedagogy",        "label": "Pedagogy",         "color": "#7c6af7" },
    { "id": "active-learning", "label": "Active Learning",  "color": "#4fc3f7" },
    { "id": "code-focused",    "label": "Code Focused",     "color": "#69f0ae" },
    { "id": "exam-prep",       "label": "Exam Prep",        "color": "#ffd54f" }
  ]
}
```

Tag IDs in `.tags.json` are the canonical source. Skill frontmatter references tag IDs. If a tag ID referenced in a skill does not exist in `.tags.json`, the skill still loads but the tag is shown as "unknown."

### Tag API

| Method | Route | Action |
|--------|-------|--------|
| GET | `/api/v1/skills/tags` | List all tags |
| POST | `/api/v1/skills/tags` | Create a new tag |
| PUT | `/api/v1/skills/tags/{id}` | Rename a tag |
| DELETE | `/api/v1/skills/tags/{id}` | Delete a tag (removed from `.tags.json`; skill frontmatter not touched) |

---

## 12. Skills API

Full CRUD for skills:

| Method | Route | Action |
|--------|-------|--------|
| GET | `/api/v1/skills` | List all skills (id, name, description, tags) |
| POST | `/api/v1/skills` | Create a new skill (creates directory + SKILL.md) |
| GET | `/api/v1/skills/{name}` | Read a skill's full SKILL.md |
| PUT | `/api/v1/skills/{name}` | Update a skill's SKILL.md |
| DELETE | `/api/v1/skills/{name}` | Delete a skill and its directory |

---

## 13. Space Hub: The Four Sections

Space Hub is at `/space` (v1.3.0), which redirects to `/space/notebooks`. The sidebar exposes four sections:

```
/space/notebooks   →  Notebooks
/space/questions   →  Question Bank
/space/skills      →  Skills
/space/memory      →  Memory
```

| Section | Contents | Relevant phase |
|---------|----------|---------------|
| **Notebooks** | Saved chat outputs, research reports, Co-Writer documents | Phase 03, 08 |
| **Question Bank** | Quiz entries with bookmarks and categories | Phase 05 |
| **Skills** | User-authored skills; filter by tag, manage tags, rename, edit | This phase (09) |
| **Memory** | SUMMARY.md + PROFILE.md editor (edit/preview, save, refresh) | This phase (09) |

The Skills section UI includes:
- Tag filter bar (chips from `.tags.json`)
- Skill cards showing name, description, and tag chips
- "New skill" button that opens a SKILL.md editor pre-filled with the template
- Rename and delete actions per skill card

---

## 14. The SKILL.md Template at the Repo Root

The repository root contains a `SKILL.md` file that is a template and example showing the correct format. It is not an active skill — it lives at the repo root, not inside `data/user/workspace/skills/`. When you create a new skill via the UI, the editor is pre-filled with this template.

---

## 15. Reading the Source: Where to Start

Read these files in order:

1. `deeptutor/services/memory/service.py` — `MemorySnapshot` dataclass, `update_summary()`, `update_profile()`, NO_CHANGE logic
2. `data/user/memory/SUMMARY.md` *(runtime file)* — read your own summary after a session
3. `data/user/memory/PROFILE.md` *(runtime file)* — read your own profile
4. `deeptutor/services/skill/service.py` — skill CRUD, tag CRUD, system prompt injection
5. `data/user/workspace/skills/.tags.json` — tag vocabulary
6. `SKILL.md` *(repo root)* — the official template and format reference
7. `deeptutor/api/v1/memory.py` — GET/PUT routes for summary and profile
8. `deeptutor/api/v1/skills.py` — skill and tag API routes

---

## 16. Exercises

1. **Read your SUMMARY.md:** After at least one chat session, open Space Hub → Memory. Switch to Preview mode. Does the summary accurately reflect what you studied? If not, edit it directly and save.

2. **Read your PROFILE.md:** Check whether your knowledge levels are accurate. Add or correct a domain (e.g., add `Kotlin: intermediate` if it is missing). Save. Send a chat message. Observe whether the LLM's response style changes.

3. **Write a Socratic Teacher skill:**
   - Go to Space Hub → Skills → New Skill.
   - Fill in the frontmatter: `name: Socratic Teacher`, add tags `pedagogy` and `active-learning`.
   - In the body, write an instruction that forces DeepTutor to respond with a guiding question before giving any direct answer.
   - Save. Activate the skill in a chat session.
   - Ask "How does RAG retrieval work?" — does the LLM ask you a question back before explaining?

4. **Inspect the system prompt change:** In `deeptutor/services/skill/service.py`, find the method that assembles the system prompt. Add a `print(assembled_prompt)` (or log statement). Restart the server. Activate your Socratic Teacher skill and send a message. Confirm that the SKILL.md body appears verbatim in the printed prompt.

5. **Create and rename a tag:**
   - POST to `/api/v1/skills/tags` to create a tag `{ "id": "my-experiment", "label": "My Experiment" }`.
   - PUT to `/api/v1/skills/tags/my-experiment` to rename it to `{ "label": "Experimental" }`.
   - Open `.tags.json` directly and confirm the label changed.
   - Note that any skill referencing `my-experiment` still loads correctly.

6. **Trigger auto-update:** Send a multi-turn chat session covering at least two distinct topics. After the session ends, GET `/api/v1/memory/summary`. Confirm the summary changed. Then send a trivial one-message session ("Hello"). GET the summary again — confirm it did NOT change (the NO_CHANGE path fired).

---

## What's Next

**Phase 10** — WebSocket & Sessions: how DeepTutor maintains real-time bidirectional communication between the browser and the server, how session state is managed across reconnects, and how StreamEvents travel from capabilities to the browser.

---

*Phase 09 of 14 · Intermediate · Option 4 Beginner→Senior Plan*
