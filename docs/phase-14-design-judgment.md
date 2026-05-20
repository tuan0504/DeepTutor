# Phase 14 — Design Judgment: Senior Thinking for DeepTutor

**Difficulty:** Senior | **Time:** ~4 hours | **Goal:** Develop the architectural judgment to extend, deploy, and maintain DeepTutor confidently — understanding not just what the system does but why it is built the way it is, and when to break the rules.

---

## 1. What This Phase Is

Phases 01–13 taught you the mechanics: how RAG works, how capabilities run, how the Book Engine compiles, how streaming tokens reach the browser. You now know where the files are and what they do.

This phase is different. It is not about new APIs or new features. It is about decision-making: the judgment to know why each architectural choice was made, what it costs, and when a new requirement fits cleanly into the existing design versus when it demands something new.

Read this phase like a design review session, not a tutorial. The questions are harder. The answers involve trade-offs, not right/wrong conclusions.

---

## 2. The 10 Architectural Decisions

### Decision 1: Two-Layer Architecture — Tools vs. Capabilities

**What:** Tools are atomic, stateless, single-purpose functions. Capabilities are orchestrators that compose tools into a conversational experience. The two layers never call each other in reverse.

**Rationale:** If a tool could trigger a capability (or a capability could recursively spawn capabilities without explicit orchestration), the execution graph becomes impossible to trace. Keeping the dependency direction one-way — capabilities call tools, never the reverse — means you can add a tool without touching any capability, and you can add a capability without touching any tool.

**Trade-off:** There is no implicit magic. If you want a capability to search the web and then search the KB, you must explicitly call both `web_search_tool` and `rag_tool`. The capability author carries the orchestration burden. This is intentional — hidden orchestration is a maintenance trap.

**Lesson:** When do you add a Tool vs. a Capability vs. modifying an existing one?

| Situation | What to do |
|---|---|
| New atomic action (call an API, read a file, search an index) | Add a Tool |
| New multi-step conversational experience | Add a Capability |
| Existing tool needs a new optional parameter | Modify the Tool |
| Two existing capabilities share a new workflow | Add a third Capability that composes the others; do not modify either original |
| You are tempted to call a capability from inside a tool | Stop. Redesign. You have the layers backwards. |

---

### Decision 2: UnifiedContext as a Single Dataclass

**What:** Every tool and capability receives `UnifiedContext` — a single dataclass containing the full turn state: message, session, history, user identity, config overrides, attachments, active capability, and knowledge base.

**Rationale:** Before `UnifiedContext`, adding a new piece of context to a tool meant updating every function signature in the call chain. A single dataclass means you add one field in `deeptutor/core/context.py` and every consumer can read it immediately without any other file changes.

**Trade-off:** Every consumer receives the full context, including fields it does not use. A tool that only needs the user's message still carries session history and attachment metadata. This is acceptable at DeepTutor's scale. It becomes a problem if `UnifiedContext` grows to dozens of fields that only one or two tools ever use — the object becomes a dumping ground with unclear ownership.

**Lesson:** When does this pattern break down?

- When fields accumulate that only one capability ever reads, and those fields have complex lifecycles (e.g., streaming state machines, large intermediate buffers). At that point, carry the specialized state in a separate dataclass and attach it to `context.extra` or pass it alongside context as a second argument.
- When the same field means different things in different capabilities. If `context.knowledge_base` is used as "the KB to search" in `chat` but as "the KB to compile from" in the Book Engine, you have a naming collision waiting to cause a bug. Factor it out into capability-specific context objects that wrap `UnifiedContext`.

---

### Decision 3: Prompt Externalization in YAML

**What:** Every LLM prompt is stored in a YAML file under `deeptutor/prompts/` (or `deeptutor/book/prompts/` for Book Engine blocks). Python code loads the prompt at runtime and interpolates variables.

**Rationale:** Changing a prompt should not require a Python deployment. Bilingual support (English/Chinese, etc.) should not require forking the codebase. Product teams and non-developers can tune prompts without understanding the Python runtime.

