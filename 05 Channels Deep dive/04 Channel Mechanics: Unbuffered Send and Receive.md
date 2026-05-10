# ⚡ Go Channel Mechanics: Unbuffered Send and Receive

## 1. Overview
Unbuffered channels provide a direct synchronization point between goroutines. Unlike buffered channels, they have **zero capacity** (`dataqsiz: 0`). Consequently, there is no intermediate storage for data. This module explains how the Go runtime facilitates a "direct hand-off" of data, often bypassing the channel structure entirely to optimize performance through stack-to-stack copying.

---

## 2. Detailed Notes: Unbuffered Send Mechanics

When a goroutine (Sender) attempts to send a value on an unbuffered channel, the runtime checks for an immediate "rendezvous" point.

### ✅ Scenario A: Receiver is Already Waiting
If a receiver goroutine is already blocked in the **`recvq`**:
1.  **Direct Write:** The Sender finds the `sudog` of the receiver in the `recvq`.
2.  **Stack-to-Stack Copy:** The Sender copies the value **directly** from its own stack into the target variable on the Receiver's stack (using the address stored in the `sudog.elem` field).
3.  **Wake Up:** The Sender calls `goready` on the Receiver, moving it back to the **runnable** state.
4.  **Result:** The data transfer is completed in a single operation without ever touching a "buffer."

### ✅ Scenario B: No Receiver is Waiting
If the `recvq` is empty:
1.  **Parking:** The Sender cannot proceed. It creates a `sudog` containing a reference to the data it wants to send.
2.  **Enqueuing:** The `sudog` is placed into the **`sendq`**.
3.  **Blocking:** The Sender calls `gopark` and is context-switched out by the scheduler.
4.  **Completion:** The Sender will remain blocked until a Receiver arrives to pull the data from the `sudog.elem` and wake it up.

---

## 3. Detailed Notes: Unbuffered Receive Mechanics

When a goroutine (Receiver) attempts to receive a value on an unbuffered channel, it similarly looks for a waiting partner.

### ✅ Scenario A: Sender is Already Waiting
If a sender goroutine is already blocked in the **`sendq`**:
1.  **Data Extraction:** The Receiver finds the `sudog` in the `sendq`.
2.  **Copying:** The Receiver copies the value from the `sudog.elem` (the Sender's data) into its own local variable.
3.  **Wake Up:** The Receiver calls `goready` on the Sender, moving it back to the **runnable** state.

### ✅ Scenario B: No Sender is Waiting
If the `sendq` is empty:
1.  **Parking:** The Receiver creates a `sudog` with a pointer to its local variable (where it wants the data to land).
2.  **Enqueuing:** The `sudog` is placed into the **`recvq`**.
3.  **Blocking:** The Receiver calls `gopark` and waits.
4.  **Hand-off:** When a Sender eventually arrives, it will perform the **Direct Stack Write** described in the Send section and wake the Receiver up.

---

## 4. Text-Based Illustrations

### Direct Hand-off (Receiver Waiting)
```text
[ Sender G1 ]          [ Channel ]          [ Receiver G2 ]
      |                     |                      |
  (Value: X)                |                 (Waiting in recvq)
      |                     |                      |
      +---- Direct Copy to G2's Stack Address ---->|
      |                     |                      |
  (Continues)               |                 (Becomes Runnable)
```

### Parking (No Partner)
```text
[ Sender G1 ]          [ Channel ]          [ Receiver G2 ]
      |                     |                      |
 (ch <- 100)                |                      |
      |                     |                      |
      +---> [ sendq ] ------+                      |
      |     | sudog |                              |
      |     | elem:100 |                           |
      |                                            |
  (BLOCKED)                                    (Arrives later)
                                                   |
                                                   |<-- Copies 100
                                                   |
                                              (Wakes up G1)
```

---

## 5. Important Notes / Observations
*   **True Synchrony:** Unbuffered channels are often called "synchronous" because the send and receive operations effectively happen at the same time.
*   **The stack-to-stack copy optimization:** This is a major performance win in the Go runtime. By writing directly to the other goroutine's stack, the runtime avoids an extra memory copy to a buffer and reduces cache misses.
*   **Memory Management:** The `sudog` structs are reused by the runtime to avoid excessive allocations.
*   **Deadlock Risk:** Because both sides block, unbuffered channels are the most common source of "all goroutines are asleep - deadlock!" errors if the logic isn't perfectly balanced.

---

## 6. Additional Insights (Value Add)

### Performance: Unbuffered vs. Buffered
While unbuffered channels are slower in terms of throughput (since every send *must* wait for a receive), they provide lower **latency** for individual messages because of the direct stack-to-stack copy. Buffered channels, by contrast, always involve a copy into the `hchan.buf` first.

### Real-World Analogy: The Baton Pass
*   **Unbuffered Channel:** A **Relay Race**. The runner with the baton (Sender) cannot stop running or move forward until the next runner (Receiver) physically takes the baton from their hand. They must meet at the exact same spot.
*   **Buffered Channel:** A **Dropbox**. You leave the baton in a box and go home. The next runner picks it up whenever they get there.

### Best Practice
Use unbuffered channels when you need **guaranteed delivery**. If a sender completes its `ch <- val` operation on an unbuffered channel, it is 100% certain that a receiver has taken that value. With a buffered channel, the sender only knows the value made it into the buffer, not that it was actually processed.

---

## 7. Summary
*   **Unbuffered = Zero Capacity.**
*   **Sender arriving first:** Parks in `sendq`.
*   **Receiver arriving first:** Parks in `recvq`.
*   **The "Meeting":** When the second party arrives, a **direct stack-to-stack copy** occurs.
*   **Synchronization:** The runtime uses `gopark` to pause goroutines and `goready` to resume them once the hand-off is complete.