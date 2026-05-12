# ⛓️ Go Concurrency Patterns: Pipelines

## 1. Overview
Pipelines are a powerful concurrency pattern in Go used to process streams or batches of data efficiently. By breaking a complex task into a series of **stages** connected by **channels**, pipelines allow for a clean separation of concerns and the ability to utilize multiple CPU cores by running each stage concurrently.

---

## 2. Detailed Notes

### ✅ What is a Pipeline?
A pipeline consists of a series of stages. Each stage is a group of goroutines running the same function. In each stage, the goroutines:
1.  **Receive** values from an *inbound* channel.
2.  **Perform** a specific operation on those values (e.g., calculation, transformation, filtering).
3.  **Send** the results to an *outbound* channel.

### ✅ Key Benefits
*   **Separation of Concerns:** Each stage only cares about its specific task (e.g., Stage 1 finds files, Stage 2 processes them, Stage 3 saves results).
*   **Efficiency:** While Stage 2 is processing the first item, Stage 1 can already be fetching the second item. This minimizes idle time for I/O and CPU.
*   **Composability:** If stages consume and return the same channel types, they can be easily reordered or duplicated to increase processing power.
*   **Scalability:** If a specific stage is slow (CPU-bound), you can spin up multiple goroutines for that specific stage (Fan-out) to process the backlog faster.

### ✅ Anatomy of a Pipeline Stage
Typically, a pipeline function follows this pattern:
1.  It creates an outbound channel.
2.  It launches a goroutine to perform the work.
3.  Inside the goroutine, it ranges over the inbound channel.
4.  It **closes** the outbound channel once the inbound channel is exhausted.
5.  It returns the outbound channel.

---

## 3. Text-Based Illustrations

### General Pipeline Architecture
```text
[ Stage 1: Generator ] --(chan)--> [ Stage 2: Worker ] --(chan)--> [ Stage 3: Consumer ]
        |                          |                           |
   (Goroutine G1)             (Goroutine G2)              (Goroutine G3)
```

### Image Processing Example
```text
[ Find Images ] --(Paths)--> [ Generate Thumbnails ] --(Data)--> [ Upload to Cloud ]
       |                            |                            |
  (I/O Bound)                  (CPU Bound)                  (I/O Bound)
```

---

## 4. Code Examples (The Generator-Square Pipeline)

### Stage 1: The Generator
This stage converts a discrete set of values (a slice) into a stream (a channel).
```go
func generator(nums ...int) <-chan int {
    out := make(chan int)
    go func() {
        for _, n := range nums {
            out <- n
        }
        close(out) // Crucial to signal completion
    }()
    return out
}
```

### Stage 2: The Square
This stage transforms the data it receives.
```go
func square(in <-chan int) <-chan int {
    out := make(chan int)
    go func() {
        for n := range in {
            out <- n * n
        }
        close(out) // Signal the next stage
    }()
    return out
}
```

### Main Routine: Composition
Go's syntax allows us to "compose" these stages elegantly.
```go
func main() {
    // Pipeline setup: Gen -> Square -> Square -> Print
    // Note how square() is composed/nested
    nums := generator(2, 3)
    results := square(square(nums))

    for res := range results {
        fmt.Println(res) // Output: 16, 81 (2^2^2 and 3^2^2)
    }
}
```

---

## 5. Important Notes / Observations
*   **Closing Channels:** Every stage *must* close its outbound channel when it's done. If a stage fails to close its channel, the next stage's `range` loop will wait forever, causing a deadlock.
*   **Channel Direction:** Use directional channels (`<-chan`) in function signatures to ensure type safety—preventing a consumer from accidentally writing to a channel meant for receiving.
*   **Unbuffered vs. Buffered:** Pipelines often use unbuffered channels to ensure that stages stay in lock-step, though buffered channels can be used to handle "bursty" data.

---

## 6. Additional Insights (Value Add)

### Real-World Analogy: The Assembly Line
Think of a car assembly line:
*   **Station 1:** Attaches the chassis.
*   **Station 2:** Installs the engine.
*   **Station 3:** Paints the car.
If the painting station (Stage 3) is slow, cars start backing up. In Go, you would simply add more "Painters" (Goroutines) to Stage 3 to keep the line moving.

### Performance Consideration: Context Switching
While pipelines are powerful, adding too many stages for very simple operations (like adding 1 to a number) can introduce more overhead in context switching than the actual processing saves. Use pipelines for tasks that involve I/O or significant computation.

---

## 7. Summary
*   **Pipelines** connect multiple goroutines through channels to process data in stages.
*   Each stage is **independent** and focuses on one specific task.
*   **Composability** allows for flexible and reusable code.
*   Always **close** outbound channels to prevent deadlocks in the pipeline.
*   Pipelines are an excellent way to balance **CPU-bound** and **I/O-bound** work simultaneously.