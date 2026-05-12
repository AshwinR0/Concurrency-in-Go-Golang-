# 🛡️ Hardening Go Servers: Timeouts & Context Propagation

## 1. Overview
Setting timeouts in an HTTP server is a critical security and stability requirement. Without them, a server is vulnerable to **DDoS attacks** (like Slowloris) and **resource exhaustion**. This module covers the difference between network-level connection timeouts and application-level handler timeouts, and how to use the `context` package to ensure that slow operations are terminated across the entire call graph.

---

## 2. Detailed Notes

### ✅ The Risk: File Descriptor Exhaustion
In Go, every incoming request is served in its own goroutine, and each network connection consumes a **File Descriptor (FD)**.
*   **The Problem:** Systems have a finite number of FDs.
*   **The Attack:** A malicious user can open thousands of connections but send data very slowly. If the server doesn't close these idle/slow connections, it will hit the limit.
*   **The Error:** `accept error: too many open files`. At this point, the server can no longer accept any new legitimate traffic.

### ✅ Network-Level Timeouts (`http.Server`)
Go's `http.Server` struct allows you to set explicit deadlines for the network socket:

1.  **ReadHeaderTimeout:** Time allowed to read the request headers. (Best defense against Slowloris).
2.  **ReadTimeout:** Total time from the moment the connection is accepted until the request body is fully read.
3.  **WriteTimeout:** Time from the end of the request header read to the end of the response write. 
    *   *Note:* For HTTPS, this includes the TLS handshake.
4.  **IdleTimeout:** Maximum time to wait for the next request when "Keep-Alive" is enabled.

### ✅ The "Unaware Handler" Problem
Setting a `WriteTimeout` on the server closes the connection to the client, but it **does not** stop the Go handler function from running.
*   **Example:** Server `WriteTimeout` is 2s, but a DB query takes 5s.
*   **Result:** After 2s, the client gets a closed connection, but the server continues to run the query for the full 5s, wasting CPU, Memory, and Database workers.

### ✅ Solution 1: `http.TimeoutHandler` (Middleware)
This middleware wraps an existing handler to enforce a time limit at the application level.
*   **Signature:** `http.TimeoutHandler(h Handler, dt time.Duration, msg string) Handler`
*   **Behavior:** If the handler takes longer than `dt`, the middleware intercepts it, sends a **503 Service Unavailable** status code, and returns the provided `msg` to the client.

### ✅ Solution 2: Context Propagation
To truly save resources, the "timeout awareness" must reach the I/O operations (like Database queries).
1.  **Request Context:** Every `http.Request` has a context (`r.Context()`).
2.  **Internal Magic:** The `TimeoutHandler` automatically creates a child context with the specified timeout and attaches it to the request.
3.  **DB Integration:** By passing `r.Context()` to database methods like `QueryContext` or `ExecContext`, the database driver will automatically cancel the query if the timeout is reached.

---

## 3. Text-Based Illustrations

### Request Lifecycle with TimeoutHandler
```text
[ Client ]          [ TimeoutHandler ]          [ Your Slow Handler ]
    |                       |                            |
    |--- HTTP Request ----->|                            |
    |                       |--- Start Timer (1s)        |
    |                       |--- Create Context (ctx)    |
    |                       |                            |
    |                       |--- Run Handler(ctx) ------>|
    |                       |                            |--- DB.QueryContext(ctx)
    |                       |                            |         |
    |                       |<-- (1s Elapsed!)           |         |
    |<-- 503 Unavailable ---|                            |<-- (CANCEL SIGNAL)
    |   "Timeout Message"   |                            |         |
    |                       |                            |--- (Query Aborted)
```

---

## 4. Code Examples

### Setting up a Secure Server with Timeouts
```go
func main() {
    // 1. Define the slow logic
    slowHandler := http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        ctx := r.Context()
        // Pass context to the database to ensure query stops on timeout
        _, err := db.QueryContext(ctx, "SELECT pg_sleep(5)") 
        if err != nil {
            return // Query was aborted
        }
        w.Write([]byte("OK"))
    })

    // 2. Wrap the handler in a TimeoutHandler (Application Level)
    // Timeout (1s) should be less than WriteTimeout (2s)
    h := http.TimeoutHandler(slowHandler, 1*time.Second, "Handler Timeout reached!")

    // 3. Configure the Server (Network Level)
    server := &http.Server{
        Addr:              ":8080",
        Handler:           h,
        ReadHeaderTimeout: 1 * time.Second,
        WriteTimeout:      2 * time.Second,
        IdleTimeout:       30 * time.Second,
    }

    server.ListenAndServe()
}
```

---

## 5. Key Definitions
*   **503 Service Unavailable:** The standard HTTP status code returned when a server-side timeout occurs via `TimeoutHandler`.
*   **Accept Error:** A failure state where the server cannot take new connections because it has exhausted its file descriptor limit.
*   **Context-Aware API:** Methods (like `PingContext`, `QueryContext`) that accept a `context.Context` and can cancel their operation mid-way if the context signals `Done`.

---

## 6. Important Notes / Observations
*   **Timeout Hierarchy:** The `TimeoutHandler` duration must be **shorter** than the `WriteTimeout`. This allows the handler enough time to actually write the "503 Service Unavailable" error message to the client before the network socket is killed.
*   **Database Terminals:** When the context's `Done` channel is closed, a well-behaved database driver (like `pq` for Postgres) sends a cancellation signal to the database engine to kill the PID of the query.
*   **PingContext:** Always use `PingContext` rather than `Ping` when initializing app connections to ensure that a hanging DB connection doesn't block your server startup indefinitely.

---

## 7. Additional Insights (Value Add)

### Real-World Analogy: The Restaurant Pager (Part 2)
*   **ReadTimeout:** The host waits for you to tell them your order. If you take too long to speak, they give the table to someone else.
*   **TimeoutHandler:** The chef starts cooking. If the food isn't ready in 15 minutes, the waiter brings you a "Sorry" card (503) and tells the chef to throw the food away and stop wasting ingredients (Context Cancellation).

### Best Practices for Production
1.  **Always set `ReadHeaderTimeout`:** This is the most effective way to prevent clients from holding connections open without sending data.
2.  **Propagate Context:** Never ignore `r.Context()`. Pass it to every function that does I/O.
3.  **Metrics:** Log when timeouts happen. Frequent 503s suggest that your backend (DB) is under-resourced or your timeout is too aggressive.

---

## 8. Summary
*   **System Protection:** Server timeouts protect against resource exhaustion and DDoS.
*   **Two Layers:** Use `http.Server` for network limits and `TimeoutHandler` for code limits.
*   **The Link:** `r.Context()` connects the handler's time limit to the Database/IO layer.
*   **Result:** Efficient, secure, and responsive servers that clean up after themselves.