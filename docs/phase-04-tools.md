# Phase 04 — The Tools Layer

**Difficulty:** Beginner | **Time:** ~3 hours | **Goal:** Understand what a tool is, how the LLM decides to call one, and how to write your own.

---

## 1. What Is a Tool?

In DeepTutor, a **tool** is a single, atomic, LLM-callable function. It has one job, takes well-defined inputs, and returns a well-defined output. The LLM decides *when* to call it — you only define *what* it does.

```
User message
      │
      ▼
  Capability (agentic loop)
      │
      ├── LLM sees the tool list (as OpenAI function schemas)
      │
      ├── LLM decides: "I need to search the KB"
      │
      ▼
  ToolRegistry.get("rag_tool")
      │
      ▼
  tool.execute(context)
      │
      ▼
  Result injected back into LLM prompt
```

**Tools are Layer 1.** They do not coordinate with each other — that is the job of Capabilities (Layer 2, covered in Phase 05).

---

## 2. The Two-Layer Architecture

| Layer | Name | What It Does |
|---|---|---|
| Layer 1 | **Tools** | Single LLM-callable function. Thin wrapper around a service. |
| Layer 2 | **Capabilities** | Multi-step pipeline. Orchestrates tools to answer complex queries. |

A capability may call several tools in sequence. A tool never calls another tool. This separation keeps each layer testable in isolation.

---

## 3. BaseTool: The Interface Every Tool Implements

File: `deeptutor/core/tool_protocol.py`

```python
# deeptutor/core/tool_protocol.py (simplified)
from abc import ABC, abstractmethod
from dataclasses import dataclass
from typing import Any

@dataclass
class ToolParameter:
    name: str
    type: str          # "string", "integer", "boolean", etc.
    description: str
    required: bool = True
    enum: list = None  # optional allowed values

@dataclass
class ToolDefinition:
    name: str
    description: str   # ← the LLM reads this to decide when to call
    parameters: list[ToolParameter]

class BaseTool(ABC):
    name: str          # unique identifier, e.g. "rag_tool"
    description: str   # one-line summary for humans

    @property
    @abstractmethod
    def definition(self) -> ToolDefinition:
        """Return the OpenAI function-calling schema for this tool."""
        ...

    @abstractmethod
    async def execute(self, context: UnifiedContext, **kwargs) -> Any:
        """Run the tool. kwargs come from the LLM's parsed arguments."""
        ...
```

Every built-in tool and every plugin tool subclasses `BaseTool` and implements exactly these two methods.

---

## 4. ToolDefinition: How the LLM Knows When to Call a Tool

The LLM never sees your Python code. It only sees the `ToolDefinition` serialized as an OpenAI function schema:

```json
{
  "name": "rag_tool",
  "description": "Search the user's knowledge base for relevant passages. Use when the user asks about the content of their uploaded documents.",
  "parameters": {
    "type": "object",
    "properties": {
      "query": {
        "type": "string",
        "description": "The search query to run against the knowledge base."
      },
      "top_k": {
        "type": "integer",
        "description": "Number of results to return. Default 5."
      }
    },
    "required": ["query"]
  }
}
```

**The `description` field is the most important part.** It is the natural-language contract that tells the LLM when to call this tool versus another. A poor description → wrong tool selection. A precise description → correct tool selection.

---

## 5. The 6 Built-In Tools

All built-in tools live in `deeptutor/tools/builtin/`.

