# Roadmap & Future Vision

`cachex` is an evolving project. Our goal is to become the de-facto standard for high-performance caching in the Go ecosystem.

### 🚀 Short-Term (v0.2.x - v0.3.x)
- [ ] **Custom Serializers:** Support for Protobuf/MessagePack in L2 stores.
- [ ] **Dynamic Sharding:** Ability to configure shard counts based on `runtime.GOMAXPROCS`.
- [ ] **Advanced Metrics:** Grafana Dashboard templates for Prometheus.

### 🛰️ Mid-Term (v0.5.x)
- [ ] **Native Clustering:** Gossip-based invalidation for multi-node deployments.
- [ ] **S3-FIFO Support:** Adding S3-FIFO as an alternative eviction policy for specific workloads.

### 🏔️ Long-Term (v1.0.0)
- [ ] **API Stability:** Finalizing the interface for long-term LTS.
- [ ] **100% Test Coverage:** Hardening the library against every possible edge case.