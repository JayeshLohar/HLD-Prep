# Querying and routing

## Cross-shard queries and joins

When a query does not include the shard key, the router has to send it to every shard (**scatter-gather**), then merge, sort, and paginate the combined results before returning a response.

* **Latency and pagination cost**
  * Tail latency tracks the slowest shard because the router cannot finish until every participating shard responds.
  * `LIMIT` and `OFFSET` queries become expensive across shards; if you ask for page 10 with 20 rows, each shard may need to scan and return up to 200 rows just so the router can sort and discard most of them.
  * Keyset (cursor) pagination avoids that waste by passing the last seen sort value instead of an offset.

* **Join strategies**
  * **Co-location** shards related tables on the same key (such as `customer_id`) so their matching rows live on the same machine and joins stay local.
  * **Broadcast / replicate small tables** copies tiny reference tables (such as currencies, tax rates, or feature flags) onto every shard so joins never leave the node.
  * **Denormalize** duplicates a few frequently read fields directly onto the main row to skip the join altogether.
  * **Application-side join** fetches rows from each shard separately and stitches them together in the service layer when no shared key exists.

* **Cross-shard writes**
  * Updating rows across multiple shards atomically cannot rely on one shard's local transaction; it requires distributed transaction protocols to keep both shards consistent.

* **Watch-outs** Keep hot read and write paths anchored to a single shard key so scatter-gather stays rare rather than the default.

<div align="center">
  <img src="diagrams/cross_shard_queries_joins.svg" width="1200" />
</div>

<br>

---

## Secondary indexes on partitioned data

Indexing a column that is not the shard key forces a trade-off between write fan-out and read fan-out.

* **Local (document-partitioned) indexes**
  * Each shard builds and maintains an index covering only the rows it owns.
  * Writes stay cheap and local because only one shard updates its index, while reads on the secondary column must scatter-gather across all shards and merge the matches.

* **Global (term-partitioned) indexes**
  * The index itself is partitioned across shards by the indexed value rather than by the main table's shard key.
  * Reads on the secondary column usually hit a single index shard, while writes may need to touch multiple index shards.
  * Because synchronous updates across shards add latency and failure risk, global indexes are often updated asynchronously, trading immediate consistency for faster writes.

* **Watch-outs** Pick local indexes when write speed and strong read-your-writes consistency matter more, and global indexes when single-hop secondary lookups justify extra write work or slight replication lag.

<div align="center">
  <img src="diagrams/secondary_indexes_partitioned.svg" width="1200" />
</div>

<br>

---

## Request routing

Request routing controls how an incoming read or write finds the shard that owns the target key.

* **Routing models**
  * **Client-aware routing** embeds the shard map inside the client library so requests go straight to the right shard with zero extra hops, though every client must stay up to date when shards move.
  * **Proxy / routing tier** places a stateless router layer between clients and shards, hiding cluster topology while handling connection pooling, retries, and scatter-gather merges.
  * **Coordinator-based routing** uses a metadata service (such as ZooKeeper or etcd) to store the authoritative shard map and notify routers or clients whenever ownership changes.

* **Keeping the shard map current**
  * Routers and clients refresh their cached maps when notified by the coordinator, or reactively when a shard rejects a request and returns a redirect to the new owner.

* **Stale-map failure modes**
  * A lagging map sends requests to the wrong shard, causing failed lookups, retry storms, or split-brain writes during a migration.
  * Shards prevent silent corruption by checking epoch or version numbers on incoming requests and rejecting traffic from older map versions.

* **Watch-outs** Make stale-map rejections explicit so clients immediately refresh their metadata instead of blindly retrying the old shard.

<div align="center">
  <img src="diagrams/request_routing.svg" width="1200" />
</div>