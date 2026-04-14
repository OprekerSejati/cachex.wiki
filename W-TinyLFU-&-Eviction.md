# W-TinyLFU & Eviction Policy

`cachex` doesn't just store data; it intelligently decides which data is worth keeping. Most caches use **LRU (Least Recently Used)**, which is simple but fails when faced with "one-hit wonders"—data that is accessed once and never again, pushing out valuable long-term data.

To solve this, `cachex` implements **Window TinyLFU (W-TinyLFU)**.

---

### 🧱 The Three Segments of cachex

Unlike a flat map, our memory engine is divided into three distinct segments to balance recency and frequency:

```mermaid
graph LR
    A["New Data"] --> B("Window Cache 1%")
    B --> C{"Admission Filter"}
    C -- "Winner" --> D("Protected 80%")
    C -- "Loser" --> E("Probation 19%")
    E -- "Evicted" --> F["Discarded"]
```

1. Window Cache (1%): All new entries start here. It captures immediate bursts of traffic (recency).
2. Probation Segment (~19%): When items are evicted from the Window, they enter here for "trial."
3. Protected Segment (~80%): Frequently accessed items are promoted here. This is the "safe zone."

he Admission Policy: TinyLFU Filter

When the cache is full, `cachex` performs a "competition" instead of just dropping the oldest item:

* **The Victim:** The Least Recently Used item in the **Probation** segment.
* **The Candidate:** The item being evicted from the **Window** cache.

We use a **Count-Min Sketch** to track frequency using only 4 bits per entry.

**The Logic:**
- If **Candidate** frequency > **Victim** frequency: Candidate enters Protected/Probation, Victim is discarded.
- If **Victim** frequency > **Candidate** frequency: Candidate is discarded immediately.

Comparison: LRU vs W-TinyLFU

| Feature | Standard LRU | W-TinyLFU (cachex) |
| :--- | :--- | :--- |
| **One-Hit Wonder Resistance** | Poor | **Excellent** |
| **Scan Resistance** | Poor | **Excellent** |
| **Memory Efficiency** | High | **Extremely High** |
| **Hit-Rate Performance** | Average | **Near-Optimal** |

---

### ⚙️ Aging Mechanism (Reset)

To prevent old "hot" data from permanently occupying the cache, `cachex` implements an **Aging Mechanism**:

After every `N` operations (where `N` is the cache capacity), we divide all counters in the Count-Min Sketch by 2. This decays the frequency of old items, giving new data a chance to prove its relevance.

---

> **Architect's Tip:**
> This approach ensures `cachex` behaves like an LRU for short-term bursts but shifts to LFU-like behavior for long-term stability.