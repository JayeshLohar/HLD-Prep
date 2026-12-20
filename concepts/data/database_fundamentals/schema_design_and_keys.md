# Schema design and keys

<!--
Covers:
- Normalisation: 1NF, 2NF, 3NF, BCNF (4NF and 5NF for awareness)
- Denormalisation and when to do it
- Primary key, foreign key, candidate key, surrogate vs natural key, composite key
- Soft delete vs hard delete
- Database per service vs shared database
-->

Good schema design balances **data integrity and write simplicity** against **read speed, operational autonomy, and evolution cost**.

## Normalisation

Normalisation is the process of **organizing tables cleanly** so the same fact is not repeated across multiple places where it can quietly go out of sync.

- **1NF (First Normal Form):** Keep each cell atomic (no comma-separated lists like `tags = "a,b,c"` or repeating columns like `item1, item2, item3`) and give every row a unique identifier.
- **2NF (Second Normal Form):** Already in 1NF, and if your primary key has multiple columns, every non-key column must depend on the **whole** key, not just part of it. (Tables with a single-column primary key already satisfy 2NF.)
- **3NF (Third Normal Form):** Already in 2NF, and non-key columns should not depend on other non-key columns. For example, avoid storing `zip_code`, `city`, and `state` together inside `orders` if `zip_code` already determines the city and state.
- **BCNF (Boyce-Codd Normal Form):** A stricter form of 3NF for overlapping candidate keys. Every column or set of columns that determines another value must itself be a candidate key (for example, if each professor teaches only one course, do not mix `(student, course, professor)` in one table).
- **4NF and 5NF (Good to know):**
  - **4NF:** Separates independent multi-value relationships so they do not multiply into unnecessary combinations (for example, keeping `user_roles` and `user_regions` in separate tables instead of storing every combination together).
  - **5NF:** Ensures tables are split only when joining them back cannot produce extra, unintended rows; mostly theoretical in day-to-day application databases.
- **Why it matters (the 3 common anomalies):**
  - **Insert anomaly:** You cannot add a new department or tax tier without inserting a placeholder employee or order row.
  - **Update anomaly:** A customer changes their address, you update only some of the duplicated rows, and the database now holds conflicting values.
  - **Delete anomaly:** Deleting the last order for a customer accidentally removes the customer's contact details as well.
- **How to apply it in practice:**
  - **How it works:** Keep core transactional tables around 3NF or BCNF -> enforce foreign keys, uniqueness, and check constraints -> check join counts and index coverage on hot queries.
  - **Pros:** Single source of truth, safer updates, fewer conflicting copies, and smaller transactional writes.
  - **Cons:** More joins can increase read latency, complicate ad-hoc queries, or add lock contention across tables.
  - **Watch-outs:** Avoid over-normalising into tiny tables just for textbook purity; aim for clear boundaries, data integrity, and measured query performance.

<div align="center"><img src="diagrams/database_normalisation_forms.svg" width="1000" /></div><br>

<div align="center">
  <img src="diagrams/normalisation.svg" width="1200" />
</div>

<br>

---

## Denormalisation and when to do it

Denormalisation is the deliberate choice to **copy, combine, or pre-compute data** across tables so reads are faster and simpler, even though writes require a bit more care.

Think of it as a trade-off: **normalisation protects write accuracy**, while **denormalisation speeds up read paths**.

- **Common techniques:**
  - **Duplicating columns:** Storing `customer_name` or `merchant_tier` directly on an `orders` table to avoid joining `users` on every list query.
  - **Pre-computing aggregates:** Keeping `order_count`, `like_count`, or `wallet_balance` on a parent row instead of running `COUNT(*)` or `SUM()` on every page load.
  - **Historical snapshots:** Copying `unit_price_cents`, `tax_rate`, and `shipping_address` into `order_items` at checkout so future catalog or profile updates never alter past invoices.
  - **Wide / flattened tables:** Pre-joining fact and dimension tables for dashboards, search indexes, or reporting feeds.