**Trade-off:** YAML files can drift from the Python code that reads them. If a prompt template references `{session_summary}` but the code no longer populates that variable, the substitution silently becomes the literal string `{session_summary}` in the LLM call. There is no compile-time type check. The only guard is a test that exercises the prompt with all expected variables.

**Lesson:** How to add a new prompt without breaking existing behavior:

1. Add the new YAML file under the correct prompt directory.
2. Define every variable the template uses. Do not leave any `{variable}` without a corresponding population site in Python.
3. Add a unit test that loads the YAML, provides all required variables, and asserts the rendered string contains expected substrings.
4. If the new prompt replaces an existing one, keep the old YAML file temporarily and gate the switch behind a config flag. Remove the old file only after the new behavior is validated in production.

---

### Decision 4: Versioned KB Indexes

**What:** Each KB can hold multiple index versions simultaneously. A version corresponds to a specific embedding model and its parameters. When you change `EMBEDDING_MODEL`, a new version is created — the old version is not deleted.

**Rationale:** Switching embedding models requires re-embedding every document. Before versioning, that meant destroying your existing searchable index during the transition. A user who changed `EMBEDDING_MODEL` in `.env` would get a broken RAG until the full re-embedding completed. Versioned indexes let the old version remain queryable while the new version builds.

**Trade-off:** Disk usage grows as versions accumulate. A large KB with many historical embedding model changes can consume significant storage. There is no automatic garbage collection — old versions must be deleted manually (or by a maintenance script).

**Lesson:** When to delete old versions vs. keep them:

- Keep an old version as long as you might need to roll back to the embedding model it represents. This is usually until the new version is confirmed healthy in production.
- Delete old versions as part of a scheduled maintenance task, not during a live deploy. Never delete a version that is currently the active version for any user.
- If you are running multi-user and different users are on different embedding models (because their KBs were created at different times), deleting old versions can break those users silently. Audit active versions before any deletion.

---

### Decision 5: StreamBus Fan-Out with Sequence Numbers

**What:** `StreamBus` is an async fan-out bus. One capability run produces `StreamEvent` objects. Multiple subscribers — the WebSocket handler, TutorBot channel forwarding, and the audit/logging subscriber — receive every event independently. Each event carries a monotonically increasing `seq` number.

**Rationale:** The capability should not know whether its output is going to a browser, a Telegram bot, or a log file. The `seq` number enables reconnect-resume: a WebSocket that drops mid-stream can reconnect, report the last `seq` it received, and get only the events it missed.

**Trade-off:** Event history for the current turn is held in memory until the turn ends. If a subscriber is slow — for instance, a TutorBot forwarder that is waiting on a rate-limited Telegram API — it blocks its own queue but does not block other subscribers. However, if a slow subscriber's backlog grows unbounded (because events arrive faster than it can consume), you eventually hit memory pressure. The design assumes subscribers process faster than capabilities produce, which is true for most LLM output rates but could fail under pathological conditions (e.g., a capability that floods 10,000 events per second while a subscriber is blocked on network I/O).

**Lesson:** What breaks if you add a slow subscriber:

- Other subscribers are not affected — fan-out is independent per subscriber.
- The slow subscriber's own queue grows. If it never catches up, you need to add a max-queue-depth guard and a drop policy (drop oldest, drop newest, or raise an error).
- Never add a slow subscriber that performs synchronous blocking I/O (database writes, HTTP calls) directly in the event loop. Wrap it in `asyncio.create_task` or push to a background queue.

---

### Decision 6: AUTH_ENABLED as an Explicit Flag

**What:** Multi-user authentication is off by default. Single users and developers can run DeepTutor without any auth setup. The full isolation and JWT system only activates when `AUTH_ENABLED=true`.

**Rationale:** The overwhelming majority of DeepTutor installs are single-user, local, on a laptop or personal server. Requiring auth setup for those users creates friction with no security benefit. Developers testing new features locally should not need to manage tokens and user databases.

**Trade-off:** The flag makes it dangerously easy to ship a production instance with auth disabled. A developer who forgets to set `AUTH_ENABLED=true` in production gives all users full access to all data with no identity checks.

