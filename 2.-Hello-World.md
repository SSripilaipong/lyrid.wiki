# Building the simplest actor

Here is how we can implement a simple actor that will send text message "world" back when received text message "hello" from an actor.

```python
import time
from dataclasses import dataclass
from lyrid import ActorSystem, Actor, Address, Message, switch, use_switch

@dataclass
class TextMessage(Message):
    value: str

@use_switch
class HelloWorld(Actor):

    @switch.message(type=TextMessage)
    def receive_text_message(self, sender: Address, message: TextMessage):
        if message.value == "hello":
            self.tell(sender, TextMessage("world"))
```

First, we declare a new message type called `TextMessage` with property value of type string. The `@dataclass` is optional. You can implement a class yourself, but `@dataclass` is more convenient and makes our life easier.

```python
@dataclass
class TextMessage(Message):
    value: str
```

Then, we declare an actor called `HelloWorld`. `@use_switch` is decorated to the class to make the declaration of message handlers readable with Switch API.

```python
@use_switch
class HelloWorld(Actor):
```

We want the actor to respond to messages of type `TextMessage` with this method. This is how we can declare the handler using Switch API.
You can name the method anything you want.

Notice the relevant parameters are specified which are `sender` and `message` with its type annotations. The type annotation is required by the switch API that `sender`'s type should be `Address` and `message`'s type should be the same as in the decorator. But the absence of `sender` and/or `message` parameters is allowed. For example you can declare the method to accept only `message` or none at all.


```python
    @switch.message(type=TextMessage)
    def receive_text_message(self, sender: Address, message: TextMessage):
```

In the handler, we do a simple calculation to check if the text message says "hello". If it does we want the actor to tell the sender "world".

`tell()` will send message to the sender actor asynchronously and not necessarily successfully. So the `receive_text_message()` method ends without waiting the sender to receive the message.

```python
        if message.value == "hello":
            self.tell(sender, TextMessage("world"))
```

And that's our first actor. But if you try to run the script, it will, of course, output nothing. Because we didn't spawn it and send anything to it yet.






# Running an actor system

This is how we can put an actor to work.

```python
if __name__ == "__main__":
    system = ActorSystem(n_nodes=1)
    my_actor = system.spawn(HelloWorld())
    time.sleep(1)
    system.tell(my_actor, TextMessage("hello"))
    system.force_stop()
```

This line is compulsory especially when running on an OS like Windows. Since Lyrid uses multiprocessing in the backend, this line will separate the main process and child processes, otherwise it will fail.

```python
if __name__ == "__main__":
```

Then, we create an actor system. `n_nodes=1` meaning that we will spawn 1 process for the system. Generally, you might want to use `n_nodes` equal to the numbers of your CPU cores minus 2 for the best performance.

```python
    system = ActorSystem(n_nodes=1)
```

Next, we spawn our `HelloWorld` actor and sleep for 1 second to make sure the actor has initialized.

Using time delay like this is not a great idea in actor model, since we never know exactly how long things're gonna happen outside our local actor. Other mechanisms such as ping/pong or polling might be preferred. But this is just good enough for this demo.

The `spawn()` returns an `Address` of the actor which can be used to reference to the actor when, for example, sending a message to.

```python
    my_actor = system.spawn(HelloWorld())
    time.sleep(1)
```

To trigger the actor to run, we send `TextMessage` from outside the system to the actor inside referenced by the previously returned `Address` using `tell()` method just like before.

```python
    system.tell(my_actor, TextMessage("hello"))
```

Then we stop the system.

```python
    system.force_stop()
```

Here is the complete script so far:

```python
import time
from dataclasses import dataclass
from lyrid import ActorSystem, Actor, Address, Message, switch, use_switch

@dataclass
class TextMessage(Message):
    value: str

@use_switch
class HelloWorld(Actor):

    @switch.message(type=TextMessage)
    def receive_text_message(self, sender: Address, message: TextMessage):
        if message.value == "hello":
            self.tell(sender, TextMessage("world"))

if __name__ == "__main__":
    system = ActorSystem(n_nodes=1)
    my_actor = system.spawn(HelloWorld())
    time.sleep(1)
    system.tell(my_actor, TextMessage("hello"))
    system.force_stop()
```

When you run the script, what happens is the `HelloWorld` has received the "hello" message and tell us back "world" message.

However, we cannot receive it. If it was another actor who `tell()` the `HelloWorld` actor with "hello" message, the another actor will receive "world" message later. But, what we did was using `tell()` as a user from outside the system. We cannot receive messages like actors.

So, next, we will modify the script to work with user interaction from outside the system.






# User interaction

To support user interaction from outside the actor system, we must use another type of message sending called `ask()` like this.

```python
@use_switch
class HelloWorld(Actor):

    @switch.ask(type=TextMessage)
    def receive_text_message(self, sender: Address, message: TextMessage, ref_id: str):
        if message.value == "hello":
            self.reply(sender, TextMessage("world"), ref_id=ref_id)

if __name__ == "__main__":
    system = ActorSystem(n_nodes=1)
    my_actor = system.spawn(HelloWorld())
    time.sleep(1)
    print("response from actor:", system.ask(my_actor, TextMessage("hello")))
    system.force_stop()
```

First, look at how the user outside system interacts with the actor in the main block. Instead of using `tell()`, we use `ask()`.

`ask()` will send `Ask` message to the actor and wait for the actor to send `Reply` message back to user. `ask()`, then, return the content of the reply message back. So we print it out to see if the returned text message is "world".

```python
    time.sleep(1)
    print("response from actor:", system.ask(my_actor, TextMessage("hello")))
    system.force_stop()
```

Then, in the `HelloWorld` actor, we modify the switch decorator and the handler method. Instead of using `@switch.message()`, we use `@switch.ask()` for `Ask` message.

We, also, accept another parameter in handler method called `ref_id` with type annotation `str`. `ref_id` is a reference id for the system to match with each `Ask` message, so the system can identify which `Ask` a `Reply` belongs to.

```python
    @switch.ask(type=TextMessage)
    def receive_text_message(self, sender: Address, message: TextMessage, ref_id: str):
```

And to send `Reply` message back, just use `reply()` instead of `tell()` in the `receive_text_message()` method with `ref_id` parameter.

```python
            self.reply(sender, TextMessage("world"), ref_id=ref_id)
```

That's it. Here is the final script.

```python
import time
from dataclasses import dataclass
from lyrid import ActorSystem, Actor, Address, Message, switch, use_switch

@dataclass
class TextMessage(Message):
    value: str

@use_switch
class HelloWorld(Actor):

    @switch.ask(type=TextMessage)
    def receive_text_message(self, sender: Address, message: TextMessage, ref_id: str):
        if message.value == "hello":
            self.reply(sender, TextMessage("world"), ref_id=ref_id)

if __name__ == "__main__":
    system = ActorSystem(n_nodes=1)
    my_actor = system.spawn(HelloWorld())
    time.sleep(1)
    print("response from actor:", system.ask(my_actor, TextMessage("hello")))
    system.force_stop()
```

You can run it now. This time, it will give an output as follow.

```
response from actor: TextMessage(value='world')
```

And this is how you can build the simplest actor system using Lyrid.


Note that `ask()` is available only for user outside the system.

And `@switch.ask()` also works only with `ask()`. So, if you want the actor to receive message from an another actor, you still need to add a `@switch.message()` with a handler method.