# Phase 05 — Capabilities Layer: Multi-Step Pipelines

**Difficulty:** Beginner→Intermediate | **Time:** ~4 hours | **Goal:** Understand what capabilities are, how all 6 built-in capabilities work, and how to write your own.

---

## 1. Capability vs Tool: The Key Distinction

In Phase 04 you learned about Tools (Layer 1). Capabilities are Layer 2.

```
Layer 2: Capabilities
  ┌─────────────────────────────────────────────────────────┐
  │  Multi-step agentic pipeline                            │
  │  Owns the think → act → observe → respond loop         │
  │  Calls tools as sub-steps                               │
  │  Produces a stream of StreamEvents                      │
  └─────────────────────────────────────────────────────────┘
              │  calls
              ▼
Layer 1: Tools
  ┌─────────────────────────────────────────────────────────┐
  │  Single LLM-callable function                           │
  │  One input → one output (dict)                          │
  │  No loop, no streaming                                  │
  │  Does not know who called it                            │
  └─────────────────────────────────────────────────────────┘
```

**The golden rule:** A capability calls tools. Tools never call capabilities.

| Dimension | Tool | Capability |
|---|---|---|
| Granularity | Single action | Full agentic pipeline |
| Caller | The LLM (via tool call) | The Orchestrator |
| Output | dict | AsyncIterator[StreamEvent] |
| Agentic loop | No | Yes — owns the loop |
| Examples | `rag_tool`, `web_search`, `code_executor` | `chat`, `deep_solve`, `deep_research` |

---

## 2. BaseCapability: The Interface

Every capability implements this abstract class:

```python
# deeptutor/core/capability_protocol.py (simplified)
from abc import ABC, abstractmethod
from typing import AsyncIterator

class BaseCapability(ABC):

    @property
    @abstractmethod
    def name(self) -> str:
        """Unique string identifier, e.g. 'deep_solve'."""
        ...

    @abstractmethod
    async def run(
        self, context: UnifiedContext
    ) -> AsyncIterator[StreamEvent]:
        """
        Main entry point. Receives the full context,
        yields StreamEvents for every token / stage transition.
        """
        ...
```

Two requirements:
1. `name` — unique string the registry uses to look it up
2. `run(context)` — async generator; yields `StreamEvent` objects as the pipeline progresses

`UnifiedContext` flows in. A stream of `StreamEvent` objects flows out. The capability owns everything in between.

---

## 3. The 6 Built-In Capabilities

### 3.1 `chat` — Conversational Q&A

**File:** `deeptutor/capabilities/chat.py`

The simplest capability. Start here when reading the source.

```
Stage: THINKING
  └── LLM reads message + history, decides if tools are needed

Stage: ACTING  (optional)
  └── Calls rag_tool if the question needs document retrieval

Stage: OBSERVING  (optional)
  └── Receives tool results

Stage: RESPONDING
  └── Streams the final answer token by token
```

**When to use:** Everyday questions, follow-ups, clarifications.
**Key trait:** May or may not use tools — the LLM decides at THINKING.

---

### 3.2 `deep_question` — Socratic Decomposition

**File:** `deeptutor/capabilities/deep_question.py`

Takes a complex question and breaks it into focused sub-questions, then answers each one before synthesizing.

```
Stage: THINKING
  └── Decompose question into N sub-questions

Stage: ACTING × N  (one loop per sub-question)
  └── For each sub-question:
        call rag_tool / web_search
        generate a partial answer

Stage: OBSERVING × N
  └── Accumulate sub-answers

Stage: RESPONDING
  └── Synthesize all sub-answers into one coherent response
```

**When to use:** Broad, multi-part questions. "Explain X and how it relates to Y and Z."
**Key trait:** The decomposition step is visible in the stream — the user sees sub-questions appear before the final answer.

---

### 3.3 `deep_solve` — Step-by-Step Problem Solving

**File:** `deeptutor/capabilities/deep_solve.py`

Designed for problems that require reasoning steps: math, debugging, algorithm design, logical puzzles.

