# AG-UI Event Reference

All AG-UI communication is a stream of `BaseEvent` objects. The `type` field is the discriminator. Wire format is JSON (camelCase); Python SDK (`ag_ui.core`) exposes snake_case attributes that serialize to camelCase automatically.

```ts
interface BaseEvent {
  type: EventType
  timestamp?: number    // Optional, ms since epoch
  rawEvent?: any        // Optional, source event before transformation (for adapters)
}
```

```python
# Python equivalents — all importable from ag_ui.core
from ag_ui.core import EventType, BaseEvent
# subclasses: RunStartedEvent, TextMessageContentEvent, ToolCallChunkEvent, ...
```

## EventType enum (full list)

| Category | Events | Python event classes (`ag_ui.core`) |
|---|---|---|
| Lifecycle | `RUN_STARTED`, `RUN_FINISHED`, `RUN_ERROR`, `STEP_STARTED`, `STEP_FINISHED` | `RunStartedEvent`, `RunFinishedEvent`, `RunErrorEvent`, `StepStartedEvent`, `StepFinishedEvent` |
| Text message | `TEXT_MESSAGE_START`, `TEXT_MESSAGE_CONTENT`, `TEXT_MESSAGE_END`, `TEXT_MESSAGE_CHUNK` | `TextMessageStartEvent`, `TextMessageContentEvent`, `TextMessageEndEvent`, `TextMessageChunkEvent` |
| Tool call | `TOOL_CALL_START`, `TOOL_CALL_ARGS`, `TOOL_CALL_END`, `TOOL_CALL_RESULT`, `TOOL_CALL_CHUNK` | `ToolCallStartEvent`, `ToolCallArgsEvent`, `ToolCallEndEvent`, `ToolCallResultEvent`, `ToolCallChunkEvent` |
| State | `STATE_SNAPSHOT`, `STATE_DELTA`, `MESSAGES_SNAPSHOT` | `StateSnapshotEvent`, `StateDeltaEvent`, `MessagesSnapshotEvent` |
| Activity | `ACTIVITY_SNAPSHOT`, `ACTIVITY_DELTA` | `ActivitySnapshotEvent`, `ActivityDeltaEvent` |
| Reasoning | `REASONING_START`, `REASONING_MESSAGE_START`, `REASONING_MESSAGE_CONTENT`, `REASONING_MESSAGE_END`, `REASONING_MESSAGE_CHUNK`, `REASONING_END`, `REASONING_ENCRYPTED_VALUE` | `ReasoningStartEvent`, `ReasoningMessageStartEvent`, `ReasoningMessageContentEvent`, `ReasoningMessageEndEvent`, `ReasoningMessageChunkEvent`, `ReasoningEndEvent`, `ReasoningEncryptedValueEvent` |
| Special | `RAW`, `CUSTOM` | `RawEvent`, `CustomEvent` |
| Deprecated | `THINKING_*` (use `REASONING_*` instead) | — |

---

## Lifecycle

### `RUN_STARTED` (mandatory, first)

```ts
{
  type: "RUN_STARTED"
  threadId: string
  runId: string
  parentRunId?: string    // For branching/time travel — references a prior run on same thread
  input?: RunAgentInput   // Exact agent input (may omit messages already in history)
}
```

### `RUN_FINISHED` (mandatory terminal — success path)

```ts
{
  type: "RUN_FINISHED"
  threadId: string
  runId: string
  result?: any                          // Free-form completion payload
  outcome?:                             // Discriminated union (interrupt-aware)
    | { type: "success" }
    | { type: "interrupt"; interrupts: Interrupt[] }
}
```

- **`outcome` omitted** → legacy / treated as success.
- **`outcome.type === "interrupt"`** → run paused, the `interrupts[]` array is non-empty, client must resume. See [interrupts.md](interrupts.md).

### `RUN_ERROR` (mandatory terminal — failure path)

```ts
{
  type: "RUN_ERROR"
  message: string
  code?: string
}
```

After `RUN_ERROR`, no further events for this run. Use this for unrecoverable agent failures, `resume` validation failures, expired interrupts, etc.

### `STEP_STARTED` / `STEP_FINISHED` (optional, paired)

```ts
{ type: "STEP_STARTED",  stepName: string }
{ type: "STEP_FINISHED", stepName: string }
```

Use to expose internal phases (LangGraph node names, plan steps). `stepName` must match between start/finish. Highly recommended for long runs.

---

## Text messages (assistant streaming)

Pattern: `TEXT_MESSAGE_START` → N × `TEXT_MESSAGE_CONTENT` → `TEXT_MESSAGE_END`. All share the same `messageId`.

### `TEXT_MESSAGE_START`

```ts
{
  type: "TEXT_MESSAGE_START"
  messageId: string
  role: "assistant"   // Always "assistant" — user messages don't stream
}
```

