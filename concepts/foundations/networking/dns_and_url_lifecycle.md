# DNS and the URL lifecycle

<!--
Covers:
- DNS: resolution flow, recursive vs iterative, record types (A, AAAA, CNAME, MX, NS, TXT), TTL, DNS caching, GeoDNS, DNS load balancing
- What happens when you type a URL into a browser
-->

## DNS

- **What DNS Does:** Translates human-readable domain names (e.g., `api.example.com`) into routable IP addresses and service metadata -> acts as a distributed, hierarchical directory on the internet.
- **Resolution Flow & Hierarchy:**
  1. Client checks local/OS/browser/resolver cache first.
  2. Cache miss -> query goes to a **Recursive Resolver** (ISP, `8.8.8.8`, `1.1.1.1`, or internal resolver).
  3. Recursive resolver queries a **Root Server** (`.` -> points to TLD servers).
  4. Recursive resolver queries a **TLD Server** (e.g., `.com` -> points to authoritative name servers for `example.com`).
  5. Recursive resolver queries the **Authoritative Name Server** for `example.com` -> returns the answer record (or alias chain), which the resolver caches and returns to the client.
- **Recursive vs. Iterative Queries:**
  - **Recursive Query:** Client/stub asks the resolver -> *"Get me the final answer or an error."* Resolver does the full lookup walk on the client's behalf.
  - **Iterative Query:** Resolver asks a name server -> *"Do you have the answer? If not, give me a referral to ask next."* Used between recursive resolvers and root/TLD/authoritative servers.
- **Common DNS Record Types:**

| Record Type | Purpose | Example / HLD Notes |
| :--- | :--- | :--- |
| **`A`** | Maps a domain/hostname to an **IPv4** address (`32-bit`) | `example.com -> 93.184.216.34` |
| **`AAAA`** | Maps a domain/hostname to an **IPv6** address (`128-bit`) | `example.com -> 2606:2800:220:1:...` |
| **`CNAME`** | Canonical Name -> aliases one domain to **another domain** (not an IP) | `www.example.com -> example.com` (cannot sit at zone apex in standard DNS; needs extra lookup) |
| **`MX`** | Mail Exchange -> specifies mail servers and **priority** for email routing | `example.com -> priority 10 mail.example.com` |
| **`NS`** | Name Server -> delegates a zone to **authoritative DNS servers** | `example.com -> ns1.dnsprovider.com` |
| **`TXT`** | Arbitrary text metadata -> used for verification, policy, and security | `SPF`, `DKIM`, `DMARC`, domain ownership tokens |

- **TTL (Time To Live):** Duration (in seconds) a resolver or client may cache a DNS record before re-querying.
  - *High TTL (`hours/days`):* Fewer DNS lookups, lower resolver/authoritative load, faster resolution -> slower failover or IP cutover.
  - *Low TTL (`30s–300s`):* Faster failover/cutover -> higher DNS query volume and potential impact from stubborn OS/JVM/client caching.
- **DNS Caching:** Happens at multiple layers -> **Browser cache**, **OS cache**, **Router/ISP/Recursive resolver**, and **Authoritative/Anycast edge**.
  - *Gotcha:* Runtime environments (like older JVM DNS cache defaults) or ISPs ignoring short TTLs can delay updates during incidents or migrations.
- **GeoDNS:** Returns different IP answers based on the client's (or resolver's) geographic location or network region -> routes users to the nearest regional endpoint or CDN POP for lower latency and regional compliance/failover.
- **DNS Load Balancing:** Distributes traffic across multiple IPs/endpoints via DNS responses (e.g., round-robin IPs, weighted routing, latency/health-based routing).
  - *Limitations:* Resolvers cache answers up to TTL, clients may stick to one IP across keep-alive connections, and coarse health checks cannot react instantaneously to per-instance overload -> usually paired with L4/L7 load balancers behind the DNS IP.

<div align="center">
  <img src="diagrams/dns.svg" width="800" />
</div>

<br>

---

## What happens when you type a URL into a browser

1. **URL Parsing & HSTS Check:** Browser parses scheme (`https`), host, port, path, and query -> enforces `HTTPS` if on the HSTS list.
2. **Cache & DNS Lookup:** Browser checks its cache, then OS/resolver cache -> performs DNS resolution if needed to get the target IP (or CDN/Anycast edge IP).
3. **TCP Handshake & TLS Negotiation (`HTTPS`):**
   - Client completes TCP `3-way handshake` (`SYN` -> `SYN-ACK` -> `ACK`) to port `443` (or negotiates `QUIC`/UDP for `HTTP/3`).
   - Client and server/edge perform **TLS handshake** (certificate validation, key exchange, cipher negotiation) -> establishes encrypted channel.
4. **HTTP Request Over Edge / Load Balancer:** Browser sends the HTTP request (headers, cookies/auth token, method, path, body) -> typically hits a **CDN / WAF / API Gateway / L7 Load Balancer**.
5. **Backend Processing & Data Tier:** Ingress routes request to a stateless service instance (or upstream microservice) -> may check **Redis/cache**, query **database / read replica**, or publish events to a **queue/broker**.
6. **Response & Browser Rendering:** Server returns HTTP status + headers + payload -> browser decodes/decompresses, parses HTML/CSS/JS, fetches sub-resources, and paints/renders the page.

<div align="center">
  <img src="diagrams/url_lifecycle.svg" width="800" />
</div>