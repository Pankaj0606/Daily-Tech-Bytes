# 💡 Monolith vs Microservices vs Modular Monolith

> **TL;DR:** Monolith bundles everything, microservices split into networked services, while a modular monolith keeps logical separation inside a single deployable unit.

---

## 👶 Explain Like I'm 5 (ELI5)

Imagine a restaurant kitchen. In a monolith, all chefs share one huge counter, passing dishes hand‑to‑hand; everything happens in the same room, so the food moves fast but the space gets crowded. In a microservices kitchen, each chef works in a separate room with its own stove and tools; they send dishes through a hallway (the network) which adds a few steps, but each room can be expanded or renovated without disturbing the others. A modular monolith is like a single kitchen divided by movable partitions: chefs have their own stations and can focus on their recipes, yet they still share the same floor and can hand dishes directly without walking down a hallway, giving a balance of speed and independence.

---

## 🔍 The Technical Deep-Dive

At the OS level a monolith is a single process with one address space; all modules share the same heap, thread pool, and file descriptors, so system calls (e.g., read/write, socket I/O) incur no inter‑process context switch. Microservices are multiple processes, often containerized, each with its own PID, namespace, and cgroup. Calls between services travel the TCP/IP stack (or HTTP/2, gRPC) incurring kernel‑mode transitions, packet framing, serialization (JSON, Protobuf), and possible retries. A modular monolith uses a single process but enforces boundaries via language‑level modules, dependency injection containers, and bounded‑context APIs. The code is compiled into separate binaries or dynamically loaded libraries, allowing the linker to enforce versioning while still avoiding network latency. Independent scaling in microservices is achieved by replicating containers behind a load balancer; the OS schedules each replica on separate cores or nodes, and autoscaling policies react to metrics like CPU or request latency. In a modular monolith, scaling is coarse‑grained: you duplicate the whole service, but you can still isolate resource‑heavy modules by running them in separate thread pools or using async queues, reducing contention without spawning new network hops. Deployment blast radius is limited in microservices because a faulty container can be killed without affecting others; the OS can use cgroups to enforce memory/CPU caps per service. In a modular monolith, a bug in one module can crash the whole process, so defensive coding (circuit breakers, isolation via actors or isolates) is essential. Organizationally, microservices map to small, cross‑functional teams that own a service end‑to‑end, while a modular monolith aligns with teams that own a bounded context but share the same repo and CI pipeline, reducing coordination overhead but requiring strict code‑ownership conventions.

### 📊 Comparison Matrix

| Feature | Monolith | Modular Monolith | Microservices |
|---|---|---|---|
| Deployment Unit | Single binary / container | Single binary with internal modules | Multiple containers / VMs |
| Network Latency | None (in‑process) | None (in‑process) | Inter‑service (TCP/HTTP) |
| Independent Scaling | Coarse (whole app) | Coarse (whole app) | Fine‑grained per service |
| Blast Radius | Whole app if one part fails | Whole app if process crashes | Limited to failing service |
| Organizational Fit | Small teams, simple domains | Medium teams, clear bounded contexts | Large orgs, autonomous squads |
| Operational Overhead | Low | Low‑moderate (module governance) | High (service discovery, monitoring) |
| Complexity | Low | Moderate (module boundaries) | High (distributed system) |
| Deployment Frequency | Fast (single pipeline) | Fast (single pipeline) | Variable (per service) |
| Data Consistency | Easy (shared DB) | Easy to moderate (shared DB with module contracts) | Hard (distributed transactions) |

---

## 🗺️ Visual Architecture & Flow

```mermaid
graph TD
    A[Client] -->|HTTP/API| B[Monolith]
    A -->|HTTP/API| C[Modular Monolith]
    A -->|HTTP/API| D[Microservice A]
    A -->|HTTP/API| E[Microservice B]
    D --> F[DB A]
    E --> G[DB B]
    B --> H[Shared DB]
    C --> H[Shared DB]
```

---

## 🛠️ Real-World Production Scenarios

1. **High‑throughput e‑commerce checkout** – The payment flow must respond in milliseconds and cannot tolerate network hops; a monolith or modular monolith keeps the transaction in‑process, while microservices would add latency and complexity. 2. **Global SaaS platform with tenant‑specific features** – Different teams own distinct product modules that evolve at different speeds; a modular monolith lets each team work in its bounded context without the operational burden of separate services, yet still enables independent versioning via feature flags. 3. **IoT data ingestion pipeline handling millions of events per second** – Scaling read/write paths independently is crucial; splitting ingestion, validation, and analytics into microservices allows each stage to be autoscaled, isolated failures, and deployed with different technology stacks (e.g., Rust for ingestion, Python for analytics).

---

## ⚠️ Common Myths & Gotchas

*Microservices are always faster* – In reality the added network round‑trips and serialization often make simple calls slower than in‑process calls. *Modular monoliths are just “pretend” microservices* – They deliberately avoid network boundaries while still enforcing strict module contracts, offering a different trade‑off rather than a half‑baked microservice. *Scaling means adding more servers* – Independent scaling can also be achieved by allocating more CPU/memory to specific threads or containers within a monolith, not only by horizontal replication of services.

---

## 🔗 Authoritative References & RFCs

- https://martinfowler.com/articles/microservices.html
- https://microservices.io/patterns/monolith.html
- https://www.infoq.com/articles/modular-monolith-architecture/
- RFC 7230: Hypertext Transfer Protocol (HTTP/1.1)