### `TEXT_MESSAGE_CONTENT`

```ts
{
  type: "TEXT_MESSAGE_CONTENT"
  messageId: string
  delta: string       // NON-EMPTY — empty deltas raise validation errors
}
```

Concatenate all `delta`s in order to reconstruct the message text.

### `TEXT_MESSAGE_END`

```ts
{ type: "TEXT_MESSAGE_END", messageId: string }
```

### `TEXT_MESSAGE_CHUNK` (convenience — auto start/end)

```ts
{
  type: "TEXT_MESSAGE_CHUNK"
  messageId?: string                                          // Required on FIRST chunk
  role?: "developer" | "system" | "assistant" | "user"        // Defaults to "assistant"
  delta?: string                                              // May be empty to close
}
```

The JS/TS client auto-expands chunks into the standard triad. First chunk for a `messageId` implies `START`; switching `messageId` or stream completion implies `END`. Useful when adapting from APIs that already give you single-chunk frames.

---

## Tool calls

Pattern: `TOOL_CALL_START` → N × `TOOL_CALL_ARGS` → `TOOL_CALL_END` → (later) `TOOL_CALL_RESULT`.

### `TOOL_CALL_START`

```ts
{
  type: "TOOL_CALL_START"
  toolCallId: string
  toolCallName: string
  parentMessageId?: string   // Recommended: link to the assistant message that triggered it
}
```

### `TOOL_CALL_ARGS`

```ts
{
  type: "TOOL_CALL_ARGS"
  toolCallId: string
  delta: string              // JSON fragment — concatenate to a valid JSON string
}
```

### `TOOL_CALL_END`

```ts
{ type: "TOOL_CALL_END", toolCallId: string }
```

### `TOOL_CALL_RESULT` (sent after the tool actually executes)

```ts
{
  type: "TOOL_CALL_RESULT"
  messageId: string          // ID of the conversation message this result belongs to
  toolCallId: string
  content: string            // Tool output (typically JSON-stringified)
  role?: "tool"
}
```

This becomes a `ToolMessage` in `messages` history. The agent sees it on the next turn.

### `TOOL_CALL_CHUNK` (convenience — auto start/end)

```ts
{
  type: "TOOL_CALL_CHUNK"
  toolCallId?: string         // Required on FIRST chunk
  toolCallName?: string       // Required on FIRST chunk
  parentMessageId?: string
  delta?: string
}
```

Same auto-expansion semantics as `TEXT_MESSAGE_CHUNK`.

---

## State synchronization

### `STATE_SNAPSHOT`

```ts
{ type: "STATE_SNAPSHOT", snapshot: any }   // Full replacement
```

Sent at run start, after reconnect, or when delta application fails. Client **replaces** its state — does not merge.

### `STATE_DELTA`

```ts
{
  type: "STATE_DELTA"
  delta: JsonPatchOperation[]       // RFC 6902
}

interface JsonPatchOperation {
  op: "add" | "remove" | "replace" | "move" | "copy" | "test"
  path: string                      // RFC 6901 JSON Pointer
  value?: any                       // For add, replace
  from?: string                     // For move, copy
}
```

Apply with `fast-json-patch` (JS) or `jsonpatch` (Python). On conflict → request fresh `STATE_SNAPSHOT`.

### `MESSAGES_SNAPSHOT`

```ts
{ type: "MESSAGES_SNAPSHOT", messages: Message[] }
```

Full conversation history. Sent at boundaries (interrupt boundary, reconnect, branch). Client replaces `messages`.

---

## Activity (frontend-only structured progress)

Activity messages render as UI widgets (plan, search-in-progress, scrape progress). They are **not** sent to the LLM on subsequent turns.

### `ACTIVITY_SNAPSHOT`

```ts
{
  type: "ACTIVITY_SNAPSHOT"
  messageId: string
  activityType: string              // e.g. "PLAN", "SEARCH"
  content: Record<string, any>
  replace?: boolean                 // Default true; if false, ignore when message exists
}
```

### `ACTIVITY_DELTA`

```ts
{
  type: "ACTIVITY_DELTA"
  messageId: string
  activityType: string
  patch: JsonPatchOperation[]       // RFC 6902 applied to the activity content
}
```

---

## Reasoning (chain-of-thought visibility + ZDR)

Pattern: `REASONING_START` → (optionally) `REASONING_MESSAGE_*` triad → (optionally) `REASONING_ENCRYPTED_VALUE` → `REASONING_END`.

```ts
{ type: "REASONING_START", messageId: string }
{ type: "REASONING_MESSAGE_START", messageId: string, role: "reasoning" }
{ type: "REASONING_MESSAGE_CONTENT", messageId: string, delta: string }
{ type: "REASONING_MESSAGE_END", messageId: string }
{ type: "REASONING_MESSAGE_CHUNK", messageId?: string, delta?: string }
{ type: "REASONING_END", messageId: string }
{
  type: "REASONING_ENCRYPTED_VALUE"
  subtype: "message" | "tool-call"
  entityId: string                  // ID of message or tool call to attach to
  encryptedValue: string            // Opaque blob — client stores, forwards, never decrypts
}
```

