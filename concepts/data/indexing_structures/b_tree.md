# B-tree

A B-tree is a **self-balancing, multi-way search tree** generalized from binary search trees so each node can store many keys and child pointers, keeping tree height shallow on disk. Every root to leaf path has the exact same length, and nodes stay within a configured occupancy range (commonly parameterized by branching factor or order `m` or minimum degree `t`, where non root nodes hold at least `t - 1` keys and at most `2t - 1` keys).

## Core invariants

* **Sorted order:** Keys inside each node are sorted ascending.
* **Uniform depth:** All leaf nodes sit at the same level.
* **Occupancy bounds:** Non root nodes stay partially full to reduce write thrashing, and an internal node with `k` keys has `k + 1` child pointers.

## How search works

Start at the root → binary search keys in the current node → return on match (or follow its record pointer) → otherwise descend via the child pointer between bounding keys → repeat until a leaf is reached or the key is absent.

## Complexity and disk behavior

* Search, insert, and delete are `O(log_B N)` (typically 3 to 5 page reads at massive scale).
* **Pros:** Guaranteed balance, predictable worst case depth, solid mixed read and write behavior, supports equality and range queries.
* **Cons:** Internal nodes hold keys and pointers (lower fan out than B+ trees), range scans bounce across levels, and splits or merges create page churn and latch contention.

## Watch outs

* Production RDBMS engines generally favor **B+ trees** for primary indexes and **B link trees** (right sibling pointers and latch coupling) for concurrency.
* Out of order inserts accelerate page splits and internal fragmentation.


<div align="center">
  <img src="diagrams/b_tree_concept.svg" width="1200" />
</div>

<br>

## How insertion works and what happens on overflow

1. Descend to the target leaf node where the key belongs in sorted order.
2. If the leaf has free capacity, insert in place and finish.
3. On **overflow** (exceeding max keys), split around the **median key** → promote that median key to the parent → keep the two halves as its left and right children.
4. If the parent overflows, **cascade the split upward** recursively.
5. If the root splits, create a **new root** holding the promoted median key, which is the only way a B tree grows taller while keeping all leaves at equal depth.

* *Proactive variant:* Top down (CLRS style) B trees split full nodes eagerly during descent so splits do not backtrack up the tree.

## Update flow: complex insertion example

* **Rule:** Max `3` keys per node (overflow at `4` keys `[k0, k1, k2, k3]`). Sort and promote the median `k1` to the parent, leaving `[k0]` on the left and `[k2, k3]` on the right.
* **Sequence:** `40, 10, 80, 30, 60, 20, 90, 50, 70, 25, 35, 55, 65`

### Phase 1: first split (`40, 10, 80, 30`)

* Leaf reaches `[10, 30, 40, 80]` → overflow → promote median `30` to form root `[30]` with children `[10]` and `[40, 80]`.

### Phase 2: interior and right leaf splits (`60, 20, 90, 50`)

* `60` → `[40, 60, 80]`; `20` → `[10, 20]`.
* `90` → `[40, 60, 80, 90]` overflows → promote `60` to root `[30, 60]`, splitting leaf into `[40]` and `[80, 90]`.
* `50` → `[40, 50]`.

### Phase 3: intermediate split before cascade (`70, 25, 35, 55`)

* `70` → `[70, 80, 90]`; `25` → `[10, 20, 25]`; `35` → `[35, 40, 50]`.
* `55` → `[35, 40, 50, 55]` overflows → promote `40` to root `[30, 40, 60]`, leaving `[35]` and `[50, 55]`.

### Phase 4: cascading split and new root (`65`)

* `65` → `[65, 70, 80, 90]` overflows → promote `70` to root `[30, 40, 60, 70]` (root overflow!).
* Root splits at `40` → **new root `[40]`**, left internal `[30]` (children `[10, 20, 25]`, `[35]`), right internal `[60, 70]` (children `[50, 55]`, `[65]`, `[80, 90]`).

<div align="center">
  <img src="diagrams/b_tree_insertion.svg" width="1200" />
</div>

<br>

## How deletion works and what happens on underflow

* **Case 1: key is in a leaf:** Remove it. If occupancy drops below minimum (**underflow**), **borrow or rotate** via an adjacent sibling and parent separator if one has spare keys; otherwise **merge** with a sibling and pull the parent separator down.
* **Case 2: key is in an internal node:** Swap with its **in order predecessor** (max in left subtree) or **in order successor** (min in right subtree), then delete that key from its leaf and apply underflow repairs.
* **Cascading and root shrink:** Merges can propagate upward; if the root becomes empty after merging its children, drop the empty root and promote its single child, reducing tree height by 1.

## Update flow: complex deletion example

* **Starting tree (after `65`):** Root `[40]`; left internal `[30]` with leaves `[10, 20, 25]` and `[35]`; right internal `[60, 70]` with leaves `[50, 55]`, `[65]`, and `[80, 90]` (min `1`, max `3` keys per node).

### Step D1: delete root `40` (predecessor swap and borrow)

* `40` is internal, so swap it with its in order predecessor `35` (max key in left subtree) → root becomes `[35]`, and `35` is removed from its leaf (which underflows).
* Leaf `[35]` borrows from its left sibling via parent `30` → **borrow `25` up to `P_L`**, pulling `30` down to `[30]`, leaving `P_L = [25]` and left leaves `[10, 20]` and `[30]`.

### Step D2: delete `35` (cascade merge and root shrink)

* Swap `35` with `30` → root becomes `[30]`; leaf `[30]` is now empty and merges with sibling `[10, 20]` via `P_L1` (`25`) → `[10, 20, 25]`, leaving `P_L1` empty.
* `P_L1` underflows and **merges with `P_R1` (`[60, 70]`) by pulling root `30` down**, forming a single internal node `[30, 60, 70]` under an empty root, which is then **dropped**, shrinking tree height from `3` to `2`.

<div align="center">
  <img src="diagrams/b_tree_deletion.svg" width="1200" />
</div>
