The actor model is _a programming paradigm_, in other words, a way of reasoning about a system (OOP and Functional Programming are also programming paradigms), that simplifies concurrent system design.

In an actor model, a system composed of actors communicating to each other by message passing asynchronously. When an actor receives a message, it could perform a set of actions:
1. Sending messages to actors (`tell()`/`reply()`)
2. Spawning new child actors (`spawn()`)
3. Change its state or behavior for the next message receiving (`become()`)

With the assumption of asynchronous message passing enables concurrency without thread/process/async/await as well as makes failure recovery more robust.