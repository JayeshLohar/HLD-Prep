# B+ tree

A B+ tree is a **self balancing, multi way search tree** and the **database optimized evolution of the B tree**. Internal nodes act purely as compact routing signposts (keys and child pointers only), while **all actual data payloads or row pointers live exclusively in the leaf nodes**, which are linked together as a doubly linked list for fast sequential scans.

## Core invariants

* **Sorted order:** Keys inside every node are sorted ascending; internal nodes store routing separators that direct searches toward the matching leaf range.
* **Uniform depth:** Every leaf node sits at the exact same level.
* **Data only in leaves:** Internal nodes carry zero row payloads or record pointers, allowing far higher branching factor (**fan out**) per disk page.
* **Linked leaf tier:** Leaves connect horizontally (`prev` and `next` pointers) so range scans move straight across the bottom tier without climbing back up the tree.
* **Occupancy bounds:** Non root nodes stay partially full (minimum `ceil(m/2) - 1` keys, maximum `m - 1` keys for order `m`), keeping height shallow and limiting page churn.

## Key difference from a B tree

* **On split:** A **B tree** *promotes* the median key out of the leaf into the parent. A **B+ tree** *copies* the split key up into the parent as a routing signpost while **keeping that key in the right leaf** so no data record ever leaves the bottom tier.
* **On search:** Every lookup always traverses all the way down to a leaf node, giving completely uniform lookup cost.

## How search works

Start at the root → binary search routing keys in the current internal node → follow the matching child pointer down → repeat until reaching the target leaf node → binary search inside the leaf to return the row or pointer (or follow `next` pointers across sibling leaves for range queries).

## Complexity and disk behavior

* Search, insert, and delete are `O(log_B N)` (typically 3 to 5 page reads even for billions of rows).
* **Pros:** Maximum fan out in internal nodes, upper routing levels stay hot in buffer pool RAM, blazingly fast range scans (`BETWEEN`, `>`, `<`, `ORDER BY`) and cursor pagination via linked leaves, uniform lookup latency, and natural fit for covering indexes.
* **Cons:** Point lookups always descend to the leaf tier even if a key appears in an internal node, and random out of order inserts (like UUIDv4) cause page splits, internal fragmentation, and write amplification.

## Watch outs

* **Clustered vs secondary indexes:** In engines like InnoDB, the clustered B+ tree stores full rows in leaves while secondary B+ trees store `(index key, primary key)` pointers, meaning secondary lookups may trigger a second lookup into the clustered tree unless covered.
* **Key choice matters:** Prefer monotonic or time ordered keys (`BIGINT`, UUIDv7) over random UUIDv4 to append at the rightmost leaf and keep page fill factors high.

<div align="center">
  <img src="diagrams/b+_tree_concept.svg" width="1200" />
</div>

<br>

---

## How insertion works and what happens on overflow

1. Descend through internal routing nodes to the target leaf where the new key belongs in sorted order.
2. If the leaf has free capacity, insert the key and payload in place and finish.
3. On **leaf overflow** (exceeding max keys), split the leaf into left and right leaves → **copy up** the first key of the right leaf into the parent as a routing separator → update the horizontal leaf pointers (`next` and `prev`).
4. If the **parent (internal node) overflows**, split it just like a classic B tree: **push up** (promote, do not duplicate) the median key to the grandparent and attach the two internal halves as its children.
5. If the root itself splits, create a **new root** containing the promoted separator key, increasing tree height by 1 while keeping all leaves at the same depth.

### Overflow rule for odd split size (max `2` keys, `[10, 20, 30]`)

* **Leaf node (copy up):** Split into `[10]` and `[20, 30]` → copy `20` up to parent; `20` stays in the right leaf (left biased splits `[10, 20]` and `[30]`, copying `30` up).
* **Internal node (move up):** Promote `20` to parent; children become `[10]` and `[30]`.

## Update flow: complex insertion example

* **Rule:** Max `3` keys per node (overflow at `4` keys `[k0, k1, k2, k3]`).
  * **Leaf split:** Split into `[k0]` and `[k1, k2, k3]` (or `[k0, k1]` and `[k2, k3]`), and **copy `k2` up** to the parent while keeping `k2` in the right leaf.
  * **Internal split:** Promote (move, do not copy) the median `k1` up to the parent, leaving `[k0]` and `[k2, k3]`.
