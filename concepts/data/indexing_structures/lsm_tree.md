# LSM tree

An LSM tree (Log Structured Merge tree) is a **write optimized storage structure** built to turn random disk writes into fast, **sequential append only writes**. Instead of modifying pages in place like a B+ tree, it buffers writes in memory, flushes them as immutable sorted files (**SSTables**) to disk, and merges those files in the background via **compaction**.

## Core invariants

* **Append only writes:** Incoming writes (inserts, updates, and deletes) are never overwritten in place on disk; updates append a newer version and deletes append a **tombstone** marker.
* **Sorted tiers:** Both the in memory **MemTable** and on disk **SSTables** (Sorted String Tables) keep keys sorted ascending, enabling binary search and fast sequential merge sorts.
* **Immutability on disk:** Once flushed from memory, an SSTable is never modified again; changes happen only by creating new SSTables during compaction and deleting obsolete ones.
* **Newest version wins:** Reads check layers from newest to oldest (MemTable → immutable MemTables → newer disk levels → older disk levels), returning the first matching key or stopping on a tombstone.

## Key components

* **WAL (Write Ahead Log):** Append only on disk log that records every write before updating the MemTable so recent un flushed data survives a crash.
* **MemTable:** Active in memory sorted structure (typically a Skip List or Red Black tree) absorbing live writes.
* **Immutable MemTable:** Frozen MemTable waiting to be flushed to disk while a new active MemTable takes incoming writes.
* **SSTable (Sorted String Table):** Immutable on disk file storing sorted key value pairs, usually paired with a sparse index and block checksums.
* **Bloom filter:** Compact probabilistic bit array stored per SSTable to quickly rule out files that definitely do **not** contain a key, avoiding unnecessary disk reads.
* **Compaction engine:** Background process that merge sorts overlapping SSTables, drops overwritten values, and clears expired tombstones to control read and space amplification.

## How write (insert, update, delete) works

1. Append the mutation to the **WAL** sequentially on disk for durability.
2. Insert the key and value (or **tombstone** for deletes) into the active **MemTable** in memory.
3. Once the MemTable reaches its size threshold, freeze it as an **immutable MemTable** and spin up a fresh active MemTable.
4. Flush the immutable MemTable sequentially to disk as a new **Level 0 (L0) SSTable** and discard its corresponding WAL segment.

## How read (search) works

1. Check the active **MemTable** → return immediately on hit (or return "not found" if it is a tombstone).
2. Check any **immutable MemTables** currently queued for flushing.
3. Check on disk **SSTables** from newest to oldest (`L0` first, then `L1`, `L2`, ...):
   * Test the SSTable's **Bloom filter** first → skip the file if it says the key is absent.
   * Use the SSTable's sparse index to jump to the target block and binary search for the key.
   * Return the first (newest) match found, or "not found" if a tombstone is encountered.

## Compaction strategies

* **Size tiered compaction (STCS):** Groups SSTables of similar size and merges them into a larger SSTable (common in write heavy systems like Cassandra). Great write throughput, but higher temporary disk space overhead and worse read amplification.
* **Leveled compaction (LCS):** Organizes disk into levels (`L0`, `L1`, `L2`, ...) where each level is roughly 10x larger than the last, and SSTables within `L1+` have **non overlapping key ranges** (common in RocksDB and LevelDB). Better read performance and predictable space usage, at the cost of higher write amplification.

## Update flow: end to end example

* **Setup:** MemTable max capacity `3` keys.
* **Writes:** `put(20, A)`, `put(10, B)`, `put(30, C)` → WAL records all 3 → MemTable holds `[10:B, 20:A, 30:C]` → full → flush to **L0 SSTable 1**.
* **Update and delete:** `put(20, A2)`, `delete(10)`, `put(40, D)` → active MemTable holds `[10:TOMBSTONE, 20:A2, 40:D]` → full → flush to **L0 SSTable 2**.
* **Read `20`:** Checks L0 SSTable 2 first → finds `20:A2` immediately (ignores older `20:A` in SSTable 1).
* **Read `10`:** Checks L0 SSTable 2 first → hits `10:TOMBSTONE` → stops and returns "not found".
* **Compaction:** Merge sorts SSTable 1 and SSTable 2 → outputs a clean, non overlapping **L1 SSTable** `[20:A2, 30:C, 40:D]` (dropping `20:A` and eventually clearing `10:TOMBSTONE` at the deepest level).

## Complexity and disk behavior

* **Writes:** `O(log N)` in memory MemTable + sequential WAL append (no random disk seeks on the write path).
* **Reads:** Worst case `O(L * log N)` across uncompacted levels, heavily accelerated in practice by **Bloom filters** and block caches.
* **Pros:** Extremely high write throughput, strong disk compression (sorted immutable blocks compress well), and efficient sequential disk I/O.
* **Cons:** **Read amplification** (may check multiple SSTables), **space amplification** (stale versions and tombstones linger until compaction), **write amplification** (data is rewritten across levels during compaction), and potential p99 latency spikes during heavy background compaction.

## Watch outs

* **RUM conjecture tradeoff:** LSM trees optimize for write throughput at the expense of read overhead and compaction CPU/IO.
* **Tombstone storms:** Heavy delete workloads leave tombstones that slow down range scans until compaction purges them at the bottommost level.
* **Real world usage:** Powers modern write intensive engines and KV stores such as RocksDB, LevelDB, Apache Cassandra, ScyllaDB, and Pebble.

<div align="center">
  <img src="diagrams/lsm_tree.svg" width="1200" />
</div>