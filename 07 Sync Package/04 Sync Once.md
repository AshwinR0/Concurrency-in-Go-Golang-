# ☝️ sync.Once: One-Time Initialization

## 1. Overview
In concurrent programming, there are often tasks that **must** be performed exactly once, even if multiple goroutines are running simultaneously. Examples include initializing a global configuration, connecting to a database, or setting up a singleton object. The `sync.Once` utility provides a thread-safe way to ensure that an initialization function is executed only once, regardless of how many times or from how many goroutines it is called.

---

## 2. Detailed Notes

### ✅ The Problem: Concurrent Initialization
Imagine 10 goroutines all needing a configuration file to be loaded.
*   **Sequential approach:** You call `load()` before starting goroutines.
*   **Concurrent challenge:** If the goroutines are started dynamically and each checks "is it loaded?", they might all try to load it at the same time, leading to redundant work or resource conflicts.

### ✅ Manual Implementation (The Hard Way)
To achieve "run-once" behavior manually, you would need:
1.  A **Boolean Flag** (to track if it's done).
2.  A **Mutex** (to protect the flag).
3.  **Check-Lock-Check Logic:** Lock the mutex, check the flag, run the function, set the flag, unlock.
*   *Result:* This is boilerplate-heavy and prone to errors.

### ✅ The Go Solution: `sync.Once`
`sync.Once` is a simple struct with a single method: `Do(f func())`.
*   **Thread Safety:** It ensures that even if 1,000 goroutines call `once.Do(f)` at the exact same moment, only one will succeed in running `f`.
*   **Blocking:** All other goroutines will block at the `once.Do` call until the one running `f` has finished. Once `f` returns, all waiting goroutines unblock and continue.
*   **Permanence:** After `Do` has been successfully executed once, all future calls to that `Once` instance will return immediately without executing the function again.

---

## 3. Code Example (Based on Exercise)

### Implementation of `sync.Once`
```go
package main

import (
	"fmt"
	"sync"
)

func load() {
	fmt.Println("--- Initializing Resource (Loading) ---")
}

func main() {
	var wg sync.WaitGroup
	var once sync.Once

	// 10 Goroutines all trying to call 'load'
	for i := 0; i < 10; i++ {
		wg.Add(1)
		go func(id int) {
			defer wg.Done()
			
			// sync.Once ensures only the first goroutine triggers load()
			// Subsequent calls return immediately without doing anything.
			once.Do(load)
			
			fmt.Printf("Goroutine %d is working with the loaded resource\n", id)
		}(i)
	}

	wg.Wait()
}
```

---

## 4. Text-Based Illustrations

### Concurrent Execution Flow
```text
G1 -> once.Do(load) --+--> (Running load()...) --+--> (Done)
G2 -> once.Do(load) --|                          |
G3 -> once.Do(load) --|---- (Blocked/Waiting) ---|--> (Proceed)
G4 -> once.Do(load) --+                          |

Later calls:
G5 -> once.Do(load) ------> (Checks flag: Done) ----> (Proceed)
```

---

## 5. Important Notes / Observations
*   **Function Signature:** The function passed to `Do` must have the signature `func()`. If you need to pass arguments, wrap them in a closure (e.g., `once.Do(func() { myFunc(arg) })`).
*   **One Instance per Task:** `sync.Once` is tied to the **instance** of the `Once` struct. If you create a new `Once` variable, it will allow the function to run again.
*   **Deadlock Warning:** Do not call `once.Do` recursively within the function being initialized. If `f` calls `once.Do(f)`, it will result in a deadlock.

---

## 6. Additional Insights (Value Add)

### Internal Mechanics: How it works
The `sync.Once` struct contains two fields:
1.  **done (uint32):** An atomic flag that is checked first. This makes it extremely fast after the first call because it doesn't need a Mutex once the flag is set.
2.  **m (Mutex):** Used to synchronize the very first call and ensure only one goroutine executes the code.

### Real-World Use Case: The Singleton Pattern
In Go, the idiomatic way to implement a Singleton (a single instance of an object) is via `sync.Once`:
```go
var (
    instance *Database
    once     sync.Once
)

func GetDatabase() *Database {
    once.Do(func() {
        instance = &Database{Connected: true}
    })
    return instance
}
```

### Common Pitfall: Error Handling
`sync.Once` does not care if your function fails. If the function inside `Do` returns an error or panics, `sync.Once` still considers itself "done." If you need to retry on failure, `sync.Once` is not the right tool; you would need a custom implementation with a Mutex.

---

## 7. Summary
*   **`sync.Once`** is the standard tool for thread-safe, one-time initialization.
*   **`Do(f)`** is the only method you need.
*   It is **efficient** because it uses atomic checks for subsequent calls.
*   It simplifies code by removing the need for manual flag/mutex management.
*   Ideal for **Singletons** and **Resource Loading**.