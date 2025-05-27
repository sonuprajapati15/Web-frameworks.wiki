# Java Servlet 3+ Concurrency System Design Patterns

## Introduction

This document details various concurrency models for Java web applications built on Servlet 3+ platforms. It covers how requests are processed, third-party API calls are handled, and data is stored in MongoDB, with a focus on thread management, IO blocking, optimizations, pros/cons, suitable tech stacks, and practical sequence diagrams (using Mermaid).  
It also explains the role of platform threads, how they can be released and reused, the impact of JDK 7 NIO (non-blocking IO), and provides a thorough performance comparison based on resource usage, scalability, and traffic handling. Each section includes a Java code snippet for illustration.

---

## Platform Thread vs IO Thread in Servlet 3+

- **Platform Thread**: A native OS thread managed by the JVM. In traditional servlet containers (Tomcat, Jetty), each HTTP request is assigned a platform thread from a thread pool. This thread processes the entire request (including IO) and is **blocked** during any synchronous IO operation, making it unavailable for other requests until the response is sent back to the client.
- **IO Thread**: Handles network or disk IO operations. In blocking models, the platform thread itself performs IO. In non-blocking/reactive models, IO threads are decoupled – a small pool of threads handles IO readiness (using NIO selectors) and dispatches work to event loops or other threads for business logic.

### Servlet 3+ and Asynchronous Processing

Servlet 3+ introduces the AsyncContext API, allowing the servlet/request thread to be released back to the pool while background work continues. This enables higher concurrency since the limited number of platform threads can now serve more incoming requests, especially when IO (e.g., remote API calls, database writes) is the bottleneck.

### JDK 7 NIO (Non-blocking IO) and Optimization

JDK 7 introduced NIO.2 (New IO), offering non-blocking capabilities (selectors, channels, asynchronous file/network IO). This allows:
- A small pool of threads to handle thousands of concurrent connections.
- Threads aren't blocked during IO; instead, they're notified when IO is ready, maximizing CPU and minimizing thread contention.
- Reactive frameworks (Spring WebFlux, Vert.x, Netty) leverage NIO to decouple request processing from platform threads.

---

## Common Example (for all models)

1. **Client** sends HTTP request.
2. **Application** (Servlet 3+) receives the request.
3. Application makes an **HTTP call to a third-party API**.
4. Application **stores the response in MongoDB**.
5. Application **returns a response to the client**.

---

## 1. Synchronous Blocking Design

### Description

- Each client request is served by a single platform thread.
- All operations (API call, MongoDB write) are performed sequentially on this thread.
- Thread is blocked during HTTP and DB IO, and **cannot serve another request**.

### How Platform Thread Is Used

- Assigned at request start, held until response sent.
- During blocking IO, the thread does nothing and is unavailable for new requests.

### Sequence Diagram

```mermaid
sequenceDiagram
    participant Client
    participant ServletThread as "Servlet Platform Thread"
    participant ThirdParty
    participant MongoDB

    Client->>ServletThread: HTTP Request
    ServletThread->>ThirdParty: HTTP Call (blocks)
    ThirdParty-->>ServletThread: HTTP Response
    ServletThread->>MongoDB: Write Data (blocks)
    MongoDB-->>ServletThread: Write Ack
    ServletThread-->>Client: HTTP Response
```

### Code Snippet

```java name=SyncBlockingServlet.java
@WebServlet("/sync-blocking")
public class SyncBlockingServlet extends HttpServlet {
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws IOException {
        String apiResponse = callThirdPartyApi(); // blocking
        saveToMongo(apiResponse); // blocking
        resp.getWriter().write("Done");
    }
    private String callThirdPartyApi() { /* ... synchronous HTTP client ... */ }
    private void saveToMongo(String data) { /* ... synchronous Mongo driver ... */ }
}
```

### Concurrency & Optimization

- Number of concurrent requests == size of thread pool.
- High traffic: threads quickly exhausted; further requests queued or rejected.
- No benefit from JDK 7 NIO; all IO is blocking.

### Pros & Cons

**Pros:**
- Simple, easy to debug/maintain.
- Works with any Java EE stack.

**Cons:**
- Poor scalability (limited by thread pool).
- High memory usage under load.

### Tech Stack

- Servlet 3+, Spring MVC, Tomcat/Jetty.

---

## 2. Asynchronous Blocking Design with Future

### Description

- Uses Servlet 3+ AsyncContext to free the IO thread.
- Delegates work to a worker thread (via ExecutorService, Future).
- Servlet IO thread is **released and reused** for new incoming requests.

