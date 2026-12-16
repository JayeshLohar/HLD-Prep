# Cache failure modes

<!--
Covers:
- Cache stampede / thundering herd / dog-piling; fixes: locking, request coalescing, probabilistic early expiry
- Cache penetration (keys that don't exist): Bloom filter, caching nulls
- Cache avalanche (many keys expiring at once): jittered TTLs
- Hot keys: replication, local caching, key splitting
-->

## Cache stampede / thundering herd / dog-piling; fixes

<!-- notes -->

## Cache penetration (keys that don't exist)

<!-- notes -->

## Cache avalanche (many keys expiring at once)

<!-- notes -->

## Hot keys

<!-- notes -->