| Tool | File | What It Does | Returns |
|---|---|---|---|
| `rag_tool` | `deeptutor/tools/rag_tool.py` | Searches the active knowledge base for relevant document chunks | `{results, kb_name, query}` — list of `{text, score, source, page}` |
| `web_search` | `deeptutor/tools/builtin/web_search.py` | Runs a live web search via configured search provider | `{results: [{title, url, snippet}], query}` |
| `code_executor` | `deeptutor/tools/builtin/code_executor.py` | Executes Python code in a sandboxed environment | `{stdout, stderr, return_value, execution_time_ms}` |
| `reason` | `deeptutor/tools/reason.py` | Asks the LLM to produce an explicit reasoning chain before answering | `{reasoning_steps: [...], conclusion}` |
| `brainstorm` | `deeptutor/tools/builtin/brainstorm.py` | Generates multiple diverse ideas or approaches for a problem | `{ideas: [...], count}` |
| `paper_search` | `deeptutor/tools/builtin/paper_search.py` | Searches academic paper databases (arXiv, Semantic Scholar) | `{papers: [{title, authors, abstract, url, year}], query}` |

### rag_tool — The Simplest Example

`deeptutor/tools/rag_tool.py` is deliberately thin. Its `execute()` does exactly one thing: call `RAGService.search()` and return the result. No logic lives in the tool itself.

```python
# deeptutor/tools/rag_tool.py (simplified)
class RagTool(BaseTool):
    name = "rag_tool"
    description = "Search the knowledge base for relevant passages."

    @property
    def definition(self) -> ToolDefinition:
        return ToolDefinition(
            name=self.name,
            description=self.description,
            parameters=[
                ToolParameter("query", "string", "The search query.", required=True),
                ToolParameter("top_k", "integer", "Max results.", required=False),
            ]
        )

    async def execute(self, context: UnifiedContext, query: str, top_k: int = 5):
        return await self._rag_service.search(
            query=query,
            kb_name=context.knowledge_base,
            top_k=top_k,
        )
```

### reason — A Good Second Example (No External Service)

`deeptutor/tools/reason.py` calls no external service. It makes a second LLM call with a chain-of-thought prompt and returns the structured reasoning. This illustrates that tools do not have to call services — they can use the LLM itself.

---

## 6. ToolRegistry: Discovery and Lookup

File: `deeptutor/runtime/registry/tool_registry.py`

The `ToolRegistry` does three things:

1. **Discovers** all tools (both built-in and plugin) at startup
2. **Instantiates** each tool with its required service dependencies
3. **Looks up** tools by name or alias at call time

```python
# deeptutor/runtime/registry/tool_registry.py (simplified)
class ToolRegistry:
    def __init__(self):
        self._tools: dict[str, BaseTool] = {}
        self._aliases: dict[str, str] = {}

    def register(self, tool: BaseTool) -> None:
        self._tools[tool.name] = tool

    def register_alias(self, alias: str, canonical_name: str) -> None:
        self._aliases[alias] = canonical_name

    def get(self, name: str) -> BaseTool:
        # resolve alias first
        canonical = self._aliases.get(name, name)
        tool = self._tools.get(canonical)
        if tool is None:
            raise ToolNotFoundError(f"No tool registered: {name!r}")
        return tool

    def all_definitions(self) -> list[ToolDefinition]:
        """Returns all tool schemas — passed to the LLM at each turn."""
        return [t.definition for t in self._tools.values()]
```

At each agentic loop turn, the capability calls `registry.all_definitions()` and passes the result to the LLM. The LLM replies with a tool name + arguments if it wants to call one.

---

## 7. Tool Aliases

Aliases let you call the same tool by a shorter or more natural name.

| Alias | Resolves To |
|---|---|
| `"rag"` | `"rag_tool"` |
| `"search"` | `"web_search"` |
| `"code"` | `"code_executor"` |
| `"think"` | `"reason"` |

Aliases are registered at startup in the same registry. Plugin tools can register their own aliases.

```python
registry.register_alias("rag", "rag_tool")
registry.register_alias("think", "reason")
```

When the LLM (or your code) requests `"rag"`, `registry.get("rag")` resolves it to `"rag_tool"` and returns the correct instance.

---

## 8. The Actual Logic Lives in Services

Tools are thin wrappers. The real work is done in `deeptutor/services/`:

