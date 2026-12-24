# Bitmap index

A bitmap index represents each distinct attribute value as a **bit array (bitmap)** where bit `i` is `1` if row `i` has that value and `0` otherwise. Instead of scanning row IDs or traversing trees for multi filter queries, engines combine bitmaps directly using fast **CPU bitwise operations** (`AND`, `OR`, `XOR`, `NOT`).

## Core invariants

* **Row ID alignment:** Every bitmap for a table shares the same positional indexing (or mapped document/record ID space) so bit `i` always refers to the same logical row.
* **Value partitioned bitsets:** Each distinct key (or bucket/range) owns its own bitset; in **compressed** variants (such as Roaring bitmaps), bitsets are segmented into containers or run length encoded blocks rather than dense raw arrays.
* **Null/visibility handling:** Presence or validity bitmaps (or MVCC visibility bitsets) accompany data bitmaps so deleted or invisible rows are masked out before returning results.

## How search works

For a single equality predicate (`status = 'ACTIVE'`) → fetch the `ACTIVE` bitmap → locate set bit positions (`popcount` / trailing zero scans) → translate offsets to row IDs. For compound predicates (`country = 'IN' AND plan = 'PRO' AND active = 1`) → evaluate `bitmap(IN) & bitmap(PRO) & bitmap(active)` in registers → materialize only matching rows.

## How updates and maintenance work

1. **Insert:** Assign a new row ID (or append to the current segment) and set bit `1` in the matching value bitmaps; set `0` elsewhere (or lazily extend on read).
2. **Update:** Clear the bit in the old value's bitmap and set the bit in the new value's bitmap — in MVCC systems, often deferred via delta/append bitmaps or rebuilt during merges.
3. **Delete:** Mark the row in a deletion/tombstone bitmap (or clear its bits across value bitmaps) so future queries mask it out.
4. **Compression & re-encoding:** Periodically compact run length encodings (WAH, EWAH, Concise) or Roaring containers to reclaim fragmentation and keep SIMD scans fast.

## Encoding variants

* **Equality encoded:** One bitmap per distinct value; ideal for low cardinality columns (boolean, status, tier).
* **Range / interval encoded:** Bitmaps represent `<= v` (or bucketed ranges), speeding up `<`, `<=`, and `BETWEEN` at the cost of extra bitsets.
* **Bit sliced (BSI):** Decomposes numeric/metric columns into binary bit planes so aggregations (`SUM`, `MIN`, `MAX`, `>` filters) run as bitwise arithmetic across columns.

## Update flow: complex example (compound filter, MVCC delete, and Roaring/RLE idea)

* **Setup:** Rows `0..5`: `(IN, FREE)`, `(US, PRO)`, `(IN, PRO)`, `(DE, FREE)`, `(IN, PRO)`, `(US, FREE)`.
  * `country=IN`: `101010`
  * `plan=PRO`: `011010`
  * `deleted`: `000010` (row `4` deleted)
* **Query `country = IN AND plan = PRO` (live):** `(101010 & 011010) & ~000010` = `001010 & 111101` = `001000` → only row `2` matches.
* **High cardinality guard:** `1,000,000` distinct `user_id` values would create `1,000,000` sparse bitmaps — engines switch to **bitmap join indexes**, **value binning/bucketing**, or **B+ tree / inverted** indexes instead.

## Complexity and storage behavior

* **Multi predicate filtering:** Near linear in compressed block count with hardware `AND`/`OR` and `POPCNT`, often beating B+ tree index intersection on read heavy analytics.
* **Pros:** Tiny footprint for low cardinality columns, blazing fast boolean combinations, great cache residency, and natural fit for OLAP/columnar and search engines.
* **Cons:** **Cardinality blowup** on high cardinality or unique keys, **write amplification / lock contention** on OLTP updates (especially if a single bitmap page is shared across concurrent writers), and extra visibility masking under MVCC.

## Watch outs

* **OLTP vs OLAP:** Pure bitmap indexes struggle under heavy concurrent row updates unless backed by append only segments, delta buffers, or lock free container formats (such as Roaring bitmaps in analytics/search engines).
* **Row ID stability:** Reordering or compacting tables invalidates positional bit offsets unless an indirection map or segment local IDs are maintained.

<div align="center">
  <img src="diagrams/bitmap_index.svg" width="1200" />
</div>