**Lesson:** Deployment checklist discipline is the only mitigation. The system cannot protect you from a misconfigured deploy. The correct practice is to bake `AUTH_ENABLED=true` into your production infrastructure-as-code (Docker Compose, Helm values, systemd environment file) and never rely on human memory to set it. Treat it like `DEBUG=false` in Django — the kind of setting that must be wrong before you can deploy.

---

### Decision 7: `[tutorbot]` as a Separate Install Layer

**What:** The TutorBot integration (Telegram, Slack, etc.) is not bundled with the core DeepTutor install. It is an optional extra: `pip install deeptutor[tutorbot]`.

**Rationale:** Channel SDK dependencies — `python-telegram-bot`, `slack-sdk`, and their transitive dependencies — are large, have their own version conflicts, and are completely irrelevant to users who only want the web UI. Bundling them by default would slow install times and increase the surface area for dependency conflicts for every single user.

**Lesson:** Dependency layering is a first-class design decision. When a feature requires heavy or platform-specific dependencies, it belongs in an optional extra — not in the base install. When evaluating a new integration (e.g., a Discord channel, a Teams bot), the first question is not "how do we implement it" but "should this be a `[tutorbot]` extension or a new extra group?"

---

### Decision 8: Matrix E2EE as Explicit Opt-In

**What:** End-to-end encryption for the Matrix channel (via `libolm` / `python-olm`) is not enabled by default. Users must explicitly opt in with an environment flag and install the native library themselves.

**Rationale:** `libolm` has a native C build step that fails on new toolchain versions, ARM Macs with specific Xcode configurations, and certain Linux distributions with non-standard library paths. The failure mode is a cryptic build error during `pip install` that blocks the entire DeepTutor install. Most Matrix deployments in enterprise environments use server-side TLS and do not require E2EE at the client level.

**Lesson:** Opt-in over opt-out for any dependency with native build risk. The cost of opt-in is that users who want E2EE must take an extra step. The cost of opt-out is that every single install breaks on any platform where the native build fails. Opt-out failure costs are paid by all users; opt-in costs are paid only by users who need the feature.

---

### Decision 9: Book Engine Parallel to ChatOrchestrator

**What:** The Book Engine (`deeptutor/book/`) does not go through `ChatOrchestrator`. It has its own entry point, its own pipeline stages, and its own streaming path. It is not a capability in the capability registry.

**Rationale:** Books are long-running (minutes, not seconds), multi-stage, non-conversational processes. Forcing a book compilation through `ChatOrchestrator` — which is designed for single-turn question/answer cycles — would require either (a) making the orchestrator aware of multi-stage pipelines with checkpointing, or (b) wrapping a multi-minute operation inside a single "capability run" that holds a connection open for the entire duration. Both are wrong abstractions.

**Lesson:** Recognizing when a new system needs its own entry point is one of the most important senior-level skills. The question to ask is: does this fit the existing execution model without contorting it? If the honest answer is no, build a parallel system. The cost of a second entry point is modest. The cost of abusing an existing abstraction until it collapses under the weight of a use case it was never designed for is much higher.

---

### Decision 10: No Mocks in Integration Tests

**What:** DeepTutor's integration test suite does not mock the LLM, the embedding model, or the RAG pipeline. It runs against real (or locally hosted) endpoints.

**Rationale:** This rule was established after an incident. A migration introduced a schema change in the KB index format. The unit tests passed because the mock returned a hardcoded result that matched the old schema. The real LlamaIndex pipeline failed silently. The bug reached production because integration tests with mocked services never caught the schema mismatch.

**Lesson:** Mock at the right level. Unit tests should mock external I/O to run fast. Integration tests should not mock the system under test — they exist precisely to catch the failures that unit tests with mocks cannot. The boundary is: mock things outside your system (external APIs, the network) at the integration test level; never mock the core pipeline components the test is supposed to verify.

---

## 3. Seven "What Do We Touch?" Questions

These are the questions a senior engineer must be able to answer without looking anything up. Each answer lists the files and layers involved.

### "We want to add a new block type to the Book Engine."

