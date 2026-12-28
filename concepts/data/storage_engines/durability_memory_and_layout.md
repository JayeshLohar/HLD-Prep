# Durability, memory and layout

<!--
Covers:
- Write-ahead log (WAL), redo and undo logs
- Buffer pool / page cache
- Row-oriented vs column-oriented storage
- Compression: dictionary, run-length, delta encoding
-->

Once you know how keys are indexed and how versions are tracked, the next layer of database internals decides whether writes survive crashes, how RAM absorbs hot data, and how many bytes disk has to move.

## Write-ahead log (WAL), redo and undo logs

Databases rarely flush modified data pages directly to disk on every commit because random page writes are slow. Instead, they record changes in sequential logs first so durability and recovery stay fast.

* **Write-ahead log (WAL):** An append-only disk log that records every mutation before the corresponding data page is flushed to disk.
  * **Why it matters:** Sequential appends are fast, and a crash during a page flush does not lose committed state as long as the log record is durable.


* **Redo logs (roll-forward):** Capture the *new* values (or state transitions) produced by transactions.
  * **Role in recovery:** After a crash, the engine replays redo records so committed changes that never reached their data pages are restored.


* **Undo logs (roll-back and visibility):** Capture the *previous* values (or reverse operations) before a change takes effect.
  * **Role in recovery and concurrency:** Abort and roll back uncommitted transactions after a crash, and in many engines also supply older row versions for MVCC readers.


### Steal / Force policy

Two buffer pool rules decide when dirty pages can flush to disk and which logs you need for crash recovery:

* **Steal (flush before commit):** Uncommitted changes can be written to disk to free memory → requires **undo logs** to roll back partial work after a crash.
* **No-Force (flush after commit):** Commits wait only for durable log writes, not data page flushes → requires **redo logs** to replay committed changes after a crash.

Most OLTP engines use **Steal + No-Force** (with WAL backing both undo and redo) so large transactions do not stall memory and commits avoid slow random page I/O.

<div align="center">
  <img src="diagrams/wal_redo_undo.svg" width="1200" />
</div>

<br>

---

## Buffer pool / page cache

The buffer pool (or page cache) is the in-memory staging area where fixed-size disk pages are cached so queries avoid disk seeks whenever possible.

* **How reads and writes work:** Reads check RAM first and load missing pages from disk into a frame. Writes modify the cached frame in memory and mark it **dirty**. Background flusher threads then write dirty frames back to disk later.
* **Replacement policies:** Plain LRU (Least Recently Used) can get polluted when a large table scan pushes hot index pages out of RAM. Engines use **LRU-K**, **2Q**, or **Clock/LRU-midpoint** variants to separate one-time scan pages from repeatedly hit working-set pages.
* **Pinning and latches:** A page stays **pinned** while a thread is actively reading or writing it so eviction cannot discard it mid-operation. Short-lived **latches** (low-level read/write locks) protect page bytes during access. They are distinct from logical transaction locks.
* **Buffer pool vs. OS page cache:** Direct I/O bypasses the OS page cache to avoid double buffering. It also gives the database explicit control over eviction and prefetching. Buffered I/O relies on the OS kernel instead, which can make memory pressure harder to predict.
* **Checkpoints and dirty-page flushing:** Background flusher threads drain dirty frames continuously using periodic or fuzzy checkpoints. This keeps crash recovery time bounded and prevents sudden write spikes from stalling foreground queries.

<div align="center">
  <img src="diagrams/buffer_pool_page_cache.svg" width="1200" />
</div>

<br>

---


## Row-oriented vs column-oriented storage

Row and column layouts optimize opposite access patterns by deciding which values sit next to each other on disk. That choice controls how much data a query reads, how well values compress, and how expensive updates become.

### Row-oriented storage (N-ary Storage Model / NSM)

* **Layout.** Stores all columns of a single record together inside slotted pages (typically 4 KB to 16 KB), followed by the next record.
* **Best fit.** Point lookups by primary key, single-row inserts, updates, and deletes, and transactions that return full records.
* **Trade-offs.** Analytical scans (`SUM`, `AVG`, `GROUP BY`) over a few columns still pull every untouched column across the page into memory.

### Column-oriented storage (Decomposition Storage Model / DSM)

* **Layout.** Groups rows into horizontal batches (row groups or stripes) and stores each column's values inside its own contiguous segment or file.
* **Best fit.** Analytical queries, wide tables, selective projections, and heavy aggregations over millions or billions of rows.
* **Trade-offs.** Point updates and single-row mutations are expensive because one logical row spans multiple column segments. Many columnar engines handle mutations through append-only deltas, merge-on-read, or copy-on-write rewrites.

### Query execution mechanics in columnar engines

* **Projection pruning.** Reads only the column chunks referenced by the query (`SELECT user_id, revenue` skips `bio` and `metadata`).
* **Predicate pushdown and block skipping.** Row groups store min/max bounds, null counts, and Bloom filters so readers skip entire blocks before decompressing them.
* **Late materialization.** Evaluates filters on compressed column data using bitmaps or row IDs first, then reconstructs full tuples only for matching rows.

