# 🛑 Pipeline Cancellation: Avoiding Goroutine Leaks

## 1. Overview
In previous modules, our pipelines relied on upstream stages closing channels to signal the end of work. However, in real-world scenarios, a downstream stage might only need a **subset of results** or might need to **exit early** due to an error. If a downstream stage stops receiving while upstream stages are still trying to send, those upstream goroutines will block forever, causing a **Goroutine Leak**. This module introduces the **Done Channel Pattern** to safely signal all stages to terminate immediately.

---

## 2. Detailed Notes

### ✅ The Problem: Goroutine Leaks
*   **Blocking Sends:** If the `main` routine (the consumer) stops reading from the pipeline but the `generator` or `square` stages are still trying to send data, they will block on the channel operation.
*   **Resource Waste:** These blocked goroutines stay in memory indefinitely, consuming resources and potentially causing the application to crash or slow down over time.
*   **The Goal:** We need a way for the "Consumer" to tell the "Producers": *"I have enough data, you can stop now."*

### ✅ The Solution: The "Done" Channel
Go facilitates a broadcast signal through the closing of a channel.
1.  **Creation:** A channel of type `chan struct{}` (empty struct) is created. An empty struct is used because it consumes **zero memory**.
2.  **Broadcast:** When `close(done)` is called, all goroutines listening to that channel receive a signal immediately.
3.  **Preemption:** Inside the pipeline stages, every `send` or `receive` operation is wrapped in a `select` statement that checks for the `done` signal.

### ✅ Idiomatic Implementation Rules
*   **First Argument:** It is a Go idiom to pass the `done` channel as the **first argument** to any function that supports cancellation.
*   **Type Safety:** Pass the channel as a receive-only type (`done <-chan struct{}`) to the pipeline stages.

---

## 3. Step-by-Step Implementation

### 1. The Main Routine (The Trigger)
The main routine decides when the work is finished.
```go
done := make(chan struct{})
defer close(done) // Ensures all goroutines exit when main finishes

out := merge(done, ch1, ch2)
fmt.Println(<-out) // Only consume ONE value
// Once this line finishes, 'defer close(done)' triggers, signaling others to exit.
```

### 2. Modifying the Stages (The Workers)
Every stage must be made "preemptible" using `select`.

**The Generator Stage:**
```go
func generator(done <-chan struct{}, nums ...int) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)
        for _, n := range nums {
            select {
            case out <- n:      // Try to send data
            case <-done:        // OR catch the cancellation signal
                return          // Exit the goroutine
            }
        }
    }()
    return out
}
```

**The Merge Stage:**
```go
func merge(done <-chan struct{}, cs ...<-chan int) <-chan int {
    var wg sync.WaitGroup
    out := make(chan int)

    output := func(c <-chan int) {
        defer wg.Done()
        for n := range c {
            select {
            case out <- n:
            case <-done:
                return // Stop reading if the pipeline is cancelled
            }
        }
    }
    // ... rest of merge logic
}
```

---

## 4. Text-Based Illustrations

### The Broadcast Signal
```text
[ Main Routine ] 
       |
  (close(done)) -------------------+
       |                           |
       v                           v
[ Generator G1 ] <--- [ done ] ---> [ Square G2 ]
       |             (Signal)              |
    (Terminates)                      (Terminates)
```

### Select Preemption Logic
```text
Inside Worker:
    SELECT:
        - Send Data to 'out' channel? (Wait for receiver)
        - Receive from 'done' channel? (If closed, EXIT)
```

---

## 5. Important Notes / Observations
*   **Zero-Memory Signal:** `chan struct{}` is more efficient than `chan bool` because `struct{}` takes up no space in the channel buffer.
*   **Deferred Cleanup:** Always use `defer wg.Done()` and `defer close(out)` to ensure that even if a goroutine exits early due to a `done` signal, it properly cleans up its state.
*   **Verification:** Use `runtime.NumGoroutines()` during testing to verify that your cancellation logic actually clears the memory.

---

## 6. Additional Insights (Value Add)

### Verification with `runtime`
To prove the fix works, you can check the goroutine count before and after the `close(done)` signal:
```go
fmt.Println("Active Goroutines:", runtime.NumGoroutines())
time.Sleep(10 * time.Millisecond) // Give the scheduler a moment to clean up
fmt.Println("After Cleanup:", runtime.NumGoroutines())
```

### Real-World Context: `context.Context`
In modern production Go code, we rarely use a manual `done` channel. Instead, we use the `context` package:
*   `ctx, cancel := context.WithCancel(context.Background())`
*   The `ctx.Done()` method returns a channel that behaves exactly like our manual `done` channel.
*   This module provides the foundational understanding of how the `context` package works internally.

---

## 7. Summary
*   **Goroutine Leaks** occur when producers block on a channel and the consumer disappears.
*   **The Done Channel Pattern** uses a closed channel to broadcast a "Stop" signal to all workers.
*   **Select Statements** allow channel operations to be interrupted by the `done` signal.
*   **Result:** Applications remain memory-efficient and responsive, even when performing partial processing.