| Step | File / Layer |
|---|---|
| 1. Define the block dataclass | `deeptutor/book/models.py` — add a new `@dataclass` for the block's fields |
| 2. Write the block generator | `deeptutor/book/blocks/<your_block>_generator.py` — implements `generate(block, sources, context)` |
| 3. Register the generator | `deeptutor/book/compiler.py` — add an entry in the `_GENERATORS` dispatch dict |
| 4. Write the prompt YAML | `deeptutor/book/prompts/<your_block>.yaml` — the LLM prompt for generating this block's content |
| 5. Update the PagePlanner prompt | `deeptutor/book/prompts/page_planner.yaml` — include the new block type in the planner's list of available blocks so it can emit it |
| 6. Add a test | `tests/book/test_<your_block>_generator.py` — generate a real example and assert structure |

Nothing else changes. `ChatOrchestrator` is not touched. `UnifiedContext` is not touched.

---

### "We want to support a new LLM provider."

| Step | File / Layer |
|---|---|
| 1. Add provider config | `deeptutor/config/llm_config.py` — add a new provider enum value and its required env vars |
| 2. Write the client wrapper | `deeptutor/services/llm/<provider>_client.py` — wraps the provider SDK, implements the shared `LLMClient` interface (stream, complete, count_tokens) |
| 3. Register in the factory | `deeptutor/services/llm/factory.py` — add a branch in `create_llm_client()` that instantiates your client when the provider is selected |
| 4. Add SSL patch if needed | `deeptutor/services/llm/ssl_patch.py` — if the new provider SDK uses `httpx`, wire it into the shared `DISABLE_SSL_VERIFY` patch |
| 5. Update model access | `deeptutor/multi_user/model_access.py` — add the new provider's model IDs to the grantable model list |
| 6. Document the env vars | `.env.example` — add the new provider's keys with comments |

Capabilities, tools, and prompts do not change. They talk to the `LLMClient` interface, not to provider SDKs directly.

---

### "We want to add a new capability."

| Step | File / Layer |
|---|---|
| 1. Write the capability class | `deeptutor/capabilities/<name>.py` — subclass `BaseCapability`, implement `run(context)` as an async generator of `StreamEvent` |
| 2. Register it | `deeptutor/capabilities/registry.py` — add an entry mapping the capability name string to your class |
| 3. Write the agent config | `deeptutor/prompts/agents.yaml` — add the agent config block (stage names, token budgets, tool list) for your capability |
| 4. Write prompts | `deeptutor/prompts/<name>_*.yaml` — one file per LLM call stage |
| 5. Add an integration test | `tests/capabilities/test_<name>.py` — send a real context and assert `StreamEvent` types are correct |

`ChatOrchestrator` is not touched. It reads the registry dynamically.

---

### "A user reports RAG is returning stale results."

Work through this diagnostic path in order:

```
1. Check the KB version
   deeptutor/services/rag/index_versioning.py
   → Is the active version's meta.json showing status: "ready"?
   → Does the embedding signature in meta.json match the current EMBEDDING_MODEL?

2. Check when the index was last built
   → meta.json has a build timestamp.
   → Was the index built before the documents were last updated?

3. Check if the documents were re-uploaded after the index was built
   → data/knowledge_bases/<kb>/raw/ — compare file modification times to meta.json build time.
   → If documents are newer than the index, trigger a reindex.

4. Check for a version mismatch
   → If EMBEDDING_MODEL changed after the index was built, a new version should have been
     created. If it was not, the retriever may be using cosine similarity across incompatible
     embedding spaces. This produces confident but semantically meaningless results.

5. Check the retriever configuration
   → deeptutor/services/rag/smart_retriever.py
   → What is the top-K setting? A very low top-K may exclude the relevant chunk.
   → Is the similarity threshold too high? A threshold that is too strict silently drops results.

6. Test the retrieval in isolation
   → Use the /api/v1/debug/rag endpoint (if available in dev mode) to query the index
     directly and inspect scores and returned chunks.
```

---

### "We want to deploy to 50 concurrent users — what are the bottlenecks?"

