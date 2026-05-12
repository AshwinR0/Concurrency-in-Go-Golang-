# ⏱️ Go Concurrency: Context Cancellation, Deadlines, and Timeouts

## 1. Overview
This module dives into the practical application of the `context` package for managing the lifecycle of goroutines. Since `context.Context` is **immutable**, we add functionality (like cancellation or timeouts) by **deriving** new contexts from parent ones. This creates a tree-like structure where signals flow downward to ensure resources are cleaned up and operations don't run longer than intended.

---

## 2. Detailed Notes

### ✅ Context Derivation and Immutability
*   **Immutability:** You cannot modify a context once created. Instead, you use functions like `WithCancel`, `WithDeadline`, or `WithTimeout` to create a **child context**.
*   **Propagation:** The derived context is passed down the call graph. If the parent is canceled, all children are automatically canceled.

### ✅ Cancellation Mechanics (`WithCancel`)
*   **The Function:** `context.WithCancel(parent)` returns a child context and a `cancel` function.
*   **The Signal:** Calling `cancel()` closes the `Done()` channel of that context.
*   **Preemption:** Worker goroutines use a `select` statement to listen to `<-ctx.Done()`. When received, they should stop immediately.
*   **Resource Management:** It is critical to call `cancel()` as soon as an operation is finished. If not, the resources (and the goroutine tracking the context) may "leak" until the parent context is eventually destroyed.

### ✅ Deadlines and Timeouts
1.  **`WithDeadline`**: Takes a specific `time.Time` (absolute clock time). The context expires when the system clock reaches that time.
    *   *Checkable:* A worker can call `ctx.Deadline()` to see exactly how much time is left and decide if it's even worth starting a task.
2.  **`WithTimeout`**: Takes a `time.Duration` (relative time). 
    *   *Implementation:* Internally, `WithTimeout` is just a wrapper for `WithDeadline`. It takes `time.Now().Add(duration)` to set an absolute deadline.
    *   *Countdown:* The timer starts the moment the context is created.

---

## 3. Text-Based Illustrations

### Context Derivation Tree
```text
[ Background ]
      |
      V
[ WithCancel (Parent) ] <--- cancel() closes this and all below
      |
      +---- [ WithTimeout (Child 1) ]
      |
      +---- [ WithDeadline (Child 2) ]
```

### The Worker Select Pattern
```text
for {
    select {
    case data := <-workSource:
        // Process data
    case <-ctx.Done():
        // SIGNAL RECEIVED: Abandon work
        return ctx.Err() 
    }
}
```

---

## 4. Code Examples (Based on Exercises)

### A. Manual Cancellation (`WithCancel`)
```go
func generator(ctx context.Context) <-chan int {
    out := make(chan int)
    n := 1
    go func() {
        defer close(out)
        for {
            select {
            case out <- n:
                n++
            case <-ctx.Done(): // Listen for the cancel() call
                return
            }
        }
    }()
    return out
}

func main() {
    ctx, cancel := context.WithCancel(context.Background())
    // Important: ensure resources are released
    defer cancel() 

    ch := generator(ctx)
    for i := 1; i <= 5; i++ {
        fmt.Println(<-ch)
    }
    cancel() // Terminate the generator after 5 values
}
```

### B. Checking Deadline Sufficiency (`WithDeadline`)
```go
func compute(ctx context.Context) {
    if deadline, ok := ctx.Deadline(); ok {
        // Decide if we have the 50ms needed for work
        if time.Until(deadline) < 50*time.Millisecond {
            fmt.Println("Not enough time, aborting!")
            return
        }
    }
    // Proceed with work...
}
```

### C. HTTP Client Timeout (`WithTimeout`)
```go
func main() {
    ctx, cancel := context.WithTimeout(context.Background(), 100*time.Millisecond)
    defer cancel()

    req, _ := http.NewRequestWithContext(ctx, "GET", "http://google.com", nil)
    client := &http.Client{}
    
    resp, err := client.Do(req) // Will abort if > 100ms
    if err != nil {
        fmt.Println("Request failed:", err) // Outputs "context deadline exceeded"
    }
}
```

---

## 5. Important Notes / Observations
*   **Immediate Return:** The `cancel` function does not wait for the goroutines to finish. It only sends the signal.
*   **Idempotency:** Calling `cancel()` multiple times is safe; the first call does the work, and subsequent calls are ignored.
*   **Error Types:** 
    *   `context.Canceled`: Returned if `cancel()` was called manually.
    *   `context.DeadlineExceeded`: Returned if a timeout or deadline was reached.

---

## 6. Additional Insights (Value Add)

### Real-World Analogy: The Restaurant Ticket
*   **WithCancel:** You order food. After 10 minutes, you realize you're late for a meeting and tell the waiter to cancel the order.
*   **WithTimeout:** You tell the waiter, "If the food isn't here in 15 minutes, I'm leaving."
*   **WithDeadline:** You tell the waiter, "I have to leave at 1:00 PM sharp."
*   **Context Check:** The chef looks at the clock. If it's 12:58 PM and the dish takes 10 minutes to cook, the chef doesn't even start (Efficiency!).

### Performance Tip: `defer cancel()`
Always `defer cancel()`. Even if the context times out naturally, calling `cancel` manually releases the internal timer and resources immediately rather than waiting for the garbage collector, which is much better for high-performance servers.

---

## 7. Summary
*   **Derive** contexts to add specific constraints (Cancel, Timeout, Deadline).
*   **`Done()`** provides the coordination channel for goroutines to exit.
*   **`WithTimeout`** is a relative time wrapper for the absolute time of **`WithDeadline`**.
*   **Context-Aware APIs** (like `http.Client`) respect these signals automatically, making them essential for robust network programming.
*   **Always Cleanup:** Use `cancel()` to prevent memory and resource leaks.