```
deeptutor/tools/rag_tool.py          ← tool (10-30 lines)
        │  calls
        ▼
deeptutor/services/rag/service.py    ← RAGService (all logic)

deeptutor/tools/builtin/web_search.py   ← tool (thin)
        │  calls
        ▼
deeptutor/services/search/service.py    ← SearchService (API calls, caching)
```

**Why the split?** The service can be tested without the LLM framework. The tool can be swapped without touching the service. You can also call the service directly from a capability without going through the tool layer.

---

## 9. Plugin Tools: Same Registration, Different Location

Plugin tools are registered exactly the same way as built-ins — they subclass `BaseTool`, implement `definition` and `execute()`, and call `registry.register()` at startup.

```python
# my_plugin/my_tool.py
from deeptutor.core.tool_protocol import BaseTool, ToolDefinition, ToolParameter

class MyCustomTool(BaseTool):
    name = "my_custom_tool"
    description = "Does something custom."

    @property
    def definition(self) -> ToolDefinition:
        return ToolDefinition(
            name=self.name,
            description="Does something custom. Use when the user asks about X.",
            parameters=[
                ToolParameter("input_text", "string", "The input to process.", required=True),
            ]
        )

    async def execute(self, context, input_text: str):
        # Your logic here. Can call external APIs, databases, anything.
        result = do_something(input_text)
        return {"output": result}
```

Register it at startup:

```python
registry.register(MyCustomTool())
registry.register_alias("my_tool", "my_custom_tool")   # optional
```

That is everything needed. The LLM will now see your tool in its schema list and can call it.

---

## 10. How to Write a Custom Tool (Step by Step)

1. Create a file in `deeptutor/tools/` (or your plugin directory)
2. Subclass `BaseTool` from `deeptutor/core/tool_protocol.py`
3. Set `name` and `description` class attributes
4. Implement `definition` — write the `description` field carefully (the LLM reads it)
5. Implement `execute(context, **kwargs)` — put all real logic in a service, keep the tool thin
6. Register in the registry at startup
7. Optionally register an alias

**Key rule:** The `description` in `ToolDefinition` must tell the LLM precisely *when* to use the tool. Test it by asking: "if the LLM reads only this description, will it know when to call my tool versus `web_search`?"

---

## 11. Reading the Source: Where to Start

Read these files in order:

1. `deeptutor/core/tool_protocol.py` — `BaseTool`, `ToolDefinition`, `ToolParameter`
2. `deeptutor/tools/rag_tool.py` — simplest real tool (read the whole file, ~40 lines)
3. `deeptutor/tools/reason.py` — second example, no external service
4. `deeptutor/tools/builtin/` — skim the other four tools
5. `deeptutor/runtime/registry/tool_registry.py` — `ToolRegistry.get()` and `all_definitions()`

Do not read the service files yet. Focus only on what each tool's `execute()` calls and what shape of data it returns.

---

## 12. Exercises

1. **Trace a tool call:** Open `deeptutor/runtime/registry/tool_registry.py`. Find the `get()` method. Add a `print(f"[registry] resolving: {name!r} → {canonical!r}")`. Send a message that triggers RAG. Can you see the alias resolution in the logs?

2. **Print the schema:** In the Python REPL, import `ToolRegistry`, build it, and call `registry.all_definitions()`. Print each definition's `name` and `description`. Can you see exactly what the LLM sees at each turn?

3. **Write your own tool:** Create `deeptutor/tools/echo_tool.py`. It should accept a `message` string and return `{"echo": message, "length": len(message)}`. Register it. Verify it appears in `all_definitions()`.

4. **Test alias resolution:** Register `registry.register_alias("echo", "echo_tool")`. Call `registry.get("echo")`. Confirm it returns your `EchoTool` instance.

---

## What's Next

**Phase 05** — The Capabilities Layer: how multi-step pipelines are built on top of tools, how `deep_solve`, `deep_question`, and other capabilities work, and how the agentic loop decides when to stop calling tools.

---

*Phase 04 of 14 · Option 4 Beginner→Senior Plan*