### How Platform Thread Is Used

- Servlet thread handles request up to AsyncContext start, then is **released**.
- Worker thread handles blocking IO and business logic, then signals completion.

### Sequence Diagram

```mermaid
sequenceDiagram
    participant Client
    participant IOThread as "Servlet IO Thread"
    participant WorkerThread
    participant ThirdParty
    participant MongoDB

    Client->>IOThread: HTTP Request
    IOThread->>WorkerThread: Submit Task (AsyncContext)
    IOThread-->>Client: (Thread released with response pending)
    WorkerThread->>ThirdParty: HTTP Call (blocks)
    ThirdParty-->>WorkerThread: HTTP Response
    WorkerThread->>MongoDB: Write Data (blocks)
    MongoDB-->>WorkerThread: Write Ack
    WorkerThread->>IOThread: Complete AsyncContext
    IOThread-->>Client: HTTP Response
```

### Code Snippet

```java name=AsyncFutureServlet.java
@WebServlet(urlPatterns = "/async-future", asyncSupported = true)
public class AsyncFutureServlet extends HttpServlet {
    private ExecutorService executor = Executors.newFixedThreadPool(20);

    protected void doGet(HttpServletRequest req, HttpServletResponse resp) {
        AsyncContext asyncContext = req.startAsync();
        executor.submit(() -> {
            try {
                String apiResponse = callThirdPartyApi(); // blocking
                saveToMongo(apiResponse); // blocking
                asyncContext.getResponse().getWriter().write("Done");
            } catch (IOException e) { /* handle */ }
            asyncContext.complete();
        });
    }
    private String callThirdPartyApi() { /* ... synchronous HTTP client ... */ }
    private void saveToMongo(String data) { /* ... synchronous Mongo driver ... */ }
}
```

### Concurrency & Optimization

- Servlet IO threads serve more requests (not blocked by IO).
- Limited by worker thread pool size.
- Still blocking IO, so worker threads may be exhausted under high load.
- JDK 7 NIO can optimize internal servlet container handling, but app logic is still blocking.

### Pros & Cons

**Pros:**
- Higher throughput than sync blocking.
- Servlet IO threads are not blocked.

**Cons:**
- Still limited by worker thread pool.
- More complex error handling.

### Tech Stack

- Servlet 3+ Async API, Spring @Async, ExecutorService.

---

## 3. Partial Reactive Design

### Description

- Non-blocking HTTP client for third-party API (using JDK 7 NIO under the hood).
- Blocking MongoDB driver.
- Servlet IO thread is released during non-blocking HTTP, but DB write still blocks a worker thread.

### How Platform Thread Is Used

- Platform thread is released during async HTTP call.
- Picked up again for DB write (blocking), occupying a worker thread.

### Sequence Diagram

```mermaid
sequenceDiagram
    participant Client
    participant IOThread as "Servlet IO Thread"
    participant NonBlockingHTTP
    participant WorkerThread
    participant MongoDB

    Client->>IOThread: HTTP Request
    IOThread->>NonBlockingHTTP: Async HTTP Call (NIO)
    NonBlockingHTTP-->>IOThread: Callback with result
    IOThread->>WorkerThread: Write Data (blocking)
    WorkerThread->>MongoDB: Write Data (blocks)
    MongoDB-->>WorkerThread: Write Ack
    WorkerThread-->>IOThread: Continue
    IOThread-->>Client: HTTP Response
```

### Code Snippet

```java name=PartialReactiveController.java
@RestController
@RequestMapping("/partial-reactive")
public class PartialReactiveController {
    private final WebClient webClient = WebClient.create();

    @GetMapping
    public void handle(HttpServletResponse resp) {
        webClient.get().uri("https://third-party/api")
          .retrieve().bodyToMono(String.class)
          .subscribe(apiResponse -> {
              saveToMongo(apiResponse); // blocking
              try { resp.getWriter().write("Done"); } catch (IOException e) { }
          });
    }
    private void saveToMongo(String data) { /* ... synchronous Mongo driver ... */ }
}
```

### Concurrency & Optimization

- High concurrency for HTTP calls (thanks to NIO).
- Blocking on DB limits overall scalability.
- JDK 7 NIO directly optimizes external HTTP calls; benefit is partial.

### Pros & Cons

**Pros:**
- Lower thread usage for HTTP calls.
- Good step toward full reactivity.

**Cons:**
- Still limited by DB blocking.
- Some complexity in mixing async and blocking code.

### Tech Stack

- Servlet 3+ Async, Spring WebClient, Sync MongoDB driver.

