# Implementing an AG-UI Server (Python)

Three implementation styles share the same wire contract:

1. **LangGraph integration** — wrap a `CompiledStateGraph` with `ag_ui_langgraph.LangGraphAgent` and mount it with `add_langgraph_fastapi_endpoint`. **Use this whenever your runtime is LangGraph.** See [LangGraph integration](#langgraph-integration).
2. **Direct server (Python, FastAPI)** — a FastAPI endpoint that accepts `RunAgentInput` and streams `BaseEvent` SSE frames using `ag_ui.encoder.EventEncoder`. Best when the runtime is a raw LLM call, custom orchestrator, or you need bespoke control. See [Direct server (Python, FastAPI)](#direct-server-python-fastapi).
3. **Other framework adapters** — `ag-ui-mastra`, `ag-ui-agno`, `ag-ui-crewai`, etc. follow the same shape as the LangGraph adapter. See [Other framework adapters](#other-framework-adapters).

A short [TypeScript appendix](#typescript-appendix) documents the Node/Fastify shape for cross-stack work.

---

## The contract

A server endpoint:

- accepts `POST` with body matching `RunAgentInput` (JSON, camelCase),
- responds `Content-Type: text/event-stream` (SSE) — or the binary protocol if negotiated via `Accept`,
- streams a sequence of `BaseEvent` objects starting with `RUN_STARTED` and ending with `RUN_FINISHED` or `RUN_ERROR`,
- closes the stream after the terminal event.

That's the whole contract. The Python SDK (`ag_ui.core` Pydantic models + `ag_ui.encoder.EventEncoder`) handles validation, JSON encoding, and SSE framing — write to the SDK types, never hand-roll the wire format.

---

## LangGraph integration

The fast path. `ag-ui-langgraph` provides a production-grade `LangGraphAgent` that translates LangGraph's streaming events to AG-UI events for you (lifecycle, text streaming, tool calls, state snapshots/deltas, interrupts, reasoning), plus a one-line FastAPI mount.

### Smallest working server

```python
from ag_ui_langgraph import LangGraphAgent, add_langgraph_fastapi_endpoint
from fastapi import FastAPI
from my_workflow import build_graph  # returns a CompiledStateGraph

graph = build_graph()
agent = LangGraphAgent(name="research", graph=graph, description="Research assistant")

app = FastAPI()
add_langgraph_fastapi_endpoint(app, agent, path="/agents/research")
```

`add_langgraph_fastapi_endpoint` registers two routes:

| Method | Path | Purpose |
|---|---|---|
| `POST` | `<path>` | Streams AG-UI events for a `RunAgentInput` body |
| `GET` | `<path>/health` | Returns `{ "status": "ok", "agent": { "name": ... } }` |

Internally, the helper calls `agent.clone()` per request so each run gets isolated `active_run` state. Concurrent requests against a single `agent` instance would otherwise corrupt that state — keep this property if you build a custom transport.

### `LangGraphAgent` constructor

```python
LangGraphAgent(
    *,
    name: str,                                # required, used for logs/health
    graph: CompiledStateGraph,                # required
    description: Optional[str] = None,
    config: Optional[RunnableConfig | dict] = None,  # base RunnableConfig merged into every run
)
```

`config` is the place to inject a `checkpointer` configurable, recursion limits, or callbacks shared across runs. Per-thread configurables (`thread_id`) are added by the agent automatically from `RunAgentInput.thread_id`.

### Subclassing `LangGraphAgent`

Subclass when you need to alter how a run is prepared or how events are dispatched. Override these hooks:

| Hook | Use for |
|---|---|
| `async run(self, input: RunAgentInput) -> AsyncGenerator[ProcessedEvents, None]` | Top-level entry point — wrap to inject state, intercept events, or auto-resume interrupts. |
| `async prepare_stream(self, input, agent_state, config) -> PreparedStream` | Override to bypass the default "regenerate last response" heuristic when it misfires (e.g. interrupt resumes). |
| `_dispatch_event(self, event) -> ProcessedEvents` | Filter or transform every emitted event (drop `RAW`, redact fields, etc.). |
| `set_message_in_progress(self, run_id, data)` | Customize how partially-streamed messages are tracked. |
| `clone(self) -> Self` | **Required** when your `__init__` adds non-standard required parameters. |

**Always override `clone()` if you change the `__init__` signature.** The default implementation re-instantiates with `(name, graph, description, config)` only.

```python
class MyAgent(LangGraphAgent):
    def __init__(self, *, telemetry: Telemetry, **kwargs):
        super().__init__(**kwargs)
        self._telemetry = telemetry

    def clone(self) -> "MyAgent":
        return type(self)(
            telemetry=self._telemetry,
            name=self.name,
            graph=self.graph,
            description=self.description,
            config=dict(self.config) if self.config else None,
        )
```

### Custom transport (when one route per agent isn't enough)

If you need to multiplex many agents under a registry, do auth, or serve other endpoints alongside, replicate the helper inline:

```python
from ag_ui.core import RunAgentInput
from ag_ui.encoder import EventEncoder
from fastapi import APIRouter, Request
from fastapi.responses import StreamingResponse

router = APIRouter()

@router.post("/agents/{name}")
async def run_agent(name: str, input_data: RunAgentInput, request: Request):
    encoder = EventEncoder(accept=request.headers.get("accept"))
    agent = registry.create_agent(name).clone()  # always clone per request

    async def event_generator():
        async for event in agent.run(input_data):
            yield encoder.encode(event)

    return StreamingResponse(event_generator(), media_type=encoder.get_content_type())
```

This is the pattern Backbase Delivery OS uses (`app/transports/agui/routes.py`) and the same shape `add_langgraph_fastapi_endpoint` implements.

### Frontend tools (AG-UI tools → LangChain stubs)

`RunAgentInput.tools` carries the frontend-defined tools the agent may call. To make the LLM aware of them, convert each AG-UI `Tool` (with a JSON-Schema `parameters` field) into a LangChain `StructuredTool` stub before binding it to the model. The recommended LangChain agent middleware pattern:

1. Add `agui_tools` (and optionally `agui_context`) to your agent's state schema.
2. In your transport / `run()` override, populate `state["agui_tools"] = [t.model_dump() for t in run_input.tools or []]` before streaming.
3. In a LangChain `AgentMiddleware.awrap_model_call`, rebuild a LangChain `StructuredTool` per AG-UI tool (build a Pydantic schema from the JSON Schema, wrap a passthrough that returns `{"tool": name, "args": kwargs}`) and bind them onto the model.
4. To pause for HITL execution on the client, call `interrupt({"tool": name, "args": kwargs, "tool_call_id": id})` from a tool node — the LangGraph `interrupt()` is mapped automatically to an AG-UI `RUN_FINISHED { outcome: "interrupt" }`. See [interrupts.md](interrupts.md).

### Streaming graph state to the client

Inside any LangGraph node:

```python
from copilotkit.langgraph import copilotkit_emit_state
# or, if not using copilotkit, return the new state from the node and let
# LangGraphAgent's StateStreamingMiddleware emit STATE_DELTA automatically.

async def my_node(state, config):
    new_state = compute(state)
    await copilotkit_emit_state(config, new_state)
    return new_state
```

The adapter computes JSON Patch (RFC 6902) deltas against the prior emitted state and emits `STATE_DELTA` events; it falls back to `STATE_SNAPSHOT` when the delta would be larger than the snapshot or when the schema changes.

### Error handling

`LangGraphAgent` catches stream errors and emits `RUN_ERROR` automatically. For transport-level failures (auth, validation, agent not found), return a regular FastAPI error response — do not start the stream:

```python
@router.post("/agents/{name}")
async def run_agent(name: str, input_data: RunAgentInput, request: Request):
    try:
        agent = registry.create_agent(name)
    except ValueError as exc:
        raise HTTPException(status_code=404, detail=str(exc)) from exc
    # ... stream as above
```

If a streaming error escapes the agent, wrap the generator and emit a `RunErrorEvent` before closing:

```python
from ag_ui.core import RunErrorEvent

async def event_generator():
    try:
        async for event in agent.run(input_data):
            yield encoder.encode(event)
    except Exception as exc:
        yield encoder.encode(RunErrorEvent(message=str(exc), code=type(exc).__name__))
```

---

## Direct server (Python, FastAPI)

Use this when there is no framework adapter — e.g. a raw OpenAI / Anthropic / Bedrock streaming call, a custom planner, or a deterministic pipeline. Stack: `fastapi`, `uvicorn`, `ag-ui-protocol`, plus the LLM SDK.

```python
import os
import uuid

import uvicorn
from ag_ui.core import (
    EventType,
    RunAgentInput,
    RunErrorEvent,
    RunFinishedEvent,
    RunStartedEvent,
    TextMessageChunkEvent,
    ToolCallChunkEvent,
)
from ag_ui.encoder import EventEncoder
from fastapi import FastAPI, Request
from fastapi.responses import StreamingResponse
from openai import OpenAI

app = FastAPI(title="AG-UI server")
client = OpenAI()  # OPENAI_API_KEY from env


@app.post("/")
async def agentic_chat(input_data: RunAgentInput, request: Request):
    encoder = EventEncoder(accept=request.headers.get("accept"))

    async def event_generator():
        try:
            yield encoder.encode(
                RunStartedEvent(
                    type=EventType.RUN_STARTED,
                    thread_id=input_data.thread_id,
                    run_id=input_data.run_id,
                )
            )

            stream = client.chat.completions.create(
                model="gpt-4o",
                stream=True,
                tools=[
                    {
                        "type": "function",
                        "function": {
                            "name": t.name,
                            "description": t.description,
                            "parameters": t.parameters,
                        },
                    }
                    for t in input_data.tools
                ] or None,
                messages=[
                    {
                        "role": m.role,
                        "content": m.content or "",
                        **({"tool_calls": m.tool_calls}
                           if m.role == "assistant"
                           and getattr(m, "tool_calls", None) else {}),
                        **({"tool_call_id": m.tool_call_id}
                           if m.role == "tool" else {}),
                    }
                    for m in input_data.messages
                ],
            )

            message_id = str(uuid.uuid4())
            for chunk in stream:
                delta = chunk.choices[0].delta
                if delta.content:
                    yield encoder.encode(
                        TextMessageChunkEvent(
                            type=EventType.TEXT_MESSAGE_CHUNK,
                            message_id=message_id,
                            delta=delta.content,
                        )
                    )
                elif delta.tool_calls:
                    tc = delta.tool_calls[0]
                    yield encoder.encode(
                        ToolCallChunkEvent(
                            type=EventType.TOOL_CALL_CHUNK,
                            tool_call_id=tc.id,
                            tool_call_name=tc.function.name if tc.function else None,
                            parent_message_id=message_id,
                            delta=tc.function.arguments if tc.function else None,
                        )
                    )

            yield encoder.encode(
                RunFinishedEvent(
                    type=EventType.RUN_FINISHED,
                    thread_id=input_data.thread_id,
                    run_id=input_data.run_id,
                )
            )
        except Exception as exc:
            yield encoder.encode(
                RunErrorEvent(type=EventType.RUN_ERROR, message=str(exc))
            )

    return StreamingResponse(event_generator(), media_type=encoder.get_content_type())


def main():
    uvicorn.run("server:app", host="0.0.0.0",
                port=int(os.getenv("PORT", "8000")), reload=True)


if __name__ == "__main__":
    main()
```

Test:

```bash
curl -N -X POST http://localhost:8000/ \
  -H "Content-Type: application/json" \
  -H "Accept: text/event-stream" \
  -d '{
    "threadId": "t-1",
    "runId":    "r-1",
    "state":    {},
    "messages": [{"id": "m-1", "role": "user", "content": "Hello"}],
    "tools":    [],
    "context":  [],
    "forwardedProps": {}
  }'
```

### Pydantic deserialization quirks

- The Python SDK reads camelCase from the wire and exposes snake_case in code (`thread_id`, `tool_call_id`). FastAPI binds `RunAgentInput` automatically.
- For multimodal inputs, `UserMessage.content` may be `str` or `list[InputContent]`. Branch on `isinstance(content, list)`.
- `BinaryInputContent` is deprecated; prefer `ImageInputContent` / `AudioInputContent` / `VideoInputContent` / `DocumentInputContent` with `InputContentDataSource` or `InputContentUrlSource`.

### Emitting non-streaming chunks

If your upstream gives you the full message in one go, `TextMessageChunkEvent` with the entire string + a follow-up `TextMessageChunkEvent` with empty `delta` (to close) works — but it's cleaner to emit the explicit triad:

```python
from ag_ui.core import TextMessageStartEvent, TextMessageContentEvent, TextMessageEndEvent

yield encoder.encode(TextMessageStartEvent(
    type=EventType.TEXT_MESSAGE_START, message_id=mid, role="assistant",
))
yield encoder.encode(TextMessageContentEvent(
    type=EventType.TEXT_MESSAGE_CONTENT, message_id=mid, delta=full_text,
))
yield encoder.encode(TextMessageEndEvent(
    type=EventType.TEXT_MESSAGE_END, message_id=mid,
))
```

---

## Other framework adapters

The pattern mirrors `ag-ui-langgraph`:

| Framework | Package | Entry point |
|---|---|---|
| Mastra | `ag-ui-mastra` | `MastraAgent` + `add_mastra_fastapi_endpoint` |
| Agno | `ag-ui-agno` | `AgnoAgent` |
| CrewAI | `ag-ui-crewai` | `CrewAIAgent` |
| Pydantic AI | community ports — check the AG-UI repo `integrations/` directory |

If your framework already produces an event stream, write an adapter that translates each native event one-to-one to AG-UI events. Examples from real adapters:

| Framework event | AG-UI event |
|---|---|
| LangGraph node start | `STEP_STARTED { stepName: <node> }` |
| LangGraph node end | `STEP_FINISHED` |
| LangGraph LLM token | `TEXT_MESSAGE_CHUNK` |
| LangGraph tool call start | `TOOL_CALL_START` |
| LangGraph tool call args delta | `TOOL_CALL_ARGS` |
| LangGraph tool result | `TOOL_CALL_RESULT` |
| LangGraph state update | `STATE_DELTA` (compute the JSON Patch) or `STATE_SNAPSHOT` |
| LangGraph `interrupt()` | `RUN_FINISHED { outcome: { type: "interrupt", interrupts: [...] } }` |
| Generic "thinking" trace | `REASONING_MESSAGE_CHUNK` |

---

## Cross-cutting concerns

For both LangGraph and direct servers, prefer middleware over per-handler logic:

- **HTTP-level concerns (auth, CORS, request logging, rate limiting):** FastAPI middleware / `Depends` / `APIRouter` dependencies.
- **LLM-level concerns (token tracking, tracing, error wrapping):** LangChain callbacks / agent middleware.
- **Tool-level concerns (allowlisting, redaction, frontend-tool conversion):** LangChain `AgentMiddleware` (`awrap_model_call`, `awrap_tool_call`).

Example LangChain agent middleware that intercepts frontend tool calls and pauses the graph for HITL:

```python
from langchain.agents.middleware.types import AgentMiddleware
from langgraph.types import interrupt

class AGUIToolMiddleware(AgentMiddleware):
    async def awrap_tool_call(self, request, handler):
        # Frontend tools are passthroughs that return {"tool": ..., "args": ...}
        result = await handler(request)
        if isinstance(result, dict) and result.get("__frontend_tool__"):
            value = interrupt({"tool": result["tool"], "args": result["args"], "tool_call_id": request.tool_call_id})
            return value  # the value supplied via Command(resume=...) on the next turn
        return result
```

---

## Production hardening

- **Auth.** Read from `Authorization` (FastAPI dependency injection). Don't trust `forwardedProps` for security.
- **Rate limit.** FastAPI middleware with a Redis token bucket. Reject pre-`RUN_STARTED` with 429.
- **Telemetry.** LangChain callbacks / OpenTelemetry instrumentation; correlate with `runId` for distributed traces. Langfuse callbacks integrate cleanly.
- **Backpressure.** For very chatty streams, throttle `TEXT_MESSAGE_CONTENT` deltas (combine 3–5 chunks before flushing) or rely on `compactEvents` post-hoc for log storage.
- **Reconnection.** Emit `MESSAGES_SNAPSHOT` + `STATE_SNAPSHOT` on the new run after a disconnect, so the client recovers cleanly.
- **Resumable runs.** Declare `transport.resumable: true` in capabilities, then implement sequence-numbered events so clients can re-attach.
- **Per-request isolation.** Always `agent.clone()` per request when using `LangGraphAgent` or any subclass. Concurrent runs sharing a single instance will corrupt `self.active_run`.

---

## Server checklist

- [ ] Endpoint accepts `POST` with `RunAgentInput` body (Pydantic validates).
- [ ] First emitted event is `RUN_STARTED { threadId, runId }`.
- [ ] Last emitted event is exactly one of `RUN_FINISHED` or `RUN_ERROR`.
- [ ] Long-running work is wrapped in `try/except` so failures emit `RUN_ERROR` instead of leaking exceptions.
- [ ] Streaming triads are matched: `TEXT_MESSAGE_START` ↔ `TEXT_MESSAGE_END`, `TOOL_CALL_START` ↔ `TOOL_CALL_END`.
- [ ] `TEXT_MESSAGE_CONTENT.delta` is never empty.
- [ ] `messageId` / `toolCallId` are unique per message / call.
- [ ] If using `LangGraphAgent`, every request gets a fresh `agent.clone()`.
- [ ] If you support HITL, `RUN_FINISHED.outcome` is set correctly and the resume value is validated on the next request. See [interrupts.md](interrupts.md).
- [ ] Optional but recommended: `getCapabilities()` declares what you support.
- [ ] CORS is open enough for your client origin (server-side concern, not AG-UI).
- [ ] If multimodal: handle `UserMessage.content` as `str | list[InputContent]`.
- [ ] Auth is on HTTP headers, not `forwardedProps`.

---

## TypeScript appendix

For Node.js servers (Fastify / Express / Next.js route handlers), the wire contract is identical. Stack: `@ag-ui/core`, `@ag-ui/encoder`, plus the LLM SDK.

```ts
import Fastify from "fastify"
import {
  EventType,
  type RunAgentInput,
  type BaseEvent,
} from "@ag-ui/core"
import { EventEncoder } from "@ag-ui/encoder"
import OpenAI from "openai"

const app    = Fastify()
const client = new OpenAI()

app.post("/", async (req, reply) => {
  const input    = req.body as RunAgentInput
  const encoder  = new EventEncoder({ accept: req.headers.accept })
  reply.raw.setHeader("Content-Type", encoder.getContentType())
  reply.raw.flushHeaders()

  const send = (e: BaseEvent) => reply.raw.write(encoder.encode(e))

  try {
    send({ type: EventType.RUN_STARTED, threadId: input.threadId, runId: input.runId } as BaseEvent)

    const stream = await client.chat.completions.create({ model: "gpt-4o", stream: true, /* ... */ })
    const messageId = crypto.randomUUID()
    for await (const chunk of stream) {
      const d = chunk.choices[0].delta
      if (d.content) {
        send({ type: EventType.TEXT_MESSAGE_CHUNK, messageId, delta: d.content } as BaseEvent)
      }
    }

    send({ type: EventType.RUN_FINISHED, threadId: input.threadId, runId: input.runId } as BaseEvent)
  } catch (err: any) {
    send({ type: EventType.RUN_ERROR, message: err.message } as BaseEvent)
  } finally {
    reply.raw.end()
  }
})

app.listen({ host: "0.0.0.0", port: 8000 })
```

For framework-wrapped agents in TypeScript, subclass `AbstractAgent` from `@ag-ui/client` and implement `run(input): Observable<BaseEvent>`. The TS adapters (`@ag-ui/langgraph`, `@ag-ui/mastra`, `@ag-ui/agno`, `@ag-ui/crewai`, `@ag-ui/vercel-ai-sdk`) follow this pattern. Their `run()` implementations are good references for production-quality translation logic.
