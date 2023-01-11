Among the varieties of Actor Model concepts, this section explores the ones that the Lyrid framework uses as a reference.





# Core idea
The actor model is _a programming paradigm_, in other words, a way of reasoning about a system (OOP and Functional Programming are also programming paradigms), that simplifies concurrent system design.

In an actor model, a system composed of actors communicating to each other by message passing asynchronously. When an actor receives a message, it could perform a set of actions:
1. Sending messages to actors (`tell()`/`reply()`)
2. Spawning new child actors (`spawn()`)
3. Change its state or behavior for the next message receiving (`become()`)

With the assumption of asynchronous message passing enables concurrency without thread/process/async/await as well as makes failure recovery more robust.

# Message delivery
There are couples of versions message delivery could be in actor model. Lyrid uses **at-most-once message delivery guarantee**, meaning that user should design a system while always keeping in mind that a message might not make it to the receiver. So, well-defined communication pattern should be considered.





# Actor hierarchy
Actors in an actor system form a tree structure representing "supervise" relations. When an actor _A_ spawns an actor _B_, _A_ becomes a _supervisor_ of _B_ and _B_ becomes a child of _A_, as displayed in the diagram below.
```mermaid
graph TD;
    A-->B;
```

**When the user outside the system spawns an actor, the new actor is supervised by a special actor named _$_.**

Consider the following scenario:
```
User spawns A
A spawns B
User spawns C
B spawns D
B spawns E
```

The resulting actor hierarchy is as follow:
```mermaid
graph TD;
    $-->A;
    A-->B;
    $-->C;
    B-->D;
    B-->E;
```

```
In Lyrid,
an actor can be referenced by using Address

For example, if we want to send a message to E, we can send it to Address("$.A.B.E").

The name of a new actor can be auto-generated or specified by its supervisor when spawning.
```

The actor hierarchy defines how the actor system behaves when an actor is stopped and when failure occurs.





# Actor stopping

When an actor _A_ receives a message from an actor _B_ and _A_ decides to stop itself, 3 events happen:
1. _A_ is stopped and will no longer receive any coming messages.
2. If _A_ has children, all the children will be forced to stop.
3. After that, the stopping event of _A_ will be reported (as a message) to _A_'s supervisor (in Lyrid, it will be called `ChildStopped` message).





# Failure handling

When an actor _A_ receives a message from an actor _B_ and an exception occurs while _A_ is handling the message, similar to when [actor stopping](#Actor-stopping), 3 events occurs.
<br>
The difference is that when reporting stopping event of _A_ to its supervisor, the occurred exception will be attached with the message (in Lyrid, the exception will be attached in attribute `exception` in `ChildStoppped` message).

In case _A_'s supervisor is _$_, the entire actor system will be forced stopped and the exception will be thrown to the user outside the system.




# Useless Caveat
Lyrid, by the way, isn't fit for all problems, neither is Actor Model.

Just like every tools/frameworks/paradigms/languages, there are problems that can easily be done in one tool, while giving lots of pain when using another tool.

For example, if you simply want to calculate something in parallel and gather results back, you might find something like `multiprocessing.Pool.map()` more useful than designing and building the whole actor system for that.

So, it's our job to choose wisely.

Hope you already knew that.