---

## 4. Fully Reactive Design

### Description

- Both HTTP and MongoDB operations are non-blocking (using NIO).
- Uses event loops and minimal threads; requests do not block threads during IO.

### How Platform Thread Is Used

- Platform threads are used for short tasks only.
- IO readiness is handled by event loops/selectors (JDK 7 NIO), not by blocking threads.

### Sequence Diagram

```mermaid
sequenceDiagram
    participant Client
    participant Reactor as "Reactive Event Loop"
    participant ThirdParty
    participant MongoDB

    Client->>Reactor: HTTP Request
    Reactor->>ThirdParty: Non-blocking HTTP Call (NIO)
    ThirdParty-->>Reactor: Callback with result
    Reactor->>MongoDB: Non-blocking Write Data (NIO)
    MongoDB-->>Reactor: Callback with ack
    Reactor-->>Client: HTTP Response
```

### Code Snippet

```java name=FullyReactiveController.java
@RestController
@RequestMapping("/fully-reactive")
public class FullyReactiveController {
    private final WebClient webClient = WebClient.create();
    private final ReactiveMongoTemplate mongoTemplate; // injected

    @GetMapping
    public Mono<String> handle() {
        return webClient.get().uri("https://third-party/api")
            .retrieve().bodyToMono(String.class)
            .flatMap(apiResponse -> mongoTemplate.save(new MyDoc(apiResponse)))
            .thenReturn("Done");
    }
}
```

### Concurrency & Optimization

- Thousands of concurrent requests per thread.
- Optimal usage of CPU and memory.
- JDK 7 NIO is fully leveraged for both HTTP and DB IO.

### Pros & Cons

**Pros:**
- Maximum scalability for IO-bound workloads.
- Efficient resource usage.

**Cons:**
- Complex code, harder debugging.
- All libraries must be reactive.

### Tech Stack

- Spring WebFlux, Project Reactor, Reactive MongoDB, Vert.x.

---

## 5. Virtual Thread Design (Synchronous)

### Description

- Uses Java 21+ virtual threads (Project Loom).
- Each request handled by a lightweight virtual thread; code remains synchronous.
- Blocking calls are scheduled efficiently by JVM; virtual threads are parked during IO and released for new tasks.

### How Platform Thread Is Used

- Virtual threads multiplexed on a small pool of platform threads.
- Platform threads are released when virtual threads are parked on IO.

### Sequence Diagram

```mermaid
sequenceDiagram
    participant Client
    participant VThread as "Virtual Thread"
    participant ThirdParty
    participant MongoDB

    Client->>VThread: HTTP Request
    VThread->>ThirdParty: HTTP Call (blocks, but virtual)
    ThirdParty-->>VThread: HTTP Response
    VThread->>MongoDB: Write Data (blocks, but virtual)
    MongoDB-->>VThread: Write Ack
    VThread-->>Client: HTTP Response
```

### Code Snippet

```java name=VirtualThreadSyncServlet.java
@WebServlet("/virtual-thread-sync")
public class VirtualThreadSyncServlet extends HttpServlet {
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws IOException {
        Thread.startVirtualThread(() -> {
            try {
                String apiResponse = callThirdPartyApi(); // blocking but virtual
                saveToMongo(apiResponse); // blocking but virtual
                resp.getWriter().write("Done");
            } catch (IOException e) { }
        });
    }
    private String callThirdPartyApi() { /* ... synchronous HTTP client ... */ }
    private void saveToMongo(String data) { /* ... synchronous Mongo driver ... */ }
}
```
> Note: Make sure your servlet container supports virtual threads (e.g. Tomcat 10.1+ with Loom).

### Concurrency & Optimization

- Tens of thousands of virtual threads possible.
- High throughput even with blocking IO, since platform threads are freed during IO.
- Scales better than classic threading, nearly as well as reactive (for IO-bound apps).
- JDK 7 NIO and Project Loom together maximize IO efficiency.

### Pros & Cons

**Pros:**
- Synchronous, readable code.
- High scalability, minimal refactoring.

**Cons:**
- Requires Java 21+.
- Underlying IO must be Loom-friendly.

### Tech Stack

- Java 21+, Tomcat/Jetty (virtual thread support), Spring Boot 3.2+.

---

## 6. Virtual Thread Design (Asynchronous)

### Description

- Hybrid: virtual threads + async API (CompletableFuture, etc.).
- Allows async logic inside virtual threads for more complex workflows.

### How Platform Thread Is Used

- Virtual threads are parked and platform threads released during IO or async tasks.

