# 🔒 Sync Package: Mutex and RWMutex

## 1. Overview
While Go emphasizes "sharing memory by communicating" via channels, there are scenarios where "communicating by sharing memory" using traditional synchronization primitives is more efficient. This module explores the **Mutex** (Mutual Exclusion) and **RWMutex**, focusing on when to use them versus channels, and how to protect shared state from race conditions.

---

## 2. Channels vs. Mutex: When to Use Which?

Choosing the right tool depends on the nature of the data and the goal of the concurrency.

| Feature | Channels | Mutex |
| :--- | :--- | :--- |
| **Primary Goal** | Communication & Data Flow | Protecting Shared State |
| **Best For** | Passing ownership of data, distributing work, collecting results. | Caches, Registries, complex State objects. |
| **Logic** | "Share memory by communicating." | "Communicate by sharing memory." |
| **Data Size** | Small/Medium data. | Large data (too expensive to copy/pass). |

---

## 3. The Mutex (Mutual Exclusion)

A Mutex is used to guard access to a shared resource, ensuring that only one goroutine can enter a specific "Critical Section" at a time.

### ✅ Key Concepts:
*   **The Critical Section:** The block of code between `Lock()` and `Unlock()`. This represents a bottleneck where execution becomes sequential.
*   **Developer Convention:** Unlike channels, the compiler doesn't force you to use a Mutex. It is a convention developers must follow to avoid race conditions.
*   **Exclusive Access:** If Goroutine A holds the lock, Goroutine B must wait (block) until A calls `Unlock()`.

### ✅ Idiomatic Usage:
It is standard practice in Go to use `defer` to ensure the lock is always released, even if the function panics or returns early.
```go
mu.Lock()
defer mu.Unlock()
// Critical Section logic here
```

---

## 4. RW Mutex (Read-Write Mutex)

In many scenarios, you have many goroutines reading data and only a few writing. A standard Mutex is inefficient here because it blocks readers from each other.

*   **`RLock()` / `RUnlock()`:** Allows **multiple readers** to hold the lock simultaneously.
*   **`Lock()` / `Unlock()`:** Provides **exclusive access** to a writer. No readers or other writers can enter.
*   **Performance:** Significantly improves performance in read-heavy workloads.

---

## 5. Practical Exercise: The Bank Balance Problem

### ⚠️ The Problem: Race Conditions
In the exercise, 100 goroutines deposit $1 and 100 goroutines withdraw $1. Without synchronization, the final balance is rarely $0.
*   **Reason:** The operation `balance = balance + amount` is **not atomic**. 
*   **The Cycle:** 
    1. Read `balance` from memory.
    2. Add `amount` in CPU register.
    3. Write `balance` back to memory.
*   **The Race:** If two goroutines read the balance simultaneously before either has written back, one update will be overwritten and lost.

### ✅ The Solution: Implementation
```go
type Bank struct {
    mu      sync.Mutex
    balance int
}

func (b *Bank) Deposit(amount int) {
    b.mu.Lock()
    b.balance += amount
    b.mu.Unlock()
}

func (b *Bank) Withdraw(amount int) {
    b.mu.Lock()
    defer b.mu.Unlock() // Using defer is safer
    b.balance -= amount
}
```

---

## 6. Text-Based Illustrations

### The Critical Section Bottleneck
```text
Goroutine A ----> [ Lock ] ----( Critical Section )---- [ Unlock ] ----> Done
Goroutine B                  |                                  ^
                             +--- ( Waiting for Lock ) ---------+
```

### Read-Modify-Write Race
```text
Time | Goroutine 1 (G1)      | Goroutine 2 (G2)      | Balance
-----|-----------------------|-----------------------|---------
T1   | Read Balance (100)    |                       | 100
T2   |                       | Read Balance (100)    | 100
T3   | Calc (100+1=101)      |                       | 100
T4   | Write Balance (101)   |                       | 101
T5   |                       | Calc (100-1=99)       | 101
T6   |                       | Write Balance (99)    | 99 (ERROR!)
```
*Expected: 100. Actual: 99. G1's update was lost.*

---

## 7. Important Notes / Observations
*   **Zero Value:** The zero value for `sync.Mutex` and `sync.RWMutex` is an unlocked mutex. You do not need to initialize them with a constructor.
*   **Copying Mutexes:** Never copy a Mutex (e.g., by passing a struct that contains a Mutex by value). This copies the internal state of the lock. Always pass by **pointer**.
*   **Granularity:** Keep your critical sections as small as possible to minimize the time other goroutines spend waiting.

---

## 8. Additional Insights (Value Add)

### Mutex vs. Atomic
For simple counters (like an integer balance), the `sync/atomic` package can be even faster than a Mutex because it uses hardware-level atomic instructions without the overhead of a full lock. Use Mutex for more complex logic (e.g., updating a map and a counter together).

### Best Practices
1.  **Group with Data:** Define the Mutex right above the variable it protects in a struct to make the relationship clear.
2.  **Avoid Nested Locks:** Trying to acquire a lock while already holding another can easily lead to deadlocks.
3.  **Use `go test -race`:** Always run Go's built-in race detector to find subtle synchronization bugs.

---

## 9. Summary
*   **Mutex** provides exclusive access to shared data.
*   **Critical Sections** should be protected by `Lock()` and `Unlock()`.
*   **RW Mutex** optimizes performance for read-heavy state.
*   **Data Races** occur when non-atomic operations overlap on shared memory.
*   **Synchronization** ensures that the final state of the program is consistent and deterministic.