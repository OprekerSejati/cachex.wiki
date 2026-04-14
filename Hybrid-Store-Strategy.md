# Hybrid Store Strategy (L1/L2)

`cachex` is designed to be more than just a local cache. It supports a **Hybrid Architecture** that combines the extreme speed of local memory (L1) with the persistence and shared nature of a distributed store like Redis (L2).

---

### 🏗️ The Multi-Layer Architecture

In Hybrid mode, `cachex` acts as a coordinator between your application and two storage layers:

```mermaid
graph TD
    App[Application] -->|1. Get| L1[L1: Local Memory]
    L1 -->|Miss| L2[L2: Redis Store]
    L2 -->|Hit| Prom[Async Promotion]
    Prom --> L1
    L2 -->|Miss| DB[(Database/API)]
```

Why use Hybrid Mode?
1. Network Offloading: Frequently accessed data stays in L1, reducing thousands of network calls to Redis.
2. Cold Start Protection: When a new pod/instance starts, it can fetch the "warm" state from L2 instead of hitting the database.
3. High Availability: If Redis (L2) goes down, cachex gracefully degrades to a standalone L1 cache.

🔄 Data Flow Logic

#### 1. The Write Path (Set)
When you save data in Hybrid mode, `cachex` performs a **Write-Through** strategy:
- Data is saved immediately to **L1** for instant local access.
- Data is pushed to **L2 (Redis)**. This ensures that other instances of your application can eventually see the update.

#### 2. The Read Path (Get)
1. **L1 Check:** We check local memory first (sub-150ns latency).
2. **L2 Check:** If L1 misses, we query Redis.
3. **Async Promotion:** If found in L2, the data is returned to the user immediately, while a background routine "promotes" (saves) the data back into L1 for future fast access.

### ⏱️ Intelligent TTL Preservation

One of the "elite" features of `cachex` is how it handles expiration in Hybrid mode. 

When data is promoted from L2 (Redis) to L1 (Memory), `cachex` doesn't just reset the timer. It calculates the **Remaining TTL**:
- If a key has 10 seconds left in Redis, it will be saved in L1 with a 10-second expiry.
- This prevents "Zombie Data" where an item stays alive in local memory long after it should have expired globally.

### ⚙️ Example Configuration

```go
cache, _ := cachex.New[string, User](
    cachex.WithMaxSize(10000),
    cachex.WithRemoteStore(redisStore), // Your Redis implementation
    cachex.WithPromotion(true),         // Enable L2 -> L1 promotion
)
```

> **Architect's Tip:**
> Use Hybrid Mode for distributed systems where you need to balance between Local Latency and Global Consistency.

