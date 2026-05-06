# State, Tools, Reasoning, Capabilities

This file covers the **patterns built on top of the wire events**: shared state sync, tool-call lifecycle, reasoning (with optional encryption), the `getCapabilities()` contract, activity messages, and serialization/branching. For raw event payloads, see [events.md](events.md). For HITL pause/resume, see [interrupts.md](interrupts.md).

---

## Shared state

State is a **structured JSON object** that round-trips between agent and frontend on every run. The agent receives the latest state in `RunAgentInput.state` and emits updates as `STATE_SNAPSHOT` / `STATE_DELTA` events. The client merges them and sends the resulting state on the next run.

### Snapshot vs delta

| Event | Payload | When to use |
|---|---|---|
| `STATE_SNAPSHOT` | `{ snapshot: <full state> }` — complete replacement | First emission, after major rewrites, or to recover from delta-apply errors |
| `STATE_DELTA` | `{ delta: JsonPatchOperation[] }` — RFC 6902 patches | Incremental updates during streaming. Bandwidth-friendly. |
| `MESSAGES_SNAPSHOT` | `{ messages: Message[] }` — full history | Replace conversation history (after compaction or branching). |

**Rule of thumb:** emit one `STATE_SNAPSHOT` near the start of the run, then `STATE_DELTA` events for incremental updates. Re-snapshot after large structural changes.

### Applying deltas (client side)

Use a real RFC 6902 implementation — never hand-roll patch application:

| Language | Library |
|---|---|
| TypeScript / JS | `fast-json-patch` |
| Python | `jsonpatch` |

```ts
import { applyPatch } from "fast-json-patch"

case EventType.STATE_DELTA: {
  try {
    const result = applyPatch(state, event.delta, true, false)  // validate=true, mutate=false
    state = result.newDocument
  } catch (err) {
    // Conflict: request fresh snapshot from agent (re-run, or surface UX)
    requestStateResnapshot()
  }
}
```

Don't mutate the original object. Treat state as immutable; produce a new document each apply.

### Emitting deltas (agent side)

Compute the patch against the previous state you emitted, not against `RunAgentInput.state` directly (the client may have applied other deltas in between).

```python
import jsonpatch
from ag_ui.core import StateDeltaEvent, EventType

delta = jsonpatch.make_patch(prev_state, new_state).patch
yield StateDeltaEvent(type=EventType.STATE_DELTA, delta=delta)
prev_state = new_state
```

### LangGraph mapping (Python)

For LangGraph workflows, you almost never compute deltas by hand. `ag-ui-langgraph` ships `StateStreamingMiddleware` (registered automatically by `LangGraphAgent`) that:

1. Snapshots the LangGraph state at run start and emits `STATE_SNAPSHOT`.
2. Diffs subsequent state updates against the prior emission and emits `STATE_DELTA` (RFC 6902 patches).
3. Falls back to a fresh `STATE_SNAPSHOT` when the schema changes or the diff would be larger than the snapshot.
4. Emits `MESSAGES_SNAPSHOT` at subgraph boundaries so the client always sees a coherent message history when nodes split work.

To emit ad-hoc state updates from inside a node — useful for streaming progress without waiting for the node to return — call `copilotkit_emit_state(config, new_state)` (from `copilotkit.langgraph`):

```python
from copilotkit.langgraph import copilotkit_emit_state

async def research_node(state, config):
    state["progress"] = 0
    await copilotkit_emit_state(config, state)
    for i, source in enumerate(sources):
        state["progress"] = (i + 1) / len(sources)
        state["last_source"] = source
        await copilotkit_emit_state(config, state)
    return state
```

If you don't use CopilotKit, `LangGraphAgent` still emits the right events when each node returns its updated state — explicit emissions are only needed for *intra-node* progress.

**Filtering internal-only state keys.** Some keys in your LangGraph state are protocol-internal and shouldn't leak to the frontend (e.g. `agui_tools`, `agui_context`, `messages`). Either keep them out of the channels your snapshots include, or override `_dispatch_event` / state-emitting helpers in a `LangGraphAgent` subclass to strip them. The Backbase Delivery OS routes drop `messages`, `agui_tools`, and `agui_context` when serializing state for the `/state` endpoint — same pattern applies to streamed snapshots.

### State design tips

- **Flat-ish keys.** Deep nested mutations produce verbose patches. Group by feature: `{ checkout: {...}, search: {...}, profile: {...} }`.
- **Stable shape.** Avoid renaming top-level keys mid-run; downstream JSON Pointers break.
- **Don't put secrets in state.** It round-trips through the client. Server-only secrets stay server-side.
- **Don't serialize blobs.** Binary content (images, PDFs) belongs in messages or storage URLs, not in state.
- **Never store auth tokens or PII** that the user shouldn't see.

