# Async request handling for downstream third‑party API calls
*(Servlet 3 Async + Spring MVC DeferredResult + routing patterns)*

## 1) Why async helps (the core problem)
### Synchronous (blocking) servlet model
- **One HTTP request occupies one Tomcat request thread** from start to finish.
- If the request spends time waiting on slow I/O (downstream APIs / DB), that Tomcat thread stays **blocked**.
- With `maxThreads=200`, you can hit thread exhaustion quickly → queueing, timeouts, degraded throughput.

### What Servlet 3 Async adds
- Servlet 3 introduces **asynchronous request processing**:
  - Call `request.startAsync()`
  - Tomcat can **release the request thread** back to the pool
  - Slow work runs on an **application-managed executor**
  - When work finishes, write response and call `asyncContext.complete()`

### Benefits
- Frees Tomcat threads while waiting on downstreams → **higher concurrency** and less thread starvation.
- Provides lifecycle controls:
  - `asyncContext.setTimeout(...)`
  - `AsyncListener` (`onTimeout`, `onError`, `onComplete`, ...)

### What it does NOT do automatically
- It doesn’t make I/O non-blocking by itself; it only moves waiting off the Tomcat request thread.
- You still need correct sizing/controls for:
  - async executor pool
  - downstream HTTP client connection pool
  - timeouts/retries/circuit breaking
  - context propagation (MDC/security/request context) when needed


## 2) Mermaid diagrams

### 2.1 Synchronous (blocking) model
```mermaid
sequenceDiagram
  autonumber
  actor U as User/Client
  participant T as Tomcat (Request Thread)
  participant A as App (Controller/Service)
  participant R as Router (decides which 3P API)
  participant P1 as ThirdParty API A
  participant P2 as ThirdParty API B
  participant P3 as ThirdParty API C

  U->>T: HTTP Request
  T->>A: Dispatch to servlet/controller
  A->>R: chooseProvider(route/pos/tpid/etc)

  alt Provider = A
    R->>P1: HTTP call (blocking)
    P1-->>R: Response
  else Provider = B
    R->>P2: HTTP call (blocking)
    P2-->>R: Response
  else Provider = C
    R->>P3: HTTP call (blocking)
    P3-->>R: Response
  end

  R-->>A: normalized result
  A-->>T: write HTTP response
  T-->>U: 200 OK
```

### 2.2 Servlet 3 Async model (Tomcat thread is released)
```mermaid
sequenceDiagram
  autonumber
  actor U as User/Client
  participant T as Tomcat (Request Thread)
  participant S as Servlet (Async supported)
  participant E as App Executor Thread Pool
  participant R as Router (decides which 3P API)
  participant P1 as ThirdParty API A
  participant P2 as ThirdParty API B

  U->>T: HTTP Request
  T->>S: servlet/service()
  S->>S: request.startAsync()
  note over S,T: Tomcat thread can return to pool
  S-->>T: return (no response yet)

  E->>R: async task begins
  alt Provider = A
    R->>P1: HTTP call (may block on executor thread)
    P1-->>R: Response
  else Provider = B
    R->>P2: HTTP call (may block on executor thread)
    P2-->>R: Response
  end

  R-->>S: normalized result
  S->>S: write response + asyncContext.complete()
  S-->>U: 200 OK (completed later)
```

### 2.3 Spring MVC `DeferredResult` model (built on Servlet 3 Async)
```mermaid
sequenceDiagram
  autonumber
  actor U as User/Client
  participant T as Tomcat (Request Thread)
  participant C as Spring MVC Controller
  participant D as DeferredResult
  participant E as App Executor / Async Callback Thread
  participant R as Router
  participant P as ThirdParty API

  U->>T: HTTP Request
  T->>C: Invoke controller method
  C->>D: create DeferredResult(timeout)
  note over C,T: Controller returns DeferredResult quickly
  C-->>T: return DeferredResult (async started)

  E->>R: callDownstream()
  R->>P: HTTP call (blocking or async)
  P-->>R: Response
  R-->>E: normalized result
  E->>D: deferred.setResult(...)
  D-->>U: HTTP response written by Spring later
```


## 3) Java code examples

