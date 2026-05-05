# 📂 Go Scheduler: Handling Synchronous System Calls

## 1. Overview
This module explores how the Go runtime maintains high performance and parallelism even when a goroutine performs a **Synchronous System Call** (e.g., reading or writing to a file). Since these operations block the underlying Operating System thread, Go uses a "Hand-off" mechanism to ensure that other goroutines can continue to execute on available CPU cores.

---

## 2. Detailed Notes

### ✅ The Problem: Blocking I/O
When a goroutine performs a synchronous system call (like file I/O with the `sync` flag):
1.  The operation must wait for the physical hardware (disk/network) to respond.
2.  The **OS Thread (M)** executing that goroutine enters a "waiting" state.
3.  **The Consequence:** If the Logical Processor (P) stayed attached to that blocked thread, all other goroutines in its local run queue would also be blocked, drastically reducing the application's parallelism.

### ✅ The Go Solution: The Processor "Hand-off"
Go's scheduler is designed to detect when an OS thread is about to block and react by moving the scheduling context to a different thread.

#### Step-by-Step Breakdown:
1.  **Detection:** Goroutine **G1** (running on **M1**) makes a synchronous system call.
2.  **Thread Blocking:** The OS blocks **M1**.
3.  **Thread Acquisition:** The Go scheduler identifies the block. it retrieves a new OS thread (**M2**) from the **Thread Pool Cache**. If no idle threads exist, it creates a new one.
4.  **The Detach:** The scheduler detaches the **Logical Processor (P)** from the blocked thread **M1**.
5.  **The Move:** **P** is moved to the new thread **M2**.
    *   Note: **G1** remains attached to **M1** while it waits for the system call to return.
6.  **Resuming Work:** **P** can now continue scheduling and executing other goroutines from its local run queue on thread **M2**.
7.  **Recovery:** Once **G1**'s system call completes:
    *   **G1** is moved back to the **Local Run Queue** of **P** to wait for its next turn.
    *   **M1** is put to sleep and placed back into the **Thread Pool Cache** for future reuse.

---

## 3. Text-Based Illustrations

### Before System Call
```text
[ Core ]
   |
 [ P ] <--- (Local Run Queue: G2, G3, G4)
   |
 [ M1 ]
   |
 [ G1 ] (Executing)
```

### During System Call (The Hand-off)
```text
(Blocked Branch)               (Active Branch)
      [ M1 ]                      [ Core ]
        |                            |
      [ G1 ] (Waiting for I/O)     [ P ] <--- (Local Run Queue: G2, G3, G4)
                                     |
                                   [ M2 ] (New/Cached Thread)
                                     |
                                   [ G2 ] (Now Executing)
```

### After System Call (Recovery)
```text
      [ M1 ] --> (Goes to Thread Pool Cache/Sleep)

      [ P ] 
        |
      [ M2 ]
        |
      [ G2 ] ... then [ G3 ] ... then [ G1 ] (G1 joins back at end of queue)
```

---

## 4. Key Definitions
*   **Synchronous System Call:** A function call to the OS that halts execution of the calling thread until the requested operation is completed.
*   **Thread Pool Cache:** A collection of previously created OS threads that are currently idle, kept by the Go runtime to avoid the high cost of creating new threads from scratch.
*   **Parallelism Reduction:** The loss of efficiency that occurs when a CPU core sits idle because its assigned thread is blocked by I/O.

---

## 5. Important Notes / Observations
*   **Thread Count vs. GOMAXPROCS:** During synchronous syscalls, the number of OS threads can actually **exceed** the value of `GOMAXPROCS`. While `GOMAXPROCS` limits the number of *executing* logical processors, Go will spawn/manage extra threads to handle blocked I/O.
*   **The "Worker" remains with the "Task":** When a syscall is made, the G and the M stay together. The P (the "manager") is what moves to find a new worker.
*   **Efficiency:** By utilizing a Thread Pool Cache, Go minimizes the overhead of context switching by reusing existing OS-level resources.

---

## 6. Additional Insights (Value Add)

### Real-World Analogy: The Bank Teller
*   **P (The Register/Window):** There are only 4 windows open (GOMAXPROCS=4).
*   **M (The Teller):** The person working the window.
*   **G (The Customer):** A customer has a complex request that requires the teller to leave the window and go to the vault (The Syscall).
*   **The Hand-off:** Instead of the window staying closed while the teller is in the vault, a backup teller (M2) comes from the breakroom (Thread Pool Cache), takes over the register (P), and starts serving the next customer (G2). When the first teller comes back from the vault, they wait in line to get back to a window.

### Performance Considerations
*   **Excessive Syscalls:** If an application performs a massive amount of synchronous syscalls, the OS thread count can spike. This is why non-blocking I/O (Asynchronous) is generally preferred for high-concurrency network services.
*   **Sync Flag:** Using the `sync` flag on file operations ensures data is written to the physical disk, which is significantly slower than writing to the OS cache, making this "Hand-off" mechanism critical for performance.

---

## 7. Summary
1.  **Synchronous syscalls block OS threads.**
2.  To prevent this from stopping all progress, the Go scheduler **detaches P from the blocked M**.
3.  **P moves to a new/cached M** to keep running other goroutines.
4.  Once the syscall is finished, the original **G returns to the queue** and the **M is cached**.
5.  This mechanism ensures that Go's parallelism is not limited by slow I/O operations.