| Bottleneck | Why | Mitigation |
|---|---|---|
| LLM API rate limits | Each concurrent user can be mid-stream on a 10–30s LLM call. 50 users means up to 50 simultaneous LLM API connections. Most providers have per-minute token limits and per-second request limits. | Implement a request queue with per-user rate limiting in `deeptutor/services/llm/factory.py`. Consider multiple API keys with a round-robin distributor. |
| SQLite write contention | SQLite supports only one writer at a time. 50 concurrent sessions that each write session state, memory, and audit logs will serialize writes. Read throughput is fine; write throughput collapses above ~20 concurrent writers. | Migrate the session/memory/audit storage layer to PostgreSQL. `deeptutor/services/storage/` is the abstraction point. |
| WebSocket connection count | Each user holds one persistent WebSocket connection. This is lightweight per-connection but requires the event loop to be healthy. A blocking coroutine anywhere in the loop will cause all 50 connections to stall. | Profile the event loop under load. Confirm all I/O in the hot path is fully async. |
| Embedding throughput | If 50 users are all uploading documents simultaneously, the embedding step (CPU or GPU bound) becomes a queue. | Run embedding in a dedicated worker process with a job queue (see `deeptutor/services/embedding/`). Do not embed in the request handler. |
| StreamBus memory | 50 simultaneous capability runs, each with in-memory event history, multiplied by any slow subscribers. | Set a max-history limit in `StreamBus` and evict old events once all current subscribers have consumed them. |

---

### "We want to add a new embedding provider."

| Step | File / Layer |
|---|---|
| 1. Write the embedder class | `deeptutor/services/embedding/<provider>_embedder.py` — implements `EmbeddingProvider` interface: `embed_texts(texts) -> list[list[float]]` |
| 2. Register in the factory | `deeptutor/services/embedding/factory.py` — add a branch for the new provider |
| 3. Update the signature | `deeptutor/services/rag/embedding_signature.py` — ensure the new provider produces a distinct signature string so versioned indexes are correctly differentiated |
| 4. Update model access | `deeptutor/multi_user/model_access.py` — add the new provider's embedding model IDs to the grantable list |
| 5. Test with KB round-trip | Create a KB, embed documents with the new provider, run a search query, assert results are returned with scores above threshold |

Note: changing `EMBEDDING_MODEL` to a new provider in production will trigger a new index version for every existing KB. Budget time for re-embedding if the KB corpus is large.

---

### "A new language needs to be supported in prompts."

| Step | File / Layer |
|---|---|
| 1. Add language detection or user preference | `deeptutor/core/context.py` — add a `language` field to `UnifiedContext` (or read it from user profile in `deeptutor/multi_user/models.py`) |
| 2. Update prompt loading | `deeptutor/services/prompt_service.py` — update `load_prompt()` to accept a language parameter and look up `<name>.<lang>.yaml` before falling back to `<name>.yaml` |
| 3. Create translated YAML files | For each prompt that needs translation, create `<name>.<lang>.yaml` alongside the existing `<name>.yaml`. Example: `chat_respond.zh.yaml` alongside `chat_respond.yaml`. |
| 4. Set the language in context | Wherever the context is built for a new turn (in the WebSocket handler or TutorBot handler), populate `context.language` from the user's session preference or browser locale. |
| 5. Test language fallback | Confirm that a language with no translated YAML falls back to the default language without error, rather than raising a `FileNotFoundError`. |

---

## 4. Performance Mental Model

When reasoning about DeepTutor performance, internalize this hierarchy:

```
Slowest → Fastest

1. LLM API call          1–30 seconds per call
                         Dominates everything. Every other optimization
                         is noise compared to reducing LLM call count.

2. Document embedding    ~100ms per chunk
                         Acceptable for upload-time indexing.
                         Unacceptable in the request path.
                         Rule: never embed at query time.

3. Database writes       ~1–10ms (SQLite); ~1–5ms (PostgreSQL)
                         Fine per-request. Problematic under high concurrency
                         with SQLite due to write serialization.

4. Vector similarity     ~1–10ms (LlamaIndex in-process)
search                   Fast. Not a bottleneck at current scale.

5. Prompt loading        ~1ms (YAML file read + interpolation)
                         Negligible. Do not optimize until profiled.

6. WebSocket frame       ~0.1ms per frame
dispatch                 Not a bottleneck. StreamBus fan-out is the
                         relevant cost, not the WebSocket itself.
```