### Conflict resolution

If the client and agent both write the same path concurrently, the agent's last `STATE_SNAPSHOT` is the source of truth. Clients that allow user-initiated state edits should:

1. Apply the user's change locally.
2. Send the new state in the next `RunAgentInput.state`.
3. Reconcile if the agent's response patches conflict — typically by re-snapshotting.

---

## Tools

Tools in AG-UI are **frontend-defined**. The client passes a list of `Tool` definitions on every `RunAgentInput`; the agent picks from them and emits tool-call events. The client executes the tool and pushes the result back into `messages` for the next run.

### Tool shape

```ts
interface Tool {
  name: string                     // unique id
  description: string              // when/why the agent should use it
  parameters: JsonSchema           // standard JSON Schema (must include `type`, `properties`, `required`)
}
```

The agent's LLM is given these tools verbatim; the schema is the only source of truth for argument validity. Don't paraphrase descriptions — write them as if they were docstrings the LLM will read.

### Tool-call lifecycle (single run)

```
TOOL_CALL_START   { toolCallId, toolCallName, parentMessageId? }
TOOL_CALL_ARGS    { toolCallId, delta: '{"que' }     # JSON fragments
TOOL_CALL_ARGS    { toolCallId, delta: 'ry":"x"}' }
TOOL_CALL_END     { toolCallId }
TOOL_CALL_RESULT  { toolCallId, content: "..." }     # if agent executes the tool
```

`TOOL_CALL_ARGS.delta` chunks must concatenate to a valid JSON string. Do **not** pre-parse and re-serialize — the LLM stream order matters.

### Two execution patterns

| Pattern | Where the tool runs | Lifecycle |
|---|---|---|
| **Server-executed** | Agent calls the tool itself (e.g., DB lookup, API call) | Agent emits `TOOL_CALL_RESULT` in the same run, then continues. |
| **Client-executed** | Client (browser/UI/CLI) executes after receiving the call | Agent emits `TOOL_CALL_END`, run ends, client appends a `ToolMessage` to `messages` and starts the next run. |