* **Sequence:** `40, 10, 80, 30, 60, 20, 90, 50, 70, 25, 35, 55, 65`

### Phase 1: first leaf split (`40, 10, 80, 30`)

* Leaf reaches `[10, 30, 40, 80]` → overflow → split into `[10, 30]` and `[40, 80]`, and **copy `40` up** as the new root routing key. Note that `40` stays in the right leaf.

### Phase 2: right leaf split (`60, 20, 90, 50`)

* `60` → `[40, 60, 80]`; `20` → `[10, 20, 30]`.
* `90` → `[40, 60, 80, 90]` overflows → split into `[40, 60]` and `[80, 90]`, and **copy `80` up** to root `[40, 80]`.
* `50` → `[40, 50, 60]`.

### Phase 3: left and middle leaf splits (`70, 25, 35, 55`)

* `70` → `[40, 50, 60, 70]` overflows → split into `[40, 50]` and `[60, 70]`, **copy `60` up** to root `[40, 60, 80]`.
* `25` → `[10, 20, 25, 30]` overflows → split into `[10, 20]` and `[25, 30]`, **copy `25` up** to root `[25, 40, 60, 80]` (**root overflow!**).
* **Internal root split:** Move median `40` up to a **new root `[40]`**, leaving left internal `[25]` and right internal `[60, 80]`.
* `35` → `[25, 30, 35]`; `55` → `[40, 50, 55]`.

### Phase 4: final insert (`65`)

* `65` → `[60, 65, 70]` (fits cleanly inside leaf `L_D` with no split needed).

<div align="center">
  <img src="diagrams/b+_tree_insertion.svg" width="1200" />
</div>

<br>

---

## How deletion works and what happens on underflow

* **Leaf only deletion:** Because every key resides in a leaf, deletion always starts by removing the key from its leaf node. Internal routing keys may stay temporarily as valid signposts even if that exact key was removed from the leaf.
* **Borrow or rotate:** If the leaf drops below minimum occupancy (**underflow**), borrow a key from an adjacent sibling leaf, update the horizontal links, and update the separating key in the parent to reflect the new first key of the right leaf.
* **Merge:** If adjacent siblings are at minimum capacity, merge the underflowing leaf with a sibling, update `next` and `prev` links, and **remove the separating key from the parent** (no need to pull a key down from the parent like in a B tree).
* **Internal underflow and root shrink:** Removing a separator can cause an internal node to underflow, triggering standard B tree internal borrow or merge rules with its parent. If the root drops to `0` keys, discard the empty root and promote its single child, shrinking tree height by `1`.

## Update flow: complex deletion example

* **Starting tree (after `65`):** Root `[40]`; left internal `[25]` with leaves `[10, 20]`, `[25, 30, 35]`; right internal `[60, 80]` with leaves `[40, 50, 55]`, `[60, 65, 70]`, `[80, 90]` (min `1`, max `3` keys per node).

### Step D1: delete `40` (data key removed, routing key updated)

* Descend to leaf `[40, 50, 55]` and remove `40`, leaving `[50, 55]` (still `>= 1` key, so no underflow).
* The root routing signpost `40` can either remain as a valid boundary (`< 40` goes left, `>= 40` goes right) or be updated to `50` (the new minimum of the right subtree).

### Step D2: delete `10`, then `20` (leaf merge and root shrink)

* Delete `10` → leaf `[20]` (still valid).
* Delete `20` → leaf becomes empty (**underflow**) → borrow `25` from right sibling `[25, 30, 35]`, leaving `[25]` and `[30, 35]`, and update parent `P_L1` separator to `30`.
* Now suppose we also delete `25` → leaf becomes empty, and we merge with `[30, 35]` into `[30, 35]`, dropping separator `30` from `P_L1` (`P_L1` is now empty and underflows).
* `P_L1` **merges with `P_R1` (`[60, 80]`) by pulling root `50` down**, forming `[50, 60, 80]` under an empty root, which is then **dropped**, shrinking tree height from `3` to `2`.

<div align="center">
  <img src="diagrams/b+_tree_deletion.svg" width="1200" />
</div>