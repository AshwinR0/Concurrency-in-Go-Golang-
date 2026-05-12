# 🎒 Go Context as a Data Bag: `context.WithValue`

## 1. Overview
Beyond cancellation and timeouts, the `context` package serves as a **"Data Bag"** to transport request-scoped metadata down the call graph. This allows developers to pass information—like User IDs, Authentication Tokens, or Trace IDs—through multiple layers of an application without modifying every function signature in between.

---

## 2. Detailed Notes

### ✅ Associating Values: `WithValue`
To add data to a context, we use the `context.WithValue` function.
*   **Immutability:** Since context is immutable, `WithValue` returns a **copy** of the parent context with the new key-value pair associated with it.
*   **Input:** It takes three arguments:
    1.  The `parent` context.
    2.  The `key` (used for lookup).
    3.  The `value` (the data to store).

### ✅ Best Practice: User-Defined Key Types
To prevent **key collisions** (where two different packages might use the same string "ID" as a key), Go requires a specific pattern:
*   **Custom Types:** Never use a built-in type (like `string`) as a context key.
*   **Unexported Types:** Define an unexported, empty type specifically for the key.
*   **Example:** `type userIDKeyType int`.

### ✅ Extracting Values: `Value` method
To retrieve data from a context, use the `ctx.Value(key)` method.
*   **Interface Return:** The method returns an `interface{}` (or `any` in modern Go).
*   **Type Assertion:** Because it returns a generic interface, you **must** perform a type assertion to convert the data back to its original concrete type.

---

## 3. Step-by-Step Breakdown: The Membership Exercise
The transcription demonstrates passing a User ID through layers to check a membership status.

1.  **Main Routine:** Creates the root context and calls `processRequest`.
2.  **`processRequest`:** 
    *   Defines a custom key type: `type userIDKeyType string`.
    *   Creates a new context with a specific value: `ctx = context.WithValue(ctx, userIDKey, "Jane")`.
    *   Passes this new context to `checkMembership`.
3.  **`checkMembership`:**
    *   Extracts the value: `val := ctx.Value(userIDKey)`.
    *   Asserts the type: `userID := val.(string)`.
    *   Performs the logic (map lookup) using the extracted ID.

---

## 4. Text-Based Illustrations

### Context Key-Value Wrapping
```text
[ Parent Context ]
       |
       V
[ Child Context ] 
| Key: userIDKey | Value: "Jane" |
+--------------------------------+
       |
       V
[ G-Child Context ]
| Key: AuthToken | Value: "XYZ123" |
+----------------------------------+
```
*Lookups travel UP the tree. If G-Child asks for 'userIDKey', it checks itself, then its parent.*

### Data Propagation Flow
```text
main() 
  |-- ctx := context.Background()
  |
  V
processRequest(ctx)
  |-- ctxWithValue := context.WithValue(ctx, key, "Jane")
  |
  V
checkMembership(ctxWithValue)
  |-- id := ctx.Value(key).(string)  // Success!
```

---

## 5. Code Example (Based on Exercise)

```go
package main

import (
	"context"
	"fmt"
)

// 1. Define a custom type for the key to avoid collisions
type userIDKeyType string

const userIDKey userIDKeyType = "userID"

func checkMembership(ctx context.Context) {
	// 4. Extract value and perform type assertion
	val := ctx.Value(userIDKey)
	if userID, ok := val.(string); ok {
		fmt.Printf("Checking membership for: %s\n", userID)
		// ... lookup logic ...
	}
}

func processRequest(ctx context.Context) {
	// 3. Associate value with a NEW context
	newCtx := context.WithValue(ctx, userIDKey, "Jane")
	checkMembership(newCtx)
}

func main() {
	// 2. Start with a root context
	ctx := context.Background()
	processRequest(ctx)
}
```

---

## 6. Important Notes / Observations
*   **Request-Scoped Only:** Context values should only be used for data that transits with the lifecycle of a single request. Do not use it to pass optional parameters to functions.
*   **Thread Safety:** Because contexts are immutable and values are read-only once set, passing a context to multiple goroutines is perfectly safe.
*   **Nil Checks:** If `ctx.Value` doesn't find the key, it returns `nil`. Always check for `nil` before performing a type assertion to avoid panics.

---

## 7. Additional Insights (Value Add)

### When to use Context Values?
*   **Authentication:** Passing user identity or permissions.
*   **Tracing:** Correlation IDs (TraceIDs) to track a single request across multiple microservices.
*   **Logging:** Logger instances that are pre-configured with request details.

### When NOT to use Context Values?
*   **Global State:** Don't put a database connection pool in a context.
*   **Optional Parameters:** If a function needs a configuration struct, pass the struct as an argument. Context is for metadata, not for function configuration.

---

## 8. Summary
*   **`context.WithValue`** creates a child context containing metadata.
*   **Keys** should be custom types to ensure uniqueness.
*   **Values** are stored as interfaces and require **type assertion** to retrieve.
*   **Propagation** allows metadata to flow seamlessly through complex call graphs.
*   **Constraint:** Use only for **request-scoped** data, not for general dependency injection.