## 3.1 Plain Servlet 3 Async + provider routing (no Spring)
```java
import javax.servlet.AsyncContext;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.time.Duration;
import java.util.Map;
import java.util.Objects;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

/**
 * Servlet 3 Async + routing to different third-party APIs.
 * - startAsync() releases Tomcat request thread
 * - downstream calls run on app executor
 */
@WebServlet(urlPatterns = "/shop", asyncSupported = true)
public class ThirdPartyRoutingServlet extends HttpServlet {

    private final ExecutorService downstreamExecutor = Executors.newFixedThreadPool(50);

    private final HttpClient httpClient = HttpClient.newBuilder()
            .connectTimeout(Duration.ofSeconds(2))
            .build();

    private final Map<String, String> providerBaseUrl = Map.of(
            "PROVIDER_A", "https://api.provider-a.com",
            "PROVIDER_B", "https://api.provider-b.com",
            "PROVIDER_C", "https://api.provider-c.com"
    );

    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
        AsyncContext async = req.startAsync();
        async.setTimeout(5000);

        downstreamExecutor.submit(() -> {
            try {
                String route = req.getParameter("route");
                String posId = req.getParameter("pos_id");

                String provider = chooseProvider(route, posId);
                String baseUrl = providerBaseUrl.get(provider);
                if (baseUrl == null) {
                    writeError(async, 400, "Unknown provider: " + provider);
                    return;
                }

                HttpRequest downstreamRequest = buildDownstreamRequest(provider, baseUrl, route, posId);

                HttpResponse<String> downstreamResponse = httpClient.send(
                        downstreamRequest,
                        HttpResponse.BodyHandlers.ofString()
                );

                HttpServletResponse out = (HttpServletResponse) async.getResponse();
                out.setContentType("application/json");
                out.setCharacterEncoding("UTF-8");

                if (downstreamResponse.statusCode() >= 200 && downstreamResponse.statusCode() < 300) {
                    out.setStatus(200);
                    out.getWriter().write(normalize(provider, downstreamResponse.body()));
                } else {
                    out.setStatus(502);
                    out.getWriter().write("{\"error\":\"Downstream failure\",\"provider\":\"" + provider + "\"}");
                }

            } catch (Exception e) {
                try {
                    writeError(async, 500, "Internal error: " + e.getMessage());
                } catch (IOException ignored) {
                }
            } finally {
                async.complete();
            }
        });
    }

    private String chooseProvider(String route, String posId) {
        if (route == null || route.isBlank()) return "PROVIDER_A";
        if (Objects.equals(posId, "IN")) return "PROVIDER_B";
        return "PROVIDER_C";
    }

    private HttpRequest buildDownstreamRequest(String provider, String baseUrl, String route, String posId) {
        String url;
        switch (provider) {
            case "PROVIDER_A":
                url = baseUrl + "/v1/search?route=" + encode(route) + "&pos=" + encode(posId);
                return HttpRequest.newBuilder(URI.create(url))
                        .timeout(Duration.ofSeconds(4))
                        .header("Accept", "application/json")
                        .header("X-Client", "egencia")
                        .GET()
                        .build();

            case "PROVIDER_B":
                url = baseUrl + "/shopping/offers";
                return HttpRequest.newBuilder(URI.create(url))
                        .timeout(Duration.ofSeconds(4))
                        .header("Accept", "application/json")
                        .header("X-Route", route == null ? "" : route)
                        .header("X-Pos-Id", posId == null ? "" : posId)
                        .GET()
                        .build();

            case "PROVIDER_C":
            default:
                url = baseUrl + "/api/search";
                return HttpRequest.newBuilder(URI.create(url))
                        .timeout(Duration.ofSeconds(4))
                        .header("Accept", "application/json")
                        .GET()
                        .build();
        }
    }

    private String normalize(String provider, String downstreamJson) {
        return "{"
                + "\"provider\":\"" + provider + "\","
                + "\"data\":" + (downstreamJson == null ? "null" : downstreamJson)
                + "}";
    }

    private void writeError(AsyncContext async, int status, String message) throws IOException {
        HttpServletResponse out = (HttpServletResponse) async.getResponse();
        out.setStatus(status);
        out.setContentType("application/json");
        out.setCharacterEncoding("UTF-8");
        out.getWriter().write("{\"error\":\"" + escapeJson(message) + "\"}");
    }

    private String encode(String s) {
        if (s == null) return "";
        return s.replace(" ", "%20");
    }

    private String escapeJson(String s) {
        if (s == null) return "";
        return s.replace("\\", "\\\\").replace("\"", "\\\"");
    }
}
```

## 3.2 Spring MVC `DeferredResult` (cleaner API; uses Servlet 3 Async underneath)
```java
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.context.request.async.DeferredResult;

import java.time.Duration;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

/**
 * DeferredResult is a Spring abstraction over Servlet 3 Async:
 * - Controller returns immediately (Tomcat thread freed)
 * - Downstream work happens in executor
 * - Response completes when deferred.setResult(...) is called
 */
@RestController
public class ShopController {

    private final ExecutorService downstreamExecutor = Executors.newFixedThreadPool(50);
    private final ThirdPartyRouter router = new ThirdPartyRouter();

    @GetMapping("/shop")
    public DeferredResult<String> shop(String route, String pos_id) {
        DeferredResult<String> deferred = new DeferredResult<>(Duration.ofSeconds(5).toMillis());

        deferred.onTimeout(() -> deferred.setErrorResult("{\"error\":\"timeout\"}"));
        deferred.onError((Throwable t) -> deferred.setErrorResult("{\"error\":\"" + t.getMessage() + "\"}"));

        CompletableFuture
                .supplyAsync(() -> router.callDownstream(route, pos_id), downstreamExecutor)
                .thenAccept(deferred::setResult)
                .exceptionally(ex -> {
                    deferred.setErrorResult("{\"error\":\"downstream failure\"}");
                    return null;
                });

        return deferred;
    }

    // Example router stub; implement your real provider selection + calling logic here.
    static class ThirdPartyRouter {
        public String callDownstream(String route, String posId) {
            // Choose provider, call it, normalize response
            return "{\"provider\":\"PROVIDER_A\",\"data\":[]}";
        }
    }
}
```

## 4) Operational checklist (important when using async)
- **Tomcat threads (`maxThreads`)**: sized for CPU + short work, not long waits.
- **Async executor threads**: must be sized to handle expected downstream concurrency.
- **HTTP client connection pool**: must be sized too (threads alone won’t help).
- **Timeouts**:
  - async timeout (server-side overall)
  - connect timeout
  - request/read timeout
- **Failure handling**: retries (careful), circuit breaker, fallbacks.
- **Context propagation**: MDC/security/request context may not automatically flow to executor threads.