- **When to do it:**
  - **Read-heavy hot paths:** High-QPS feeds, product pages, or checkout screens where multi-table joins hurt p99 latency.
  - **Historical immutability:** Financial records, invoices, and audit trails that must reflect values *as they were at that moment*.
  - **Analytical and reporting workloads:** Star/snowflake schemas, rollups, or materialized views where scanning wide pre-joined rows beats runtime joins.
  - **Cross-service boundaries:** Caching lightweight reference fields (like `author_name` inside a `comments` service) so one service does not have to call another on every read.
- **How to keep it safe in production:**
  - **How it works:** Keep normalized source-of-truth tables -> update derived copies via transactions, CDC, outbox consumers, triggers, or scheduled jobs -> run periodic reconciliation checks to catch drift.
  - **Pros:** Faster reads, fewer joins, predictable latency, and simpler single-table queries.
  - **Cons:** Higher write amplification, extra storage, dual-write or sync bugs, and more work during schema changes.
  - **Watch-outs:** Measure the bottleneck with `EXPLAIN` and real traffic before denormalising; always document **which table is the source of truth** and how stale copies get repaired if a sync job fails.

<div align="center">
  <img src="diagrams/denormalisation.svg" width="1200" />
</div>

<br>

---

## Primary key, foreign key, candidate key, surrogate vs natural key, composite key

Keys give every row a reliable identity, enforce uniqueness, and define how tables connect without creating orphaned or duplicate records.

- **Candidate key:**
  - **What it is:** Any minimal column or combination of columns that can uniquely identify a row in a table. "Minimal" means you cannot remove a column from it without losing uniqueness.
  - **Example:** In a `users` table, `user_id`, `email`, and `phone_number` (if unique and verified) could each be candidate keys.
  - **Why it matters:** All candidate keys deserve a `UNIQUE` constraint (even the ones you do not pick as the primary key) so duplicates never sneak in.
- **Primary key:**
  - **What it is:** The single candidate key you officially choose as the main identifier for every row. It must be unique and `NOT NULL`, and it should never change over the row's lifetime.
  - **How it behaves under the hood:** In engines like MySQL InnoDB, the primary key is typically the clustered index, meaning the table data is physically ordered by it on disk. In PostgreSQL, it is backed by a unique B-tree index pointing to the heap.
  - **Watch-outs:** Keep primary keys narrow and stable because every secondary index (in InnoDB) and every referencing foreign key stores a copy of it.
- **Foreign key:**
  - **What it is:** A column (or set of columns) in a child table that points to a primary key or candidate key in a parent table to enforce **referential integrity** (ensuring you cannot reference a record that does not exist).
  - **Delete / update behaviors:**
    - `RESTRICT` / `NO ACTION`: Blocks deleting the parent while child rows still exist (safest default for financial and audit data).
    - `CASCADE`: Automatically deletes or updates child rows when the parent changes (convenient for owned sub-items, risky if triggered accidentally on huge tables).
    - `SET NULL` / `SET DEFAULT`: Keeps the child row around while clearing or resetting the link.
  - **Watch-outs:** Always index foreign-key columns on child tables; otherwise, parent deletes or joins can trigger slow full table scans and long locks.
- **Surrogate key vs natural key:**
  - **Surrogate key:** A system-generated identifier with no business meaning, such as `BIGINT IDENTITY`, UUIDv4, UUIDv7, ULID, or a Snowflake ID.
    - **Pros:** Immutable even when a user changes their email or a product SKU is renamed; safe to expose without leaking sensitive attributes; works well for distributed ID generation (with time-ordered IDs like UUIDv7/ULID avoiding random B-tree index fragmentation).
    - **Cons:** Not self-describing on its own, and requires an extra lookup or join if callers query by a business identifier.
  - **Natural key:** A real-world domain identifier that already exists, such as an ISO country code (`IN`, `US`), currency code (`INR`, `USD`), ISBN, or SKU.
    - **Pros:** Readable in queries and logs, prevents duplicate business values automatically, and can avoid extra joins for small lookup tables.
    - **Cons:** External formats can change or get recycled, and personal identifiers (like SSN, PAN, or email) should never be used as primary keys because they leak PII across indexes and logs.
  - **Practical rule:** Use **surrogate keys** for most core business entities (users, orders, payments) and **natural keys** mainly for small, truly immutable reference tables (country or currency codes), while keeping a `UNIQUE` constraint on natural business identifiers like `email` or `sku`.
