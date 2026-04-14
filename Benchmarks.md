# Benchmarks

We believe in "Show, don't tell." Below is our performance data compared to other industry-standard libraries.

### 💻 Environment
- **CPU:** Apple M1 Pro (10 Cores)
- **RAM:** 16GB
- **Go Version:** 1.23
- **OS:** Darwin arm64

### 📈 Results (Sub-150ns Club)

| Library | Latency (ns/op) | Memory (B/op) | Allocs/op |
| :--- | :--- | :--- | :--- |
| **cachex v0.1.0** | **125.0 ns** | **21 B** | **1** |
| **Otter** | 110.4 ns | 22 B | 1 |
| **Standard Map+Mutex** | ~450+ ns | Variable | High |

### 🛠️ How to Reproduce
You can run the benchmarks yourself using the following command in the root directory:

```bash
go test -bench=. -benchmem ./benchmark/...