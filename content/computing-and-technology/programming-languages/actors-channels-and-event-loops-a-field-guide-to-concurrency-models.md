# Actors, Channels, and Event Loops: A Field Guide to Concurrency Models

A web server handling ten thousand connections at once, a phone switch routing calls, a game updating physics while loading textures and playing sound: each of these programs must make progress on many things at the same time. How a programming language lets you express that is one of its most consequential design decisions, and the answers vary enormously. Some languages hand programmers threads and locks and wish them luck. Others forbid shared memory entirely and make every piece of the program a sealed box that communicates by mail. Still others pretend there is only one thing happening at a time and interleave tasks cooperatively behind the scenes.

These approaches are not simply different syntaxes for the same thing. Each one makes certain bugs impossible and certain designs natural, and each brings its own characteristic failures. What follows is a guide to the major species, how to recognize them, and what each is good for.

## Shared Memory With Threads

The most familiar model, and the one closest to the hardware, is shared-memory threading. A program runs several threads of execution, each with its own sequence of instructions, all able to read and write the same memory. The operating system schedules them onto processor cores, switching between them whenever it decides to.

This model is general and efficient. Threads can exchange data simply by writing it somewhere another thread can read it, with no copying. But that freedom is exactly what makes it treacherous. When two threads access the same data and at least one is writing, the outcome depends on the precise timing of their operations, and programs must use locks or atomic operations to coordinate. Getting this right is notoriously hard; getting it wrong produces bugs that appear rarely and unpredictably, often only under load in production. Most languages offer this model in some form, and Java and C++ made it the default way to write concurrent programs for many years. Its hazards are the backdrop against which every other model defines itself.

## Actors: Isolated Objects That Exchange Mail

The actor model was formulated by Carl Hewitt and colleagues in the early 1970s. In this model, the basic unit of computation is an actor, an entity with its own private state that no other actor can touch directly. Actors communicate only by sending each other asynchronous messages. Each actor has a mailbox, and it processes the messages in its mailbox one at a time. In response to a message, an actor can update its own state, send messages to other actors it knows about, and create new actors.

Because an actor processes one message at a time and its state is private, there are no data races within an actor. Concurrency exists among actors, not inside them. A system is built as a society of many small actors, each handling a narrow responsibility.

The language that made actors practical at scale was Erlang, developed at Ericsson in the late 1980s by Joe Armstrong and colleagues for building telephone switching systems, which must run continuously and tolerate failures. Erlang processes are actors: extremely lightweight, created by the thousands or millions, scheduled by the language runtime rather than the operating system, and sharing no memory. Erlang's crucial insight was about failure. Rather than trying to anticipate and handle every possible error inside each process, Erlang programmers organize processes into supervision trees. A supervisor process watches a group of worker processes, and if a worker crashes, the supervisor restarts it in a known good state. The resulting philosophy is often summarized as "let it crash": write the normal case clearly, and rely on the supervision structure to recover from the abnormal ones.

The actor model's weaknesses mirror its strengths. Because messages are asynchronous, it can be hard to follow the flow of a computation that bounces among many actors. Mailboxes can fill up if an actor receives messages faster than it can handle them. And while actors avoid data races, they can still deadlock if two actors each wait for a reply from the other. The Akka toolkit brought actors to the Java Virtual Machine, and Elixir, built on Erlang's runtime, has given the model a newer audience.

## Channels: Communicating Sequential Processes

A related but distinct model comes from Tony Hoare's work on communicating sequential processes, published in the late 1970s. In this model, independent processes also share no state, but instead of sending messages to named recipients' mailboxes, they communicate through channels, which are typed conduits that connect processes. A process sends a value into a channel; another process receives it from the other end. In the classic form, channels are unbuffered: the sender waits until a receiver is ready, and the transfer happens as a synchronized handoff, so communication also serves as coordination.

The distinction from actors is subtle but real. In the actor model, the identity of the recipient is what matters; you send to a particular actor. In the channel model, the channel is the first-class thing, and processes may not know or care who is on the other end. Channels can be passed around, and several processes can read from or write to the same one.

Go brought this model into the mainstream. Its goroutines are lightweight threads managed by the Go runtime, and its channels let goroutines pass values to each other, with a `select` statement that waits on several channel operations at once and proceeds with whichever becomes ready first. The Go community popularized the maxim that programs should share memory by communicating, rather than communicate by sharing memory. Go does not enforce this, however; goroutines can still share variables and use locks, and many Go programs mix the two styles.

## Event Loops and Async

A very different approach dispenses with parallel execution within a program altogether. In an event loop model, a single thread runs a loop that waits for events, such as data arriving on a network connection, a timer expiring, or a user clicking a button, and dispatches each event to a handler. Handlers must run quickly and return, never blocking; if a handler needs to wait for something, such as a database query, it starts the operation and registers a callback to run when the result arrives.

This model is how JavaScript works in web browsers, where all code runs on a single main thread, and Node.js brought it to servers. Because only one handler runs at a time, programmers need not worry about two pieces of code modifying the same data simultaneously, which eliminates a whole class of bugs. And because waiting costs almost nothing, an event loop can manage huge numbers of idle connections efficiently.

The problem was the callbacks. Code that performs a series of asynchronous steps had to be written as a chain of nested functions, each invoked when the previous step completed, which made it hard to read and harder still to handle errors. Promises, objects representing a result that will be available later, made chaining more manageable. Then came async and await, syntax that lets programmers write asynchronous code that looks sequential. An async function can pause at an await expression, yielding control back to the event loop, and resume when the awaited result arrives. C# popularized this syntax, and it spread to JavaScript, Python, Rust, Kotlin, Swift, and others.

Async code has its own peculiar costs. A function that awaits must itself be async, and any function that calls it must await it in turn, so asynchrony tends to spread upward through a codebase. Programmers sometimes describe this as functions acquiring a color that cannot be mixed freely with the other color. And a single handler that performs a long computation without yielding blocks every other task, so heavy computation must still be moved elsewhere.

## Software Transactional Memory

One more model deserves mention. Software transactional memory borrows the idea of transactions from databases. A programmer marks a block of code as atomic, and the runtime ensures that it either completes entirely as if no other thread ran during it, or has no effect at all. Under the hood, the runtime records each transaction's reads and writes, and if two transactions conflict, one is rolled back and retried.

Haskell offers a particularly clean implementation, made possible by its type system's ability to prevent operations that cannot be undone, such as printing output, from appearing inside a transaction. Clojure also built its approach to shared state partly around transactional references. Transactional memory makes composing operations much easier than locks do, since two atomic blocks can be combined into a larger one without risking deadlock, though its overhead and the difficulty of handling irreversible effects have kept it from becoming widespread.

## Choosing Among Them

No model wins everywhere. Shared-memory threads remain essential for performance-critical computation that operates on large shared data structures. Actors fit systems built from many independent long-lived components that must survive failures. Channels suit pipelines and structured coordination among workers. Event loops excel at handling many simultaneous slow operations, like network requests, with little overhead. Increasingly, languages offer more than one, and the skill lies in recognizing which shape a problem has before choosing the tools to express it.
