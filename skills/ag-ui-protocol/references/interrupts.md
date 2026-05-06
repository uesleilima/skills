# Interrupts (Human-in-the-Loop Pause/Resume)

AG-UI exposes HITL as an **interrupt-aware run lifecycle**: a run terminates with `RUN_FINISHED { outcome: { type: "interrupt", interrupts: [...] } }`, the client resolves each interrupt, and the next `RunAgentInput` carries a `resume` array that addresses every open interrupt id. The new run continues from the pause point.

This is the canonical mechanism for tool approval, edit-with-approve, structured input forms, out-of-band policy decisions, and any other "pause and ask the human" flow.

---

## Lifecycle

```
Run 1: RUN_STARTED → ... → ToolCall*/TextMessage*/StateSnapshot ... → RUN_FINISHED { outcome.interrupt }
                                                                       │
                                                                       ▼
                                                       Client resolves interrupts (UI)
                                                                       │
                                                                       ▼
Run 2: RUN_STARTED → ToolCallResult / continued work → RUN_FINISHED { outcome.success }
```

The two runs share the same `threadId`. `parentRunId` is **orthogonal** — it tracks branching/time-travel, not interrupt linkage. The link is `resume[].interruptId → interrupts[].id`.

---

## Types

### `RunFinished` outcome (server emits)

```ts
type RunFinishedOutcome =
  | { type: "success" }
  | { type: "interrupt"; interrupts: Interrupt[] }   // non-empty array

type RunFinishedEvent = {
  type: "RUN_FINISHED"
  threadId: string
  runId: string
  result?: unknown
  outcome?: RunFinishedOutcome
}
```

If `outcome` is omitted, treat as success (legacy producers).

### `Interrupt`

```ts
type Interrupt = {
  id: string                                      // correlation key — used by resume[]
  reason: string                                  // taxonomy below
  message?: string                                // human-readable prompt
  toolCallId?: string                             // when bound to a prior tool call
  responseSchema?: JsonSchema                     // schema for resume.payload
  expiresAt?: string                              // ISO-8601; stale resumes → RunError
  metadata?: Record<string, any>                  // framework-specific
}
```

### `resume` (client emits on next `RunAgentInput`)

```ts
type RunAgentInput = {
  // ... usual fields
  resume?: Array<{
    interruptId: string
    status: "resolved" | "cancelled"
    payload?: any                                 // shape matches Interrupt.responseSchema
  }>
}
```

- `resolved` — user provided input. Express denials as **payload content** (e.g., `{ approved: false }`), not as a separate status.
- `cancelled` — user abandoned. Omit `payload`.

---

## Reason taxonomy

| `reason` | Semantics | Companion fields |
|---|---|---|
| `tool_call` | Interrupt tied to a specific tool call awaiting decision | `toolCallId` is required |
| `input_required` | Agent needs structured input to proceed | `responseSchema` should be set |
| `confirmation` | Free-standing yes/no decision (not bound to a tool) | `responseSchema` optional, defaults to boolean |
| `<framework>:<name>` | Custom (e.g., `langgraph:database_modification`, `mastra:workflow_suspend`) | Free-form |
| `core:*` | **Reserved** for future spec additions — do not use |

Clients should switch on known core values and render dedicated UI; for unknown reasons, render generic UI from `message`, `responseSchema`, and `metadata`.

---

## Contract rules (the eight commandments)

1. **Same thread.** `resume` requests must use the same `threadId` as the interrupted run.
2. **Resume linkage.** Every `resume[].interruptId` must reference an `id` from the interrupted run's `interrupts[]`.
3. **Cover every open interrupt.** A single `resume[]` must address all open interrupts. No partial resumes.
4. **Pending interrupts block new input.** If a thread has unresolved interrupts, any `RunAgentInput` on that thread **must** include `resume`. Non-conforming inputs → emit `RUN_ERROR`.
5. **Idempotency.** Same `(threadId, interruptId, status, payload)` resumes must be replay-safe.
6. **Payload validation.** If `responseSchema` is set, validate `payload` (server) and emit `RUN_ERROR` on mismatch. Clients should validate before submitting too.
7. **Expiry.** Stale resumes (past `expiresAt`) → `RUN_ERROR`. Don't accept them silently.
8. **Graceful errors.** Use `RUN_ERROR` for missing/invalid resume payloads; never silent failures.

