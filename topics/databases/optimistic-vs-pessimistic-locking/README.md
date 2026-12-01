# 💡 Optimistic vs Pessimistic Locking

> **TL;DR:** Optimistic locking checks versions at commit, while pessimistic locking blocks with SELECT FOR UPDATE to prevent conflicts.

---

## 👶 Explain Like I'm 5 (ELI5)

Imagine a library where kids want to borrow the same popular book. In the optimistic approach, each kid writes down the book’s current "stamp" on a sticky note, takes the book home, and when they return it, they compare the stamp; if someone else changed it, they have to put the book back and try again. In the pessimistic approach, the librarian puts a "Do Not Touch" sign on the book as soon as one kid picks it up, forcing everyone else to wait until the sign is removed.

The first method trusts that collisions are rare and resolves them after the fact, saving time when the book is rarely contested. The second method assumes the book will be hotly contested and prevents anyone else from even looking at it until the current borrower finishes, guaranteeing no surprise changes but potentially making others wait.

---

## 🔍 The Technical Deep-Dive

When a client issues a SELECT ... FOR UPDATE, the database engine translates the request into a lock request at the storage engine layer. The InnoDB (or equivalent) buffer pool pins the target rows, creates an exclusive lock record in the lock table, and registers the transaction ID. The lock is held until the transaction issues COMMIT or ROLLBACK, during which the OS may keep the affected pages in memory, preventing other transactions from acquiring conflicting locks. The lock manager serializes access, and any competing transaction attempting to read or write the same rows will block, generating a wait‑event that the scheduler can put to sleep, reducing CPU churn but increasing latency under high contention.

Optimistic locking, by contrast, stores a version column (often a BIGINT or timestamp) alongside each row. On UPDATE, the client sends a WHERE clause that includes the expected version value (e.g., UPDATE tbl SET col=?, version=version+1 WHERE id=? AND version=?). The storage engine scans the index, reads the current version, and performs an atomic compare‑and‑swap at the page level. If the version matches, the row is updated and the version incremented; otherwise, zero rows are affected, and the application must retry. No explicit lock objects are created, so the lock manager is bypassed, reducing lock table bloat and context switches. The trade‑off is that under high write contention the retry loop can cause CPU spikes and increased round‑trips, while under low contention it yields higher throughput because most transactions proceed without waiting.

### 📊 Comparison Matrix

| Feature | Optimistic Locking | Pessimistic Locking |
|---|---|---|
| Mechanism | Version check / compare‑and‑swap | Row‑level lock (SELECT FOR UPDATE) |
| Typical Overhead | Low (no lock until commit) | High (holds lock) |
| Collision handling | Retry on version mismatch | Blocking until lock released |
| Best for | Low contention, read‑heavy workloads | High contention, critical updates |

---

## 🗺️ Visual Architecture & Flow

```mermaid
graph LR
    A[Start Transaction] --> B{Lock Strategy?}
    B -->|Optimistic| C[Read row + version]
    C --> D[Perform work]
    D --> E[UPDATE ... WHERE version=old]
    E -->|Success| F[COMMIT]
    E -->|0 rows| G[Retry]
    G --> D
    B -->|Pessimistic| H[SELECT ... FOR UPDATE]
    H --> I[Row locked in lock table]
    I --> J[Perform work]
    J --> K[UPDATE row]
    K --> L[COMMIT & release lock]
```

---

## 🛠️ Real-World Production Scenarios

1. **High‑frequency trading order book** – Updates to price levels occur thousands of times per second with many concurrent actors. Pessimistic locking (SELECT FOR UPDATE) ensures that two traders never overwrite each other's price adjustments, preventing market‑making anomalies.
2. **User profile edits in a social app** – Most users edit their own profile infrequently, and collisions are rare. Optimistic locking with a version column lets the service scale to millions of concurrent reads while only retrying the few conflicting writes.
3. **Inventory reservation in an e‑commerce flash sale** – Stock levels drop rapidly and many users attempt to reserve the same SKU. A pessimistic lock on the inventory row guarantees that the quantity never goes negative, at the cost of higher lock contention during the sale window.

---

## ⚠️ Common Myths & Gotchas

* Myth 1: Optimistic locking is always faster. In reality, when write contention spikes, the cost of repeated retries can exceed the blocking cost of pessimistic locks.
* Myth 2: SELECT FOR UPDATE locks the entire table. It only locks the rows that satisfy the query predicate and only for the duration of the transaction, though index scans can cause more rows to be locked than expected.
* Trivia: The term "optimistic" comes from early database research in the 1980s that treated conflicts as rare exceptions rather than the norm, a philosophy that influenced modern MVCC implementations.

---

## 🔗 Authoritative References & RFCs

- https://dev.mysql.com/doc/refman/8.0/en/innodb-locking-reads.html
- https://www.postgresql.org/docs/current/transaction-iso.html#XACT-READ-COMMITTED
- https://martinfowler.com/articles/patterns-of-distributed-systems/optimistic-concurrency-control.html
