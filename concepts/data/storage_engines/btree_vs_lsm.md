# B-tree vs LSM storage

<!--
Covers:
- Page-oriented (B-tree) storage vs log-structured (LSM tree) storage
- LSM internals: memtable, SSTable, WAL, compaction (size-tiered, leveled), tombstones
- Write amplification, read amplification, space amplification
- InnoDB vs RocksDB vs LevelDB (awareness)
-->

Storage engines decide how rows and indexes live on disk, how fast writes land, and how many disk pages a query must touch. Two dominant designs power almost every modern database: **page-oriented B-trees** and **log-structured merge (LSM) trees**.

---

## Page-oriented (B-tree) storage vs log-structured (LSM tree) storage

Both designs keep keys sorted for fast lookups and range scans, yet they store pages, handle updates, and use disk I/O in opposite ways.

### Page-oriented (B-tree) storage

* **Core layout:** Data and indexes are divided into fixed-size pages (often 4 KB to 16 KB) organized as a balanced tree, usually a B+ tree where internal nodes guide the search and leaf nodes hold keys with row pointers or full rows.
* **Read path:** A lookup walks down from the root to a single leaf page in just a few hops, and range scans follow sibling links across neighboring leaf pages.
* **Write path:** Inserts and updates find the target page in memory, update it in place (or write a copy), and flush the modified page back to disk later.
* **Page splits and slack space:** When a page becomes full, the database splits it into two half-full pages and updates the parent links, leaving some empty space inside nodes for future inserts.
* **Strengths:** Predictable point reads and range scans, simple memory caching with fixed-size buffer pools, and straightforward enforcement of unique keys in one place.
* **Trade-offs:** Random writes cause extra page reads, split overhead, fragmentation, and full-page flushes even when only a small row changes.


### Log-structured (LSM tree) storage

* **Core layout:** Updates first append sequentially to a log and sit inside a sorted in-memory buffer, then flush to disk as immutable sorted files grouped into tiers or levels.
* **Read path:** A lookup checks the memory buffers first, then inspects disk files from newest to oldest using indexes and Bloom filters to skip files that do not contain the key.
* **Write path:** Inserts, updates, and deletes append sequentially with minimal disk seeking, grouping many small changes into large batched flushes instead of editing scattered pages.
* **Compaction and immutability:** Because existing files never change in place, background compaction merges overlapping files, removes overwritten versions, and clears out deleted markers.
* **Strengths:** Very high sustained write throughput, efficient sequential I/O on SSDs and HDDs, and strong compression across tightly packed immutable files.
* **Trade-offs:** Reads may need to check more than one file or level, range scans must merge data across active segments, and background compaction uses extra CPU and disk bandwidth.


### Side-by-side summary

| Dimension | Page-oriented (B-tree) | Log-structured (LSM tree) |
| --- | --- | --- |
| **Storage unit** | Mutable fixed-size pages | Immutable sorted files and logs |
| **Write behavior** | In-place or copy-on-write page updates | Sequential appends and batched flushes |
| **Read behavior** | Single tree walk to one leaf page | Memory buffers plus ordered file checks |
| **Range scans** | Linked leaf page chains | Merged scan across active levels |
| **Fragmentation** | Empty slack space inside pages and splits | Old versions waiting for compaction |
| **Best fit** | Read-heavy and balanced OLTP workloads | Write-heavy ingest and time-series data |

<div align="center">
  <img src="diagrams/btree_vs_lsm.svg" width="1200" />
</div>

<br>

---

## LSM internals

An LSM (Log-Structured Merge) storage engine splits writes from in-place disk updates and moves data through a pipeline: log first for durability, sorted memory for fast ingestion, immutable disk files for sequential reads, and background compaction to keep space and lookups under control.

### WAL (write-ahead log)

