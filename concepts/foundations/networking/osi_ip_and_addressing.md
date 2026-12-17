# OSI, IP and addressing

<!--
Covers:
- OSI model and the TCP/IP model
- IP addressing, IPv4 vs IPv6, subnets, CIDR, NAT
- Public vs private IP, VPC
- Anycast vs unicast vs multicast vs broadcast
-->

## OSI model and the TCP/IP model

- **OSI Model (7 Layers):** A conceptual reference model for how network communication is structured from physical wire to application → useful in HLD for pinning down where a bottleneck, load balancer, or failure occurs.
  1. **Physical (L1):** Raw bits, electrical/optical signals, cables, NICs.
  2. **Data Link (L2):** Frames, MAC addresses, local switching, Ethernet/ARP.
  3. **Network (L3):** Packets, logical IP addressing, routing across networks (`IP`, `ICMP`, routers).
  4. **Transport (L4):** End-to-end delivery, ports, reliability/flow control (`TCP`, `UDP`).
  5. **Session (L5):** Session establishment, checkpointing, dialog control (often folded into L7/L4 in practice).
  6. **Presentation (L6):** Data formatting, serialization (`JSON`, `Protobuf`), compression, encryption (`TLS`).
  7. **Application (L7):** High-level protocols and app semantics (`HTTP/1.1`, `HTTP/2`, `HTTP/3`, `gRPC`, `WebSockets`, `DNS`).
- **TCP/IP Model (4 Layers):** The practical protocol suite underlying the modern internet → maps onto the 7-layer OSI model rather than replacing the mental model.

| OSI Layer | TCP/IP Layer | Key Protocols / Tech | HLD / Debugging Relevance |
| :--- | :--- | :--- | :--- |
| **L7 Application / L6 Presentation / L5 Session** | **Application** | `HTTP`, `gRPC`, `WebSocket`, `DNS`, `TLS` | L7 load balancers, path/header routing, retries, auth, payload size |
| **L4 Transport** | **Transport** | `TCP`, `UDP` | L4 load balancers (NLB), connection pooling, TCP handshakes/SYN backlog |
| **L3 Network** | **Internet** | `IPv4`, `IPv6`, `CIDR`, `NAT`, `ICMP` | Routing tables, subnets, security groups/ACLs, cross-AZ/region hops |
| **L2 Data Link / L1 Physical** | **Link (Network Access)** | `Ethernet`, `MAC`, `ARP`, fiber/NICs | Local switch/rack limits, MTU/fragmentation, physical link drops |

> **Interview tip:** Call out **L4 vs. L7** clearly → L4 routes TCP/UDP connections/packets fast without inspecting payloads, while L7 terminates/parses HTTP/gRPC so it can route by URL path, headers, cookies, or JWT claims.

<div align="center">
  <img src="diagrams/osi_tcpip.svg" width="1000" />
</div>

<br>

---

## IP addressing, IPv4 vs IPv6, subnets, CIDR, NAT

- **IP Addressing:** Logical network-layer identifiers used to route packets from source to destination across IP networks.
- **IPv4 vs. IPv6:**
  - **IPv4:** `32-bit` addresses (`~4.3 billion` total addresses, dotted-quad like `10.24.1.15`) → address exhaustion drives private ranges, NAT, and IPv6 adoption.
  - **IPv6:** `128-bit` addresses (hexadecimal groups like `2001:db8::1`) → massive address space, simplifies end-to-end reachability, though dual-stack/NAT64 considerations remain in mixed environments.
- **Subnets & CIDR (Classless Inter-Domain Routing):**
  - A **subnet** divides a network into smaller logical blocks for isolation, routing, and security boundaries.
  - **CIDR notation** (`ip/prefix`, e.g., `10.10.0.0/16` or `10.10.1.0/24`) specifies the routing prefix length (`32 - prefix` host bits for IPv4):
    - `/24` → $2^{32-24} = 2^8 = 256$ IP addresses (`~251` usable in cloud subnets after reserved IPs).
    - `/16` → $2^{32-16} = 2^{16} = 65,536$ IP addresses.
- **NAT (Network Address Translation):** Maps one or more IP addresses to another (commonly translating private source IPs to a shared public IP for outbound internet access, or port-forwarding via `NAPT/PAT`).
  - *HLD trade-off:* Preserves public IPv4 addresses and hides internal topology, but adds stateful translation state, potential port/connection limits on NAT gateways, and complicates direct inbound connections.

<div align="center">
  <img src="diagrams/ip_addressing.svg" width="1000" />
</div>

<br>

---

## Public vs private IP, VPC

- **Public IP vs. Private IP:**
  - **Public IP:** Globally routable on the public internet → required for direct internet reachability (e.g., public load balancers, bastion/edge endpoints).
  - **Private IP:** Routable only within private/internal networks (e.g., RFC 1918 ranges `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) → used for internal service-to-service traffic, databases, caches, and internal brokers.
- **VPC (Virtual Private Cloud):** An isolated virtual network in a cloud provider where you define your own IP address space (`CIDR`), subnets, route tables, and security boundaries.
  - **Public Subnet vs. Private Subnet:** A subnet with a route to an Internet Gateway (and public IPs) is generally treated as public; a subnet without direct internet gateway routing relies on **NAT gateways** for outbound internet access and **VPC endpoints / PrivateLink** for private access to cloud services without traversing the public internet.
  - **Security & Traffic Control:** Security groups (stateful instance/ENI-level rules) and network ACLs (stateless subnet-level rules) isolate tiers (e.g., public ingress → private app tier → isolated data tier).

<div align="center">
  <img src="diagrams/public_private_vpc.svg" width="1000" />
</div>

<br>

---

## Anycast vs unicast vs multicast vs broadcast

| Delivery Mode | Target Scope | How Routing Works | Typical Use Cases |
| :--- | :--- | :--- | :--- |
| **Unicast** | **One sender to one specific receiver** | Standard point-to-point routing to a single destination IP | Most HTTP/gRPC API calls, DB queries, SSH/TLS sessions |
| **Anycast** | **One sender to one of several nodes** sharing the same IP | Multiple nodes advertise the same IP via BGP; network routes packet to **nearest/topologically closest** healthy node | **DNS** (`8.8.8.8`, `1.1.1.1`), **CDN** edge/origin shielding, DDoS mitigation |
| **Multicast** | **One sender to a subscribed group** of receivers | Network replicates packets along multicast distribution trees only to interested group members | Live IPTV/broadcast feeds, market data distribution, LAN discovery (`mDNS`/`IGMP`) |
| **Broadcast** | **One sender to all hosts** on a local broadcast domain | Sent to broadcast address (e.g., `255.255.255.255` or subnet broadcast); **not routed** across routers | **ARP** (IP-to-MAC resolution), **DHCP** discovery on local subnet |

> **Interview tip:** Use **Anycast** when you want clients to automatically hit the nearest edge/POP for lower latency and automatic failover via routing, and **Unicast** for standard client-server traffic.

<div align="center">
  <img src="diagrams/cast_types.svg" width="1000" />
</div>