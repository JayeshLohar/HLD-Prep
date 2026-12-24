# Skip list

A skip list is a **probabilistic, multi level sorted linked list** that supports fast search, insertion, and deletion without the pointer rotations or rebalancing logic of balanced search trees. It starts with a base sorted linked list and layers **express lanes** on top so searches can jump over large spans of keys in `O(log N)` expected time.

## Core invariants

* **Sorted bottom lane:** Level `0` contains all keys in ascending order as a standard linked list.
* **Subset hierarchy:** Every node appearing at level `k` also appears at all lower levels `0, 1, ..., k - 1` (tower structure).
* **Probabilistic tower heights:** Each node's maximum level is chosen randomly at insertion time using a geometric or coin flip rule (typically probability `p = 0.5` or `0.25` per extra level), capped by `max_level`.
* **Monotonic forward links:** Within each level, forward pointers (`next`) stay strictly sorted; many implementations also keep `down` pointers (and optional `prev` links for reverse scans).

## How search works

Start at the highest level of the header node → move right along `next` while the next key is less than or equal to (or strictly less than) the target → drop `down` one level when overshooting or hitting null → repeat until reaching level `0` → inspect the candidate node for an exact match or range start.

## How insertion works

1. Search from the top level down to level `0`, recording the **update predecessors** (`update[level]`) — the rightmost node at each level strictly before the insertion point.
2. Generate a random tower height `h` (flipping until failure or `max_level`).
3. If `h` exceeds the current list height, extend `update` with the sentinel head for the new top levels.
4. Splice the new node into levels `0` through `h` by rewiring `next` pointers right after each `update[i]`.

## How deletion works

1. Locate the target across levels using `update[level]` predecessors (same descent path as search).
2. For every level where the key exists, unlink the node by setting `prev_or_update[i].next = target.next[i]`.
3. Trim any empty topmost levels from the header so searches do not waste time scanning vacant lanes.

## Update flow: complex example (inserts, range jump, and delete)

* **Setup:** `p = 0.5` tower promotion, sentinel `HEAD` at levels `0..2`.
* **Inserts:** `10` (height `0`), `20` (height `1`), `30` (height `2`), `40` (height `0`), `50` (height `1`).
  * Level `2`: `HEAD` → `30` → `NULL`
  * Level `1`: `HEAD` → `20` → `30` → `50` → `NULL`
  * Level `0`: `HEAD` → `10` → `20` → `30` → `40` → `50` → `NULL`
* **Search `40`:** At level `2`, `30 < 40` (next is `NULL`) → drop to level `1`, `30 < 40` (next is `50`, overshoot) → drop to level `0`, step to `40` (hit).
* **Delete `30`:** Unlink `30` at levels `2`, `1`, and `0` → level `2` becomes empty and drops, leaving levels `1` (`HEAD` → `20` → `50`) and `0` (`HEAD` → `10` → `20` → `40` → `50`).

## Complexity and memory behavior

* **Search, insert, and delete:** `O(log N)` expected time; `O(N)` worst case only under pathological randomness (practically negligible with good PRNGs).
* **Space:** `O(N)` expected pointers; with `p = 0.5`, average pointers per node is `1 / (1 - p) = 2` (plus base data).
* **Pros:** Lock free / fine grained concurrency is much easier to implement than B tree or AVL rotations, supports range scans naturally at level `0`, and serves as a classic **MemTable** structure in LSM engines (such as RocksDB and LevelDB).
* **Cons:** Extra pointer overhead per node, poor spatial locality on disk compared to slotted B+ tree pages, and variance in worst case tail latency.

## Watch outs

* **Concurrency:** Unlike tree rebalancing where a single rotation can lock a whole subtree, skip lists localize updates to `update[]` links — still requiring careful atomic CAS ordering or hazard pointers/epochs so concurrent readers do not follow freed nodes.
* **Memory vs disk:** Best suited for RAM structures (MemTables, sorted sets in Redis, concurrent maps); for on disk indexes, prefer B+ trees or SSTables/LSMs.

<div align="center">
  <img src="diagrams/skip_list.svg" width="1200" />
</div>