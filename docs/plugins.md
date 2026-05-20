# Plugin Guide: Tools & Capabilities

DeepTutor's two-layer plugin architecture lets you extend the system with custom **Tools** (single-function, LLM-callable) and **Capabilities** (multi-step agent pipelines).

---

## Layer 1: Custom Tools

A Tool is a single function the LLM can call on demand during a conversation turn.

### Implement `BaseTool`

```python
# my_plugin/tools/weather_tool.py
from deeptutor.core.tool_protocol import BaseTool
from deeptutor.core.context import UnifiedContext

class WeatherTool(BaseTool):
    name = "weather"
    description = "Get the current weather for a given city."

    # JSON schema describing the arguments this tool accepts
    parameters = {
        "type": "object",
        "properties": {
            "city": {
                "type": "string",
                "description": "The city name, e.g. 'Tokyo'"
            }
        },
        "required": ["city"]
    }

    async def run(self, city: str, context: UnifiedContext) -> str:
        # Implement your logic here
        # Return a plain string — the LLM will read this as tool output
        weather_data = await fetch_weather(city)
        return f"Current weather in {city}: {weather_data['description']}, {weather_data['temp']}°C"
```

Key points:
- `name` — unique identifier used in tool lists and `/tool` REPL commands
- `description` — shown to the LLM to decide when to call this tool
- `parameters` — JSON Schema for the tool's arguments
- `run()` — async method; receives typed arguments + `UnifiedContext`; returns a string

---

## Layer 2: Custom Capabilities

A Capability is a multi-stage pipeline. Each stage can call tools, invoke the LLM, and emit streaming events.

### Implement `BaseCapability`

```python
# my_plugin/capabilities/summarize.py
from deeptutor.core.capability_protocol import BaseCapability
from deeptutor.core.context import UnifiedContext
from deeptutor.core.stream import StreamEvent
from deeptutor.core.stream_bus import StreamBus

class SummarizeCapability(BaseCapability):
    name = "summarize"
    description = "Summarize a document or conversation in structured bullet points."

    stages = ["extract", "summarize"]

    async def run(self, context: UnifiedContext, bus: StreamBus) -> str:
        # Stage 1: extract key points
        async with bus.stage("extract"):
            key_points = await self._extract(context, bus)

        # Stage 2: synthesize summary
        async with bus.stage("summarize"):
            summary = await self._summarize(key_points, context, bus)

        return summary

    async def _extract(self, context: UnifiedContext, bus: StreamBus) -> list[str]:
        prompt = f"List the key points from:\n{context.last_message}"
        result = []
        async for chunk in context.llm.stream(prompt):
            await bus.emit(StreamEvent(type="chunk", content=chunk))
            result.append(chunk)
        return ["".join(result)]

    async def _summarize(self, points: list[str], context: UnifiedContext, bus: StreamBus) -> str:
        prompt = f"Summarize these points as bullets:\n{''.join(points)}"
        result = []
        async for chunk in context.llm.stream(prompt):
            await bus.emit(StreamEvent(type="chunk", content=chunk))
            result.append(chunk)
        return "".join(result)
```

Key points:
- `name` — unique identifier; becomes selectable via `--cap` flag or `/cap` REPL command
- `stages` — list of stage names (used for progress display and `stage_start`/`stage_end` events)
- `run()` — receives `UnifiedContext` and `StreamBus`; returns the final response string
- Use `async with bus.stage("name"):` to wrap each stage (emits lifecycle events automatically)

---

## Plugin Package Structure

Organize your plugin as a Python package with a `manifest.yaml`:

```
my_plugin/
├── manifest.yaml
├── __init__.py
├── tools/
│   └── weather_tool.py
└── capabilities/
    └── summarize.py
```

### `manifest.yaml`

```yaml
name: my_plugin
version: 1.0.0
description: Weather tool and summarize capability

tools:
  - my_plugin.tools.weather_tool.WeatherTool

capabilities:
  - my_plugin.capabilities.summarize.SummarizeCapability
```

---

## Installing a Plugin

### Via CLI

```bash
deeptutor plugin install ./my_plugin
```

### Via File System

Copy your plugin directory into the DeepTutor plugins folder:

```bash
cp -r my_plugin/ deeptutor/plugins/my_plugin/
```

DeepTutor discovers plugins automatically on startup by scanning `deeptutor/plugins/` for `manifest.yaml` files.

### Verify

```bash
deeptutor plugin list
# my_plugin v1.0.0 — Weather tool and summarize capability
#   tools: weather
#   capabilities: summarize
```

---

## Using `UnifiedContext`

`UnifiedContext` provides everything a tool or capability needs:

```python
context.last_message          # str — current user message
context.history               # list[dict] — full conversation history
context.kb                    # KBClient | None — attached knowledge base
context.memory                # MemoryStore — persistent user memory
context.llm                   # LLMClient — configured LLM provider
context.tools                 # list[BaseTool] — active tools
context.lang                  # str — response language code
context.session_id            # str — current session ID
context.user_id               # str | None — user ID (multi-user mode)
context.config                # dict — raw resolved config
```

---

## Using `StreamBus`

Emit events from within a tool or capability to stream output to the client:

```python
# Emit a text chunk (streamed to the client immediately)
await bus.emit(StreamEvent(type="chunk", content="Analyzing your document..."))

# Emit a structured result
await bus.emit(StreamEvent(type="result", content=final_text, refs=refs))

# Emit an error
await bus.emit(StreamEvent(type="error", message="API key missing", code="PROVIDER_ERROR"))

# Wrap a stage (auto-emits stage_start and stage_end)
async with bus.stage("my_stage"):
    ...
```

---

## Calling Tools from a Capability

```python
# Inside a Capability.run()
rag = context.get_tool("rag_tool")
if rag:
    refs = await rag.run(query="explain transformers", context=context)
    await bus.emit(StreamEvent(type="tool_result", tool="rag_tool", refs=refs))
```

---

## Testing Your Plugin

```python
# tests/test_my_plugin.py
import pytest
from deeptutor.core.context import UnifiedContext
from deeptutor.core.stream_bus import StreamBus
from my_plugin.capabilities.summarize import SummarizeCapability

@pytest.mark.asyncio
async def test_summarize():
    cap = SummarizeCapability()
    ctx = UnifiedContext(last_message="The quick brown fox jumps over the lazy dog.")
    bus = StreamBus()
    result = await cap.run(ctx, bus)
    assert len(result) > 0
```

Run with:

```bash
pytest tests/test_my_plugin.py
```
