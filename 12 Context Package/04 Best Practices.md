# 🏁 Go Idioms: Best Practices for the `context` Package

## 1. Overview
The `context` package is the standard way to handle timeouts, cancellation signals, and request-scoped metadata in Go. To write idiomatic Go, developers must follow a set of established patterns that ensure resource efficiency, code readability, and predictable system behavior. This module covers the essential rules for creating, passing, and utilizing context values.

---

## 2. Detailed Notes

### ✅ Creation and Initialization
*   **Early Creation:** A context should be created as early as possible in the processing of a request or task.
*   **Top-Level Context:** Use `context.Background()` in the `main` routine or the entry point of a process to create the root of the context tree.
*   **HTTP Integration:** In web servers, the `http.Request` object already carries a context. Access it using `r.Context()` rather than creating a new background context.

### ✅ Function Signatures and Naming
*   **Standard Naming:** Always use the variable name **`ctx`** for context values.
*   **The "First Argument" Rule:** Functions that perform I/O, network calls, or long-running computations should accept a context as their **first parameter**.
    *   *Example:* `func FetchData(ctx context.Context, id string) (...)`
*   **Context-Aware APIs:** When using the standard library (e.g., `database/sql`, `net/http`), always prefer the methods that accept a context (like `QueryContext` or `Do`).

### ✅ Propagation and Immutability
*   **Pass by Value:** Contexts are immutable. When you add a timeout or a value, the function returns a **new** context value.
*   **Forward Propagation:** Pass the context "down" the call graph (from higher-level functions to lower-level functions).
*   **Isolation:** Because contexts are passed by value, a child context (e.g., one with a 100ms timeout) does not affect the parent context. 
*   **Downward Cancellation:** If a parent context is cancelled, **all** contexts derived from it (children, grandchildren, etc.) are automatically cancelled.

### ✅ Using `context.TODO()`
*   **Placeholder Utility:** Use `context.TODO()` specifically when you are unsure which context to use or when a function is intended to receive a context but the calling code hasn't provided one yet.
*   **Temporary Status:** It serves as a marker for developers to come back and refactor the code once the context flow is determined.

### ✅ Use of `context.Value` (The Data Bag)
*   **Request-Scoped Only:** Only use context values for data that is specific to the current request (e.g., Trace IDs, Authentication Tokens, User IDs).
*   **No Optional Parameters:** Never use context to pass optional parameters to a function.
*   **Non-Essential Data:** A function's core logic should **never** strictly depend on a context value to execute. It should be able to run (perhaps with limited logging or tracing) even with an empty context.

---

## 3. Text-Based Illustrations

### Context Hierarchy (Cancellation Tree)
```text
[ Parent Context ]
       |
       |--- cancel() is called ---+
       |                          |
       V                          V
[ Child Context A ]       [ Child Context B ]
       |                          |
       V                          V
[ G-Child C ]              [ G-Child D ]

RESULT: All contexts below the cancellation point are terminated.
```

### Context Flow in I/O
```text
[ Incoming Request ] -> [ Create ctx ]
                              |
                              V
                       [ Business Logic ]
                              |
                              V
                       [ External API Call ] (Pass ctx)
                              |
                              V
                       [ DB Query ] (Pass ctx)
```

---

## 4. Important Notes / Observations
*   **Standard Naming:** Sticking to `ctx` makes code immediately recognizable to any Go developer.
*   **I/O Respect:** If a function performs I/O but doesn't take a context, it is considered "uncooperative" and can cause resource leaks during timeouts.
*   **Value Assertions:** Remember that `ctx.Value` returns `interface{}`, so you must always use type assertions to retrieve the underlying data safely.

---

## 5. Additional Insights (Value Add)

### Real-World Analogy: The Management Chain
*   **The CEO (Background):** Starts the company goals.
*   **The Manager (Parent):** Receives the goal. If the manager is fired (cancelled), all their subordinates (Children) stop working on that project.
*   **The Employee (Child):** Might set a personal deadline for a task. If they miss their deadline, they stop, but the manager is still employed and can assign a new task.

### Performance Considerations
*   **Allocations:** While contexts are lightweight, creating deeply nested trees in a high-frequency loop can increase GC pressure. However, for almost all standard web and API use cases, this overhead is negligible.
*   **Timer Resources:** When using `WithTimeout` or `WithDeadline`, the runtime starts a timer. Always calling `cancel()` ensures these timers are cleaned up immediately.

---

## 6. Examples & Use Cases

### Proper Context Usage in HTTP
```go
func handler(w http.ResponseWriter, r *http.Request) {
    // 1. Get context from request
    ctx := r.Context()

    // 2. Derive a timeout context for a downstream call
    ctx, cancel := context.WithTimeout(ctx, 100*time.Millisecond)
    defer cancel()

    // 3. Pass ctx as the first argument
    result, err := callDatabase(ctx)
    if err != nil {
        // Handle error (e.g., timeout)
    }
}
```

---

## 7. Summary
*   **Always** create contexts early and name them `ctx`.
*   **Pass** contexts as the first argument to functions performing I/O.
*   **Cancel** parent contexts to shut down entire branches of work.
*   **Use** `WithValue` only for request metadata, not for function arguments.
*   **Leverage** `TODO()` as a temporary bridge during development.
*   **Result:** Context provides a unified way to handle timeouts and cancellations across your entire Go application.