### What streaming actually hides

LLM streaming via WebSocket does not make the LLM faster. It makes the user's perceived wait time shorter. The first token arrives in 0.5–2s; the user sees output immediately and does not notice that the complete response takes 10s. This is the single most important UX optimization in DeepTutor's architecture. Remove streaming and a capable RAG pipeline suddenly feels broken.

### Book Engine: parallel compilation amortizes block latency

A book with 30 blocks, each requiring one LLM call at 5s average, would take 150s sequentially. With parallel block compilation in Stage 5, blocks on the same page compile concurrently. With adequate API rate limits, 30 blocks can compile in ~10–20s. Blocking behavior in any block generator (synchronous I/O, `time.sleep`) destroys this parallelism silently — the block holds the semaphore and starves other blocks.

### The SQLite cliff

SQLite is fine for one user. Two users is fine. Ten users is fine for reads. At high-concurrency writes (50+ users writing session state simultaneously), SQLite's serialized write lock causes request queuing. The symptom is not errors — it is latency spikes on operations that should take 1ms taking 200ms or more. The solution is not SQLite tuning; it is migrating to PostgreSQL via the `deeptutor/services/storage/` abstraction layer.

---

## 5. How to Evaluate a PR or Feature Addition

Use this checklist when reviewing a PR that adds or modifies DeepTutor functionality:

### Architectural fit

- [ ] Does the change add a Tool, a Capability, a Book Engine block, or a new system? Is that the right layer for this functionality?
- [ ] If a new system, does it go through `ChatOrchestrator` or does it correctly bypass it?
- [ ] Does the change respect the one-way dependency between Tools and Capabilities?
- [ ] If a new field is added to `UnifiedContext`, is it truly a turn-level concern, or does it belong in a more specific object?

### Prompt hygiene

- [ ] Are new prompts in YAML, not hardcoded strings in Python?
- [ ] Does every `{variable}` in the YAML have a corresponding population site in Python?
- [ ] Is there a test that exercises the prompt with all variables and asserts output structure?

### Multi-user safety

- [ ] Does any new file path construction go through `PathService`, or does it hardcode `data/user/`?
- [ ] If the new feature touches a resource that should be access-controlled, does it check `grants.py`?
- [ ] Is the feature behavior correct when `AUTH_ENABLED=false` and when `AUTH_ENABLED=true`?

### Performance

- [ ] Does the change introduce any blocking I/O in the async event loop?
- [ ] If the change touches the streaming path, does it hold any lock across an `await`?
- [ ] If the change adds a new StreamBus subscriber, is it guaranteed to process events at least as fast as they are produced?
- [ ] Does the change embed at request time? (It should not.)

### Deployment safety

- [ ] Does the change introduce a new environment variable? Is it documented in `.env.example`? Does it have a safe default?
- [ ] Does the change add a native dependency? If yes, should it be an optional extra?
- [ ] If the change affects auth or isolation behavior, has it been tested with both `AUTH_ENABLED` values?

### Test coverage

- [ ] Is there an integration test (not mocked) for the happy path?
- [ ] Is there a test for the failure path (bad input, missing KB, provider error)?
- [ ] If the change touches the Book Engine, is there a test that produces a real compiled block?

---

## 6. When to Fork vs. Extend vs. Modify

This is the hardest judgment call in system design. Use this decision tree:

```
New requirement arrives
         │
         ▼
Does it fit within the current execution model
without requiring the model to change?
         │
    YES  │  NO
         │   └──► Is the new execution model reusable
         │         beyond this one feature?
         │              │
         │         YES  │  NO
         │              │   └──► Modify an existing entry point
         │              │         carefully, with a feature flag
         │              │
         │              ▼
         │         Build a parallel system
         │         (like Book Engine vs. ChatOrchestrator)
         │
         ▼
Does it add behavior or change behavior?
         │
    ADD  │  CHANGE
         │   └──► Is the existing behavior still needed for any user?
         │              │
         │         YES  │  NO
         │              │   └──► Modify in place.
         │              │         Deprecate and remove old behavior.
         │              │
         │              ▼
         │         Extend with a flag or parameter.
         │         Do not silently change behavior for existing users.
         │
         ▼
Add via the appropriate extension point
(see Section 7).
```