### Sequence Diagram

```mermaid
sequenceDiagram
    participant Client
    participant VThread as "Virtual Thread"
    participant ThirdParty
    participant MongoDB

    Client->>VThread: HTTP Request
    VThread->>ThirdParty: HTTP Call (async, virtual)
    ThirdParty-->>VThread: Callback/Future complete
    VThread->>MongoDB: Write Data (async, virtual)
    MongoDB-->>VThread: Callback/Future complete
    VThread-->>Client: HTTP Response
```

### Code Snippet

```java name=VirtualThreadAsyncServlet.java
@WebServlet("/virtual-thread-async")
public class VirtualThreadAsyncServlet extends HttpServlet {
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws IOException {
        Thread.startVirtualThread(() -> {
            try {
                CompletableFuture.supplyAsync(this::callThirdPartyApi)
                    .thenCompose(apiResponse -> CompletableFuture.runAsync(() -> saveToMongo(apiResponse)))
                    .thenRun(() -> {
                        try { resp.getWriter().write("Done"); } catch (IOException e) { }
                    });
            } catch (Exception e) { }
        });
    }
    private String callThirdPartyApi() { /* ... synchronous HTTP client ... */ }
    private void saveToMongo(String data) { /* ... synchronous Mongo driver ... */ }
}
```
> Note: Virtual threads allow you to mix sync and async logic with minimal resource cost.

### Concurrency & Optimization

- Combines benefits of virtual threads and async paradigms.
- Platform threads are heavily reused and never blocked for long.

### Pros & Cons

**Pros:**
- Synchronous or async code as needed.
- Great for evolving systems.

**Cons:**
- Still evolving ecosystem.
- Care needed with library compatibility.

### Tech Stack

- Java 21+, Spring Boot 3.2+, CompletableFuture, Mongo driver supporting virtual threads.

---

# Comparative Performance Table

| Model                     | Max Parallelism    | Thread Usage                | IO Handling         | Scalability       | Resource Usage | Best Fit Traffic Level | Complexity | Notes                                       |
|---------------------------|--------------------|-----------------------------|---------------------|-------------------|---------------|-----------------------|------------|---------------------------------------------|
| Synchronous Blocking      | Thread pool size   | Many platform threads       | All blocking        | Poor              | High          | Low                   | Low        | Easy, but blocks threads per request        |
| Async Blocking (Future)   | Worker pool size   | Fewer servlet threads, many workers | All blocking | Moderate          | Med-High      | Med                   | Med        | Servlet threads not blocked, still limited  |
| Partial Reactive          | HTTP: High, DB: worker pool | Fewer threads for HTTP, many for DB | Partial NIO      | Med-High          | Med           | Med-High              | Med        | HTTP scalable, DB is bottleneck             |
| Fully Reactive            | Thousands+         | Event loop, few threads     | All non-blocking    | Excellent         | Low           | High                  | High       | All reactive, steep learning curve          |
| Virtual Thread Sync       | Tens of thousands  | Many virtual, few platform  | All blocking (but virtual) | Excellent  | Low-Med       | High                  | Low-Med    | Simple code, needs Java 21+                 |
| Virtual Thread Async      | Tens of thousands+ | Many virtual, few platform  | Async/blocking (virtual)   | Excellent  | Low-Med       | High                  | Med        | Flexible, best with Loom-friendly libraries |

---

## Key Takeaways

- **Blocking models** quickly exhaust thread pools under high concurrency, leading to queuing or dropped requests.
- **Async and reactive models** (leveraging JDK 7 NIO) scale to thousands of concurrent requests, as threads are released during IO.
- **Virtual threads** allow synchronous-style code to scale like async/reactive, provided IO libraries are Loom-compatible.
- **Best performance and scalability** is achieved with fully reactive or virtual thread-based designs, especially for IO-heavy workloads.
- **Choose model** based on team expertise, legacy codebase, library support, and expected traffic/concurrency.

---

## References

- [Servlet 3.0 Async API](https://docs.oracle.com/javaee/7/api/javax/servlet/AsyncContext.html)
- [Spring WebFlux](https://docs.spring.io/spring-framework/docs/current/reference/html/web-reactive.html)
- [Java Virtual Threads (Loom)](https://openjdk.org/projects/loom/)
- [Reactive MongoDB Driver](https://mongodb.github.io/mongo-java-driver-reactivestreams/)
- [Java NIO.2 (Asynchronous IO)](https://docs.oracle.com/javase/7/docs/api/java/nio/channels/AsynchronousChannelGroup.html)