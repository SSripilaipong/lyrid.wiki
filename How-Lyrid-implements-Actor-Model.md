### Big challange in Python: GIL
As we all know, in Python, Global Interpreter Lock, GIL, has always been our pain in the necks every time we do parallel computing. Since it the one who locks threads to run on only one CPU core at a time. So, if you have tasks that require lots of computation from CPUs, or so called CPU-bounded tasks, you can't just spawn threads for the tasks and expect things to be faster. Because all threads will run on only one CPU core, so it will not be faster than running without threads. In fact, it might be slower due to context switch overhead.

### Lyrid uses multiprocessing and shared Queue
To overcome GIL, Lyrid runs actors on top of multiprocessing built-in library. When actor system is started, a fixed-number of processes, called node, are created. Each node is attached with a shared queue which works across nodes for messaging mechanism. When a new actor is spawned, the actor will be assigned to one of the nodes. And if there is a message sent to the actor via attached shared queue, the node will schedule the message to be received by the actor asynchronously.

<br>

This gives users the ability to do parallel programming in Python without worrying about thread/process/async/await.

