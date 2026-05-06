---
name: ag-ui-protocol
description: Implements, consumes, and debugs the AG-UI (Agent–User Interaction) protocol — the open, event-driven standard for connecting AI agents to user-facing applications. Server-side guidance is Python-first (FastAPI + `ag_ui.core` + `ag_ui_langgraph.LangGraphAgent`). Use when building or wiring an AG-UI server (emitting events from a Python/LangGraph agent), an AG-UI client (subscribing to event streams from web/CLI/Python), a custom `LangGraphAgent` subclass, or when consuming AG-UI agent APIs from any frontend, CLI, or backend. Triggers on any mention of AG-UI, ag-ui, `ag_ui.core`, `ag_ui.encoder`, `ag-ui-langgraph`, `ag_ui_langgraph`, `LangGraphAgent`, `add_langgraph_fastapi_endpoint`, `RunAgentInput`, `BaseEvent`, `EventEncoder`, `@ag-ui/client`, `AbstractAgent`, `HttpAgent`, `RUN_STARTED`, `TEXT_MESSAGE_*`, `TOOL_CALL_*`, `STATE_DELTA`, `MESSAGES_SNAPSHOT`, interrupt-aware run lifecycle (LangGraph `interrupt()` / `Command(resume=…)`), or generative UI specs (MCP-UI, A2UI, Open-JSON-UI) carried over AG-UI.
---

# AG-UI Protocol

AG-UI is an open, lightweight, event-based protocol that standardizes how AI agents stream output to user-facing applications. It sits alongside MCP (agent ↔ tools) and A2A (agent ↔ agent) in the agentic protocol stack, covering the agent ↔ user layer.

**Core mental model:** the client `POST`s a `RunAgentInput` (JSON body) to a server endpoint, and the server streams back a sequence of `BaseEvent` objects — typically as Server-Sent Events (SSE). Every interaction is a "run" bracketed by `RUN_STARTED` and either `RUN_FINISHED` or `RUN_ERROR`. Streaming content (text, tool calls, reasoning) follows a Start → Content/Args → End pattern; state uses Snapshot + JSON-Patch Delta.