```
Stage: THINKING
  └── LLM plans the solution steps

Stage: ACTING  (iterative)
  └── Executes each step:
        code_executor  — runs code, gets output
        reason         — pure reasoning step (no code)
        rag_tool       — looks up reference material

Stage: OBSERVING  (per tool call)
  └── Reads execution results, decides next step

Stage: RESPONDING
  └── Writes up the full solution with all steps shown
```

**When to use:** Coding problems, math problems, debugging, anything needing a "show your work" answer.
**Key trait:** Uses `code_executor` — can actually run code and show output within the pipeline.

---

### 3.4 `deep_research` — Multi-Source Research

**File:** `deeptutor/capabilities/deep_research.py`

The most tool-heavy capability. Orchestrates three separate search sources, then writes a structured research report.

```
Stage: THINKING
  └── Analyze the research question, plan source strategy

Stage: ACTING  (parallel where possible)
  ├── web_search    — finds recent web sources
  ├── paper_search  — finds academic papers
  └── rag_tool      — searches your local KB

Stage: OBSERVING
  └── Merges and deduplicates results from all three sources

Stage: RESPONDING
  └── Writes a structured report:
        • Summary
        • Key Findings  (with citations)
        • Sources
```

**When to use:** Research questions, literature reviews, "what does the evidence say about X?"
**Key trait:** The report cites each claim back to a source. Three tools fire in the same pipeline.

---

### 3.5 `math_animator` — Animated Math Visualizations

**File:** `deeptutor/capabilities/math_animator.py`

Converts a mathematical expression or concept into an animation. Uses LaTeX for rendering.

```
Stage: THINKING
  └── Parse the math expression, identify animation type

Stage: ACTING
  └── latex_render  — converts expression to LaTeX AST
      animator      — generates animation frames / script

Stage: OBSERVING
  └── Validates the render output

Stage: RESPONDING
  └── Streams animation data (JSON frames or embed code)
        → browser renders the animation
```

**When to use:** Visualizing formulas, showing step-by-step equation manipulation, explaining geometric concepts.
**Key trait:** Output is not just text — it is structured animation data the frontend knows how to render.

---

### 3.6 `visualize` — Diagrams and Charts

**File:** `deeptutor/capabilities/visualize.py`

Produces visual diagrams from a natural-language description. Supports 4 render types:

| Render Type | Format | Best For |
|---|---|---|
| `svg` | SVG markup | Custom vector diagrams, icons |
| `chartjs` | Chart.js JSON config | Bar, line, pie charts |
| `mermaid` | Mermaid DSL | Flowcharts, sequence diagrams, ER diagrams |
| `html` | Self-contained HTML | Rich visual layouts |

```
Stage: THINKING
  └── Determine best render type for the request

Stage: ACTING
  └── Generate the render payload (LLM writes SVG/Mermaid/etc.)

Stage: OBSERVING
  └── Validate the payload (syntax check)

Stage: RESPONDING
  └── Emit StreamEvent with render_type + payload
        → frontend picks the correct renderer
```

**When to use:** "Draw a flowchart of X", "chart this data", "show the architecture as a diagram."
**Key trait:** The capability decides which of the 4 render types fits best — the user does not need to specify.

---

## 4. Capability Summary Table

| Capability | Tools Used | Output Type | Typical Latency |
|---|---|---|---|
| `chat` | rag_tool (optional) | Streamed text | ~1–5s |
| `deep_question` | rag_tool, web_search | Streamed text (sub-q + synthesis) | ~5–15s |
| `deep_solve` | code_executor, reason, rag_tool | Streamed steps + solution | ~5–20s |
| `deep_research` | web_search, paper_search, rag_tool | Structured report | ~10–30s |
| `math_animator` | latex_render, animator | Animation data | ~3–10s |
| `visualize` | (LLM generates directly) | Render payload | ~2–8s |

---

## 5. The Answer Now Fast-Path

Every capability shares the same fast-path logic, extracted into a single file:

```
deeptutor/capabilities/_answer_now.py
```

When `context.config_overrides["answer_now_context"]` is set, the capability skips the THINKING and ACTING stages and jumps directly to RESPONDING, using whatever context it has already accumulated (or just the original message if nothing has been accumulated yet).

