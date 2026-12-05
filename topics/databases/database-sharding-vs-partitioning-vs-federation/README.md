# 💡 Database Sharding vs Partitioning vs Federation

> **TL;DR:** Sharding spreads data across many nodes, partitioning slices a single node’s data, while federation stitches independent databases together for a unified view.

---

## 👶 Explain Like I'm 5 (ELI5)

Imagine a giant library. In sharding, the library decides to open several tiny branches across the city, each holding a different set of books based on the first letter of the title. If you need a book, you go to the branch that has that letter. Partitioning is like taking one huge bookshelf and labeling sections (A‑M, N‑Z) so the librarian knows exactly where to look on the same shelf. Federation is like having several completely separate libraries—one for fiction, one for science, one for history—each with its own catalog, but a magical desk that lets you search all catalogs at once and brings the results together.

When a new book arrives, sharding may open a brand‑new branch or move books between branches to keep things balanced. Partitioning just adds the book to the right section of the existing shelf. Federation doesn’t move books at all; it just asks each library for its copy. The key idea is where the data lives and how you find it, not the content of the books themselves.

---

## 🔍 The Technical Deep-Dive

At the OS level, sharding typically involves multiple processes or containers each running a full database instance bound to its own storage volume. The client driver or a proxy layer (e.g., Vitess, Citus) intercepts queries, extracts the shard key, hashes or ranges it, and routes the request over TCP/IP to the appropriate node. The routing decision is often cached in a hash ring or range map stored in memory; updates to the map trigger a rebalancing phase where data chunks are streamed using the database's bulk copy protocol (e.g., PostgreSQL COPY, MySQL binlog replication) while the node remains online. Consistency across shards is maintained via two‑phase commit or distributed transaction coordinators that lock rows on each shard, apply writes, and commit or abort atomically.

Partitioning is implemented inside a single DB engine. The table definition includes a partition key column; the storage engine creates separate physical files or sub‑tables for each partition. The query planner evaluates the partition pruning rules during the planning phase, eliminating irrelevant partitions before any I/O. Range partitions map to contiguous key intervals, while hash partitions distribute rows by applying a modulo operation to the key. Rebalancing a partitioned table usually means adding or dropping a partition and moving data with an ALTER TABLE ... ATTACH PARTITION command, which internally rewrites the affected rows.

Federation does not split a single logical table; instead, each autonomous database owns a complete schema. A federation layer (e.g., PostgreSQL FDW, SQL Server Linked Servers, or a GraphQL gateway) rewrites incoming SQL into sub‑queries, dispatches them over the network using the native protocol, and then performs a join or aggregation in the gateway process. Cross‑shard joins become cross‑database joins, requiring the federation layer to pull result sets into memory, sort, and merge them. Network latency, result‑set size, and differing transaction isolation levels become the primary performance factors. The federation layer may cache metadata about remote schemas, but data movement is explicit and on‑demand, not continuous.

Across all three approaches, the choice of partition key (shard key, partition key) directly influences data locality, hotspot risk, and the complexity of cross‑entity queries. Hash keys give uniform distribution but obscure range scans; range keys enable efficient scans but can concentrate hot spots. Rebalancing strategies differ: sharding needs live data migration, partitioning can often be done with metadata changes, and federation rarely moves data, only query logic.

### 📊 Comparison Matrix

| Feature | Sharding | Partitioning | Federation |
|---|---|---|---|
| Data locality | Across multiple nodes | Within one node (multiple files) | Across independent databases |
| Routing logic | External router/proxy | Built‑in planner | Query rewrite layer |
| Cross‑entity queries | Requires cross‑shard joins (often costly) | Same‑node joins, fast | Cross‑DB joins, high latency |
| Scaling model | Horizontal (add nodes) | Horizontal (add partitions) but limited by single node resources | Horizontal (add databases) but coordination overhead |
| Rebalancing | Data migration, streaming, possible downtime | Metadata change, optional data move | Usually none, just query routing |
| Best for | Massive write/read workloads, geo‑distributed data | Large tables with clear range/hash keys, single‑node performance | Polyglot persistence, legacy systems, reporting across silos |
| Overhead | Network hop, proxy layer, consistency protocol | Slightly higher storage metadata, planner cost | Query federation layer, result merging |

---

## 🗺️ Visual Architecture & Flow

```mermaid
graph TD
    Client -->|SQL Query| Router[Sharding/Partitioning Router]
    Router -->|Key extraction| ShardA[Shard A]
    Router -->|Key extraction| ShardB[Shard B]
    Router -->|Key extraction| ShardC[Shard C]
    subgraph PartitionedNode
        Partition1[Partition 1]
        Partition2[Partition 2]
        Partition3[Partition 3]
    end
    ShardA -->|Range/Hash| Partition1
    ShardB -->|Range/Hash| Partition2
    ShardC -->|Range/Hash| Partition3
    Client -->|Federated Query| FDW[Federation Layer]
    FDW --> DB1[Database 1]
    FDW --> DB2[Database 2]
    FDW --> DB3[Database 3]
    FDW -->|Merge results| Client
```

---

## 🛠️ Real-World Production Scenarios

1. **High‑traffic SaaS multi‑tenant app** – A fintech platform stores transaction logs for millions of users. It shards by tenant ID across three geographic regions to keep latency low and comply with data‑residency laws. Rebalancing is automated when a region exceeds 70% storage.
2. **Time‑series IoT sensor data** – An industrial monitoring system collects temperature readings every second. The table is partitioned by month (range) and then by device hash within each month. Queries for recent data hit only the latest partitions, while older partitions are moved to cheaper cold storage.
3. **Enterprise reporting across legacy systems** – A retail chain runs separate Oracle, PostgreSQL, and MySQL databases for inventory, sales, and CRM. A federation layer using PostgreSQL FDW provides a unified analytics view, allowing analysts to join sales orders with inventory levels without migrating data.

---

## ⚠️ Common Myths & Gotchas

*Myth 1*: Sharding and partitioning are interchangeable – In reality, sharding distributes data across independent nodes, while partitioning slices data inside a single node’s storage engine.
*Myth 2*: Federation automatically optimizes cross‑database joins – The federation layer merely forwards sub‑queries; join performance depends on network latency and result‑set size, not on any hidden optimizer.
*Myth 3*: Hash sharding eliminates all hotspots – Even hash keys can produce uneven distribution if the key space is poorly chosen or if write patterns are skewed.

---

## 🔗 Authoritative References & RFCs

- https://www.citusdata.com/blog/2020/03/24/sharding-vs-partitioning/
- https://www.postgresql.org/docs/current/ddl-partitioning.html
- https://www.vitess.io/docs/user-guides/sharding
- https://docs.microsoft.com/en-us/sql/relational-databases/linked-servers/linked-servers-database-federation