**Server-side stack (assumed):** Python 3.12+, FastAPI, `ag-ui-protocol` (`ag_ui.core` + `ag_ui.encoder`), and — when the agent is a LangGraph workflow — `ag-ui-langgraph` (`LangGraphAgent`, `add_langgraph_fastapi_endpoint`). Use `uv` for dependency management. TypeScript transports are documented as an appendix in [server.md](server.md#typescript-appendix).

## When to use which file

| Task | Read this |
|---|---|
| Look up an event's payload, ordering, or which events to emit | [events.md](events.md) |
| Build/extend a Python AG-UI server (FastAPI + LangGraph or raw) | [server.md](server.md) |
| Consume an AG-UI agent (web/React, Node CLI, or in-process Python) | [client.md](client.md) |
| Implement human-in-the-loop pauses (LangGraph `interrupt()` ↔ AG-UI interrupts) | [interrupts.md](interrupts.md) |
| Wire shared state, tool calls, capabilities, or reasoning/encrypted reasoning | [state-tools-reasoning.md](state-tools-reasoning.md) |

## Decision tree

```
Are you on the agent side or the consumer side?

├─ AGENT SIDE (you produce events)
│  ├─ You have a LangGraph CompiledStateGraph (most common path).
│  │   → Wrap it with ag-ui-langgraph. One liner: `add_langgraph_fastapi_endpoint(app, agent, "/")`.
│  │     Override behavior by subclassing `LangGraphAgent`.
│  │     See server.md › LangGraph integration.
│  ├─ You own a non-LangGraph runtime (raw LLM call, custom orchestrator).
│  │   → Direct FastAPI endpoint: accept RunAgentInput, stream BaseEvent via SSE
│  │     using ag_ui.core + ag_ui.encoder.EventEncoder.
│  │     See server.md › Direct server (Python, FastAPI).
│  └─ Server is in TypeScript / Node.
│      → See server.md › TypeScript appendix. Same wire contract, different SDK.
│
└─ CLIENT SIDE (you consume events)
   ├─ Web/Node app talking to a remote AG-UI endpoint
   │   → Use HttpAgent from @ag-ui/client. See client.md › HttpAgent.
   ├─ Python script / test harness / eval pipeline driving an in-process agent
   │   → Drive `LangGraphAgent.run(input_data)` directly (async generator of BaseEvent).
   │     See client.md › In-process Python consumer.
   ├─ Custom/in-process JS agent (no HTTP) → subclass AbstractAgent in TS.
   │   See client.md › AbstractAgent.
   └─ Cross-cutting concern (auth, logging, tool filtering)
       → Server: FastAPI middleware + LangChain agent middleware. See server.md.
       → Client: agent.use(...) or AgentSubscriber. See client.md › Middleware & Subscribers.
```

## Hard rules (the protocol is strict — violating these breaks clients)

1. **Mandatory lifecycle.** A run **must** start with `RUN_STARTED { threadId, runId }` and end with exactly one of `RUN_FINISHED` or `RUN_ERROR`. No other terminal events.
2. **Streaming triads stay matched.** `TEXT_MESSAGE_START` ↔ `TEXT_MESSAGE_END` (same `messageId`), `TOOL_CALL_START` ↔ `TOOL_CALL_END` (same `toolCallId`), `REASONING_MESSAGE_START` ↔ `REASONING_MESSAGE_END`. Do not interleave a second message of the same kind under the same id.
3. **`delta` is non-empty for `TEXT_MESSAGE_CONTENT`.** Empty deltas raise Pydantic validation errors. Use `*_CHUNK` events when you want auto-managed start/end and an empty delta to close.
4. **`role` on `TEXT_MESSAGE_START` is always `"assistant"`** — user messages are pushed into `messages` history, never streamed as `TEXT_MESSAGE_*`.
5. **Tool call args are JSON fragments.** `TOOL_CALL_ARGS.delta` chunks must concatenate into a valid JSON string. Stream them in order.
6. **State deltas use RFC 6902 JSON Patch.** Apply with a real patch library (`jsonpatch` Python, `fast-json-patch` JS). On conflict, request a fresh `STATE_SNAPSHOT`.
7. **Pending interrupts block the thread.** If a thread has unresolved interrupts, the next `RunAgentInput` on that thread **must** carry a resume value (LangGraph: `forwarded_props.command.resume`; spec-level: `RunAgentInput.resume[]`). Otherwise emit `RUN_ERROR`. See [interrupts.md](interrupts.md).
8. **JSON wire format is camelCase** (TypeScript/JSON style: `threadId`, `runId`, `toolCallId`). The Python SDK exposes snake_case attributes (`thread_id`) but Pydantic serializes to camelCase on the wire — let the SDK handle it; do not hand-craft JSON.
9. **Transport is SSE by default.** `Content-Type: text/event-stream`, each event is one `data: <json>\n\n` frame. The Python `EventEncoder` handles this; clients use `EventSource` or a streaming `fetch`. Binary protobuf transport exists but is opt-in.
10. **Never put secrets in `state` or `forwardedProps` that you don't want the client to see** — both round-trip in `RunAgentInput`.
11. **One `LangGraphAgent` instance per request.** `LangGraphAgent` stores per-run state in `self.active_run`; sharing one instance across concurrent requests corrupts that state. `add_langgraph_fastapi_endpoint` calls `agent.clone()` on every request — preserve this when writing custom transports. If you subclass and add required `__init__` args, override `clone()` accordingly.

## The 5-minute working surface

A minimum-viable AG-UI server emits 5 events for a simple "hello" turn:

```
RUN_STARTED { threadId, runId }
TEXT_MESSAGE_START { messageId, role: "assistant" }
TEXT_MESSAGE_CONTENT { messageId, delta: "Hello" }
TEXT_MESSAGE_END { messageId }
RUN_FINISHED { threadId, runId }
```

A minimum-viable client subscribes and dispatches by `event.type`. With `@ag-ui/client`'s `HttpAgent`, this is one constructor + one `runAgent(...)` call (see [client.md](client.md)).

## Packages & install

| Language | Package | Purpose |
|---|---|---|
| Python | `ag-ui-protocol` | Provides `ag_ui.core` (types/events), `ag_ui.encoder.EventEncoder` |
| Python | `ag-ui-langgraph` | `LangGraphAgent`, `add_langgraph_fastapi_endpoint`, message converters (`agui_messages_to_langchain`, `langchain_messages_to_agui`), `StateStreamingMiddleware` |
| Python (other adapters) | `ag-ui-mastra`, `ag-ui-agno`, `ag-ui-crewai`, … | Pre-built integrations for non-LangGraph frameworks |
| TypeScript | `@ag-ui/core` | Types, events, `EventType` enum |
| TypeScript | `@ag-ui/client` | `AbstractAgent`, `HttpAgent`, `AgentSubscriber`, `Middleware`, `compactEvents` |
| TypeScript | `@ag-ui/encoder` | Event → SSE / binary encoder (server-side) |
| TypeScript | `@ag-ui/proto` | Protobuf binary transport |
| TypeScript adapters | `@ag-ui/langgraph`, `@ag-ui/mastra`, `@ag-ui/agno`, `@ag-ui/crewai`, `@ag-ui/vercel-ai-sdk`, … | Pre-built `AbstractAgent` subclasses |

Install:

```bash
# Python — server-side (canonical)
uv add ag-ui-protocol ag-ui-langgraph fastapi uvicorn

# TypeScript / Node — client-side
npm install @ag-ui/core @ag-ui/client
# server-side encoder (TS)
npm install @ag-ui/encoder
```

## Common pitfalls

- **Forgetting `RUN_FINISHED`.** Clients hang. Always emit it (or `RUN_ERROR`) in a `try/finally` (Python) or `finally`/`catch` (TS).
- **Streaming an empty `delta`.** `TEXT_MESSAGE_CONTENT` with `delta=""` is a validation error; use `*_CHUNK` if you want an empty close-of-message marker.
- **Reusing a `messageId` for two messages.** Always generate a fresh `messageId` (UUID) per message.
- **Skipping `parentMessageId` on tool calls.** Optional, but breaks the UX of "this tool was triggered by this assistant message" if you emit assistant text first.
- **Sharing one `LangGraphAgent` across requests.** State leaks between threads. Always clone per request (the FastAPI helper does this for you).
- **Treating `forwardedProps` as the auth channel.** It works for prototyping; for production read from `Authorization`/custom headers (FastAPI dependencies / middleware).
- **Building tool args by hand.** Stream them with `TOOL_CALL_ARGS` deltas exactly as the upstream model emits — do not pre-parse and re-serialize, you'll desync chunks.
- **Mixing `THINKING_*` and `REASONING_*` events.** `THINKING_*` are deprecated; emit `REASONING_*` only. Clients still accept both for back-compat.
- **Assuming the client renders custom events.** `CUSTOM` and `RAW` are escape hatches; the receiving app must explicitly handle them.
- **Returning non-picklable values from a LangGraph node.** Things like `contextvars.Token` break the default state serialization. If you must return them, override `make_json_safe` / `json_safe_stringify` (see the deliveryos-agent `AGUIAdapter` for a worked example).

## Testing & debugging

- The official **AG-UI Dojo** ([github.com/ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui)) is a per-feature checklist. Implement each demo, and you cover the spec. The LangGraph reference lives at [`integrations/langgraph/python`](https://github.com/ag-ui-protocol/ag-ui/tree/main/integrations/langgraph/python).
- For server smoke tests, `curl -N -H "Accept: text/event-stream" -X POST <url> -d '<RunAgentInput JSON>'` shows the raw stream.
- For Python unit tests, drive `LangGraphAgent.run(run_input)` directly and assert on the emitted `BaseEvent` sequence — no FastAPI/HTTP needed.
- For TS client tests, use a `FakeAgent extends AbstractAgent` that emits a scripted `Observable<BaseEvent>` — no network needed.
- `compactEvents(events)` from `@ag-ui/client` collapses streamed deltas into single events for log-friendly diffs.

## Spec reference

Full source-of-truth docs: <https://docs.ag-ui.com/llms-full.txt> (single-file). Key pages:

- Concepts: `/concepts/architecture`, `/concepts/events`, `/concepts/messages`, `/concepts/tools`, `/concepts/state`, `/concepts/interrupts`, `/concepts/capabilities`, `/concepts/reasoning`, `/concepts/middleware`, `/concepts/serialization`
- Quickstarts: `/quickstart/server`, `/quickstart/clients`, `/quickstart/middleware`, `/quickstart/applications`
- SDKs: `/sdk/python/core/*`, `/sdk/python/encoder/overview`, `/sdk/js/client/*`, `/sdk/js/core/*`
- LangGraph (Python) reference implementation: <https://github.com/ag-ui-protocol/ag-ui/tree/main/integrations/langgraph/python>