### Compression and encoding advantage

* Homogeneous values inside a column compress much better than mixed types inside a row.
* Engines stack encodings (dictionary → bit-packing → RLE → delta → general codecs like Zstandard) and can sometimes run filters directly on encoded values.

### Hybrid / PAX layout (best of both worlds)

* Many analytical formats (such as Parquet and ORC) use a **PAX** (Partition Attributes Across) hierarchy. They partition rows into large blocks (for example, 64 MB to 1 GB row groups), then store columns as contiguous chunks inside each block.
* Operational systems sometimes pair a row-oriented OLTP store with a columnar replica or CDC pipeline rather than forcing one layout to do both jobs at peak scale.

| Dimension | Row-oriented (NSM) | Column-oriented (DSM / PAX) |
| --- | --- | --- |
| **Primary workload** | OLTP (point reads, frequent edits) | OLAP (scans, aggregations, wide tables) |
| **Disk read for projection** | Reads full rows, then drops extra columns | Reads only requested column chunks |
| **Update / delete cost** | In-place or MVCC version on one page | Higher → batched deltas, rewrites, or tombstones |
| **Tuple reconstruction** | Immediate (already co-located) | Deferred (via row IDs / late materialization) |
| **Compression ratio** | Moderate (mixed types per row) | High (homogeneous types + block pruning) |

<div align="center">
  <img src="diagrams/row_vs_column_storage.svg" width="1200" />
</div>

<br>

---

## Compression

Compression shrinks storage footprints and cuts disk-to-memory bandwidth. In analytical databases, it often speeds up scans even after accounting for decompression CPU cost because fewer bytes move across storage and cache hierarchies.

### Dictionary encoding

* **How it works:** Replaces repeated strings or values with compact integer codes backed by a per-block or per-segment lookup table.
* **Best fit:** Medium-to-low cardinality columns such as region codes, currencies, statuses, or product categories.
* **Execution benefit:** Equality and `IN` predicates can run directly on the integer codes instead of comparing variable-length strings, and engines can sometimes push down joins or group-bys using code IDs.
* **Example:** `["ap-south-1", "ap-south-1", "us-east-1"]` maps to `{0: "ap-south-1", 1: "us-east-1"}` and stores `[0, 0, 1]`.

### Run-length encoding (RLE)

* **How it works:** Stores each distinct run as a `(value, count)` pair (or parallel value and run-length arrays) instead of repeating identical adjacent entries.
* **Best fit:** Sorted, clustered, or low-cardinality columns where long runs appear naturally, such as booleans, flags, or partition-aligned attributes.
* **Execution benefit:** Aggregations like `COUNT` or `SUM` can multiply a value by its run length without expanding individual rows.
* **Example:** `[true, true, true, true, false, false]` becomes `(true, 4), (false, 2)`.

### Delta encoding

* **How it works:** Stores the first value in a block and records the differences between consecutive values. It is often paired with frame-of-reference offset shifting or bit-packing so small deltas fit in fewer bits.
* **Best fit:** Monotonic or nearly monotonic sequences such as timestamps, auto-increment IDs, version numbers, or sensor readings.
* **Execution benefit:** Works especially well on sorted blocks where deltas stay near zero, though out-of-order rows inflate delta magnitudes and hurt ratios.
* **Example:** `[1000, 1003, 1004, 1009]` becomes `base: 1000` with deltas `[3, 1, 5]`.

### Bit-packing and frame-of-reference (FOR)

* **How it works:** Shrinks integers to the minimum bit width needed for a block's range. Frame-of-reference subtracts a baseline minimum first so values like `1000000012` become small offsets.
* **Best fit:** Numeric columns with tight local ranges inside a row group or data page.
* **Execution benefit:** Enables SIMD vectorized decoding and keeps more values inside L1/L2 CPU caches.
* **Example:** With a reference of `1000000000`, `[1000000012, 1000000015, 1000000009]` becomes offsets `[12, 15, 9]`, fitting in 4 bits each instead of 32 or 64 bits.

### Layering and codec trade-offs

* **Encoding before compression:** Real formats usually apply lightweight encodings first (dictionary, bit-packing, RLE, or delta), then run a general-purpose compressor such as Zstandard or LZ4 on top.
* **CPU vs. I/O balance:** Heavy compression saves disk and network cost during cold reads, while lighter codecs keep latency low when CPU is the bottleneck.
* **Mutation and memory overhead:** Global dictionaries complicate concurrent appends and updates, so engines typically scope dictionaries and encodings per block, stripe, or immutable segment.
* **Example:** A status column goes through dictionary encoding → RLE → Zstandard, turning a wide text column into a tiny frame that decompresses fast during scans.

<div align="center">
  <img src="diagrams/compression_encodings.svg" width="1200" />
</div>
