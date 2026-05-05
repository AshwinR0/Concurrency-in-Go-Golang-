# 🔄 Go Scheduler: Work Stealing & Load Balancing

## 1. Overview
Work stealing is a critical load-balancing strategy used by the Go scheduler to ensure that all available CPU cores are utilized efficiently. In a multi-core environment, it is common for one logical processor to finish its tasks faster than others. Work stealing prevents these processors from sitting idle by allowing them to "steal" tasks from busier processors or global queues.

---

## 2. Detailed Notes

### ✅ The Problem: Idle Processors
In a multi-threaded Go program with multiple OS threads (**M**) and logical processors (**P**), goroutines are distributed across local run queues. 
*   Because different tasks take different amounts of time to complete, one **P** may exhaust its local run queue while another **P** is still heavily backlogged.
*   An idle **P** means an idle CPU core, which leads to wasted computational power and reduced parallelism.

### ✅ The Work Stealing Rule (The Algorithm)
When a logical processor (**P**) runs out of goroutines in its local run queue, it follows a specific sequence to find more work:

1.  **Steal from other Ps:** The idle **P** randomly selects another logical processor and attempts to steal **half** of its local run queue.
2.  **Check Global Run Queue:** If no work can be stolen from other processors, it looks in the **Global Run Queue (GRQ)**.
3.  **Check Netpoller:** If the global queue is also empty, it checks the **Netpoller** for any goroutines that have been notified of I/O readiness.

### ✅ Efficiency through "Half-Stealing"
When a processor steals work from another, it doesn't just take one goroutine; it takes **half** of the available runnable goroutines. 
*   **Why?** This reduces the frequency of stealing. By taking a chunk of work, the previously idle processor can stay busy for a longer period without needing to look for work again immediately.

---

## 3. Text-Based Illustrations

### Scenario: P1 is Idle, P2 is Busy
**Initial State:**
```text
[ Processor P1 ]          [ Processor P2 ]
      (Empty)             (G5, G6, G7, G8)
         |                       |
      [ Core 1 ]              [ Core 2 ]
```

**After Work Stealing (P1 steals half of P2):**
```text
[ Processor P1 ]          [ Processor P2 ]
     (G7, G8)                 (G5, G6)
         |                       |
      [ Core 1 ]              [ Core 2 ]
```
*Outcome: Both cores are now busy, and the work is balanced.*

---

### Scenario: Both LRQs are Empty, GRQ has work
**Initial State:**
```text
[ P1: Empty ]    [ P2: Empty ]    [ Global Run Queue: G9 ]
```

**Result:**
```text
[ P1: Empty ]    [ P2: G9 ]       [ Global Run Queue: Empty ]
```
*P2 checks other Ps (none found), then checks Global Queue and finds G9.*

---

## 4. Key Definitions
*   **Work Stealing:** A scheduling strategy where an idle processor seeks out work from other busy processors.
*   **Local Run Queue (LRQ):** A private queue of goroutines belonging to a specific Logical Processor (**P**).
*   **Global Run Queue (GRQ):** A shared queue where goroutines go when they are newly created or when local queues are full.
*   **Load Balancing:** The process of distributing a workload evenly across all available resources (CPU cores).

---

## 5. Important Notes / Observations
*   **Random Selection:** When stealing, a **P** picks another **P** at random. This prevents multiple idle processors from "ganging up" on and over-contending for the same busy processor's queue.
*   **Fairness:** Work stealing ensures that no single core is overwhelmed while others are doing nothing, making the overall execution of the application more deterministic and faster.
*   **User-Space Magic:** All of this logic happens inside the Go runtime in user space, meaning the Operating System is completely unaware that tasks are being moved between threads.

---

## 6. Additional Insights (Value Add)

### Why not just use one Global Queue?
A common question is: "Why have local queues at all? Why not just have one big global queue?"
*   **Lock Contention:** If every thread had to access the same global queue, they would have to "lock" it every time they wanted a new task. With thousands of goroutines, the time spent waiting for the lock would destroy performance.
*   **Locality:** Local queues allow the CPU to use its cache more effectively. Work stealing is a "fallback" that only happens when necessary, keeping lock contention to a minimum.

### Performance Considerations
Work stealing makes Go exceptionally good at **irregular workloads**. If you have 100 tasks where 99 are fast and 1 is slow, Go will automatically move the 99 fast tasks across all cores, while the slow task stays on its core, ensuring the program finishes as quickly as possible.

---

## 7. Summary
*   **Work Stealing** balances the load across CPU cores.
*   Idle processors look to **other Ps first**, then the **Global Queue**, then the **Netpoller**.
*   Processors steal **half** of another processor's work to minimize future overhead.
*   This mechanism is the reason Go can efficiently scale to utilize every core on high-end servers without manual tuning.