Client-executed tools enable HITL approval, UI control (open a modal, navigate, fill a form), and "frontend functions" patterns (CopilotKit's `useCopilotAction`).

### LangGraph: binding frontend tools to the LLM

Frontend tools arrive as `RunAgentInput.tools` (each carrying a JSON-Schema `parameters`). The LLM only sees them if you bind them to the model. The recommended pattern in `ag-ui-langgraph` workflows:

1. **State channel.** Add `agui_tools: NotRequired[list[dict]]` and `agui_context: NotRequired[list[dict]]` to your agent state TypedDict.
2. **Transport injection.** Before streaming, populate `state["agui_tools"] = [t.model_dump() for t in run_input.tools or []]`. The Backbase adapter does this in its overridden `run()` (`_inject_agui_state`).
3. **LangChain agent middleware.** In an `AgentMiddleware.awrap_model_call`, build a `StructuredTool` per AG-UI tool — Pydantic `args_schema` from the JSON Schema, passthrough function returning `{"tool": name, "args": kwargs}` — and append them to the model's bound tools.
4. **Optional pause.** A tool flagged `interrupt: true` calls `interrupt({"tool": name, "args": args, "tool_call_id": id})` instead of returning, pausing the graph for HITL execution. See [interrupts.md](interrupts.md).

This keeps the AG-UI transport layer free of LangChain/LangGraph types and lets multiple agents reuse the same middleware.

### Sending tool results back

Add a `ToolMessage` to the next `RunAgentInput.messages`:

```json
{
  "id": "result-789",
  "role": "tool",
  "toolCallId": "tool-123",
  "content": "true"
}
```

The agent treats it as historical context and continues reasoning.

### Tool-call interrupts (approval, edit-with-approve)

When a tool call must be reviewed before execution, end the run with an `Interrupt` whose `reason: "tool_call"` and `toolCallId` matches the proposed call. The user resolves it, the next run emits `TOOL_CALL_RESULT` against the same `toolCallId`. Full mechanics in [interrupts.md](interrupts.md).

### Parallel tool calls

If the agent supports it (`capabilities.tools.parallelCalls = true`), multiple `TOOL_CALL_START`/`END` triplets may be in flight under different `toolCallId`s. The client must buffer args per-id and not assume sequential ordering.

### Common tool patterns

| Pattern | `name` example | Notes |
|---|---|---|
| Approval | `confirmAction` | Returns boolean; gates a downstream action |
| Data lookup | `fetchUserData` | Server-side execution preferred |
| UI navigation | `navigateTo` | Always client-executed |
| Generative UI | `renderComponent` | Args carry props for a frontend component |
| HITL form | `requestUserInput` | Often replaced by `input_required` interrupts |

---

## Reasoning

Reasoning lets agents stream their **chain-of-thought** as a first-class signal — separate from the final assistant response. Use it for "thinking" indicators, audit logs, and ZDR-compliant context continuity.

### Event flow

```
REASONING_START                 { messageId: "reasoning-1" }
  REASONING_MESSAGE_START       { messageId: "summary-1" }
  REASONING_MESSAGE_CONTENT     { messageId: "summary-1", delta: "Analyzing..." }
  REASONING_MESSAGE_END         { messageId: "summary-1" }
  REASONING_ENCRYPTED_VALUE     { subtype: "message", entityId: "summary-1", encryptedValue: "..." }
REASONING_END                   { messageId: "reasoning-1" }
```

`REASONING_*` is the current spec. `THINKING_*` is **deprecated** and removed in 1.0.0 — emit `REASONING_*` for new work.

### Reasoning message

```ts
interface ReasoningMessage {
  id: string
  role: "reasoning"           // distinct from "assistant"
  content: string             // visible content
  encryptedValue?: string     // opaque blob; client stores and forwards
}
```

The `role: "reasoning"` discriminator keeps reasoning out of the assistant's final-response history while still allowing agents to consume prior reasoning in subsequent turns.

### Visibility modes

| Mode | What the user sees | What the agent persists |
|---|---|---|
| **Full** | The whole chain-of-thought streamed verbatim | Same content in history |
| **Summary** | A short visible summary | Encrypted blob carries the detailed reasoning |
| **Hidden** | Nothing (no `REASONING_MESSAGE_*`) | `REASONING_ENCRYPTED_VALUE` only |

Choose summary mode by default in production: it gives the user a "thinking" UX without exposing internal reasoning, and supports ZDR.

### Encrypted reasoning (ZDR / `store: false`)

When the agent must **not** persist plaintext reasoning on the client (HIPAA, SOC 2, GDPR right-to-erasure, OpenAI `store: false`, Anthropic `extended-thinking` with encryption):

1. Emit a visible summary via `REASONING_MESSAGE_*`.
2. Emit `REASONING_ENCRYPTED_VALUE { subtype: "message", entityId, encryptedValue }` carrying the encrypted full chain-of-thought.
3. Client stores the encrypted blob alongside the message and forwards it in the next `RunAgentInput.messages[].encryptedValue` — the agent decrypts to restore context.

`subtype` is either `"message"` (binds to a `ReasoningMessage.id`) or `"tool-call"` (binds to a `ToolCall.id`). Both forms round-trip transparently for state continuity.

### Capability flags

```ts
{
  reasoning: {
    supported: true,
    streaming: true,        // emit content via REASONING_MESSAGE_CONTENT (vs single REASONING_MESSAGE_END payload)
    encrypted: true,        // emit REASONING_ENCRYPTED_VALUE for ZDR
  }
}
```

Clients gate the "thinking" UI behind `reasoning.supported` and the encrypted-blob storage path behind `reasoning.encrypted`.

---

## Activity messages (vs reasoning)

`ActivityMessage` and `ACTIVITY_*` events expose **what the agent is doing** (tool runs, sub-agent spawns, retrieval queries) — not what it's thinking.

| | Reasoning | Activity |
|---|---|---|
| Purpose | Internal thought | Operational status |
| Sent back to agent? | Yes (state continuity) | No (display-only) |
| Encryption | Optional | N/A |
| Typical UI | Collapsible "Thinking" panel | Live progress timeline |

Use `ACTIVITY_SNAPSHOT` to seed the panel and `ACTIVITY_DELTA` (JSON Patch) for ongoing updates. Activity payload shape is application-defined — it's a free-form structured log.

---

## Capabilities

`agent.getCapabilities()` is the **discovery API** clients use to gate UI features. Implement it on every `AbstractAgent`/`HttpAgent` subclass; return only what you actually support so clients render accurately.

### Full surface

```ts
interface AgentCapabilities {
  identity?:        { name; description?; version? }
  transport?:       { streaming?; sse?; binary?; protocols? }
  tools?:           ToolsCapabilities             // see below
  output?:          { structuredOutput?; supportedMimeTypes? }
  state?:           { snapshots?; deltas?; memory?; persistentState? }
  multiAgent?:      { supported?; delegation?; handoffs?; subAgents? }
  reasoning?:       { supported?; streaming?; encrypted? }
  multimodal?:      { input?; output? }           // image, audio, video, pdf, file
  execution?:       { codeExecution?; sandboxed?; maxIterations?; maxExecutionTime? }
  humanInTheLoop?:  HumanInTheLoopCapabilities    // see interrupts.md
  custom?:          Record<string, unknown>
}
```

### Tools capability

```ts
interface ToolsCapabilities {
  supported?:      boolean         // can the agent call tools at all?
  items?:          Tool[]          // tools the agent provides intrinsically
  parallelCalls?:  boolean         // multiple in-flight tool calls per step?
  clientProvided?: boolean         // accepts RunAgentInput.tools?
}
```

Distinction: `items` describes the agent's *built-in* tools (e.g., a research agent's `web_search`). `clientProvided` declares whether it will use tools the **client** passes in `RunAgentInput.tools`.

