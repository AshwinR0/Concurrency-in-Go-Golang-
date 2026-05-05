# ⚙️ Deep Dive: The Go Scheduler (G-M-P Model)

## 1. Overview
The Go Scheduler is a sophisticated piece of software built directly into the Go runtime. It is responsible for managing how goroutines (User-space threads) are mapped onto OS threads (Kernel-space threads). Known as an **M:N Scheduler**, it allows Go to handle massive concurrency with minimal overhead by operating entirely in user space.

---

## 2. The G-M-P Model
The architecture of the Go scheduler relies on three main entities: **G**, **M**, and **P**.

### ✅ G (Goroutine)
*   Represents a single goroutine.
*   Contains the information necessary for execution, such as the **Stack** and the **Instruction Pointer**.
*   It is the smallest unit of work in the Go ecosystem.

### ✅ M (Machine / OS Thread)
*   Represents an actual Operating System thread (similar to a POSIX thread).
*   The "worker" that executes the code.
*   The number of active Ms is generally dictated by `GOMAXPROCS`.

### ✅ P (Processor / Logical Context)
*   Represents a **Logical Processor** or a resource required to execute Go code.
*   P acts as the "Scheduler Context" that bridges Gs and Ms.
*   **Local Run Queue:** Every P has its own local queue of runnable goroutines.
*   **Mapping:** An M must be associated with a P to execute a Goroutine (G).

---

## 3. Scheduling Mechanisms

### ✅ Asynchronous Preemption (Go 1.14+)
Previously, Go used "Cooperative Scheduling," where a goroutine had to reach a specific point (like a function call) to be swapped out.
*   **The Issue:** A tight loop (CPU-bound) could hog a thread and block other goroutines indefinitely.
*   **The Solution:** Go 1.14 introduced **Asynchronous Preemption**.
*   **The 10ms Rule:** Each goroutine is now given a time slice of **10 milliseconds**. If it exceeds this, the scheduler forcibly preempts it to allow others to run.

### ✅ Run Queues
1.  **Local Run Queue (LRQ):** Associated with a specific Processor (P). This is the first place P looks for work. It is fast and requires no locking.
2.  **Global Run Queue (GRQ):** A shared queue used when a P's local queue is empty. When new goroutines are created, they are often placed in the Global Run Queue.

---

## 4. Goroutine Lifecycle (States)
Goroutines move through states similar to OS threads, but managed by the Go runtime:

1.  **Runnable:** The G is created and sitting in a queue (LRQ or GRQ), waiting for an available P.
2.  **Executing:** The G is currently running on an OS thread (M) associated with a Processor (P).
3.  **Waiting (Blocked):** The G is paused because it is waiting for an event (Channel I/O, Syscall, Mutex, etc.).
4.  **Preempted:** The G has used up its 10ms time slice and is moved back to the Runnable queue.

---

## 5. Text-Based Illustrations

### The G-M-P Relationship
```text
[ G ]  [ G ]  [ G ]  <-- Goroutines (Runnable)
  \      |      /
   [ Local Queue ]   <-- Owned by P
         |
       [ P ]         <-- Logical Processor (Context)
         |
       [ M ]         <-- OS Thread (The Worker)
         |
      [ CPU ]        <-- Physical Hardware
```

### Context Switching Process
```text
Step 1: G1 is running on M.
Step 2: G1 hits 10ms limit OR a scheduling point.
Step 3: P saves G1's Instruction Pointer and Stack.
Step 4: P moves G1 back to the Local Run Queue.
Step 5: P pops G2 from the Local Run Queue.
Step 6: P loads G2 onto M and resumes execution.
*Note: The OS never knows a switch happened; it just sees M working.*
```

---

## 6. Important Notes / Observations
*   **GOMAXPROCS:** This environment variable determines how many Ps are created. By default, it matches the number of logical CPU cores on your machine.
*   **Efficiency:** Context switching between Goroutines is cheaper than OS threads because only the user-space state (Stack/PC) is saved; there is no transition into the Kernel.
*   **Fairness:** The scheduler tries to give every process a fair chance to run, preventing "starvation" of goroutines.

---

## 7. Additional Insights (Value Add)

### Real-World Analogy: The Restaurant
*   **M (Threads) = The Waiters:** The actual people doing the work.
*   **P (Processors) = The Notepad/Tablet:** A waiter cannot take an order without their tablet (the "Context"). Even if you have 10 waiters, if there are only 4 tablets (GOMAXPROCS=4), only 4 waiters can work at a time.
*   **G (Goroutines) = The Customers:** Each customer is a task. They wait in line (Run Queue) until a waiter with a tablet is ready to serve them.

### Work Stealing (Extension)
While not detailed in the transcription, it's important to know that if one P finishes its local queue, it doesn't stay idle. It will "steal" half of the goroutines from another P's local queue. This ensures that all CPU cores remain busy (load balancing).

### Performance Considerations
*   **Don't set GOMAXPROCS too high:** Setting it much higher than your core count can lead to excessive context switching between OS threads, which adds overhead.
*   **Syscalls:** When a goroutine makes a blocking system call, Go may spawn a new M (Thread) to ensure the Processor (P) isn't blocked, allowing other goroutines to keep running.

---

## 8. Summary
*   **Go Scheduler** = User-space M:N scheduler.
*   **G** = Task, **M** = Worker, **P** = Manager/Context.
*   **GOMAXPROCS** = Number of concurrent Managers (Ps).
*   **Asynchronous Preemption** = 10ms limit to prevent CPU hogging.
*   **Efficiency** comes from keeping the OS happy with a constant workload while swapping tasks (Gs) rapidly in user space.