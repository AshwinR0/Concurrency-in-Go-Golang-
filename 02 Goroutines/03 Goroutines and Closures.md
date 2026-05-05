# ➰ Goroutines and Closures: Variable Capture and Scopes

## 1. Overview
This module explores the relationship between **Goroutines** and **Closures**. We examine how goroutines interact with the lexical scope they are created in, how the Go runtime manages variable lifecycles (Stack vs. Heap), and a classic concurrency pitfall involving loop iteration variables.

---

## 2. Detailed Notes

### ✅ Goroutines and Lexical Scoping
A closure is a function value that references variables from outside its own body. 
*   **Direct Access:** Goroutines can directly access and modify variables in their enclosing lexical block.
*   **Shared Environment:** Because goroutines run in the same address space as the rest of the program, they "see" the variables available at the moment they are defined.

### ✅ Variable Pinning & Escape Analysis
In many languages, local variables are destroyed once a function returns (removed from the stack). Go handles this differently:
*   **The Problem:** If a goroutine is still running but its "parent" function has returned, the local variables the goroutine needs would normally be gone.
*   **The Solution (Pinning):** The Go compiler and runtime perform **Escape Analysis**. If they detect a goroutine is still referencing a local variable, they **"pin"** that variable by moving it from the **Stack to the Heap**.
*   **Result:** The variable survives as long as the goroutine needs it, even after the enclosing function has finished its execution.

---

## 3. Practical Exercise 1: Persistence After Return
**Scenario:** A function creates a local variable `i`, starts a goroutine that uses `i`, and then returns immediately.

**Code Logic:**
```go
func startWork() {
    i := 0
    go func() {
        // Accesses 'i' from the outer scope
        i++
        fmt.Println("Goroutine sees i as:", i)
    }()
    // Function returns here, but 'i' is pinned to the heap
}
```
**Key Takeaway:** The program does not crash. The Go runtime ensures the goroutine has a valid reference to `i` regardless of the function's lifecycle.

---

## 4. Practical Exercise 2: The Loop Iteration Pitfall
**Scenario:** Using a loop to spin up multiple goroutines, all of which print the loop's iterator `i`.

### ⚠️ The Issue: Capture by Reference
If you write a loop like this:
```go
for i := 1; i <= 3; i++ {
    go func() {
        fmt.Println(i) // All goroutines reference the SAME 'i'
    }()
}
```
**Predicted vs. Actual Output:**
*   **Expected:** 1, 2, 3 (in any order).
*   **Actual:** 4, 4, 4.
*   **Why?** The goroutines do not execute instantly. By the time the Go scheduler actually runs the goroutines, the loop has already finished. At the end of the loop, `i` has been incremented to `4`. Since all goroutines are looking at the same memory address for `i`, they all see `4`.

### ✅ The Fix: Passing by Value
To ensure each goroutine operates on the value of `i` at the moment it was created, you must pass the variable as a **parameter** to the function.

```go
for i := 1; i <= 3; i++ {
    go func(val int) { // Define a parameter
        fmt.Println(val)
    }(i) // Pass 'i' by value into the goroutine
}
```
**Result:** Each goroutine now has its own local copy of the value (1, 2, or 3), making the output correct.

---

## 5. Text-Based Illustrations

### Variable Pinning (Stack to Heap)
```text
FUNCTION CALL
[ Stack ]              [ Heap ]
| var i = 0 |  ----->  | var i = 0 | (Moved here by Runtime)
+-----------+          +-----------+
      |                      ^
  (Returns)                  |
                             |
                       [ Goroutine ]
                       (Still has access!)
```

### The Loop Pitfall Visualized
**The Wrong Way (Referencing same 'i'):**
```text
Goroutine 1 --+
              |
Goroutine 2 --+---> [ Memory Address of 'i' ] (Current Value: 4)
              |
Goroutine 3 --+
```

**The Right Way (Unique Copies):**
```text
Goroutine 1 ---> [ Local Copy: 1 ]
Goroutine 2 ---> [ Local Copy: 2 ]
Goroutine 3 ---> [ Local Copy: 3 ]
```

---

## 6. Important Notes / Observations
*   **Execution Timing:** Goroutines operate on the **current** value of a variable at the time of their execution, not the value at the time they were defined (unless passed as a parameter).
*   **Order of Execution:** Even when fixed, the output order of `1, 2, 3` is not guaranteed because the scheduler decides which goroutine runs first.
*   **Closure Power:** Closures make it very easy to share data, but that ease requires discipline to avoid accidental race conditions or stale data references.

---

## 7. Additional Insights (Value Add)

### Common Best Practice
When working with loops and goroutines, **always pass the loop variable as an argument**. Even in modern Go versions where some loop behaviors have been improved, explicit parameter passing remains the clearest and most bug-resistant pattern for developers.

### Performance Consideration: Heap Allocation
While "pinning" variables to the heap is convenient, it does come with a small performance cost (Garbage Collection overhead). If you are writing extremely high-performance code, be mindful of how many variables you are forcing onto the heap through closures.

---

## 8. Summary
*   **Closures** allow goroutines to access variables in their parent scope.
*   **Escape Analysis** ensures variables live long enough for the goroutine to finish by moving them to the heap.
*   **The Loop Gotcha:** Closures capture variables by reference. Inside loops, this leads to all goroutines seeing the final value of the iterator.
*   **The Fix:** Pass variables as **parameters** to the goroutine function to create a local copy ("Capture by Value").