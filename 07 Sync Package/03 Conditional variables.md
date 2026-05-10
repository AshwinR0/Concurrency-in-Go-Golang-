# 🔔 Sync Package: Conditional Variables (`sync.Cond`)

## 1. Overview
A **Conditional Variable** is a synchronization primitive used to coordinate goroutines that are waiting for a specific condition to become true. Instead of a goroutine constantly checking a condition in a loop (which wastes CPU cycles), `sync.Cond` allows a goroutine to be "suspended" and then "signaled" to wake up once the condition is met.

---

## 2. Detailed Notes

### ✅ Why not Polling? (The Problem)
In a shared memory model, a consumer goroutine might need to wait for a producer to populate a resource (like a map).
*   **Inefficient Approach:** Using a `for` loop with `time.Sleep`. 
    *   *Drawback:* If you sleep too long, you add latency. If you sleep too little, you waste CPU cycles repeatedly acquiring/releasing locks.
*   **The Better Way:** Use `sync.Cond` to park the goroutine until the producer explicitly says, "The data is ready."

### ✅ The `sync.Cond` API
Conditional variables are created using the `sync.NewCond(L Locker)` constructor, which requires a `sync.Mutex` (or `sync.RWMutex`).

1.  **`Wait()`:** 
    *   Must be called while the lock is held.
    *   **Internally:** It atomically releases the lock and suspends the goroutine.
    *   **On Wakeup:** It re-acquires the lock before returning.
2.  **`Signal()`:** Wakes up the **one** goroutine that has been waiting the longest.
3.  **`Broadcast()`:** Wakes up **all** goroutines currently waiting on the condition.

### ✅ The Crucial "For Loop" Rule
You must **always** call `Wait()` inside a `for` loop, not an `if` statement.
*   **Why?** Between the time a signal is sent and the goroutine actually wakes up and re-acquires the lock, another goroutine might have swooped in and changed the condition again. Re-checking in a loop ensures the condition is still true upon resumption.

---

## 3. Step-by-Step Mechanics: Wait & Signal

### ✅ The Consumer Flow:
1.  Acquire the Mutex: `mu.Lock()`.
2.  Check condition in a loop: `for !conditionMet { cond.Wait() }`.
3.  Perform work once `Wait()` returns and the condition is true.
4.  Release the Mutex: `mu.Unlock()`.

### ✅ The Producer Flow:
1.  Acquire the Mutex: `mu.Lock()`.
2.  Update the shared state (the condition).
3.  Notify the waiter(s): `cond.Signal()` or `cond.Broadcast()`.
4.  Release the Mutex: `mu.Unlock()`.

---

## 4. Text-Based Illustrations

### The Wait/Signal Handshake
```text
[ Consumer G1 ]              [ sync.Cond ]             [ Producer G2 ]
       |                            |                         |
    Lock()                          |                         |
       |                            |                         |
    Wait() ---------------------> [Queue]                     |
 (Releases Lock & Sleeps)           |                         |
       |                            |                      Lock()
       |                            |                         |
       |                            |                   Update State
       |                            |                         |
       | <---------------------- Signal()                     |
       |                            |                         |
 (Wake up & Re-acquire Lock)        |                      Unlock()
       |                            |
    Process...                      |
       |                            |
    Unlock()                        |
```

---

## 5. Code Examples (Based on Exercises)

### A. Coordination with `Signal()` (Single Consumer)
```go
func main() {
    mu := &sync.Mutex{}
    cond := sync.NewCond(mu)
    sharedResource := make(map[string]string)

    go func() {
        mu.Lock()
        // Always use a FOR loop with Wait()
        for len(sharedResource) == 0 {
            cond.Wait()
        }
        fmt.Println("G1 Processed:", sharedResource["data"])
        mu.Unlock()
    }()

    // Producer logic
    mu.Lock()
    sharedResource["data"] = "Hello World"
    cond.Signal() // Wake one waiter
    mu.Unlock()
}
```

### B. Coordination with `Broadcast()` (Multiple Consumers)
```go
func main() {
    mu := &sync.Mutex{}
    cond := sync.NewCond(mu)
    var sharedResource []string

    // Consumer 1: Wait for length 1
    go func() {
        mu.Lock()
        for len(sharedResource) < 1 { cond.Wait() }
        fmt.Println("G1 seen len 1")
        mu.Unlock()
    }()

    // Consumer 2: Wait for length 2
    go func() {
        mu.Lock()
        for len(sharedResource) < 2 { cond.Wait() }
        fmt.Println("G2 seen len 2")
        mu.Unlock()
    }()

    mu.Lock()
    sharedResource = append(sharedResource, "A", "B")
    cond.Broadcast() // Wake everyone
    mu.Unlock()
}
```

---

## 6. Important Notes / Observations
*   **Implicit Lock Handling:** The fact that `Wait()` automatically unlocks and then later re-locks the mutex is its most important (and subtle) feature.
*   **Lock Ownership:** While `Wait()` requires the lock to be held, `Signal()` and `Broadcast()` do **not** strictly require the lock to be held, though it is often cleaner to call them while still inside the locked block to ensure consistency.
*   **Efficiency:** `sync.Cond` is significantly more performant than polling or using a `time.Sleep` loop.

---

## 7. Additional Insights (Value Add)

### Real-World Analogy: The Restaurant Pager
*   **Shared Resource:** Your meal.
*   **The Waiter (Consumer):** You are hungry. You check the counter. No food? You take a **Pager** (`sync.Cond`).
*   **Wait():** You sit down and relax (Suspend). You aren't standing at the counter asking "Is it ready?" every 5 seconds (Polling).
*   **Signal():** The chef presses a button. Your pager buzzes. You stand up, go back to the counter (Re-acquire lock), and check your food.

### Common Pitfalls
*   **Forgetting the Lock:** Calling `cond.Wait()` without first calling `mu.Lock()` will result in a runtime panic.
*   **Using `if` instead of `for`:** If you use an `if` and a "spurious wakeup" occurs (or another goroutine steals the resource), your program will try to process non-existent data and crash.

---

## 8. Summary
*   `sync.Cond` is used when goroutines need to wait for a **state change** on a shared resource.
*   **`Wait()`**: Suspends the goroutine and releases the lock.
*   **`Signal()`**: Wakes up one goroutine.
*   **`Broadcast()`**: Wakes up all waiting goroutines.
*   **Standard Pattern:** Always wrap `Wait()` in a `for` loop that checks the condition.
*   It is more efficient than polling and more flexible than channels for complex state-based coordination.