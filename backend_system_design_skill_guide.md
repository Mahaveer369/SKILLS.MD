# Backend & Distributed System Design Playbook (AI Skill + Engineering Reference)

A structured, production-first blueprint for designing scalable, fault-tolerant, cost-aware backend systems from requirements and back-of-the-envelope math through HLD, LLD, data modeling, async messaging, observability, and trade-off analysis.

Built with **progressive disclosure** in mind: keep the core 6-phase workflow lightweight in context and load deep reference playbooks only when a design requires them.

---

## Core Design Philosophy

1. **Balance the Triangle:** Scalability, fault tolerance, and cost optimization compete. Anyone can scale with unlimited servers; real engineering survives spikes at optimal cost.
2. **No One-Size-Fits-All:** Match architecture to traffic shape, read/write ratio, and consistency tolerance instead of blindly copying big-tech diagrams.
3. **Avoid Premature Complexity:** Start simple (monolith, shared DB, Cache-Aside, standard CRUD) and upgrade only when metrics justify distributed overhead.
4. **Design for Failure:** Identify every Single Point of Failure (SPOF), isolate blast radiuses, and define what degrades gracefully.
5. **State Trade-Offs Explicitly:** Every pattern solves one problem and introduces another.

---

## Modular Structure (Zero Context Bloat)

If you use this repository as an AI Agent Skill, split deep tables into on-demand reference files so the agent only loads what the current design needs:

```text
backend-system-design-architect-v2/
├── SKILL.md                                    # Lean 6-phase router, decision matrices & gotchas
└── references/
    ├── estimation-and-scaling-playbook.md      # Latency numbers, QPS/storage math, burst & compute
    ├── patterns-and-tradeoffs.md               # Microservices, Gossip, CQRS, Circuit Breaker, Queues, WebRTC
    └── data-caching-and-reliability.md         # CAP/PACELC, Indexing, Sharding, Cache storms, Saga/Outbox, APIs, Observability
```

---

## Complete Topic Coverage

### 1. Requirements, Traffic Profiling & Capacity Math
- **Functional vs. Non-Functional:** Latency (p95/p99), availability, durability, SLIs/SLOs, CAP & PACELC trade-offs.
- **Traffic Shapes:** Gradual growth vs. predictable volatile bursts (live sports/flash sales: pre-scale fixed capacity, disable reactive scale-down, protect secondary browse flows) vs. unpredictable viral spikes.
- **Back-of-the-Envelope Estimations:** Explicit assumptions, powers-of-10 rounding (`100,000 sec/day`), labeled units (`QPS`, `KB` -> `PB`), Average/Peak QPS, daily & 5-year storage, and bandwidth.
- **Dev-to-Prod Sizing Calibration:** Start lean (`2 vCPU, 4 GB RAM, 256 GB SSD`), run load + stress tests to find exact degradation/crash thresholds, measure CPU/RAM/QPS/Network I/O, and extrapolate to production DAU.

### 2. Edge, Networking, APIs & Rate Limiting
- **Edge & Security:** DNS, CDN (CloudFront) for static assets & edge caching, VPC public/private subnet isolation, centralized API Gateway routing + AuthN/AuthZ (JWT/OAuth2, mTLS).
- **Load Balancing:** L4 (`NLB` for raw TCP/UDP ultra-low latency) vs. L7 (`ALB` for HTTP path/host routing & TLS termination) with active health checks.
- **API & Real-Time Protocols:** REST vs. gRPC vs. GraphQL, Cursor (Keyset) vs. Offset pagination, Short/Long Polling, SSE, WebSockets, WebRTC (`Direct P2P` vs. `Mesh P2P` vs. `MCU` vs. `SFU`), and Adaptive Bitrate Video (`HLS .m3u8` / `MPEG-DASH`).
- **All 5 Rate Limiting Algorithms:** Token Bucket, Leaky Bucket, Fixed Window Counter, Sliding Window Log, and Sliding Window Counter.

