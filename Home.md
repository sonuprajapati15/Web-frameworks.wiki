Welcome to the Web-frameworks wiki!

Pre-requisite
* [Read Threading Models](https://github.com/sonuprajapati15/Web-frameworks/wiki/Java-Servlet-3--Concurrency-System-Design-Patterns)
* [Modern Java Server Models](https://github.com/sonuprajapati15/Web-frameworks/wiki/Modern-Java-Server-Models)
* [Async request handling for downstream third‑party API calls](https://github.com/sonuprajapati15/Web-frameworks/wiki/Async-request-handling-for-downstream-third%E2%80%91party-API-calls)

----

# Efficient Multithreading in Java for High-Traffic Applications

When your Java Spring Boot application is tasked with handling massive traffic—think 100,000 requests on a 4-core, 4GB RAM server—your threading model and tuning strategy are critical to success. This guide focuses on the essentials of Java thread pool management, handling blocking IO, and understanding how Java platform threads interact with CPU and IO-bound workloads.

---

## Understanding Thread Pools in Spring Boot

**Tomcat Thread Pool Basics:**
- `server.tomcat.threads.min`: Minimum number of threads always available.
- `server.tomcat.threads.max`: Maximum concurrent threads serving requests.

**How Requests Are Handled:**
- Each incoming HTTP request is assigned a thread.
- If your application makes a blocking API call or waits on IO, that thread is blocked (idle) until the response arrives.
- Too many threads lead to memory pressure and CPU context switching; too few cause request queuing and potential rejection.

---

## Load and Blocking: What Really Happens?

Suppose you set `server.tomcat.threads.max = 200`:
- **Up to 200 requests** can run in parallel.
- Further requests are queued (`server.tomcat.accept-count`).
- If the queue overflows, requests are rejected or dropped.
- Health checks may also queue and time out, causing pods or containers to be restarted in orchestrated environments.

**Blocking API Calls:**
- A thread that waits on IO (like an API call, reading data from file or stream) is unavailable for other work.
- High blocking time reduces real concurrency, even with a large thread pool.

**CPU & RAM Impact:**
- Idle threads don’t use much CPU, but each thread uses stack memory (typically 512KB–1MB).
- 200 threads can use 100–200MB just for stacks.

---

## Sizing the Thread Pool: Pros & Cons

**High maxThreads (e.g., 500–1000):**
- Pros: Handles more concurrent requests, fewer rejections.
- Cons: Higher memory usage, more CPU context switching, increased GC pressure.

**Low maxThreads (e.g., 50–100):**
- Pros: Lower memory use, less context switching, better CPU efficiency.
- Cons: Less concurrent capacity, more queuing/dropped requests.

---

## Best Practices: Thread Pool Configuration

- For CPU-bound tasks: `maxThreads = 4 × CPU cores` (depends on how cpu intense job you are performing).
- For IO-bound tasks (APIs, DB): `maxThreads = 50–200`.

**Async Programming:**  
Use non-blocking IO (Spring WebFlux, `CompletableFuture`, `@Async`) for IO-heavy workloads. This lets you serve more requests with fewer threads.] [Read Threading Models](https://github.com/sonuprajapati15/Web-frameworks/wiki/Java-Servlet-3--Concurrency-System-Design-Patterns)

**Resource Monitoring:**  
Monitor and tune with tools like JVisualVM, JProfiler, or Prometheus.

---

## Java Thread Pools: CPU-bound vs IO-bound Tasks

### CPU-bound Tasks
- Require maximum CPU utilization.
- Best to set thread pool size ≈ number of available CPU cores.

**Example:**
```java
int availableProcessors = Runtime.getRuntime().availableProcessors();
ExecutorService cpuBoundExecutor = new ThreadPoolExecutor(
    availableProcessors, // Core pool size
    availableProcessors, // Max pool size
    60L, TimeUnit.SECONDS,
    new LinkedBlockingQueue<Runnable>()
);
```

### IO-bound Tasks
- Threads spend most of their time waiting (for network, disk, etc).
- You can set max threads much higher than CPU core count, limited by memory.

**Example:**
```java
ExecutorService ioBoundExecutor = new ThreadPoolExecutor(
    10, // Core pool size (as soon as requests comes, the minimum number of threads to keep alive)
    200, // Max pool size (spawn to the max value only if the number of items in its queue exceeds queueCapacity)
    60L, TimeUnit.SECONDS,
    new LinkedBlockingQueue<Runnable>()
);
```

---

## How Connection Threads and Platform Threads Relate to CPU and IO Tasks

### Relationship Explained

- **Platform threads** (Java’s regular threads) are mapped to native OS threads.
- Each HTTP connection (in servlet containers like Tomcat) gets its own platform thread.
- For **CPU-bound tasks**, platform threads should be limited to the number of CPU cores.
- For **IO-bound tasks**, you can have more connections/threads, since many threads spend time waiting and do not utilize CPU.

#### Sequence Diagram (Text Representation)

**Scenario: HTTP Request Triggers IO-bound Work**

```plaintext
Client           Tomcat (Thread Pool)     Application Code       External API
  |------------------HTTP Req------------------>|                     |
  |                                            |                     |
  |                                   [Platform Thread T1]           |
  |                                            |---calls--->         |
  |                                            |   (blocking IO)     |
  |                                            |<--response---       |
  |<----------------HTTP Response--------------|                     |
```

- Each request is handled by a platform thread (T1).
- When the application makes a blocking call (e.g. to External API), T1 waits (is idle).
- If many requests are IO-bound, many threads are blocked, so you need a higher thread pool to maintain throughput.
- For CPU-bound work, threads run at full capacity, so more threads than cores leads to inefficiency.

---

## Monitoring and Handling Rejections

**1. Metrics Collection with Spring Boot Actuator**
- Monitor thread pool metrics: `tomcat.threads.active`, `tomcat.threads.config.max`, etc.
- Monitor request metrics: `http.server.requests`.

**2. External Monitoring Tools**
- Prometheus + Grafana for metrics.
- ELK Stack for logs.
- APMs (New Relic, Datadog) for deep insights.

**3. Custom Monitoring**
- Use Micrometer to count rejected requests.

**4. Load Testing**
- Use tools like JMeter, Gatling, or k6 to simulate real-world traffic.

---

## Sample Tomcat Thread Pool Configuration

```java
@Bean
public TomcatServletWebServerFactory tomcatServletWebServerFactory() {
    return new TomcatServletWebServerFactory() {
        @Override
        protected void customizeConnector(Connector connector) {
            connector.setAttribute("maxThreads", 200);
            connector.setAttribute("acceptCount", 100);
        }
        @Override
        protected void postProcessContext(Context context) {
            context.getPipeline().addValve(new AccessLogValve() {{
                setPattern("%h %l %u %t \"%r\" %s %b %D");
                setDirectory("logs");
                setPrefix("access_log");
                setSuffix(".log");
            }});
        }
    };
}
```

---

## Summary of Best Practices

- For CPU-bound tasks, match thread pool size to CPU cores.
- For IO-bound tasks, increase thread pool size, but monitor memory.
- Prefer async/non-blocking APIs for IO-heavy workloads.
- Monitor, log, and alert on thread pool saturation and rejections.
- Use load testing to validate and tune configurations.

---

**By understanding the interplay between connection threads, platform threads, and the nature of your workload, you can tune your Java application to handle high loads efficiently and reliably.**

