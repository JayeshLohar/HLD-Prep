# DNS and the URL Lifecycle

<!--
Covers:
- DNS: resolution flow, recursive vs iterative, record types (A, AAAA, CNAME, MX, NS, TXT), TTL, DNS caching, GeoDNS, DNS load balancing
- What happens when you type a URL into a browser
-->

## DNS

### How It Works

DNS (Domain Name System) translates human-readable domain names (such as `api.example.com`) into routable IP addresses and service metadata → acts as a distributed, hierarchical directory on the internet.

### Resolution Flow and Hierarchy

1. The client checks its local, OS, browser, or resolver cache first.
2. On a cache miss, the query goes to a **Recursive Resolver** (such as an ISP resolver, `8.8.8.8`, `1.1.1.1`, or an internal resolver).
3. The recursive resolver queries a **Root Server** (`.` → points to TLD servers).
4. The recursive resolver queries a **TLD Server** (such as `.com` → points to authoritative name servers for `example.com`).
5. The recursive resolver queries the **Authoritative Name Server** for `example.com` → returns the answer record or alias chain, which the resolver caches and returns to the client.

### Recursive vs. Iterative Queries

- **Recursive Query:** A client or stub resolver asks the resolver to get the final answer or an error → the resolver performs the full lookup walk on the client's behalf.
- **Iterative Query:** A resolver asks a name server whether it has the answer, or for a referral to ask next → used between recursive resolvers and root, TLD, and authoritative servers.

### Common DNS Record Types

| Record Type | Purpose | Example and Design Notes |
| :--- | :--- | :--- |
| **`A`** | Maps a domain or hostname to an **IPv4** address (`32-bit`) | `example.com → 93.184.216.34` |
| **`AAAA`** | Maps a domain or hostname to an **IPv6** address (`128-bit`) | `example.com → 2606:2800:220:1:...` |
| **`CNAME`** | Canonical Name → aliases one domain to **another domain** (not an IP) | `www.example.com → example.com` (cannot sit at zone apex in standard DNS and needs an extra lookup) |
| **`MX`** | Mail Exchange → specifies mail servers and **priority** for email routing | `example.com → priority 10 mail.example.com` |
| **`NS`** | Name Server → delegates a zone to **authoritative DNS servers** | `example.com → ns1.dnsprovider.com` |
| **`TXT`** | Arbitrary text metadata → used for verification, policy, and security | `SPF`, `DKIM`, `DMARC`, domain ownership tokens |

### TTL and DNS Caching

- **TTL (Time To Live):** Duration (in seconds) a resolver or client may cache a DNS record before re-querying.
  - **High TTL (`hours` or `days`):** Fewer DNS lookups, lower resolver and authoritative load, and faster resolution → slower failover or IP cutover.
  - **Low TTL (`30s–300s`):** Faster failover or cutover → higher DNS query volume and possible impact from stubborn OS, JVM, or client caching.
- **DNS Caching Layers:** Happens across the **browser cache**, **OS cache**, **router, ISP, or recursive resolver**, and **authoritative or Anycast edge**.
  - **Watch-out:** Runtime defaults (such as older JVM DNS caching) or ISPs ignoring short TTLs can delay updates during incidents or migrations.

### GeoDNS and DNS Load Balancing

- **GeoDNS:** Returns different IP answers based on the client's or resolver's geographic location or network region → routes users to the nearest regional endpoint or CDN POP for lower latency, regional compliance, and failover.
- **DNS Load Balancing:** Spreads traffic across multiple IPs or endpoints via DNS responses (such as round-robin IPs, weighted routing, or latency and health-based routing).
  - **Key trade-offs:** Resolvers cache answers up to the TTL, clients may stick to one IP over keep-alive connections, and coarse health checks cannot react immediately to per-instance overload → pair with L4 or L7 load balancers behind the DNS IP.

<div align="center">
  <img src="diagrams/dns.svg" width="1200" />
</div>

<br>

---

## What Happens When You Type a URL into a Browser

1. **URL Parsing and HSTS Check:** The browser parses the scheme (`https`), host, port, path, and query → enforces `HTTPS` if the host is on the HSTS list.
2. **Cache and DNS Lookup:** The browser checks its cache, then the OS or resolver cache → runs DNS resolution if needed to get the target IP or CDN or Anycast edge IP.
3. **TCP Handshake and TLS Negotiation (`HTTPS`):**
   - The client completes a TCP `3-way handshake` (`SYN` → `SYN-ACK` → `ACK`) to port `443` (or negotiates `QUIC` over UDP for `HTTP/3`).
   - The client and server or edge run a **TLS handshake** (certificate validation, key exchange, cipher negotiation) → opens an encrypted channel.
4. **HTTP Request Over Edge or Load Balancer:** The browser sends the HTTP request (headers, cookies or auth token, method, path, body) → typically hits a **CDN, WAF, API Gateway, or L7 Load Balancer**.
5. **Backend Processing and Data Tier:** Ingress routes the request to a stateless service instance or upstream microservice → may check **Redis or a cache**, query a **database or read replica**, or publish events to a **queue or broker**.
6. **Response and Browser Rendering:** The server returns the HTTP status, headers, and payload → the browser decodes or decompresses the body, parses HTML, CSS, and JS, fetches sub-resources, and paints or renders the page.

<div align="center">
  <img src="diagrams/url_lifecycle.svg" width="1200" />
</div>