```
Normal path:
  THINKING → ACTING → OBSERVING → RESPONDING      (~3–30s depending on capability)

Answer Now path:
                                   RESPONDING      (~1s)
```

Each capability passes its current state to the shared `_answer_now` helper, which handles the jump uniformly. You will see the same pattern in every capability file:

```python
# Pattern found in every capability (e.g. deep_solve.py)
from deeptutor.capabilities._answer_now import maybe_answer_now

async def run(self, context: UnifiedContext) -> AsyncIterator[StreamEvent]:
    if await maybe_answer_now(context, current_state=...):
        return   # fast-path handled everything

    # ... normal agentic loop below
```

**Why shared?** Without `_answer_now.py`, every capability would duplicate the same 20-line conditional. Centralizing it means one fix applies everywhere.

---

## 6. agents.yaml — Per-Stage Token Budgets

Capabilities never hardcode token limits in Python. All budgets live in `agents.yaml`:

```yaml
# agents.yaml (structure — real file may differ slightly)
capabilities:

  chat:
    thinking_tokens: 512
    acting_tokens: 1024
    responding_tokens: 2048

  deep_question:
    thinking_tokens: 1024      # more budget — must decompose
    acting_tokens: 2048        # multiple sub-question calls
    responding_tokens: 4096    # synthesis is long

  deep_solve:
    thinking_tokens: 1024
    acting_tokens: 4096        # code execution may need retries
    responding_tokens: 4096

  deep_research:
    thinking_tokens: 1024
    acting_tokens: 8192        # three tools, potentially many results
    responding_tokens: 8192    # structured report is long

  math_animator:
    thinking_tokens: 512
    acting_tokens: 2048
    responding_tokens: 1024

  visualize:
    thinking_tokens: 512
    acting_tokens: 2048
    responding_tokens: 2048
```

**How to tune:**
- A capability that times out at ACTING? Increase `acting_tokens`.
- Answers that feel cut off? Increase `responding_tokens`.
- Slow but accurate? Decrease `thinking_tokens` if THINKING is the bottleneck.
- Changes take effect on the next server restart (no code change needed).

---

## 7. CapabilityRegistry

`deeptutor/runtime/registry/capability_registry.py`

The CapabilityRegistry follows the exact same pattern as the ToolRegistry from Phase 04:

```python
# deeptutor/runtime/registry/capability_registry.py (simplified)
class CapabilityRegistry:
    def __init__(self):
        self._capabilities: dict[str, BaseCapability] = {}

    def register(self, capability: BaseCapability) -> None:
        self._capabilities[capability.name] = capability

    def get(self, name: str) -> BaseCapability:
        if name not in self._capabilities:
            raise CapabilityNotFoundError(name)
        return self._capabilities[name]

    def list_names(self) -> list[str]:
        return list(self._capabilities.keys())
```

Built-in capabilities are registered at server startup:

```python
# deeptutor/runtime/startup.py (simplified)
registry = CapabilityRegistry()
registry.register(ChatCapability())
registry.register(DeepQuestionCapability())
registry.register(DeepSolveCapability())
registry.register(DeepResearchCapability())
registry.register(MathAnimatorCapability())
registry.register(VisualizeCapability())
```

Custom capabilities follow the same registration path — you call `registry.register(YourCapability())`.

---

## 8. How Capabilities and Tools Interact

The interaction always flows in one direction:

```
Orchestrator
    │
    │  calls run(context)
    ▼
Capability  ←─── owns the agentic loop ────────────────┐
    │                                                    │
    │  calls (via LLM tool call or direct call)          │
    ▼                                                    │
Tool                                                     │
    │                                                    │
    │  returns dict                                      │
    ▼                                                    │
Capability observes result, decides next step ──────────┘
    │
    │  yields StreamEvent
    ▼
StreamBus → WebSocket → Browser
```

Tools do not:
- Know which capability called them
- Call other capabilities
- Produce StreamEvents