* **What it is:** An append-only file on disk that records every insert, update, and delete before the database acknowledges the write.
* **Why memory alone is not enough:** A MemTable lives in RAM, so a crash or power loss would wipe out recent uncommitted or unflushed changes.
* **How it behaves on disk:** Appends go sequentially at the tail of the log, avoiding random seeks during ingestion.
* **Recovery and rotation:** On restart, the engine replays the WAL to rebuild the MemTable. Once a MemTable finishes flushing to disk, its old WAL segment can be truncated or archived.


### MemTable

* **What it is:** An in-memory, sorted data structure (commonly a skip list or balanced tree) that absorbs incoming writes in RAM.
* **Why sorting matters:** Keeping keys ordered in memory makes range scans fast and allows the engine to flush an already sorted file straight to disk.
* **Mutable vs. immutable rotation:** When the active MemTable hits a size threshold, it freezes into an immutable MemTable and a fresh one takes new writes. A background thread then flushes the frozen copy without stalling client traffic.

### SSTable (sorted string table)

* **What it is:** An immutable disk file storing key-value pairs sorted by key, usually organized into data blocks with metadata to speed up lookups.
* **Supporting structures:**
  * **Block / sparse indexes:** Record key boundaries so reads can jump near the right block instead of scanning the whole file.
  * **Bloom filters:** Compact probabilistic bitsets that answer "definitely not in this file" in memory, skipping unnecessary disk reads.


* **Why immutability helps:** Files never get edited in place, eliminating row-level page locks during flushes and making snapshots and backups simpler.

### Tombstones

* **What it is:** A special deletion marker written for a key (with a timestamp or sequence number) instead of erasing older files immediately.
* **Why deletion cannot be immediate:** Older SSTables on lower levels may still hold previous values for that key. Removing the entry too early would let an old version reappear.
* **Lifecycle:** Reads stop when they hit a tombstone and treat the key as missing. During compaction, once no older copies of that key remain below the tombstone, the engine can drop both the marker and the shadowed versions.

### Compaction strategies

Repeated flushes of immutable SSTables pile up duplicate keys, old versions, and tombstones, so background compaction merges overlapping files, discards superseded entries, and keeps disk usage and lookup latency bounded.

* **Size-tiered compaction (STC):**
  * **How it works:** Groups SSTables of roughly similar size into tiers and merges them into one larger SSTable once enough accumulate.
  * **Pros:** Lower write amplification during heavy bursts because data is rewritten fewer times; well suited to append-mostly or high-ingest workloads.
  * **Cons:** Higher space amplification (temporary duplicate files during merges and headroom needed for big output runs) and looser point-read bounds due to overlapping ranges within a tier.


* **Leveled compaction (LCS):**
  * **How it works:** Organizes SSTables into numbered tiers (`L0`, `L1`, `L2`, and beyond) with exponentially growing size limits: `L0` receives direct MemTable flushes whose key ranges can overlap, while `L1` and deeper tiers split keys into non-overlapping SSTables.
  * **Pros:** Tighter space amplification and more predictable point reads because each tier from `L1` downward keeps key ranges disjoint, so at most one SSTable per tier can contain a given key.
  * **Cons:** Higher write amplification and background I/O pressure because merging an SSTable from one level into the next level often rewrites several overlapping SSTables.


* **Time-window / FIFO compaction (brief note):** Drops or isolates expired SSTables by TTL or time slices, avoiding merge rewrites for logs and time-series data.

### Quick recap of how they fit together

| Component | Where it lives | Mutability | Primary job |
| --- | --- | --- | --- |
| **WAL** | Disk | Append-only | Crash recovery and durability |
| **MemTable** | RAM | Mutable, then frozen | Fast sorted write buffer |
| **SSTable** | Disk | Immutable | Sorted storage with indexes and filters |
| **Tombstone** | RAM / Disk | Immutable marker | Masks deleted keys until merge cleanup |
| **Compaction** | Background | Rewrites files | Drops stale versions and bounds levels |