### Fork only when:

- The new feature and the existing code share no common behavior and have diverging futures. Sharing code would create coupling with no benefit.
- The existing abstraction was designed for a fundamentally different access pattern. Trying to fit the new use case creates hacks that obscure both uses.

### Modify in place when:

- The change improves all users of the existing component with no trade-off.
- The change fixes incorrect behavior (a bug, not a design disagreement).

### Extend (add a parameter, subclass, or registration) when:

- Some users need the new behavior; others must be unaffected.
- The new behavior is a valid specialization of the existing abstraction.

---

## 7. Extension Points Map

DeepTutor is explicitly designed to be extended at these points. Each extension point follows a registration pattern: you add a file and register it; nothing else needs changing.

| Extension Point | Register In | What You Add |
|---|---|---|
| **New Tool** | `deeptutor/tools/registry.py` | A function + descriptor in `deeptutor/tools/<name>_tool.py` |
| **New Capability** | `deeptutor/capabilities/registry.py` | A `BaseCapability` subclass in `deeptutor/capabilities/<name>.py` |
| **New Book Engine block type** | `deeptutor/book/compiler.py` (`_GENERATORS` dict) | A generator in `deeptutor/book/blocks/<name>_generator.py` and a YAML in `deeptutor/book/prompts/<name>.yaml` |
| **New LLM provider** | `deeptutor/services/llm/factory.py` | A client class in `deeptutor/services/llm/<provider>_client.py` |
| **New embedding provider** | `deeptutor/services/embedding/factory.py` | An embedder class in `deeptutor/services/embedding/<provider>_embedder.py` |
| **New TutorBot channel** | `deeptutor/tutorbot/channels/registry.py` | A channel class in `deeptutor/tutorbot/channels/<channel>.py` (installed via `[tutorbot]` extra) |
| **New prompt language** | Implicit — prompt loader reads `<name>.<lang>.yaml` | A translated YAML alongside the default YAML, with no Python changes |
| **New access-controlled resource type** | `deeptutor/multi_user/grants.py` | A new `resource_type` constant and a resolver in `deeptutor/multi_user/<resource>_access.py` |

### What is NOT designed to be extended without deeper surgery

- `StreamBus` fan-out topology. Adding a new subscriber is straightforward; changing the delivery semantics (e.g., guaranteed delivery, durable queues) requires rearchitecting `stream_bus.py`.
- `UnifiedContext` fields that represent new turn-level execution modes. These usually require changes in `orchestrator.py` as well.
- `PathService` path layout. Changing where workspaces live on disk breaks existing installations. Path layout changes require a migration script.

---

## 8. Graduation Checklist

After completing all 14 phases, you should be able to do each of the following without referring to documentation:

### Architecture and Mental Model

- [ ] Draw the full message flow from WebSocket receive to StreamBus emit from memory, naming every layer
- [ ] Explain why Tools and Capabilities are separate layers and what breaks if you violate the boundary
- [ ] Explain why the Book Engine is not a capability and what would break if it were forced through `ChatOrchestrator`
- [ ] Explain the `seq` counter in `StreamBus` and how reconnect-resume works
- [ ] Explain the difference between a versioned KB index and a re-indexed KB

### Extending the System

- [ ] Add a new Tool to the registry and call it from an existing Capability
- [ ] Add a new Capability that composes two existing Tools
- [ ] Add a new Book Engine block type end-to-end (generator, YAML prompt, compiler registration, test)
- [ ] Add support for a new LLM provider without touching any Capability or Tool
- [ ] Add a new embedding provider and verify the version signature correctly differentiates it from an existing provider

### Configuration and Deployment