Capabilities do not:
- Care how a tool is implemented internally
- Access tool internals directly (only through the tool's public function)

---

## 9. Writing a Custom Capability

To add a new capability, you need three things:

1. A class that extends `BaseCapability`
2. A `name` property
3. A `run(context)` async generator

### Skeleton

```python
# deeptutor/capabilities/my_capability.py
from typing import AsyncIterator
from deeptutor.core.capability_protocol import BaseCapability
from deeptutor.core.context import UnifiedContext
from deeptutor.core.stream_event import StreamEvent
from deeptutor.capabilities._answer_now import maybe_answer_now


class MyCapability(BaseCapability):

    @property
    def name(self) -> str:
        return "my_capability"

    async def run(
        self, context: UnifiedContext
    ) -> AsyncIterator[StreamEvent]:

        # 1. Fast-path check
        if await maybe_answer_now(context, current_state=None):
            return

        # 2. THINKING stage
        yield StreamEvent(stage="THINKING", content="Analyzing…")
        plan = await self._think(context)

        # 3. ACTING stage
        yield StreamEvent(stage="ACTING", content="Working…")
        tool_result = await self._run_tools(context, plan)

        # 4. OBSERVING
        yield StreamEvent(stage="OBSERVING", content="")

        # 5. RESPONDING stage — stream the answer token by token
        async for token in self._respond(context, tool_result):
            yield StreamEvent(stage="RESPONDING", content=token)

    async def _think(self, context: UnifiedContext) -> dict:
        # Call LLM with thinking prompt from agents.yaml budget
        ...

    async def _run_tools(
        self, context: UnifiedContext, plan: dict
    ) -> dict:
        # Call whatever tools you need
        ...

    async def _respond(
        self, context: UnifiedContext, tool_result: dict
    ) -> AsyncIterator[str]:
        # Stream final answer tokens
        ...
```

### Register it

```python
# In your startup or plugin init file
from deeptutor.capabilities.my_capability import MyCapability

registry.register(MyCapability())
```

### Add token budgets to agents.yaml

```yaml
capabilities:
  my_capability:
    thinking_tokens: 512
    acting_tokens: 1024
    responding_tokens: 2048
```

That is all. The orchestrator will route requests with `active_capability: "my_capability"` to your new class automatically.

---

## 10. Reading the Source: Where to Start

Read these files in this order:

1. `deeptutor/capabilities/chat.py` — simplest capability; get the pattern first
2. `deeptutor/capabilities/_answer_now.py` — fast-path shared logic
3. `deeptutor/runtime/registry/capability_registry.py` — registration, same pattern as ToolRegistry
4. `deeptutor/capabilities/deep_solve.py` — see tool use (code_executor, reason) in action
5. `deeptutor/capabilities/deep_research.py` — multi-tool orchestration (three tools in one pipeline)
6. `deeptutor/capabilities/visualize.py` — see the 4 render types and how render_type is selected
7. `agents.yaml` — find each capability block; note the per-stage token budgets

---

## 11. Exercises

1. **Trace `deep_solve`:** Open `deeptutor/capabilities/deep_solve.py`. Add a `print("STAGE:", stage_name)` line at each stage transition. Start the server, send a math problem. Confirm all four stages print in order.

2. **Add a breakpoint in `deep_research`:** Set a Python debugger breakpoint after the `web_search` tool call returns. Inspect the raw result. How many items does it return? What fields does each item have?

3. **Read `agents.yaml`:** Open the file. Find the `deep_research` block. What is the `acting_tokens` budget? Now change it to something lower (e.g. 512). Restart the server. Ask a research question. Does the answer get shorter or cut off?

4. **Write a stub capability:** Create `deeptutor/capabilities/echo_capability.py` using the skeleton above. Make `_respond` yield the user's message back word by word (split on spaces). Register it. Test it by sending a request with `active_capability: "echo_capability"`.

5. **Identify the answer_now jump:** In `deep_solve.py`, find where `maybe_answer_now` is called. What `current_state` is passed? What does that state contain at that moment?

---

## What's Next

**Phase 06** — Prompt YAML: how DeepTutor separates prompt templates from Python code, and how to customize system prompts, tool descriptions, and stage instructions without touching source files.

---

*Phase 05 of 14 · Beginner→Intermediate boundary · Option 4 Beginner→Senior Plan*