Use cases:

- **Visible reasoning summary**: emit `REASONING_MESSAGE_*` with the user-facing summary.
- **Privacy-preserving CoT**: emit only `REASONING_ENCRYPTED_VALUE` — client stores, never sees plaintext, returns it on next turn so the agent can decrypt and resume context.
- **Both**: summary visible + encrypted full CoT attached to the same `messageId`.

---

## Special

### `RAW` (passthrough)

```ts
{ type: "RAW", event: any, source?: string }
```

Wraps non-AG-UI events from external systems. The receiver must understand `source` to handle them.

### `CUSTOM` (application-defined)

```ts
{ type: "CUSTOM", name: string, value: any }
```

Open extension point. Document custom events per project — no auto-render.

---

## `RunAgentInput` (request body shape)

```ts
type RunAgentInput = {
  threadId: string
  runId: string
  parentRunId?: string
  state: any
  messages: Message[]
  tools: Tool[]
  context: Context[]
  forwardedProps: any
  resume?: Array<{                    // Present only after an interrupt
    interruptId: string
    status: "resolved" | "cancelled"
    payload?: any
  }>
}
```

| Field | Notes |
|---|---|
| `threadId` | Conversation identifier. Persists across runs. |
| `runId` | This run's identifier. Echo back in every event. |
| `parentRunId` | For branching/time travel. |
| `state` | Free-form; the agent's current state object. |
| `messages` | Full message history (User/Assistant/System/Tool/Activity/Reasoning). |
| `tools` | Frontend-defined tools the agent may call. JSON Schema in `parameters`. |
| `context` | `[{ description, value }]` — scratchpad for ad-hoc context. |
| `forwardedProps` | Free-form passthrough; useful for auth, feature flags, debug. |
| `resume` | Required when the previous run finished with an interrupt. See [interrupts.md](interrupts.md). |

## `Message` types (in `messages` history)

Discriminated by `role`:

| Role | Type | Key fields |
|---|---|---|
| `"user"` | `UserMessage` | `content: string \| InputContent[]` (multimodal) |
| `"assistant"` | `AssistantMessage` | `content?`, `toolCalls?: ToolCall[]`, `encryptedContent?` |
| `"system"` | `SystemMessage` | `content` |
| `"tool"` | `ToolMessage` | `content`, `toolCallId`, `error?`, `encryptedValue?` |
| `"developer"` | `DeveloperMessage` | `content` (debug/dev-only) |
| `"activity"` | `ActivityMessage` | `activityType`, `content: Record<string, any>` (frontend-only) |
| `"reasoning"` | `ReasoningMessage` | `content`, `encryptedValue?` |

`UserMessage.content` accepts plain string or `InputContent[]`:

```ts
type InputContent =
  | { type: "text"; text: string }
  | { type: "image";    source: InputContentSource; metadata?: any }
  | { type: "audio";    source: InputContentSource; metadata?: any }
  | { type: "video";    source: InputContentSource; metadata?: any }
  | { type: "document"; source: InputContentSource; metadata?: any }

type InputContentSource =
  | { type: "data"; value: string; mimeType: string }   // base64 inline
  | { type: "url";  value: string; mimeType?: string }  // http(s) or data URL
```

## `ToolCall` (embedded in `AssistantMessage.toolCalls`)

```ts
{
  id: string
  type: "function"
  function: { name: string; arguments: string }   // arguments is a JSON-encoded string
  encryptedValue?: string
}
```

## `Tool` (passed in `RunAgentInput.tools`)

```ts
{
  name: string
  description: string
  parameters: any   // JSON Schema for arguments
}
```

## `Context`

```ts
{ description: string; value: string }
```

---

## Event flow patterns

1. **Start–Content–End** for streaming content (text, tool calls, reasoning).
2. **Snapshot–Delta** for state sync.
3. **Lifecycle** (`*_STARTED` / `*_FINISHED|ERROR`) for run/step boundaries.

## Capability discovery (optional, agent-side)

Agents can implement `getCapabilities(): Promise<AgentCapabilities>` to advertise what they support (transport, tools, multimodal, reasoning, HITL, etc.). Clients should treat `undefined` as unknown and gate UI on declared capabilities. Full type: see `AgentCapabilities` in the AG-UI core types.

## See also

- [server.md](server.md) for emitting these events from a server.
- [client.md](client.md) for consuming them.
- [interrupts.md](interrupts.md) for the interrupt-aware lifecycle.
- [state-tools-reasoning.md](state-tools-reasoning.md) for state-management and tool/reasoning patterns.
