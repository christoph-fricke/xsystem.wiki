## Motivation

The actor definition in _XState_ enables actors to subscribe to emitted state of other actors via the `subscribe` method. This is commonly used to subscribe UI components to state updates of an actor such as an interpreted state machines. _XSystem_ moves beyond state machines, which define an behavior, and focuses on the level of actor systems, i.e. multiple spawned behaviors that communicate with one another.

In actor systems, the different actors communicate by sending events to each other. We can identify two concepts for sending events. The fundamental concept that already exists in _XState_ is sending an event to a specific actor. However, sometimes a use-case requires sending an event to multiple, unknown actors. This is commonly referred to as publishing an event to subscribers and is known as the publish/subscribe (_pub/sub_) pattern. _XSystem_ focuses on providing support with great TypeScript inference for this pattern in _XState_-based actor systems.

## Event Subscriptions

To enable pub/sub, a mechanism is provided that allows other actors to subscribe to published events of an actors. This mechanism is purely based on events and is fully compatible with _XState_, while achieving great TypeScript inference.

> **The event that can be published by an actor are different from the events that can be send to the actor.** 

Any actor that is able to publish events can receive two _XSystem_-defined events:
- `SubscribeEvent`: Subscribes an actor reference to published events. Optionally, a _event match_ can be included, which  is used to subscribe an actor to only the specified events.
- `UnsubscribeEvent`: Unsubscribes an actor reference from all published events.

The following examples highlights how subscribe und unsubscribe events can be send to an actor that supports publishing events. Both publisher and subscriber are mocked for simplicity.
```typescript
import { ActorRef } from "xstate";
import { SubEvent, subscribe, unsubscribe } from "xsystem";

type PublishEvent = { type: "hello" } | { type: "world"; payload: number };

// `SubEvent` contains both Subscribe and UnsubscribeEvents and denotes that the
// actor is able to publish events of type `PublishEvent`.
const publisher = {} as ActorRef<SubEvent<PublishEvent>, null>;
const subscriber = {} as ActorRef<{ type: "world"; payload: number }, null>;

// Subscribes the subscriber to all PublishEvents.
publisher.send(subscribe(subscriber));

// Alternatively, subscribe to specific events. The available event types are
// inferred from PublishEvent and fully typed.
publisher.send(subscribe(subscriber, ["world"]));

// Unsubscribe from all PublishEvents.
publisher.send(unsubscribe(subscriber));
```

## Wildcards

## Publish/Subscribe

## Machine Helpers


