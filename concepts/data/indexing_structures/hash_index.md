# Hash index

A hash index maps each search key through a **hash function** to a bucket address, enabling direct **O(1) average case equality lookups** without traversing a multi level tree. Unlike ordered structures, it sacrifices key ordering and range locality in exchange for fast exact match routing.

## Core invariants

* **Deterministic mapping:** The same key always hashes to the same bucket slot within a fixed table generation (`h(key)`).
* **Bucket independence:** Keys with different hash values land in separate buckets; keys that share a bucket must store or link full keys (or discriminators) to verify exact matches.
* **Load factor bounds:** Performance depends on `entries / buckets`; keeping load factor below a target threshold limits chain length or probe clustering.

## How search works

Compute `bucket = h(key) mod N` (or mask bits in power of two / extendible layouts) → jump straight to the target bucket or page → scan matching slots/entries comparing full keys to eliminate collisions → return the row locator or indicate absence.

## How insertion and updates work

1. Hash the key to locate its target bucket.
2. Check for existing keys (if enforcing uniqueness or upserting).
3. Insert the `(key, pointer/payload)` entry into the bucket using the engine's collision strategy.
4. If load factor crosses the resize threshold, trigger bucket expansion and rehash entries (either stopping writes or migrating incrementally).

## Collision handling and dynamic resizing

* **Separate chaining (bucket overflow pages):** Each bucket holds a pointer to a linked list or overflow page of entries; simple to grow per bucket, though overflow chains add random I/O.
* **Open addressing (linear/quadratic probing, Robin Hood):** Entries sit directly inside the slot array; great cache locality at low load factors, but deletion requires tombstones and high occupancy degrades probes.
* **Dynamic growth strategies:**
  * **Static hashing:** Fixed bucket count; fast until capacity is exceeded, then requires full rebuilds.
  * **Extendible hashing:** Uses a directory of `2^d` pointers indexed by key prefixes and splits only the overflowing bucket (`local depth < global depth`), doubling the directory only when needed.
  * **Linear hashing:** Expands buckets one by one in round robin order using a split pointer, smoothing resize latency spikes without doubling the whole table at once.

## Update flow: complex example (collisions, tombstone delete, and split)

* **Setup:** `4` buckets (`0..3`), `h(k) = k mod 4`, bucket capacity `2` before overflow/split (separate chaining with overflow).
* **Inserts:** `12, 4, 16, 7, 20`:
  * `12` → bucket `0` (`[12]`); `4` → bucket `0` (`[12, 4]`).
  * `16` → bucket `0` overflows (`[12, 4, 16]`) → allocates overflow slot or triggers split/rehash.
  * `7` → bucket `3` (`[7]`); `20` → bucket `0` (`[12, 4, 16, 20]`).
* **Delete `4` (open addressing / chaining nuance):** Unlink `4` in chaining; in linear probing, mark slot as a **tombstone** so later probes for `16` or `20` do not stop early on an empty slot.
* **Resize / split:** Double to `8` buckets and rehash `12, 16, 20` across `0` and `4` (in linear/extendible hashing, only the overflowing bucket splits while untouched buckets stay put).

## Complexity and disk behavior

* **Lookup / insert / delete:** `O(1)` average; `O(n)` worst case if adversarial or skewed inputs collapse into one bucket or probe chain.
* **Pros:** Very fast exact match (`=`), join hash probes, deduplication, and existence checks; compact for fixed width keys.
* **Cons:** **No range queries** (`>`, `<`, `BETWEEN`), **no `ORDER BY` satisfaction**, **no leftmost prefix matching** on composite keys, and resize/rehash or tombstone churn can hurt p99 latency.

## Watch outs

* **Engine support varies:** Many relational engines default to B+ trees for general secondary indexes and reserve hash indexes for specialized in memory tables, adaptive buffer pool acceleration, or engine native hash structures.
* **Crash & WAL behavior:** On disk, split/rehash operations must be atomic and logged (or shadow paged) so partial bucket moves cannot lose keys or strand overflow chains.

<div align="center">
  <img src="diagrams/hash_index.svg" width="1200" />
</div>
