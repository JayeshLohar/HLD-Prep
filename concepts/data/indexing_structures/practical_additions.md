## Practical additions: Space filling curves and selection cheat sheet

### Space filling curves: Z order (Morton) vs Hilbert

Both curves map multi dimensional coordinates `(x, y, ...)` onto a single **1D key** so standard ordered indexes (such as B+ trees, LSM trees, or skip/range indexes) can execute spatial range scans.

* **Z order (Morton) curve:** Interleaves the binary bits of coordinates (`x0 y0 x1 y1 ...`). Simple and cheap to compute with bit shifts, making it popular for geohashing and columnar sorting. However, it contains **sudden jumps** where two consecutive 1D keys sit far apart in 2D space.
* **Hilbert curve:** Rotates and reflects quadrants recursively so consecutive 1D keys **always remain adjacent** in 2D space. Slightly more complex to encode and decode than Morton, but preserves **spatial locality** much better across quadrant boundaries, reducing false positives and wasted page reads during range scans.

### Quick structure to workload map

| Workload / Query Pattern | Best Fit Index Structure | Why |
| :--- | :--- | :--- |
| **General OLTP point and range queries** | B+ tree | Balanced depth, high fan out, linked leaves for `BETWEEN` and `ORDER BY` |
| **Exact key `O(1)` lookups (no ranges)** | Hash index | Direct bucket addressing without tree traversal |
| **Write heavy ingestion / KV / time series** | LSM tree (with Bloom filters) | Turns random writes into sequential WAL and SSTable flushes |
| **In memory ordered sets / concurrent MemTables** | Skip list | Simple lock free or fine grained updates without tree rotations |
| **Low cardinality analytical filters** | Bitmap / Roaring bitmap index | Fast CPU bitwise `AND`, `OR`, `NOT` across multi filter OLAP queries |
| **Keyword search and ranking** | Inverted index | Term to posting list mapping with delta compression and BM25 scoring |
| **Polygons, bounding boxes, proximity** | R tree / GiST (or Geohash / Quadtree) | MBR pruning for complex shapes; hierarchical grids for tiled or distributed lookups |

<div align="center">
  <img src="diagrams/practical_additions.svg" width="1200" />
</div>