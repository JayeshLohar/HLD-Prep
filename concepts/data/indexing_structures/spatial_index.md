# Spatial indexes (R-tree, GiST, geohash, quadtree, k-d tree)

Spatial indexes organize multi dimensional objects (points, lines, polygons, bounding boxes) so queries like **bounding box overlap**, **point in polygon**, **radius search**, and **nearest neighbor (`k-NN`)** avoid full table scans. Unlike 1D B+ trees, multidimensional spaces have no single canonical total order, so engines trade overlap, split heuristics, or grid quantization for query speed.

## Core invariants

* **Spatial containment / coverage:** Every parent region (bounding box, cell, or partition) covers all geometries inside its child subtrees; if a query geometry does not intersect a parent region, the entire subtree is pruned.
* **Dimension awareness:** Coordinate comparisons cycle across dimensions (in partitioning trees), quantize into hierarchical cells (in grids/hashes), or wrap geometries in Minimum Bounding Rectangles (**MBRs**).
* **Refinement two phase rule:** Index traversal returns **candidate** hits using coarse bounds (MBRs or cells); an exact geometry check filters out false positives.

## Family breakdown

### R-tree (and R* / R+ variants)

* **How it works:** Groups nearby geometries into **Minimum Bounding Rectangles (MBRs)** in a B tree like hierarchy; internal nodes hold `(MBR, child_ptr)` and leaves hold `(MBR, row_ptr)`.
* **Search & updates:** Descend into any child MBR intersecting the query box; on insert, choose the subtree minimizing area enlargement (or overlap in R*), splitting overflowed nodes using quadratic/linear/R* heuristics.
* **Pros & cons:** Native support for non point polygons and disk pages; **overlapping MBRs** can force multi branch reads, and skewed/bulk updates degrade balance without packing or reinsertion.

### GiST (Generalized Search Tree)

* **How it works:** An extensible balanced tree **framework** (famous in PostgreSQL) where an operator class supplies pluggable predicates (`consistent`, `union`, `penalty`, `picksplit`, `compress`) rather than hardcoding geometry math.
* **Search & updates:** Uses the same structural splits and concurrency shells as a B tree/R tree while delegating containment checks and penalties to the data type.
* **Pros & cons:** Unifies spatial, range, text/trigram, and custom types under one index engine; performance depends heavily on operator class quality and lossy signatures.

### Geohash (and S2 / H3 hierarchical grids)

* **How it works:** Interleaves latitude and longitude bits (Z order / Morton curve) into base32 strings or discrete hierarchical cells (like Google S2 or Uber H3).
* **Search & updates:** Turns 2D proximity into 1D prefix/range scans on a standard B+ tree or sorted KV store; **neighbor queries** must expand to adjacent cells/prefixes.
* **Pros & cons:** Trivial to layer onto existing B+ trees, LSM stores, and caches; **boundary/dateline artifacts** split nearby points across prefixes, and fixed resolution cells cause distortion or uneven density.

### Quadtree

* **How it works:** Recursively subdivides 2D space into **4 quadrants** (NW, NE, SW, SE), splitting a cell when point/object count exceeds a bucket threshold (or up to a max depth).
* **Search & updates:** Prune quadrants outside the query window; updates localize to the affected quadrant and may collapse or split on threshold crossings.
* **Pros & cons:** Intuitive for maps and adaptive density; deep skews on clustered points, dynamic moving objects require frequent re insertions, and pointer heavy nodes fit RAM better than raw disk pages.

### k-d tree

* **How it works:** A binary space partitioning tree that alternates the **splitting axis** by depth (`x`, `y`, `z`, ..., cycling mod `k`) around a median or pivot point.
* **Search & updates:** Great for static or low churn **point clouds** and exact/approximate `k-NN` with branch and bound pruning.
* **Pros & cons:** Clean memory layout for low to moderate `k`; **curse of dimensionality** degrades pruning as `k` grows, and frequent mutations hurt balance without rebuilding or periodic rebalancing.

## Update flow: complex example (MBR overlap, boundary split, and refinement)

* **Setup:** Points/boxes `A`, `B`, `C` clustered near a city center; `D` far across a geohash/cell boundary.
* **R-tree insert & split:** Adding `E` next to `B` enlarges `MBR_1`; if `MBR_1` and `MBR_2` overlap heavily after splits, `k-NN` must track a best distance bound and check both branches.
* **Geohash boundary trap:** `A` (just west of a cell edge) and `B` (just east) share different prefixes → prefix scan misses `B` unless you compute the `3x3` neighbor ring.
* **Refinement pass:** Bounding box / cell query returns `[A, B, D]` → exact polygon intersection drops `D` → final set `[A, B]`.

## Complexity and disk behavior

* **Point / box queries:** `O(log N + k)` in well separated balanced trees, degrading toward `O(N)` when MBR overlap is high or dimensions are large.
* **Pros:** Drastic pruning over full scans, supports range/radius/k-NN workflows, and lets geohash/H3 reuse battle tested B+ tree or LSM infrastructure.
* **Cons:** High overlap or skew hurts tail latency, polygon storage bloats index size, and **moving object** streams often need periodic rebuilds or in memory grids rather than raw disk R tree churn.

## Watch outs

* **Index vs exact geometry:** Never treat MBR/cell hits as final answers for `ST_Contains` or `ST_Intersects` without exact verification.
* **Scale & shape mismatch:** Use **R-tree / GiST** for complex polygons and ACID SQL queries, **H3 / S2 / geohash** for sharding, caching, and analytics aggregations, and **k-d / ball / HNSW** structures when moving into higher dimensional embeddings.

<div align="center">
  <img src="diagrams/spatial_index.svg" width="1200" />
</div>