Plug n' Play behaviors provide common functionality that is ready-to-use and can
be spawned directly without further effort.

## `createWebSocket`

Factory that transforms a given WebSocket into a behavior. The behavior
publishes events that are received as messages from the WebSocket connection.
Events are published through the existing
[pub/sub mechanisms](./01-Event-Subscriptions). Events that are send to an actor
spawned from this behavior are forwarded to the open WebSocket connection. In
case the socket is not open, the events are queued until the connection opens to
prevent
[throwing an exception when the socket is still connecting](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket/send).

Unlike other implementations, this behavior **does not manage its own connection
state explicitly**. Instead, the state is derived from the WebSocket's
`readyState` to enure that it reflects the real WebSocket connection state.

A `filter` function can be passed to the behavior factory as an option, which is
called with every event that is received from the WebSocket before it is
published. If the filter returns `false`, the event will be discarded and not
published to subscribers.

```typescript
import { spawnBehavior } from "xstate/lib/behaviors";
import { createWebSocket } from "xsystem";

type Sendable = { type: "ping" };
type Receivable = { type: "pong" };

const actor = spawnBehavior(
  createWebSocket<Sendable, Receivable>(() => new WebSocket("ws://url.local"))
);

// Use it like any other publisher actor. Subscribe etc. ... or send events on the connection
actor.send({ type: "ping" });

// With optional filter to discard non-matching events
const actor2 = spawnBehavior(
  createWebSocket<Sendable, Receivable>(() => new WebSocket("ws://url.local"), {
    filter: (e) => e.type === "pong",
  })
);
```
