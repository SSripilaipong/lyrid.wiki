# The concept of Actor Model
The actor model is _a programming paradigm_, in other words, a way of reasoning about a system (OOP and Functional Programming are also programming paradigms), that simplifies concurrent system design.

In an actor model, a system composed of actors communicating to each other by message passing asynchronously. When an actor receives a message, it could perform a set of actions:
1. Sending messages to actors (`tell()`/`reply()`)
2. Spawning new child actors (`spawn()`)
3. Change its state or behavior for the next message receiving (`become()`)

With the assumption of asynchronous message passing enables concurrency without thread/process/async/await as well as makes failure recovery more robust.




# How Lyrid implements Actor Model

### Big challange in Python: GIL
As we all know, in Python, Global Interpreter Lock, GIL, has always been our pain in the necks every time we do parallel computing. Since it the one who locks threads to run on only one CPU core at a time. So, if you have tasks that require lots of computation from CPUs, or so called CPU-bounded tasks, you can't just spawn threads for the tasks and expect things to be faster. Because all threads will run on only one CPU core, so it will not be faster than running without threads. In fact, it might be slower due to context switch overhead.

### Lyrid uses multiprocessing and shared Queue
To overcome GIL, Lyrid runs actors on top of multiprocessing built-in library. When actor system is started, a fixed-number of processes, called node, are created. Each node is attached with a shared queue which works across nodes for messaging mechanism. When a new actor is spawned, the actor will be assigned to one of the nodes. And if there is a message sent to the actor via attached shared queue, the node will schedule the message to be received by the actor asynchronously.

<br>

This gives users the ability to do parallel programming in Python without worrying about thread/process/async/await.





# Useless Caveat
Lyrid, by the way, isn't fit for all problems, neither is Actor Model.

Just like every tools/frameworks/paradigms/languages, there are problems that can easily be done in one tool, while giving lots of pain when using another tool.

For example, if you simply want to calculate something in parallel and gather results back, you might find something like `multiprocessing.Pool.map()` more useful than designing and building the whole actor system for that.

So, it's our job to choose wisely.

Hope you already knew that.