### 3. Application Architecture & Fast-Path Memory
- **Monolith vs. Microservices:** Shared failure domains and whole-app scaling vs. independent scaling, polyglot stacks, and operational complexity.
- **Caching Strategies:** Cache-Aside (lazy loading), Write-Through, Write-Behind; LRU/LFU eviction and TTL jitter.
- **Cache Failure Guards:** Stampede (single-flight/mutex), Penetration (**Bloom Filters** + negative caching), and Avalanche (jittered TTLs + clustered caches + circuit breakers).
- **Bloom Filters:** Space-efficient $O(1)$ bit-array existence checks (zero false negatives, controlled false positives).

### 4. Data Storage, Replication, Sharding & Consistency
- **Database Selection:** Relational (PostgreSQL/MySQL), Document (MongoDB), Wide-Column/KV (Cassandra/DynamoDB/Redis), Columnar OLAP (ClickHouse), Full-Text Search (Elasticsearch).
- **Storage Engine Indexes:** B-Tree (balanced reads/range scans) vs. LSM-Tree (append-only high write throughput + SSTables + Bloom Filters).
- **Data Ownership:** Shared DB vs. Database-per-Service (polyglot persistence + application-level joins).
- **High Availability & Coordination:** Master-Slave (Leader-Follower + Read Replicas) vs. Decentralized Broadcast trade-offs (Point-to-Point $O(N)$ loss risk, Eager Reliable $O(N^2)$ storm) -> **Gossip Protocol** (Redis Cluster / Cassandra).
- **Partitioning & Sharding:** Consistent Hashing ring with **Virtual Nodes** (DynamoDB/Cassandra/Discord), Hash vs. Range vs. Directory sharding, and hot-key mitigation.
- **CQRS & Event Sourcing:** Append-only event streams, **Hydration** (state reconstruction), **Replay / Time-Machine Auditing**, and split Command/Query pipelines with eventual consistency.

### 5. Async Messaging & Distributed Reliability
- **Push vs. Pull Queues:** Push (`RabbitMQ`: broker-managed push, ack timeouts, deduplication) vs. Pull (`AWS SQS` / `BullMQ`: consumer pacing, **Long Polling**, **Exponential Backoff** on empty polls, and **Dead Letter Queues**).
- **Fan-Out Architecture:** `SNS + SQS + DLQ` so one event reliably triggers multiple independent workflows with acknowledgments and retries.
- **Strict Ordering at Scale:** Solving worker starvation and the parallel-consumer FIFO myth using **Apache Kafka + Consumer Groups** partitioned by entity key (`user_id`).
- **Fault Isolation & Multi-Service Consistency:** **Circuit Breaker** (`Closed` -> `Open` -> `Half-Open`), **Idempotency Keys** for safe retries, **Transactional Outbox + CDC** (eliminating dual-write bugs), **Saga Pattern** (Choreography vs. Orchestration), and TTL-bounded **Distributed Locks** with fencing tokens.

### 6. Compute, Scaling & Production Observability
- **Compute Models:** VMs (`EC2`: slow full-OS boot, steady baseline), Containers (`Docker + Kubernetes`: fast startup, parity, cluster brain for self-healing/scaling), Serverless (`AWS Lambda`: instant per-request scale, cold-start trade-off).
- **Observability:** RED/USE metrics, structured JSON logging, distributed tracing (OpenTelemetry), SLOs, backpressure/load shedding, and graceful degradation.

---

## 6-Phase System Design Workflow