<div align="center">
  <img src="diagrams/lsm_internals.svg" width="1200" />
</div>

<br>

---

## Write amplification, read amplification, space amplification

Amplification measures how much extra work or storage the engine spends compared to the logical bytes requested by the application.

* **Write amplification (WA):** Ratio of bytes actually written to storage vs. logical bytes written by the client.
  * **Example:** Writing a 1 KB key triggers a WAL entry, an SSTable flush, and multiple compaction rewrites, totaling 10 KB on disk (`WA = 10`).


* **Read amplification (RA):** Ratio of bytes or I/O operations read from storage vs. logical data returned to the query.
  * **Example:** A point lookup checks the MemTable, a Bloom filter, and three SSTable blocks before finding the value.


* **Space amplification (SA):** Ratio of physical disk space used vs. live logical dataset size.
  * **Example:** Overwritten keys, tombstones, and uncompacted SSTables keep a 100 GB logical dataset occupying 160 GB on disk (`SA = 1.6`).



### How the three push against each other

* **No trade-off is free:** Lowering one amplification metric usually drives at least one other metric up, so storage engines optimize for workload bottlenecks rather than minimizing all three at once.
* **In B-trees:** Small updates can inflate write amplification when entire pages flush repeatedly, while storing keys in one balanced tree keeps worst-case read amplification bounded.
* **In LSM trees:** Size-tiered compaction keeps write amplification low at the expense of higher space and read amplification, whereas leveled compaction keeps space and read amplification tight while raising write amplification.

<div align="center">
  <img src="diagrams/amplification.svg" width="1200" />
</div>

<br>

---

## InnoDB vs RocksDB vs LevelDB (awareness)

Choosing the right storage engine shapes your tail latency, memory sizing, and day-to-day tuning. Even when SQL or APIs look similar on top, the engine underneath decides how writes are absorbed, how reads are cached, and where bottlenecks appear.

### InnoDB (MySQL default)

* **Storage model:** Page-oriented B+ tree (typically 16 KB pages) tightly integrated with MVCC undo logs, a buffer pool for caching pages, and a doublewrite buffer to protect against torn writes after crashes.
* **Strengths:** Predictable point lookups, steady range scans, strong relational constraints, and mature operational tooling for mixed OLTP workloads.
* **Watch-outs:** Random writes can trigger extra page reads, secondary index updates add overhead, and large buffer pools need careful sizing to avoid swap or eviction spikes.

### LevelDB

* **Storage model:** An early, clean log-structured merge-tree key-value library that popularized SSTables, Bloom filters, and leveled compaction for embedded storage.
* **Strengths:** Compact codebase, simple mental model, and good sequential write behavior for small or educational workloads.
* **Watch-outs:** Single-threaded background compaction and simpler concurrency controls limit scaling on heavy multi-core servers, and sustained write bursts can cause stalls.

### RocksDB

* **Storage model:** A production-hardened LSM engine evolved from LevelDB, built for modern SSDs, multi-core CPUs, and large datasets.
* **Strengths:** Column families (separate keyspaces sharing WALs or tuning), prefix Bloom filters, partitioned indexes, rate-limited compaction, and detailed metrics.
* **Watch-outs:** More knobs to tune, potential write stalls when background merges fall behind, and careful space planning for compaction overhead.

### Quick selection guide

| Engine | Storage model | Typical fit | Main operational watch-out |
| --- | --- | --- | --- |
| **InnoDB** | B+ tree (paged) | General OLTP, relational joins, steady reads | Random write I/O, secondary index maintenance |
| **LevelDB** | LSM tree | Embedded, lightweight, educational KV stores | Compaction stalls under sustained write spikes |
| **RocksDB** | LSM tree | High-ingest KV, write-heavy indexes, storage layers | Write stalls, tuning compaction and space budgets |

<div align="center">
  <img src="diagrams/innodb_rocksdb_leveldb.svg" width="1200" />
</div>
