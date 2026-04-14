# Architecture Deep Dive

`cachex` is built with a "Mechanical Sympathy" mindset—understanding how the CPU and Memory interact to avoid common bottlenecks.

### 1. The 256-Shard Strategy
To scale across multiple CPU cores, `cachex` avoids a single global lock. Instead, we use **256 independent shards**.

- **Bitwise Routing:** We avoid the modulo operator `%` because it involves integer division, which is expensive for the CPU. Instead, we use a bitwise AND mask: `index = hash & 0xFF`. 
This operation takes exactly 1 clock cycle...
  This operation takes exactly **1 clock cycle**, ensuring the routing layer has near-zero overhead.
- **Lock Contention:** By splitting the keyspace into 256 segments, we ensure that the probability of two goroutines colliding on the same lock is mathematically minimized, even on 64+ core machines.

### 2. Lock-Free Read Path (Lossy Buffer)
Updating metadata (like access counts or timestamps) usually requires a Write-Lock. In `cachex`, we use a **Lossy Access Buffer** (inspired by Ben Manes' Caffeine).
- Read operations (`Get`) don't immediately lock the shard for metadata updates.
- Access events are pushed to a ring buffer.
- A background routine or a scheduled drain process updates the W-TinyLFU counters.
- **Result:** Reads stay fast and non-blocking.

### 3. Memory Layout & GC
By using Go Generics, we maintain type-safety while minimizing the need for `interface{}` casting. Each shard manages its own map, which reduces the duration of GC "Stop the World" (STW) scans compared to one giant map.