1. **Scope Requirements & Traffic Profile** — Functional APIs, CAP/PACELC priority, read/write ratio, traffic pattern, real-time needs.
2. **Back-of-the-Envelope Estimations** — Explicit assumptions, avg/peak QPS, daily & 5-year storage, bandwidth, lean starting sizing.
3. **High-Level Architecture (HLD)** — ASCII diagram + end-to-end request flow (CDN -> Gateway/Rate Limiter -> LB -> Services -> Cache/Bloom Filter -> DB).
4. **Data, Sharding & Consistency** — Schema/DB choice, B-Tree/LSM indexing, replication (Master-Slave vs. Gossip), Consistent Hashing, CQRS/Outbox/Saga.
5. **Async Pipelines & Resilience** — Queue LLD (Push/Pull/Fan-Out/Kafka), DLQs, exponential backoff, Circuit Breakers, idempotency, media topology.
6. **Compute, Observability & Failure Audit** — Compute choice, RED/USE telemetry, SPOF audit, 10x spike survival plan, and deliberate trade-offs.

---

## Architecture Decision Matrix

| Concern | Simpler Default | Scale-Out / Distributed Option | Primary Trade-Off |
| :--- | :--- | :--- | :--- |
| Service Structure | Monolith | Microservices + API Gateway | Ops simplicity vs. independent scaling & fault isolation |
| Service Data | Shared Database | Database-per-Service | Native SQL joins vs. isolation & polyglot DB choice |
| DB Coordination | Master-Slave (Read Replicas) | Peer-to-Peer (Gossip Protocol) | Strong consistency vs. high availability & no master SPOF |
| Read/Write Split | Single DB + Read Replicas | CQRS + Event Sourcing | Immediate consistency vs. independent read/write scale & audit replay |
| Caching Strategy | Cache-Aside + Jittered TTL | Write-Through / Write-Behind | Simple resilience vs. lower miss latency & write complexity |
| Multi-Service Writes | Local ACID Transaction | Idempotency + Outbox + Saga | Atomic simplicity vs. eventual consistency & compensating actions |
| Rate Limiting | Token Bucket / Fixed Window | Sliding Window Counter / Log | Low memory (burst handling) vs. exact window enforcement |
| Async Queuing | Push (RabbitMQ) | Pull (SQS + DLQ) or Kafka | Simple worker vs. consumer control / per-key ordering |
| Real-Time & Media | Polling / WebRTC P2P | SSE / WebSockets / SFU / HLS | Stateless simplicity vs. low-latency scale & client stream control |
| Compute Scaling | Containers (K8s) / VMs | Serverless (Lambda) | Predictable warm latency vs. zero-ops burst scaling with cold starts |

---

## Latency Benchmarks Cheat Sheet

| Operation | Typical Latency | Design Rule |
| :--- | :--- | :--- |
| L1 / L2 Cache | ~0.5 ns / ~7 ns | CPU-local speed |
| Main Memory (RAM) | ~100 ns | Fast & volatile — ideal for hot caches (Redis) |
| Disk Seek | ~10 ms | Slow & durable — avoid unnecessary seeks via indexes & caches |
| Cross-Region Network RTT | 50–200+ ms | Co-locate app + DB in-region; push static/media to CDN |

---

## High-Impact Production Gotchas

- **Hidden DB SPOF:** Scaling stateless servers to 1,000 instances still collapses if one un-replicated database goes down.
- **FIFO Queue Myth:** Multiple parallel workers consuming a standard queue break ordering. Partition Kafka topics by entity key (`user_id`).
- **SQS Empty-Poll Cost Trap:** Pair pull queues with Long Polling + exponential backoff when idle to avoid paying for empty API calls.
- **Dual-Write & Retry Bugs:** Retries without `Idempotency-Key` double-charge users; writing DB + Kafka separately without a Transactional Outbox drops events on crash.
- **Auto-Scaling Lag During Live Events:** Reactive CPU averages lag on sudden 10x spikes, and reactive scale-down kills servers mid-event; pre-scale fixed capacity and protect secondary browse routes.
- **WebRTC Scaling Trap:** Mesh P2P explodes past ~4 peers and MCU burns server CPU while blocking per-user mute/pinning; use an **SFU** for multi-party rooms.