- [ ] List every environment variable that must be set for a production multi-user deployment and explain why each one is required
- [ ] Reproduce and diagnose a CORS error caused by `AUTH_ENABLED=true` without `CORS_ORIGIN` set
- [ ] Identify the risk of deploying with `AUTH_ENABLED=false` and explain the correct mitigation
- [ ] Explain when `DISABLE_SSL_VERIFY` is safe and when it is blocked by the production guard
- [ ] Decide whether a new feature's dependency belongs in the base install or in an optional extra

### Debugging and Diagnosis

- [ ] Diagnose stale RAG results by working through the version, embedding signature, and retriever configuration
- [ ] Identify a SQLite write-contention symptom (latency spikes, not errors) and name the migration path
- [ ] Identify blocking I/O in an async event loop and explain why it stalls all concurrent WebSocket connections
- [ ] Explain why mocking the RAG pipeline in an integration test can mask a schema migration bug

### Code Review

- [ ] Review a PR that adds a new capability and identify whether it respects the Tool/Capability boundary
- [ ] Review a PR that adds a new prompt and verify every YAML variable has a Python population site
- [ ] Review a PR that adds a new file path construction and verify it uses `PathService`
- [ ] Review a PR that adds a new StreamBus subscriber and assess whether it can become a bottleneck

---

## 9. Exercises

These are open-ended design challenges. There are no single correct answers — the point is to reason through trade-offs explicitly.

**Exercise 1: Bloated Context**
`UnifiedContext` has grown to 40 fields. Several capabilities each use only 5–8 of them, and the fields they use do not overlap much. What is your strategy for managing this? What are the risks of splitting the context object? What would you preserve and what would you change?

**Exercise 2: A New Entry Point**
A product manager wants DeepTutor to support a "quiz mode" where the system proactively generates a question, waits for the user's answer, evaluates it, and provides feedback — without the user sending an initial message. Does this fit through `ChatOrchestrator`? Through a new Capability? Does it need its own entry point? Design the architecture and justify every choice.

**Exercise 3: Rate Limiting Under Load**
You are deploying to a company with 200 employees, all of whom may use DeepTutor during the workday. The LLM provider has a limit of 60 requests per minute per API key. How do you design a queuing and rate-limiting layer that is fair to all users, does not block the event loop, and degrades gracefully when the queue is full? Identify every file you would touch.

**Exercise 4: Zero-Downtime Embedding Migration**
You need to migrate all users' KBs from OpenAI `text-embedding-ada-002` to a local model. You cannot take DeepTutor offline. Users must be able to search their KBs during the migration. Design the migration strategy. What is the state of the system at each step? What happens if the migration is interrupted halfway?

**Exercise 5: Slow Subscriber Postmortem**
A new logging subscriber was added to `StreamBus` that writes every `StreamEvent` to a remote observability service via HTTP. Under load, users start reporting that chat responses feel slow — the streaming animation stalls for 2–3 seconds mid-response. Diagnose the root cause, explain what the correct architecture for this subscriber should be, and list every file that needs to change.

**Exercise 6: The Wrong Abstraction**
A developer proposes adding a `BookCapability` class that wraps the Book Engine and registers it in the capability registry. Their argument: "Then users can trigger book generation through the normal chat interface by typing a command." Evaluate this proposal. What are the legitimate benefits? What are the architectural risks? What is the correct counter-proposal if the feature goal is valid?

---

## Congratulations

You have completed all 14 phases of the DeepTutor learning plan.

You started with an overview of what DeepTutor is. You installed it, traced a message through the RAG pipeline, learned the Tool and Capability layers, understood how prompts are externalized, how the KB versioning system protects your indexes, how the Book Engine compiles long-form content, how memory and skills give the system persistence, how WebSocket streaming hides LLM latency, and how multi-user auth isolates workspaces. You now have the architectural judgment to extend the system correctly, diagnose failures at the right layer, evaluate new features before they are built, and deploy DeepTutor safely to real users.

The codebase will change. New providers will be added, new block types will be created, new channels will be built. But the judgment you have developed — knowing which layer owns which concern, when to extend an abstraction versus when to build alongside it, and what the right question is before writing any code — does not expire.

---

*Phase 14 of 14 · Option 4 Beginner→Senior Plan*
