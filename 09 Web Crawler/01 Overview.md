# 🕷️ Project: Building a High-Performance Concurrent Web Crawler

## 1. Overview
This module demonstrates the transition of a web crawler from a sequential implementation to a high-performance concurrent system. By utilizing Go’s concurrency primitives—**Goroutines** and **Channels**—we solve the bottleneck of I/O-bound tasks (HTTP requests), reducing execution time from over a minute to just a few seconds.

---

## 2. Detailed Notes

### ✅ The Sequential Approach (The Problem)
In the sequential version, the crawler processes one URL at a time.
*   **Logic:** It finds links on a page, then recursively calls the crawl function for each link found.
*   **Bottleneck:** The program stays idle while waiting for `http.Get` and HTML parsing to complete for every single URL.
*   **Performance:** ~1 minute 4 seconds (Depth 2).

### ✅ The Concurrent Architecture (The Solution)
The concurrent version treats every URL fetch as an independent task that can run in its own Goroutine.
*   **Divide and Conquer:** Instead of waiting for one page to finish before starting the next, we "fork" a new goroutine for every unique URL found.
*   **Communication:** A central channel is used to send results (links found, errors, metadata) back to a coordinator (the main routine).
*   **Synchronization:** A manual counter (`fetching`) keeps track of how many goroutines are currently active to ensure the program doesn't exit prematurely.
*   **Performance:** ~8 seconds (Depth 2). **A ~87% speed increase.**

---

## 3. Step-by-Step Breakdown (Concurrent Version)

### 1. Define the Data Contract
Create a `Result` struct to bundle all information needed by the coordinator.
*   `url`: The page currently being crawled.
*   `urls`: The slice of new links found on that page.
*   `err`: Any error encountered (404, timeout, etc.).
*   `depth`: The current depth level of the crawl.

### 2. The Fetcher (Goroutine)
A function called `fetch` is defined to perform the heavy lifting:
*   Calls `findLinks(url)`.
*   Wraps the output into a `Result` struct.
*   Sends that struct into the result channel.

### 3. The Coordinator (Main Routine)
The main routine manages the state of the crawl:
*   **Tracking:** Uses a `fetched` map to ensure no URL is crawled twice.
*   **Counter:** Uses a `fetching` integer. We increment this when starting a goroutine and decrement it when we receive a result.
*   **Loop:** A `for fetching > 0` loop runs as long as there is active work.
*   **Recursion via Loop:** If the current `depth > 0`, it ranges over the newly found links and launches new `fetch` goroutines for any unvisited URLs.

---

## 4. Code Examples

### The Result Structure
```go
type result struct {
    url   string
    urls  []string
    err   error
    depth int
}
```

### The Concurrent Crawl Implementation
```go
func ConcurrentCrawl(url string, depth int) {
    // Enable multi-core utilization
    runtime.GOMAXPROCS(runtime.NumCPU())

    results := make(chan result)
    fetched := make(map[string]bool)

    // Helper to start a fetch task
    fetch := func(u string, d int) {
        urls, err := findLinks(u)
        results <- result{u, urls, err, d}
    }

    // Initial seed
    go fetch(url, depth)
    fetched[url] = true
    fetching := 1 // Track active goroutines

    for fetching > 0 {
        res := <-results // Receive from channel
        fetching--      // Work item complete

        if res.err != nil {
            continue
        }

        fmt.Printf("Crawled: %s\n", res.url)

        // If we can go deeper, spawn more workers
        if res.depth > 0 {
            for _, u := range res.urls {
                if !fetched[u] {
                    fetching++ // New work item started
                    go fetch(u, res.depth-1)
                    fetched[u] = true
                }
            }
        }
    }
    close(results)
}
```

---

## 5. Text-Based Illustrations

### Sequential vs. Concurrent Flow
**Sequential (Synchronous):**
```text
URL 1: [ HTTP GET ] -> [ Parse ] -> [ Found URL 2, 3 ]
URL 2:                              [ HTTP GET ] -> [ Parse ]
URL 3:                                               [ HTTP GET ] -> [ Parse ]
(Total time = Sum of all individual tasks)
```

**Concurrent (Asynchronous):**
```text
URL 1: [ HTTP GET ] -> [ Parse ]
URL 2:      [ HTTP GET ] -> [ Parse ]
URL 3:           [ HTTP GET ] -> [ Parse ]
URL 4:      [ HTTP GET ] -> [ Parse ]
(Total time = Time of the longest single task + overhead)
```

### Coordinator Logic
```text
[ Main Loop ] <--- (Channel) --- [ Worker G1 ]
     |                          [ Worker G2 ]
     |-- (If Depth > 0) ------> [ Worker G3 ]
     |                          [ Worker G4 ]
     ^
[ fetching ] counter tracks active Workers
```

---

## 6. Important Notes / Observations
*   **The `fetching` Counter:** This acts as a synchronization primitive. Because we don't know the total number of URLs in advance, we cannot use a fixed `sync.WaitGroup` easily. Incrementing when "forking" and decrementing when "joining" is the standard pattern here.
*   **Deduplication:** The `fetched` map is critical. Without it, the crawler could enter an infinite loop if two pages link to each other.
*   **I/O Efficiency:** Go shines here because while one Goroutine is blocked waiting for a network response, the Go Scheduler context-switches to another Goroutine that is ready to parse HTML.

---

## 7. Additional Insights (Value Add)

### Real-World Best Practices
1.  **Rate Limiting:** A real crawler would need a "rate limiter" (using `time.Ticker` or a buffered channel) to avoid overwhelming the target server and getting banned.
2.  **Context for Cancellation:** Use `context.Context` to allow the user to stop the crawl manually (e.g., via Ctrl+C).
3.  **Map Safety:** In the provided code, only the main routine accesses the `fetched` map, so it is safe. If multiple goroutines accessed it, a `sync.Mutex` or `sync.Map` would be required.

### Performance Triage
*   **Sequential:** ~64 seconds.
*   **Concurrent:** ~8 seconds.
*   **The Difference:** The concurrent version is limited by network bandwidth and the server's response time, whereas the sequential version is limited by the sum of every single network round trip.

---

## 8. Summary
*   Web crawling is a classic **I/O-bound** problem, making it a perfect candidate for concurrency.
*   **Goroutines** allow us to handle hundreds of network requests in parallel.
*   **Channels** provide a thread-safe way to collect results and links.
*   **State Management** (Deduplication and active-work counters) is essential for a robust crawler.
*   Go's concurrency model drastically reduces the time required for complex recursive tasks.