- **Composite key:**
  - **What it is:** A key formed by combining two or more columns together to uniquely identify a row (when no single column is unique on its own).
  - **Example:** `(order_id, product_id)` in an `order_items` join table, or `(tenant_id, order_id)` in a multi-tenant system.
  - **Pros:** Prevents duplicate pairs cleanly at the database level and gives strong data locality when ordered well (for example, putting `tenant_id` first keeps one customer's rows together in the index).
  - **Cons:** Makes joins and foreign keys more verbose if other tables need to reference it, and widens secondary indexes.
  - **Watch-outs:** Order columns inside a composite key intentionally from the most common equality/partition filter to the more specific identifier so queries can actually use the index prefix.

<div align="center">
  <img src="diagrams/database_keys.svg" width="1200" />
</div>

<br>

---
## Soft delete vs hard delete

Deleting rows affects storage bloat, foreign keys, compliance, and auditability.

- **Soft delete (`deleted_at` / `is_deleted`):**
  - **How it works:** Stamp `deleted_at` instead of removing the row -> filter `WHERE deleted_at IS NULL` in queries -> optionally archive later.
  - **Pros:** Easy undo/recovery, preserves audit trails and foreign-key history.
  - **Cons:** Every query, unique index (use partial unique indexes), and join must remember the filter; table bloat and PII retention risks grow.
- **Hard delete:**
  - **How it works:** Remove the row physically via `DELETE` or partition drop -> reclaim space via vacuum/compaction.
  - **Pros:** Cleanest constraints, smaller working sets, simpler privacy/GDPR erasure.
  - **Cons:** Irreversible without backups; can trigger cascading deletes or lock spikes if unbatched.
- **Practical pattern:** Use **soft delete + retention/archival** for recoverable business entities, **hard delete** for ephemeral/compliance-purged data, and **append-only audit/outbox logs** when history must outlive the entity.

<div align="center">
  <img src="diagrams/soft_vs_hard_delete.svg" width="1200" />
</div>

<br>

---

## Database per service vs shared database

This is an organizational and coupling boundary as much as a storage choice.

- **Database per service:**
  - **How it works:** Each service owns its private tables/schemas -> exchanges data via APIs, events, or CDC -> no direct SQL joins from other services.
  - **Pros:** Independent schemas, deployments, scaling, and blast-radius isolation.
  - **Cons:** No cross-service ACID joins; requires sagas, outbox patterns, eventual consistency, and duplicated reference data.
- **Shared database:**
  - **How it works:** Multiple services read/write the same database (sometimes separate schemas, often shared tables).
  - **Pros:** Simple local transactions, fast ad-hoc joins, lower infra overhead early on.
  - **Cons:** Tight schema coupling, surprise lock/migration contention, unclear ownership.
- **Watch-outs:** Start with clear table ownership even in a modular monolith; split databases when team autonomy or workload isolation outweighs distributed-data complexity.

<div align="center">
  <img src="diagrams/db_per_service_vs_shared.svg" width="1200" />
</div>

<br>

---

## Practical addition: Multi-tenancy, evolution & partitioning hygiene

Real schemas rarely stay static once multiple customers, regions, and years of data pile up.

- **Multi-tenancy models:** Silo (separate DB per tenant -> strongest isolation, highest cost), Pool (shared tables with `tenant_id` + RLS/scoping -> cheapest, watch noisy neighbors), Bridge (middle ground for enterprise tiers).
- **Schema evolution (expand and contract):** Add nullable/defaulted columns -> backfill in batches -> dual-write/read if renaming -> drop old columns only after consumers move.
- **Partitioning & indexing hygiene:** Partition large append/time tables by range or tenant key to speed retention drops, and pair `tenant_id` with composite indexes so scans stay pruned.

<div align="center">
  <img src="diagrams/multitenancy_evolution_partitioning.svg" width="1200" />
</div>

<br>

---