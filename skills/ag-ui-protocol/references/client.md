# Consuming AG-UI Agents (Client Side)

Two consumer flavors:

- **Web/Node clients** use `@ag-ui/client`. Three composable layers:
  1. **Agents** — `HttpAgent` (talks to a remote AG-UI endpoint) or `AbstractAgent` (in-process / custom). Both expose `runAgent()`.
  2. **Subscribers** — react to events with typed handlers (`onTextMessageContentEvent`, `onToolCallStartEvent`, …) and optionally mutate `messages` / `state`.
  3. **Middleware** — sit between the consumer and the agent, transforming the event stream (auth, logging, filtering, retry).

- **Python consumers** drive an in-process `LangGraphAgent` (or any object with `async run(RunAgentInput) -> AsyncGenerator[BaseEvent, None]`) directly. There is no `HttpAgent` in the Python SDK — for cross-process consumption from Python, use any HTTP client that speaks SSE (`httpx`, `httpx-sse`, `aiohttp`). See [In-process Python consumer](#in-process-python-consumer) and [Python over HTTP](#python-over-http).

For 99% of front-ends it's: `new HttpAgent({ url })` → `agent.subscribe({...})` → `agent.runAgent({ tools, context })`.

---

## HttpAgent (talk to a remote endpoint)

```ts
import { HttpAgent, EventType } from "@ag-ui/client"

const agent = new HttpAgent({
  url: "https://api.example.com/agent",
  agentId:  "weather-bot",
  threadId: "thread-42",
  headers:  { Authorization: `Bearer ${token}` },
  initialMessages: [],
  initialState:    { unit: "celsius" },
})

const subscription = agent.subscribe({
  onTextMessageContentEvent: ({ textMessageBuffer }) => {
    renderAssistantText(textMessageBuffer)            // accumulated string
  },
  onToolCallStartEvent: ({ event }) => {
    showSpinner(event.toolCallName)
  },
  onToolCallEndEvent: ({ toolCallName, toolCallArgs }) => {
    hideSpinner()
    console.log(`called ${toolCallName} with`, toolCallArgs)
  },
  onRunFinishedEvent: ({ result }) => console.log("done", result),
  onRunErrorEvent:    ({ event }) => console.error(event.message),
})

agent.messages.push({ id: crypto.randomUUID(), role: "user", content: "Hi!" })

const { newMessages, result } = await agent.runAgent({
  tools:   frontendTools,                          // optional
  context: [{ description: "user-tz", value: "Europe/Amsterdam" }],
  forwardedProps: { feature_flags: ["beta"] },
})

subscription.unsubscribe()
```

What happens under the hood:

- `runAgent()` builds a `RunAgentInput` from `agent.messages`, `agent.state`, the parameters, and a generated `runId`.
- `HttpAgent` `POST`s it as JSON, sets `Accept: text/event-stream`, parses the SSE stream, and emits typed `BaseEvent`s.
- The agent's internal apply pipeline mutates `agent.messages` (appending streamed assistant messages, tool calls, tool results) and `agent.state` (applying snapshots/deltas) so React/Vue/etc. can reactively re-render against `agent.messages` / `agent.state`.

Common config knobs:

```ts
interface HttpAgentConfig extends AgentConfig {
  url: string
  headers?: Record<string, string>
}

interface AgentConfig {
  agentId?: string
  description?: string
  threadId?: string
  initialMessages?: Message[]
  initialState?: State
}
```

Override `requestInit(input)` on a subclass if you need custom request setup (e.g., signed URLs, custom Accept):

```ts
class MyAgent extends HttpAgent {
  protected requestInit(input: RunAgentInput): RequestInit {
    return {
      ...super.requestInit(input),
      headers: { ...super.requestInit(input).headers, "X-My-Header": "v" },
    }
  }
}
```

Cancel a run with `agent.abortRun()`.

---

## AbstractAgent (custom / in-process)

Build a custom agent when you don't have a remote endpoint — for example, a Vercel AI SDK call, a fake for tests, or a wrapper around an LLM library.

```ts
import { AbstractAgent, EventType, type BaseEvent, type RunAgentInput } from "@ag-ui/client"
import { Observable } from "rxjs"

class EchoAgent extends AbstractAgent {
  run(input: RunAgentInput): Observable<BaseEvent> {
    return new Observable<BaseEvent>(observer => {
      const messageId = crypto.randomUUID()
      observer.next({ type: EventType.RUN_STARTED,
                      threadId: input.threadId, runId: input.runId } as BaseEvent)
      observer.next({ type: EventType.TEXT_MESSAGE_START,
                      messageId, role: "assistant" } as BaseEvent)
      observer.next({ type: EventType.TEXT_MESSAGE_CONTENT,
                      messageId, delta: "echo: " + (input.messages.at(-1)?.content ?? "") } as BaseEvent)
      observer.next({ type: EventType.TEXT_MESSAGE_END, messageId } as BaseEvent)
      observer.next({ type: EventType.RUN_FINISHED,
                      threadId: input.threadId, runId: input.runId } as BaseEvent)
      observer.complete()
    })
  }
}

const agent = new EchoAgent()
agent.messages = [{ id: "u1", role: "user", content: "ping" }]
await agent.runAgent()
console.log(agent.messages)   // user → assistant("echo: ping")
```

`AbstractAgent` handles the full event-application loop for you (mutating `messages`, `state`, dispatching subscribers, running middleware). Subclasses only implement the abstract `run()` (and optionally `connect()`, `getCapabilities()`, `prepareRunAgentInput()`, `apply()`, `onError()`, `onFinalize()`).

Use `agent.events$` (a `ReplaySubject<BaseEvent>`) if you need raw access to the stream — late subscribers receive history.

---

## Subscribers (`AgentSubscriber`)

Subscribers are the recommended way to react to events. All handlers are optional, sync or async, and may return an `AgentStateMutation` to alter the agent's state mid-run:

```ts
interface AgentStateMutation {
  messages?: Message[]
  state?: State
  stopPropagation?: boolean   // prevent later subscribers from seeing this event
}
```

Two ways to register:

```ts
// Permanent — across all future runs
const sub = agent.subscribe(subscriber)
sub.unsubscribe()

// One-shot — only for this run
await agent.runAgent({ tools }, subscriber)
```

### Useful handlers

- **Lifecycle** — `onRunInitialized`, `onRunStartedEvent`, `onRunFinishedEvent`, `onRunErrorEvent`, `onRunFailed`, `onRunFinalized`.
- **Steps** — `onStepStartedEvent`, `onStepFinishedEvent`.
- **Text** — `onTextMessageStartEvent`, `onTextMessageContentEvent` (gets `textMessageBuffer` = accumulated string), `onTextMessageEndEvent`.
- **Tools** — `onToolCallStartEvent`, `onToolCallArgsEvent` (gets `toolCallBuffer` and parsed `partialToolCallArgs`), `onToolCallEndEvent` (gets final `toolCallArgs`), `onToolCallResultEvent`.
- **State** — `onStateSnapshotEvent`, `onStateDeltaEvent`, `onMessagesSnapshotEvent`, `onActivitySnapshotEvent`, `onActivityDeltaEvent`.
- **Reasoning** — there's no dedicated handler, use `onEvent` and switch on `EventType.REASONING_*`.
- **Generic** — `onEvent` (every event), `onRawEvent`, `onCustomEvent`.
- **State change** — `onMessagesChanged`, `onStateChanged`, `onNewMessage`, `onNewToolCall` (called *after* mutations apply).

### Example: persist messages on every change

```ts
agent.subscribe({
  onMessagesChanged: async ({ messages }) => {
    await saveToIndexedDB(agent.threadId, messages)
  },
})
```

### Example: enrich state at run start

```ts
agent.subscribe({
  onRunInitialized: async ({ state }) => ({
    state: { ...state, sessionId: await getSessionId() },
  }),
})
```

### Example: handle frontend tool calls (call back into the UI)

```ts
agent.subscribe({
  onToolCallEndEvent: async ({ toolCallName, toolCallArgs, event }) => {
    if (toolCallName === "confirmAction") {
      const ok = await showConfirmDialog(toolCallArgs.action)
      // Push the result back so the agent sees it on the next run
      agent.messages.push({
        id:         crypto.randomUUID(),
        role:       "tool",
        content:    String(ok),
        toolCallId: event.toolCallId,
      })
      // Trigger another run so the agent can react
      await agent.runAgent()
    }
  },
})
```

---

## Middleware

Middleware sits in the run pipeline (`runAgent()` only — `connectAgent()` skips middleware) and transforms the event stream. Use for stateless, cross-cutting concerns like logging, auth, rate limiting, and tool filtering.

```ts
import { type MiddlewareFunction, EventType } from "@ag-ui/client"
import { tap, map, finalize } from "rxjs/operators"

const logging: MiddlewareFunction = (input, next) =>
  next.run(input).pipe(
    tap(e => console.log(`[${input.runId}] ${e.type}`)),
    finalize(() => console.log(`[${input.runId}] done`)),
  )

agent.use(logging)
```

Class-based middleware can hold state and use `runNext` (auto-expands chunk events into full triads) or `runNextWithState` (also gives you the accumulated `messages` and `state` after each event):

```ts
import { Middleware, type RunAgentInput, AbstractAgent, type BaseEvent } from "@ag-ui/client"
import { Observable } from "rxjs"
import { map, tap } from "rxjs/operators"

class MetricsMiddleware extends Middleware {
  run(input: RunAgentInput, next: AbstractAgent): Observable<BaseEvent> {
    return this.runNextWithState(input, next).pipe(
      tap(({ event, messages, state }) => {
        if (event.type === EventType.RUN_FINISHED) {
          console.log("assistant turns:",
            messages.filter(m => m.role === "assistant").length)
        }
      }),
      map(({ event }) => event),
    )
  }
}

agent.use(new MetricsMiddleware())
```

### Built-in middleware

```ts
import { FilterToolCallsMiddleware } from "@ag-ui/client"

agent.use(new FilterToolCallsMiddleware({
  allowedToolCalls: ["search", "calculate"],
  // or: disallowedToolCalls: ["delete"]
}))
```

Filters emitted `TOOL_CALL_*` events. Does not stop the upstream model from generating them — this is a **rendering** filter.

### Order

`agent.use(a, b, c)` produces `a → b → c → agent → c → b → a` (events flow back through middleware after the agent emits). Wrap auth first, logging last, transformations between.

---

## React / CopilotKit

For React apps, the canonical client is **CopilotKit**. It wraps `HttpAgent`/`AbstractAgent`, plus components for chat UIs, frontend tools, and shared state. AG-UI is the wire layer; CopilotKit is the app layer.

Key hooks:

- `useCoAgent({ name, initialState })` — read/write agent state with React reactivity (uses `STATE_*` events under the hood).
- `useCopilotAction({ name, parameters, handler })` — define a frontend tool that the agent can call, with the handler returning the tool result. Maps directly to AG-UI's frontend-tools pattern (see [state-tools-reasoning.md](state-tools-reasoning.md)).
- `useCopilotChat()` — drop-in chat UI bound to an agent.

When *not* using CopilotKit, just call `agent.runAgent` from a React effect and surface `agent.messages` / `agent.state` via state setters in subscriber callbacks (or use a small library to wrap the `events$` observable).

---

## CLI / Node consumers

Vanilla Node (no React):

```ts
import { HttpAgent } from "@ag-ui/client"

const agent = new HttpAgent({ url: "http://localhost:8000" })
agent.messages = [{ id: "u1", role: "user", content: "Hello!" }]

await agent.runAgent({}, {
  onTextMessageStartEvent: () => process.stdout.write("🤖 "),
  onTextMessageContentEvent: ({ event }) => process.stdout.write(event.delta),
  onTextMessageEndEvent: () => process.stdout.write("\n"),
  onToolCallStartEvent: ({ event }) =>
    console.log(`\n🔧 ${event.toolCallName}`),
  onToolCallEndEvent: ({ toolCallArgs }) =>
    console.log("→", toolCallArgs),
})
```

For interactive REPLs, drive a `readline` loop and append each user input as a `UserMessage` before re-calling `runAgent()`. The agent persists `messages` between runs.

---

## Capability discovery

Before rendering UI, check what the agent supports:

```ts
const caps = await agent.getCapabilities?.()
if (caps?.tools?.supported)            enableToolUI()
if (caps?.reasoning?.supported)        enableReasoningPanel()
if (caps?.humanInTheLoop?.approvals)   enableApprovalUI()
if (caps?.multimodal?.input?.image)    showImageUploadButton()
```

`getCapabilities()` is optional — `undefined` means "unknown, render conservatively". See `AgentCapabilities` in events.md for the full type.

---

## Stream serialization & persistence

For history, branching, and replay, use the `compactEvents` utility:

```ts
import { compactEvents } from "@ag-ui/client"

const compacted = compactEvents(events)   // collapses streamed deltas to single events
await storage.save(threadId, JSON.stringify(compacted))
```

Compaction:

- Groups `TEXT_MESSAGE_START`/`CONTENT*`/`END` into a single concatenated `TEXT_MESSAGE_CONTENT`.
- Groups tool-call deltas into a single `TOOL_CALL_ARGS`.
- Leaves state, custom, and lifecycle events untouched.

For full replay/branching/time-travel semantics (using `parentRunId` and `RunStarted.input`), see the AG-UI Serialization spec.

---

## Cancellation

```ts
const promise = agent.runAgent({ ... })
// ... user clicks cancel ...
agent.abortRun()
await promise.catch(() => {})  // resolves with a RunAgentResult; abort surfaces as completion + a RUN_ERROR event
```

For `HttpAgent`, this triggers the underlying `AbortController` and tears down the SSE connection.

---

## In-process Python consumer

For tests, evals, scripts, or any Python code that needs to drive an agent without going over HTTP, call `LangGraphAgent.run(input)` directly. It returns an `AsyncGenerator[BaseEvent, None]` you can iterate.

```python
import asyncio
import uuid

from ag_ui.core import RunAgentInput, EventType, UserMessage
from ag_ui_langgraph import LangGraphAgent

from my_workflow import build_graph

async def main() -> None:
    agent = LangGraphAgent(name="research", graph=build_graph()).clone()

    run_input = RunAgentInput(
        thread_id="t-1",
        run_id=str(uuid.uuid4()),
        state={},
        messages=[UserMessage(id="m-1", role="user", content="Summarize https://example.com")],
        tools=[],
        context=[],
        forwarded_props={},
    )

    text_buffer: list[str] = []
    async for event in agent.run(run_input):
        if event.type == EventType.TEXT_MESSAGE_CONTENT:
            text_buffer.append(event.delta)
        elif event.type == EventType.TOOL_CALL_END:
            print(f"tool {event.tool_call_id} done")
        elif event.type == EventType.RUN_FINISHED:
            print("assistant:", "".join(text_buffer))
        elif event.type == EventType.RUN_ERROR:
            raise RuntimeError(event.message)

asyncio.run(main())
```

Notes:

- **Always `agent.clone()` before each run.** A fresh instance per call keeps `active_run` clean and matches what `add_langgraph_fastapi_endpoint` does.
- **`RunAgentInput` accepts snake_case kwargs in Python** (`thread_id`, `run_id`, `forwarded_props`). It serializes to camelCase on the wire automatically.
- **`event` is a typed `BaseEvent` subclass.** Branch on `event.type` and access typed attributes (`event.delta`, `event.message_id`, etc.) — no JSON parsing needed.
- For HITL resumes, set `forwarded_props={"command": {"resume": <value>}}` on the next `RunAgentInput`. See [interrupts.md](interrupts.md).

### Pytest pattern

```python
import pytest

@pytest.mark.asyncio
async def test_agent_emits_assistant_reply(agent_factory):
    agent = agent_factory().clone()
    run_input = RunAgentInput(
        thread_id="t", run_id="r", state={},
        messages=[UserMessage(id="m", role="user", content="Hi")],
        tools=[], context=[], forwarded_props={},
    )

    events = [event async for event in agent.run(run_input)]
    types = [e.type for e in events]

    assert types[0] == EventType.RUN_STARTED
    assert types[-1] == EventType.RUN_FINISHED
    assert any(e.type == EventType.TEXT_MESSAGE_CONTENT for e in events)
```

For deterministic tests, mock the chat model with `tests.test_utils.fake_chat_model.FakeChatModelWithTools` (or the equivalent in your repo) and assert on the emitted event sequence.

## Python over HTTP

If you need to consume a remote AG-UI endpoint from Python (worker, integration test, evaluator, CLI), there is no first-party `HttpAgent` in the Python SDK. Use any SSE-capable HTTP client and validate frames with `ag_ui.core` Pydantic models:

```python
import json
import httpx
from httpx_sse import aconnect_sse

from ag_ui.core import RunAgentInput, EventType
from ag_ui.core.events import parse_event  # discriminated-union parser

async def stream_events(url: str, run_input: RunAgentInput):
    payload = run_input.model_dump(by_alias=True, exclude_none=True)
    async with httpx.AsyncClient(timeout=None) as client:
        async with aconnect_sse(
            client, "POST", url,
            json=payload,
            headers={"Accept": "text/event-stream"},
        ) as source:
            async for sse in source.aiter_sse():
                yield parse_event(json.loads(sse.data))
```

`parse_event` (or whatever the current SDK exports — check the version) returns a typed `BaseEvent`. Switch on `event.type` exactly as in the in-process case.

---

## Testing patterns

- **`FakeAgent`** — `class FakeAgent extends AbstractAgent { run(input) { return from([...scriptedEvents]); } }` (TS) or a Python class with an `async run` that yields scripted `BaseEvent` instances. Drive any test scenario without HTTP.
- **MSW / `respx`** — for `HttpAgent` (TS) or `httpx` (Python), intercept the POST and return a hand-crafted SSE body.
- **Subscriber / event-list assertions** — record events, then assert on the list. In Python, just collect from the async generator into a list.
- **`compactEvents`** before snapshotting — keeps test fixtures readable.

---

## Client checklist

- [ ] `agent.messages` includes a fresh `UserMessage` before each `runAgent()`.
- [ ] `runId` is unique per run (the SDK generates this; don't override unless replaying).
- [ ] Subscribers handle the events your UI cares about; everything else is fine to ignore.
- [ ] Tool calls: read `toolCallArgs` (parsed JSON) inside `onToolCallEndEvent`, not deltas.
- [ ] State: never mutate `agent.state` directly — use returned `AgentStateMutation` from a subscriber, or let the agent apply `STATE_*` events.
- [ ] Errors: subscribe to `onRunErrorEvent` (transport/agent error) **and** `onRunFailed` (subscriber-level failures).
- [ ] Cancellation: keep an `AbortController` reference so `abortRun()` is reachable from your UI.
- [ ] Auth: pass via `headers`, not `forwardedProps`.
- [ ] Capability discovery happens before initial render.
- [ ] If you support HITL, the client renders `outcome.interrupts` and constructs the `resume[]` array on the next `runAgent()`. See [interrupts.md](interrupts.md).
