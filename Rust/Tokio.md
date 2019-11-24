# Tokio

## Content


<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

- [Tokio](#tokio)
  - [Content](#content)
  - [What is Tokio](#what-is-tokio)
  - [Getting started](#getting-started)
    - [Hello World](#hello-world)
    - [Anatomy of the source](#anatomy-of-the-source)
  - [Futures](#futures)
    - [Synchronous Model](#synchronous-model)
    - [Non-blocking sockets](#non-blocking-sockets)
    - [A closer look at futures](#a-closer-look-at-futures)
    - [Poll based Futures](#poll-based-futures)
    - [The Future trait](#the-future-trait)
    - [Streams](#streams)
  - [Runtime](#runtime)
    - [Tokio runtime](#tokio-runtime)
    - [Spawning Tasks](#spawning-tasks)

<!-- /code_chunk_output -->

## What is Tokio

- Tokio allows developers to write asynchronous programs in the Rust programming language.
- More Specifically, Tokio is an event-driven, non-blocking I/O platform for writing asynchronous applications with Rust. At a high level, it provides a few major components:
    - A multithreaded, work-stealing based task *scheduler*.
    - A *reactor* backed by the operating system's event queue (epoll, kqueue, IOCP, etc...)
    - Asynchronous TCP and UDP sockets
- Features:
    - Fast: Tokio is built on the Rust, which is itself very fast. Tokio's design is also geared towards enabling applications to be afap.
    - Zero-cost abstractions: Tokio is built around futures, which aren't a new idea but the way Tokio uses them is unique. Tokio's futures compile down to a state machine. There is no added overhead from synchronization, allocation, or other costs common with future implementations.
    - Concurrency:  Tokio provides a multi-threaded, work-stealing, scheduler.
    - Non-blocking I/O: When hitting the network, Tokio will use the most efficient system available to the operating system. On Linux this means epoll, bsd platforms provide kqueue, and Windows has I/O completion ports.
    - Reliable: While Tokio cannot prevent all bugs, it is designed to minimize them. It does this by providing APIs that are hard to misuse.
    - Ownership and type system: Rust’s ownership model and type system enables implementing system level applications without the fear of memory unsafety.
    - Backpressure: In push based systems, when a producer produces data faster than the consumer can process, data will start backing up. Pending data is stored in memory. Unless the producer stops producing, the system will eventually run out of memory and crash. The ability for a consumer to inform the producer to slow down is backpressure. Because Tokio uses a poll based model, the problem mostly just goes away. Producers are lazy by default. They will not produce any data unless the consumer asks them to. This is built into Tokio’s foundation.
    - Cancellation: Because of Tokio’s poll based model, computations do no work unless they are polled. Thanks to Rust’s ownership model, the computation is able to implement drop handles to detect the future being dropped.
    - Lightweight: Tokio scales well without adding overhead to the application, allowing it to thrive in resource constrained environments.
    - No GC
    - Modular: Tokio leverages mio for the system event queue and futures for defining tasks. Tokio implements async syntax to improve readability of futures. Many libraries are implemented using Tokio, including hyper and actix.

## Getting started

### Hello World

- First, dependencies are add to Cargo.toml

```toml
[dependencies]
tokio = "0.1"
```

- Second the source

```Rust
use tokio::io;
use tokio::net::TcpStream;
use tokio::prelude::*;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // parse the address
    let addr = "0.0.0.0:8090".parse().unwrap();
    let client = TcpStream::connect(&addr)
        .and_then(|stream| {
            println!("created client stream");
            io::write_all(stream, "hello world\n").then(|result| {
                println!("wrote to stream; success={:?}", result.is_ok());
                Ok(())
            })
        })
        .map_err(|err| {
            // all task must have an Error type of (). This forces error
            // handling and helps avoid silencing failures.

            eprintln!("connection error = {:?}", err);
        });
    println!("About to create the stream and write to it...");
    tokio::run(client);
    println!("Stream has been created and written to.");
    Ok(())
}
```

### Anatomy of the source

- `TcpStream::connect` returns a Future which is a value representing some computation that will complete at some point in the future. This means that `TcpStream::connect` does not wait for the stream to be created before it returns.
- The `and_then` method yields the stream once it has been created.
- Each combinator functions takes ownership of necessary state as well as the callback to perform and returns a new Future that the additional step sequenced.
- The returned futures are lazy, i.e., no work is performed when calling the combinator. Instead, once all the asynchronous steps are sequenced, the final Future (representing the entire task) is ‘spawned’ (i.e., run).
- `map_err` to convert whatever error we may have gotten to () to ensure that we acknowledge errors.
- `io::write_all` takes the ownership of `stream`, returning a Future that completes once the entire message has been written to the stream.
- `then` is used to sequence a step that gets run once the write has completed. The `result` is a `Result` that contains the original stream(compare to `and_then`, which passes the stream without the `Result` wrapper).
- *Executor*s are responsible for scheduling asynchronous tasks, driving them to completion. `tokio::run` is the default executor which starts the runtime, blocking the current thread until all spawned tasks have completed and all resources have been dropped.

## Futures

- This runtime model is very different than async libraries found in other languages. While, at a high level, APIs can look similar, the way code gets executed differs.

### Synchronous Model

- A briefly look at the synchronous (aka blocking) model that Rust standard library uses.

```Rust
let mut buf = [0; 1023];
let n = socket.read(&mut buf).unwrap();
```

- When the `read` is called, either the socket has pending data or it does not. 
    -If there is, the call to `read` will return immediately and the `buf` will be filled with the data.
    - However, if there is not, the `read` function will block the current thread until data is received.
- In order to perform reads on many different sockets concurrently, a thread per socket is required. Using a thread per socket does not scale up very well to large numbers of sockets. (Known as [c10k](https://en.wikipedia.org/wiki/C10k_problem))

### Non-blocking sockets

- The way to avoid blocking a thread when performing an operation like read is to not block the thread. Non-blocking sockets allow performing operations, like read, without blocking the thread.
- When the socket has no pending data in its receive buffer, the read function returns immediately, indicating that the socket was “not ready” to perform the read operation.
- When using a Tokio TcpStream, a call to read will always immediately return a value (`ErrorKind::WouldBlock`) even if there is no pending data to read.
- If there is no pending data, the caller is responsible for calling read again at a later time. The trick is to know when that “later time” is.
- Another way to think about a non-blocking read is as ‘polling’ the socket for data to read.
- Futures are an abstraction around this polling model.
    - A Future represents a value that will be available at “some point in the future”.
    - We can poll the future and ask if the value is ready or not.

### A closer look at futures

- A future is a value that represents the completion of an asynchronous computation.
- Usually, the future completes due to an event that happens elsewhere in the system.
    - **A database query**, when the query finishes, the future is completed, and its value is the result of the query.
    - **An RPC invocation** to a server. When the server replies, the future is completed, and its value is the server’s response.
    - **A timeout**. When time is up, the future is completed, the value is an empty tuple () (also referred to as “unit” or “the unit type”).
    - **A long-running CPU-intensive task**, running on a thread pool. When the task finishes, the future is completed, and its value is the return value of the task.
    - **Reading bytes from a socket**. When the bytes are ready, the future is completed – and depending on the buffering strategy, the bytes might be returned directly, or written as a side-effect into some existing buffer.
- The entire point of the future abstraction is to allow asynchronous functions, i.e., functions that cannot immediately return a value, to be able to return **something**.
- For instance, an asynchronous HTTP client could have the following code

```Rust
// a get function
pub fn get(&self, uri: &str) -> ResponseFuture { ... }

// the user of the library use this to call
// Now, the response_future isn’t the actual response.
// It is a future that will complete once the response is received.
let response_future = client.get("https://www.example.com");

// however, since the caller has a concrete value (the future)
// they can start to use it.
let response_is_ok = response_future
    .map(|response| {
        response.status().is_ok()
    });

track_response_success(response_is_ok);
```

- None of those actions taken with the future perform any immediate work. Instead, they define the work to be done when the response future completes and the actual response availabe.
- Some combinator functions of `futures`:
    - `and_then`: chains two futures together
    - `then`: allows to chain a future to a previous one even if the previous one errored
    - `map`: simply maps a future's value from one type to another

### Poll based Futures

- Future are poll based, which means that instead of a `Future` being responsible for pushing data somewhere once it is complete, it relies on being asked whether it is complete or not.
    - Most future libraries for other programming languages use a push based model where callbacks are supplied to the future and the computation invokes the callback immediately with the computation result.
    - Using a poll based model offers many advantages, including being a zero cost abstraction.

### The Future trait

- The `Future` trait is as follows:

```Rust
trait Future {
    /// The type of the value returned when the future completes.
    type Item;

    /// The type representing errors that occurred while processing the computation.
    type Error;

    /// The function that will be repeatedly called to see if the future
    /// has completed or not
    fn poll(&mut self) -> Result<Async<Self::Item>, Self::Error>;
}
```

- `Item`  is the type of the value that the Future will yield when it completes.
- `Error` is the type of Error that the Future may yield if there's an error.
- `poll` method is what the runtime will call in order to see if the future is complete or not.
    - `Async` is an enum with values `Ready(Item)` or `NotReady`

### Streams

- Streams are the iterator equivalent of futures.
- Instead of yielding a value at some point in the future, streams yield a collection of values each at some point in the future.
    - In other words, streams keep yielding values over time.
    - Streams can be used to represent a wide range of things, for instances:
        - **UI Events** caused by the user interacting with a GUI in different ways. When an event happens the stream yields a different message to your app over time.
        - **Push Notifications from a server**. Sometimes a request/response model is not what you need. A client can establish a notification stream with a server to be able to receive messages from the server without specifically being requested.
        - **Incoming socket connections**. As different clients connect to a server, the connections stream will yield socket connections.
- Streams are very similar to futures in their implementation:

```Rust
trait Stream {
    /// The type of the value yielded by the stream.
    type Item;

    /// The type representing errors that occurred while processing the computation.
    type Error;

    /// The function that will be repeatedly called to see if the 
    /// stream has another value it can yield
    fn poll(&mut self) -> Poll<Option<Self::Item>, Self::Error>;
}
```

## Runtime

### Tokio runtime

- In order for a Future to make progress, something has to call `poll`, which is the job of the runtime. The runtime is responsible for repeatedly calling `poll` on a Future until its value is returned.
- There are many different ways to do this and thus many types of runtime configurations.
    - `CurrentThread` runtime configuration will block the current thread and loop through all spawned Futures, calling poll on them.
    - `ThreadPool` configuration schedules Futures across a thread poll, which is also the default configuration used by the Tokio runtime

### Spawning Tasks

- One of the unique aspects of Tokio is that futures can be spawned on the runtime from within other futures or streams.
    - The futures used in this way are usually referred to as *task*s
    - Tasks are similar to [Go’s goroutine](https://www.golang-book.com/books/intro/10) and [Erlang’s process](http://erlang.org/doc/reference_manual/processes.html), but asynchronous.
    - In other words, tasks are asynchronous green threads.
- Given that a task runs an asynchronous bit of logic, they are represented by the Future trait. The task’s future implementation completes with a () value once the task is done processing.
- Tasks are passed to runtime, which handle scheduling the task.
- The runtime is usually scheduling many tasks across a single or small set of threads.
- Task must not perform computation-heavy logic or they will prevent other tasks from executing.
- Task are implemented by either building up a future using various combinator functions available in the futures and tokio crates or by implementing the Future trait directly.

```Rust
// Create some kind of future that we want our runtime to execute
let program = my_outer_stream.for_each(|my_outer_value| {
  println!("Got value {:?} from the stream", my_outer_value);

  let my_inner_future = future::ok(1);

  let task = my_inner_future.and_then(|my_inner_value| {
    eprintln!("Got a value {:?} from second future", my_inner_value);
    Ok(())
  });

  tokio::spawn(task);
  Ok(())
});

tokio::run(program);
```

- Spawning task can happen within other futures or streams allowing multiple things to happen concurrently.