---

## State at the interrupt boundary

**Before** emitting the `RUN_FINISHED` that carries the interrupt, the agent **must** emit any state required for resume via `STATE_SNAPSHOT` and `MESSAGES_SNAPSHOT` events.

This rule makes the protocol resume-mode-agnostic: replay-style continuations (rebuild context from messages + state) and checkpoint-style continuations (restore a suspended coroutine) must produce identical observable behavior on resume. If your framework uses native checkpointing, that's an implementation detail — the wire contract still requires the snapshots.

```
... agent work ...
STATE_SNAPSHOT     { snapshot: { ... } }
MESSAGES_SNAPSHOT  { messages: [ ... ] }
RUN_FINISHED       { outcome: { type: "interrupt", interrupts: [ ... ] } }
```

---

## Tool-bound interrupts (`reason: "tool_call"`)

When an interrupt carries `reason: "tool_call"` and a `toolCallId`, the tool call spans two runs. The full audit trail:

1. **Run 1** — `TOOL_CALL_START` → `TOOL_CALL_ARGS` (the agent's proposed args) → `TOOL_CALL_END` → state snapshots → `RUN_FINISHED { outcome.interrupt }`.
2. **Client** — collects user decision (and edits, if supported), submits `RunAgentInput.resume` on the next request.
3. **Run 2** — agent does **not** re-emit `TOOL_CALL_START`/`ARGS`/`END`. It emits `TOOL_CALL_RESULT` against the original `toolCallId`, then continues work and ends with `RUN_FINISHED { outcome.success }`.

### Approve-with-edits pattern

Recommended `responseSchema` shape:

```json
{
  "type": "object",
  "properties": {
    "approved":   { "type": "boolean" },
    "editedArgs": {
      "type": "object",
      "description": "Full replacement of the tool args. Not merged."
    }
  },
  "required": ["approved"]
}
```

`editedArgs` is a **full replacement**, not a partial merge. Its presence in the schema is the **capability signal** that the client may render edit UI. Agents implementing this should also set `humanInTheLoop.approveWithEdits = true` in `getCapabilities()`.

---

## Worked examples

### Minimal tool approval

Server (interrupted run):

```json
{
  "type": "RUN_FINISHED",
  "threadId": "t-1",
  "runId": "r-1",
  "outcome": {
    "type": "interrupt",
    "interrupts": [
      {
        "id": "int-1",
        "reason": "tool_call",
        "message": "Send email to a@b.com with subject 'Hi'?",
        "toolCallId": "tc-001",
        "responseSchema": {
          "type": "object",
          "properties": { "approved": { "type": "boolean" } },
          "required": ["approved"]
        }
      }
    ]
  }
}
```

Client resumes:

```json
{
  "threadId": "t-1",
  "runId": "r-2",
  "state": { ... },
  "messages": [ ... ],
  "tools": [ ... ],
  "context": [ ... ],
  "forwardedProps": { ... },
  "resume": [
    { "interruptId": "int-1", "status": "resolved", "payload": { "approved": true } }
  ]
}
```

Server in run 2 emits `RUN_STARTED` → `TOOL_CALL_RESULT { toolCallId: "tc-001", content: "<actual outcome>" }` → `RUN_FINISHED { outcome: { type: "success" } }`.

### Approve-with-edits (full audit)

Interrupt with editable schema:

```json
{
  "id": "int-2",
  "reason": "tool_call",
  "toolCallId": "tc-42",
  "message": "Send email? You can edit the body before approving.",
  "responseSchema": {
    "type": "object",
    "properties": {
      "approved":   { "type": "boolean" },
      "editedArgs": {
        "type": "object",
        "properties": {
          "to":      { "type": "string", "format": "email" },
          "subject": { "type": "string" },
          "body":    { "type": "string" }
        }
      }
    },
    "required": ["approved"]
  }
}
```

Resume with edits:

```json
{
  "resume": [{
    "interruptId": "int-2",
    "status":      "resolved",
    "payload": {
      "approved":   true,
      "editedArgs": { "to": "a@b.com", "subject": "Hi", "body": "Hi (revised)" }
    }
  }]
}
```

Audit trail for `tc-42`:

- Run 1 `TOOL_CALL_ARGS` — agent's original proposal.
- Run 2 `RunAgentInput.resume[0].payload.editedArgs` — user's edits.
- Run 2 `TOOL_CALL_RESULT` — actual execution outcome.

### Parallel interrupts

```json
{
  "outcome": {
    "type": "interrupt",
    "interrupts": [
      { "id": "i-1", "reason": "tool_call", "toolCallId": "tc-a", "message": "Approve sendEmail to x?" },
      { "id": "i-2", "reason": "tool_call", "toolCallId": "tc-b", "message": "Approve sendEmail to y?" },
      { "id": "i-3", "reason": "tool_call", "toolCallId": "tc-c", "message": "Approve sendEmail to z?" }
    ]
  }
}
```

Client resumes (mixing resolved/cancelled is fine):

```json
{
  "resume": [
    { "interruptId": "i-1", "status": "resolved",  "payload": { "approved": true  } },
    { "interruptId": "i-2", "status": "resolved",  "payload": { "approved": true  } },
    { "interruptId": "i-3", "status": "cancelled" }
  ]
}
```

In run 2 the agent emits `TOOL_CALL_RESULT` for `tc-a` and `tc-b`, treats `tc-c` as not executed.

### Non-tool input request

```json
{
  "outcome": {
    "type": "interrupt",
    "interrupts": [{
      "id": "int-form",
      "reason": "input_required",
      "message": "Please provide the quarterly filing details.",
      "responseSchema": {
        "type": "object",
        "properties": {
          "quarter": { "type": "string", "enum": ["Q1","Q2","Q3","Q4"] },
          "year":    { "type": "integer", "minimum": 2000 },
          "revenue": { "type": "number" }
        },
        "required": ["quarter", "year", "revenue"]
      },
      "expiresAt": "2026-04-20T17:00:00Z"
    }]
  }
}
```

Client resumes with the full payload validated against the schema.

---

## Server-side implementation hints

- Persist the agent's checkpoint (or enough state to rebuild it) keyed by `threadId` so the resumed run can restore. The state can be derived from the `STATE_SNAPSHOT`/`MESSAGES_SNAPSHOT` you emitted, but native checkpointing is faster.
- Validate the incoming `resume[]` strictly against the previous run's `interrupts[]` (load the persisted set). Reject any mismatch with `RUN_ERROR`.
- For tool-bound interrupts, when `payload.editedArgs` is present and `approveWithEdits` is supported, **execute the tool with the edited args** in run 2. Audit log both the original and edited args.
- Emit `TOOL_CALL_RESULT` even for `cancelled` interrupts if you want the conversation history to record the rejection — content can be `"<not executed: user cancelled>"`.

### LangGraph mapping (Python)

LangGraph already has a native pause/resume primitive — `langgraph.types.interrupt()` and `Command(resume=…)`. `ag-ui-langgraph` translates these to AG-UI events automatically:

| LangGraph (server) | AG-UI (wire) |
|---|---|
| `interrupt({"tool": name, "args": args, "tool_call_id": id})` inside a tool node | `RUN_FINISHED { outcome: { type: "interrupt", interrupts: [...] } }` (preceded by `STATE_SNAPSHOT` + `MESSAGES_SNAPSHOT`) |
| `interrupt({"reason": "input_required", "responseSchema": {...}})` from any node | Same — the dict is passed through as the `Interrupt` payload |
| Resume via `Command(resume=value)` on `graph.astream_events(...)` | Client sends new `RunAgentInput` whose `forwarded_props.command.resume` carries the value |
| LangGraph checkpointer | The "persist enough state to resume" side of the contract — already done for you |

**Pause from a tool node:**

```python
from langgraph.types import interrupt

async def confirm_send_email(state):
    decision = interrupt({
        "tool": "sendEmail",
        "args": state["pending_email"],
        "tool_call_id": state["tool_call_id"],
    })
    if not decision.get("approved"):
        return {"messages": [ToolMessage(content="<not executed: user cancelled>", tool_call_id=state["tool_call_id"])]}
    actual_args = decision.get("editedArgs") or state["pending_email"]
    return {"messages": [send_email(**actual_args)]}
```

**Receive the resume value on the next run.** The frontend sends a regular `RunAgentInput` with the resume payload tucked into `forwarded_props.command.resume`. `LangGraphAgent.run()` reads it and passes it to `Command(resume=…)` automatically:

```python
# Client perspective (TypeScript)
await agent.runAgent({ forwardedProps: { command: { resume: { approved: true } } } })
```

**Edge case: stale frontend-tool interrupts.** If your AG-UI tooling fires `interrupt()` for fire-and-forget frontend tools (e.g. UI navigation) and the user submits a regular message instead of a resume, the graph stays paused and the next run re-emits the stale interrupt. The Backbase Delivery OS adapter (`AGUIAdapter._maybe_auto_resume_frontend_tools`) shows one way to detect this case (active interrupts + no `resume` value + matching `ToolMessage`s in `run_input.messages`) and inject a resume value automatically so the graph unblocks. Worth replicating if you build similar tools.

**Multiple parallel interrupts.** When a single LangGraph step calls `interrupt()` from several parallel tool calls, AG-UI surfaces all of them in `outcome.interrupts[]`. The client must address every open interrupt in its resume payload — partial resumes raise `RUN_ERROR`.

**Subclassing for resume edge cases.** If the default `prepare_stream` heuristic ("more checkpoint messages than frontend sent ⇒ regenerate last response") misfires for your interrupt resume path, override it. The Backbase adapter does this by detecting `len(interrupts) > 0 and resume_input is not None`, then bypassing the regenerate path and calling `Command(resume=…)` directly — see [server.md › Subclassing `LangGraphAgent`](server.md#subclassing-langgraphagent).

## Client-side implementation hints

- After `onRunFinishedEvent`, inspect `event.outcome`:
  ```ts
  agent.subscribe({
    onRunFinishedEvent: ({ event }) => {
      if (event.outcome?.type === "interrupt") {
        renderInterrupts(event.outcome.interrupts)
      }
    },
  })
  ```
- Build resume UI from `interrupt.message` + `interrupt.responseSchema`. Use a JSON Schema form library (`react-jsonschema-form`, `Form.io`, `jsonforms`).
- When the user submits, attach the `resume` array to the next `agent.runAgent()` call. Most SDKs accept it via `forwardedProps.resume` or a dedicated `resume` parameter — check the version you're on. The wire shape is always `RunAgentInput.resume`.
- Pre-validate `payload` against `responseSchema` to give immediate feedback before the round trip.
- Surface `expiresAt` as a countdown; disable submit when stale.
- Idempotency keys: include the `(threadId, interruptId, status, payload)` tuple so a retried submission is safe.

## Capability flags

Declare HITL support in `getCapabilities()`:

```ts
{
  humanInTheLoop: {
    supported:        true,
    approvals:        true,
    interventions:    true,
    feedback:         true,
    interrupts:       true,   // emits the interrupt-aware lifecycle
    approveWithEdits: true,   // tool-call interrupts accept editedArgs
  }
}
```

Clients should gate the interrupt UI behind `humanInTheLoop.interrupts` (otherwise fall back to legacy completion handling).

---

## Errors that produce `RUN_ERROR`

| Cause | Description |
|---|---|
| Stale resume | Submitted past `expiresAt`. |
| Schema violation | `payload` does not match `responseSchema`. |
| Unknown interrupt id | `resume[].interruptId` does not correlate with any open interrupt. |
| Partial resume | Open interrupts not all addressed in the same `resume[]`. |
| Missing resume | New `RunAgentInput` on a thread with pending interrupts omits `resume`. |
