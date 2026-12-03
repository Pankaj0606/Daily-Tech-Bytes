# 💡 Transaction Isolation Levels & Anomalies

> **TL;DR:** Isolation levels trade off consistency guarantees against concurrency and latency.

---

## 👶 Explain Like I'm 5 (ELI5)

Imagine a busy kitchen where chefs are preparing dishes together. If every chef checks the pantry before grabbing ingredients and never lets anyone else change the pantry until they’re done, the meals are always perfect but the kitchen moves slowly (the highest isolation). If chefs just grab whatever they see, even if another chef just put something new in, the meals might end up with missing or extra ingredients, but the kitchen is super fast. Different "rules" about when chefs can look at or change the pantry correspond to the various isolation levels, each balancing speed and safety.

Now picture a game of building blocks. With the strictest rule, you can only add or remove blocks when no one else is touching the tower – you never get a wobble. With looser rules, you might add a block while someone else removes one elsewhere, leading to a tower that looks different each time you check. The game’s rules map directly to dirty reads, non‑repeatable reads, phantom reads, and write skew, showing how the same data can appear inconsistent depending on the chosen rule set.

---

## 🔍 The Technical Deep-Dive

At the OS level, each transaction is a sequence of read/write system calls that the DBMS buffers in memory pages. The storage engine tags each page with a transaction‑id (XID) and a commit‑timestamp. Isolation is enforced by the lock manager (pessimistic) or by version chains (optimistic/MVCC). 

* READ UNCOMMITTED (dirty reads) – The lock manager does not acquire shared locks for reads; a SELECT can see uncommitted changes in the buffer pool. No write‑write conflict detection is performed, so the transaction may read a row that later rolls back, causing a dirty read.
* READ COMMITTED – A shared lock is taken on each row or page at read time and released immediately after the row is read. The engine checks the XID of the version; if it is uncommitted, it waits or skips depending on configuration. This eliminates dirty reads but allows non‑repeatable reads because the lock is not held for the whole transaction.
* REPEATABLE READ – Shared locks are held until transaction end, or MVCC keeps a snapshot of the committed state at the first read. The engine stores a snapshot timestamp; any row version with a later commit timestamp is invisible, preventing non‑repeatable reads. However, new rows that satisfy a query predicate can appear (phantoms) because the snapshot does not include range locks.
* SERIALIZABLE – Implements true serializability via predicate locking (range locks) or by using Serializable Snapshot Isolation (SSI). SSI tracks read‑write dependencies between concurrent transactions; if a dangerous structure (rw‑rw‑rw) is detected, one transaction is aborted to preserve a serial order. This eliminates phantoms and write‑skew.
* SNAPSHOT (PostgreSQL’s "REPEATABLE READ" is actually snapshot isolation) – The transaction receives a consistent snapshot timestamp at start. All reads see the state as of that timestamp, using MVCC version chains. Write skew can still occur because two concurrent transactions can read overlapping rows, make disjoint updates, and both commit without detecting the logical conflict.

The byte‑level flow: client sends a BEGIN, DBMS allocates a transaction slot, assigns XID, records start LSN. SELECT parses, optimizer builds a plan, executor fetches pages, checks visibility bits in tuple headers (xmin/xmax). UPDATE creates a new version with new XID, marks old version as dead but retains for other snapshots. Commit writes a commit record to WAL, flushes to disk, updates transaction table, releases locks or updates MVCC visibility maps. The isolation level determines which lock/visibility checks are performed at each step, and whether the engine may abort on conflict detection (SSI).

### 📊 Comparison Matrix

| Feature | READ UNCOMMITTED | READ COMMITTED | REPEATABLE READ | SERIALIZABLE |
|---|---|---|---|---|
| Guarantees | Allows dirty reads | No dirty reads | No dirty or non‑repeatable reads | No dirty, non‑repeatable, phantom, or write‑skew |
| Typical Overhead | Minimal (no read locks) | Low (short‑lived read locks) | Moderate (long‑lived read locks or MVCC snapshots) | High (predicate locks or SSI aborts) |
| Performance Impact | Highest throughput | Slight latency increase | More CPU for version management | Potential aborts, highest latency |
| Best For | Analytics, logging where consistency is irrelevant | OLTP where occasional non‑repeatable reads are acceptable | Financial calculations, reporting where repeatable reads matter | Critical accounting, inventory, regulatory compliance |
| Common Engines | MySQL (InnoDB) with READ UNCOMMITTED | PostgreSQL default READ COMMITTED | PostgreSQL REPEATABLE READ (snapshot) | PostgreSQL SERIALIZABLE, Oracle SERIALIZABLE |

---

## 🗺️ Visual Architecture & Flow

```mermaid
graph LR
    A[Client BEGIN] --> B{Isolation Level}
    B -->|READ UNCOMMITTED| C[No shared locks]
    B -->|READ COMMITTED| D[Acquire & release shared lock per row]
    B -->|REPEATABLE READ| E[Hold shared locks OR MVCC snapshot]
    B -->|SERIALIZABLE| F[Predicate locks + SSI]
    C --> G[Dirty read possible]
    D --> H[Non‑repeatable reads possible]
    E --> I[Phantom reads possible]
    F --> J[Write‑skew detection & abort]
    G --> K[Commit]
    H --> K
    I --> K
    J --> K[Commit or Abort]
```

---

## 🛠️ Real-World Production Scenarios

1. **E‑commerce inventory checkout** – Use SERIALIZABLE (or SERIALIZABLE SNAPSHOT) to prevent two customers from buying the last item simultaneously. The system must abort one transaction if a write‑skew is detected, guaranteeing inventory never goes negative.
2. **Financial reporting batch** – REPEATABLE READ (snapshot) is ideal; the report reads a consistent view of accounts while other transactions continue updating balances. Phantoms are acceptable because the report runs on a frozen snapshot.
3. **User activity logging** – READ UNCOMMITTED can be used for a high‑volume logging table where occasional dirty reads are harmless, maximizing ingestion throughput without locking contention.

---

## ⚠️ Common Myths & Gotchas

* Myth 1: "READ COMMITTED eliminates all anomalies." – It only prevents dirty reads; non‑repeatable and phantom reads can still occur.
* Myth 2: "Serializable is always the safest and should be the default." – While it provides the strongest guarantees, the performance cost and abort rate can be prohibitive for high‑throughput workloads; choosing the right level is a trade‑off.
* Trivia: The term "write skew" was first described in a 1981 paper on multiversion concurrency control, predating modern MVCC implementations by decades.

---

## 🔗 Authoritative References & RFCs

- https://www.postgresql.org/docs/current/transaction-iso.html
- https://dev.mysql.com/doc/refman/8.0/en/innodb-transaction-isolation-levels.html
- https://www.cs.cornell.edu/home/kleinber/serializable.pdf
