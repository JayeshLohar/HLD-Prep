# CDN and Edge

<!--
Covers:
- CDN: push vs pull, edge locations, origin shielding, cache-control headers, invalidation, signed URLs
- Edge computing
-->

## CDN

### Definition

A Content Delivery Network is a global network of edge cache servers (PoPs) that serves static files, media, and cacheable API responses closer to users → cuts latency, takes load off your origin servers, and absorbs traffic spikes.

### Pull vs. Push

- **Pull CDN (Origin-Pull):**
  - **How it works:** Grabs a file from your origin on the first miss, saves it at the edge, and serves repeat requests straight from cache.
  - **Best for:** Most websites and APIs since it only caches what people actually ask for.
  - **Watch-outs:** The very first request for an item still hits your origin.
- **Push CDN:**
  - **How it works:** Your app or release pipeline uploads files directly to CDN storage or edge nodes ahead of time.
  - **Best for:** Huge media files or planned launches and traffic spikes.
  - **Watch-outs:** You have to maintain upload pipelines, storage, and sync state.

### Edge Locations (PoPs)

Edge servers placed in cities and regions close to your users.

- **How it works:** Your request gets sent to the closest edge server (often using Anycast DNS), which ends encryption nearby and returns a cached copy if it has one.
- **Best for:** Shorter round trips and less load on your origin.
- **Watch-outs:** Extra query strings, headers, or encodings can split the cache into lots of low-hit copies.

### Origin Shielding

A middle cache tier (one or more designated shield PoPs) sitting between edge servers and your origin.

- **How it works:** Cache misses and rechecks from many edge servers funnel through the shield first instead of dogpiling your origin all at once.
- **Best for:** Stopping cache stampedes and raising overall cache hit rates.
- **Watch-outs:** Adds one extra hop whenever a request misses cache.

### Cache-Control Headers

HTTP headers that tell browsers, shared proxies, and CDNs how long to keep responses, when they expire, and when to recheck them:

- **`public` vs. `private`:** `public` lets shared caches like CDNs store the response. `private` limits caching to the user's browser.
- **`max-age=<sec>` vs. `s-maxage=<sec>`:** `max-age` sets how long it stays fresh in general. `s-maxage` overrides that timer specifically for shared caches like CDNs.
- **`no-cache` vs. `no-store`:** `no-cache` forces a recheck (`ETag` or `Last-Modified`) before reusing a copy. `no-store` blocks any cache from saving sensitive data.
- **`stale-while-revalidate=<sec>` vs. `stale-if-error=<sec>`:** Serves a slightly old copy right away while refreshing in the background, or falls back to stale data if the origin goes down.
- **Rule of thumb:** Set `s-maxage` and `Vary` (like `Vary: Accept-Encoding`) explicitly for shared caches.
- **Watch-outs:** Never mark personal or user-specific data as `public`.

### Invalidation (Purging)

Clearing or expiring cached items before their timer runs out, either by exact URL, a prefix or wildcard, or **cache tags or surrogate keys** to wipe groups like a product, tenant, or release.

- **How it works:** Sends a purge request to the CDN so matching items get dropped or marked stale early.
- **Best for:** Changing content when you can target exact URLs, prefixes, or tags.
- **Watch-outs:** Use hashed filenames (`app.9f3a2c.js`) for static assets so you rarely need purges → global purges still take seconds, and wide purges can spike origin traffic.

### Signed URLs and Cookies

Short-lived, cryptographically signed URLs or cookies used to gate access to protected files at the edge.

- **How it works:** Your backend checks the user and attaches an expiring signature → the edge verifies that signature before serving the file or stream.
- **Best for:** Serving private downloads, media, or streams from the CDN without pushing every byte through your app servers.
- **Watch-outs:** Clock drift can break valid links, long expirations leak access, and users can still forward URLs unless tied to cookies or IP/device checks.

<div align="center">
  <img src="diagrams/cdn.svg" width="1000" />
</div>

<br>

---

## Edge Computing

Running small pieces of app logic, routing, auth checks, A/B tests, header or payload edits, or quick reads right on edge nodes instead of waiting for a trip back to your main region.

- **How it works:** Requests hit an edge worker at a nearby PoP, run short checks against headers, tokens, or edge KV data, and either reply immediately or forward to your origin.
- **Best for:** Token or signature checks, geo or device routing, A/B splits, header tweaks, and fast edge reads.
- **Watch-outs:** Tight CPU, memory, and timeout caps can trip up heavy code, trips back to central databases wipe out speed gains, and debugging across many locations is harder.

<div align="center">
  <img src="diagrams/edge_computing.svg" width="1000" />
</div>
