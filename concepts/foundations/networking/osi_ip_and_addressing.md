# OSI, IP, and Addressing

<!--
Covers:
- OSI model and the TCP/IP model
- IP addressing, IPv4 vs IPv6, subnets, CIDR, NAT
- Public vs private IP, VPC
- Anycast vs unicast vs multicast vs broadcast
-->

## OSI Model and the TCP/IP Model

### OSI Model (7 Layers)

A conceptual reference model for how network communication is structured from physical wire to application → helps pinpoint where a bottleneck, load balancer, or failure happens.

1. **Physical (L1):** Raw bits, electrical or optical signals, cables, and NICs.
2. **Data Link (L2):** Frames, MAC addresses, local switching, Ethernet, and ARP.
3. **Network (L3):** Packets, logical IP addressing, and routing across networks (`IP`, `ICMP`, routers).
4. **Transport (L4):** End-to-end delivery, ports, reliability, and flow control (`TCP`, `UDP`).
5. **Session (L5):** Session establishment, checkpointing, and dialog control (often folded into L7 or L4 in practice).
6. **Presentation (L6):** Data formatting, serialization (`JSON`, `Protobuf`), compression, and encryption (`TLS`).
7. **Application (L7):** High-level protocols and app semantics (`HTTP/1.1`, `HTTP/2`, `HTTP/3`, `gRPC`, `WebSockets`, `DNS`).

### TCP/IP Model (4 Layers)

The practical protocol suite behind the modern internet → maps onto the 7-layer OSI model rather than replacing it.


| OSI Layer | TCP/IP Layer | Key Protocols / Tech | Debugging and Design Relevance |
| :--- | :--- | :--- | :--- |
| **L7 Application / L6 Presentation / L5 Session** | **Application** | `HTTP`, `gRPC`, `WebSocket`, `DNS`, `TLS` | L7 load balancers, path or header routing, retries, auth, payload size |
| **L4 Transport** | **Transport** | `TCP`, `UDP` | L4 load balancers (NLB), connection pooling, TCP handshakes or SYN backlog |
| **L3 Network** | **Internet** | `IPv4`, `IPv6`, `CIDR`, `NAT`, `ICMP` | Routing tables, subnets, security groups or ACLs, cross-AZ or region hops |
| **L2 Data Link / L1 Physical** | **Link (Network Access)** | `Ethernet`, `MAC`, `ARP`, fiber or NICs | Local switch or rack limits, MTU or fragmentation, physical link drops |

- **Rule of thumb:** Separate **L4** from **L7** clearly → L4 routes TCP or UDP connections and packets fast without inspecting payloads, while L7 terminates or parses HTTP or gRPC to route by URL path, headers, cookies, or JWT claims.

<div align="center">
  <img src="diagrams/osi_tcpip.svg" width="1200" />
</div>

<br>

---

## IP Addressing, IPv4 vs. IPv6, Subnets, CIDR, and NAT

### IP Addressing and Versions

Logical network-layer identifiers route packets from source to destination across IP networks.

- **IPv4:** `32-bit` addresses (`~4.3 billion` total addresses, dotted-quad like `10.24.1.15`). Address exhaustion drives private ranges, NAT, and IPv6 adoption.
- **IPv6:** `128-bit` addresses (hexadecimal groups like `2001:db8::1`). Provides a massive address space and simplifies end-to-end reachability, though dual-stack or NAT64 details still matter in mixed environments.

### Subnets and CIDR (Classless Inter-Domain Routing)

- **Subnets:** Divide a network into smaller logical blocks for isolation, routing, and security boundaries.
- **CIDR notation (`ip/prefix`):** Specifies the routing prefix length (such as `10.10.0.0/16` or `10.10.1.0/24`), leaving `32 - prefix` host bits for IPv4:

$$\text{IPv4 Addresses in Subnet} = 2^{32 - \text{prefix}}$$

  - `/24` → $2^{32-24} = 2^8 = 256$ IP addresses (`~251` usable in cloud subnets after reserved IPs).
  - `/16` → $2^{32-16} = 2^{16} = 65,536$ IP addresses.

### NAT (Network Address Translation)

Maps one or more IP addresses to another → commonly translates private source IPs to a shared public IP for outbound internet access or port-forwards via `NAPT` or `PAT`.

- **Key trade-offs:** Saves public IPv4 addresses and hides internal topology, but adds stateful translation state, potential port or connection limits on NAT gateways, and friction for direct inbound connections.

<div align="center">
  <img src="diagrams/ip_addressing.svg" width="1200" />
</div>

<br>

---

## Public vs. Private IP and VPC

### Public vs. Private IP

- **Public IP:** Globally routable on the public internet → required for direct internet reachability (such as public load balancers or edge endpoints).
- **Private IP:** Routable only inside private or internal networks (such as RFC 1918 ranges `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) → used for internal service-to-service traffic, databases, caches, and internal brokers.

### VPC (Virtual Private Cloud)

An isolated virtual network in a cloud provider where you define your own IP address space (`CIDR`), subnets, route tables, and security boundaries.

- **Public vs. private subnet:** A subnet with a route to an Internet Gateway (and public IPs) is generally public. A subnet without a direct Internet Gateway route uses **NAT gateways** for outbound internet access and **VPC endpoints or PrivateLink** for private access to cloud services without crossing the public internet.
- **Security and traffic control:** Security groups (stateful instance or ENI-level rules) and network ACLs (stateless subnet-level rules) isolate tiers (public ingress → private app tier → isolated data tier).

<div align="center">
  <img src="diagrams/public_private_vpc.svg" width="1200" />
</div>

<br>

---

## Anycast vs. Unicast vs. Multicast vs. Broadcast

### Delivery Mode Comparison

| Delivery Mode | Target Scope | How Routing Works | Typical Use Cases |
| :--- | :--- | :--- | :--- |
| **Unicast** | One sender to one specific receiver | Standard point-to-point routing to a single destination IP | Most HTTP or gRPC API calls, DB queries, SSH or TLS sessions |
| **Anycast** | One sender to one of several nodes sharing the same IP | Multiple nodes advertise the same IP via BGP → network routes the packet to the nearest or topologically closest healthy node | **DNS** (`8.8.8.8`, `1.1.1.1`), **CDN** edge or origin shielding, DDoS mitigation |
| **Multicast** | One sender to a subscribed group of receivers | Network replicates packets along multicast distribution trees only to interested group members | Live IPTV or broadcast feeds, market data distribution, LAN discovery (`mDNS` or `IGMP`) |
| **Broadcast** | One sender to all hosts on a local broadcast domain | Sent to a broadcast address (such as `255.255.255.255` or subnet broadcast) and not routed across routers | **ARP** (IP-to-MAC resolution), **DHCP** discovery on a local subnet |

- **Rule of thumb:** Use **Anycast** when clients should automatically hit the nearest edge or POP for lower latency and automatic failover via routing, and **Unicast** for standard client-server traffic.

<div align="center">
  <img src="diagrams/cast_types.svg" width="1200" />
</div>