### Client usage patterns

```ts
// 1. Adaptive UI
const caps = await agent.getCapabilities()
if (caps.multimodal?.input?.image) showImageUploadButton()
if (caps.reasoning?.supported)     mountThinkingPanel()
if (caps.humanInTheLoop?.interrupts) wireInterruptHandler()

// 2. Feature gating (degrade gracefully)
if (!caps.state?.deltas) {
  // Fall back to whole-snapshot updates only
}

// 3. Custom capability discovery
const myFeature = caps.custom?.["mycompany.feature.x"]
```

### Dynamic capabilities

Capabilities can change per-conversation (e.g., a tool unlocks once auth completes). Re-call `getCapabilities()` after sign-in or session boundaries.

---

## Serialization & branching

The event stream itself is the persistence layer. Save the raw event log; replay or compact it later.

### Compaction

`compactEvents(events: BaseEvent[]): BaseEvent[]` (from `@ag-ui/client`) collapses streamed deltas into snapshots while preserving observable behavior. Common rules:

- Concatenate adjacent `TEXT_MESSAGE_CONTENT` for the same `messageId`, replace the `START`/`CONTENT*`/`END` triple with a `MESSAGES_SNAPSHOT` entry.
- Collapse `TOOL_CALL_START`/`ARGS*`/`END` into a single tool-call record.
- Merge consecutive `STATE_DELTA` into one `STATE_SNAPSHOT`.
- Drop `RUN_STARTED.input.messages` already present earlier in the stream.

Use compaction before persisting long histories or when computing diffs in tests.

### Branching with `parentRunId`

```ts
{ type: "RUN_STARTED", threadId: "t1", runId: "r1" }
{ type: "RUN_STARTED", threadId: "t1", runId: "r2", parentRunId: "r1" }   // branch
{ type: "RUN_STARTED", threadId: "t1", runId: "r3", parentRunId: "r1" }   // alternate branch
```

Branches form a git-like DAG over an append-only log. Time-travel by replaying from any `runId` and ignoring its non-ancestors.

`parentRunId` is **orthogonal** to interrupts — interrupts use `resume[].interruptId` for linkage; `parentRunId` is for explicit branching.

---

## Cross-cutting checklist

When implementing or wiring any of these features, verify:

- [ ] `RunAgentInput.state` is always merged from the previous run's `STATE_SNAPSHOT`/`STATE_DELTA` before submission.
- [ ] Tool-call args are streamed verbatim — no pre-parse, no re-serialize.
- [ ] `TOOL_CALL_RESULT` is emitted (or a `ToolMessage` appended) before the next agent reasoning step.
- [ ] Reasoning events use `REASONING_*` (not deprecated `THINKING_*`).
- [ ] Encrypted reasoning blobs are stored opaquely on the client and forwarded in the next request.
- [ ] `getCapabilities()` reflects only what the agent actually does — clients shouldn't have to probe.
- [ ] State patches are applied with a real RFC 6902 library; conflicts trigger a fresh snapshot.
- [ ] No secrets in `state` or `forwardedProps`.
- [ ] Activity messages are display-only; never assume they round-trip back to the agent.

---

## Related

- [events.md](events.md) — wire payload reference for every event
- [server.md](server.md) — emitting these events from a server
- [client.md](client.md) — consuming these events on the client
- [interrupts.md](interrupts.md) — HITL pause/resume (uses tool-call + state events)
