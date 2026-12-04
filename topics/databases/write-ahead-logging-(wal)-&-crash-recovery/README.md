# 💡 Write-Ahead Logging (WAL) & Crash Recovery

> **TL;DR:** WAL writes every change to an append‑only log before the data pages, enabling fast crash recovery via replay and checkpoints.

---

## 👶 Explain Like I'm 5 (ELI5)

Imagine you are writing a story in a notebook. Every time you add a new sentence, you first copy it onto a sticky note and stick it on the top of the notebook before you actually ink it onto the page. If the notebook falls and the ink gets smudged, you can still read the sticky notes to reconstruct the story exactly as it was.

Now picture a busy kitchen where chefs write each order on a whiteboard before cooking. If the power goes out, the whiteboard still shows every order that was taken, so the kitchen can resume without missing a dish. The whiteboard is the append‑only log, and the cooked meals are the data pages. The kitchen periodically copies the whiteboard notes onto a permanent recipe book (checkpoint) so the board doesn’t grow forever. This simple routine guarantees that no order is lost, even if chaos strikes.

---

## 🔍 The Technical Deep-Dive

At the operating‑system level, a DB engine allocates a dedicated file for the Write‑Ahead Log (WAL). When a transaction modifies a page, the engine generates a Log Record containing the page identifier, before‑image (optional), after‑image, and a monotonically increasing Log Sequence Number (LSN). The record is appended to the in‑memory WAL buffer and, crucially, the buffer is flushed to durable storage (fsync or O_DSYNC) **before** the modified page is written to the data file. This ordering is enforced by the OS page cache and the storage device’s write‑ordering guarantees (e.g., barrier commands on SSDs).

The ARIES recovery algorithm orchestrates three phases after a crash: **Analysis** scans the WAL from the last checkpoint LSN, rebuilding the transaction table and dirty‑page table; **Redo** re‑applies every log record whose LSN is greater than the page’s LSN on disk, ensuring the database reflects all committed work; **Undo** rolls back any incomplete transactions by applying compensation log records in reverse LSN order. Checkpointing periodically writes the transaction table, dirty‑page table, and a pointer to the latest LSN into a checkpoint record, truncating the WAL up to that point to bound log size. Durability is guaranteed because a committed transaction’s log record is on stable media before the commit returns to the client, and recovery can replay those records to reconstruct the exact pre‑crash state.

### 📊 Comparison Matrix

| Feature               | Performance Impact                     | Storage Overhead                | Best For                                 |
|-----------------------|----------------------------------------|---------------------------------|------------------------------------------|
| Pure Append‑Only WAL | Minimal latency on commit (fsync only) | Log grows until checkpoint      | High‑throughput OLTP with strict ACID   |
| Checkpointing        | Periodic I/O spikes (flush dirty pages) | Additional checkpoint records   | Balancing recovery time vs. disk usage   |
| ARIES Recovery       | Linear replay cost proportional to log | No extra storage beyond WAL    | Systems needing precise undo/redo semantics |
| No WAL (Direct Write) | Faster single writes but risky crashes | No log file                     | Read‑only or batch‑load workloads where durability can be deferred |

---

## 🗺️ Visual Architecture & Flow

```mermaid
graph LR
    A[Transaction Begins] --> B[Generate Log Record]
    B --> C[Append to WAL Buffer]
    C --> D[Flush WAL (fsync)]
    D --> E[Write Data Page]
    E --> F[Commit Returns]
    D --> G[Checkpoint Trigger?]
    G --> H[Write Dirty Pages to Data Files]
    H --> I[Write Checkpoint Record]
    I --> J[Truncate WAL]
```

---

## 🛠️ Real-World Production Scenarios

1. **High‑throughput OLTP (e.g., payment processing)** – The system must guarantee that every debit/credit is persisted before acknowledging the client. WAL with frequent checkpoints keeps commit latency low while ensuring crash recovery can replay only the recent log segment.
2. **Embedded IoT device with flash storage** – Power loss is common. An append‑only WAL stored on wear‑leveled flash, combined with lightweight checkpointing, provides durability without the overhead of full journaling filesystems.
3. **Analytical warehouse loading massive batches** – During bulk load, the engine can disable WAL or use bulk‑load‑optimized logging (group commit) and perform a single checkpoint after the load, trading off immediate durability for throughput.

---

## ⚠️ Common Myths & Gotchas

1. *"WAL eliminates the need for fsync"* – The log must still be flushed to stable storage; otherwise a crash can lose committed data.
2. *"A checkpoint is a backup"* – Checkpoints only mark a safe point for log truncation and recovery; they do not replace full backups.
3. *"ARIES is only for relational databases"* – The principles of analysis/redo/undo are used in many NoSQL and key‑value stores that implement transactional guarantees.

---

## 🔗 Authoritative References & RFCs

- https://www.cs.cmu.edu/~arvind/15-440-F11/reading/aries.pdf (Original ARIES paper)
- https://www.postgresql.org/docs/current/wal-intro.html (PostgreSQL WAL documentation)
- https://www.sqlite.org/wal.html (SQLite Write‑Ahead Logging)
- https://www.oracle.com/technical-resources/articles/database/redo-logs.html (Oracle redo log overview)
