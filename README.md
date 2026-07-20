# 🌐Two-Branch OSPFv3 (IPv6) Network with VLAN Sub-Interfacing & Centralized DHCPv6

[![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-blue?logo=cisco)](https://www.netacad.com/)
[![Protocol](https://img.shields.io/badge/Routing-OSPFv3-orange)]()
[![IP Version](https://img.shields.io/badge/IP-IPv6-brightgreen)]()
[![Status](https://img.shields.io/badge/Status-Verified%20%E2%9C%94-success)]()

> A fully IPv6-native, dual-branch enterprise network built in Cisco Packet Tracer — combining **OSPFv3**, **VLAN sub-interfacing (802.1Q)**, and **centralized DHCPv6 with relay**, verified end-to-end via cross-branch pings and a live HTTP session over IPv6.

---

## 📌 Table of Contents
- [Overview](#-overview)
- [Topology Diagram](#-topology-diagram)
- [IP Addressing Table](#-ip-addressing-table)
- [Design Highlights](#-design-highlights)
- [Configuration](#-configuration)
- [Verification](#-verification)
- [Results & Outcomes](#-results--outcomes)
- [Key Learnings](#-key-learnings)
- [Tools Used](#-tools-used)
- [Author](#-author)

---

## 🧭 Overview

This project simulates a two-branch enterprise network (**BRANCH-A** and **BRANCH-B**) that communicates purely over **IPv6**, with **no IPv4 configured anywhere** in the topology. Each branch router terminates 3 VLANs on sub-interfaces, and both branches exchange routes over a serial WAN link running **OSPFv3** in a single backbone area. A centralized server on Router2's LAN provides both **DHCPv6** (stateful, via relay) and **HTTP** services to every VLAN across both branches.

The goal was to demonstrate a production-style IPv6 deployment: trunked VLANs, dynamic addressing without a local DHCP server per site, and a clean single-area OSPFv3 design with verified convergence.

---

## 🗺️ Topology Diagram

```
                         BRANCH-A                                    BRANCH-B
                    (OSPFv3 - Area 0)                            (OSPFv3 - Area 0)

   [Server-PT]                                                                        
   HTTP+DHCPv6                                                                        
   2001:bd8:100::2                                                                    
        |                                                                             
        | Fa0/1                                                                       
   +-----------+   Se0/2/0        2001:bd8:200::/64        Se0/2/0   +-----------+
   |  Router2  |======================================================|  Router3  |
   | (R-ID 1.1.1.1) 2001:bd8:200::1              2001:bd8:200::2 (R-ID 2.2.2.2)   |
   +-----------+                                                       +-----------+
        |                                                                    |
     Switch0                                                             Switch1
   (Trunk 802.1Q)                                                     (Trunk 802.1Q)
    /    |    \                                                        /    |    \
 VLAN10 VLAN20 VLAN30                                              VLAN40 VLAN50 VLAN60
  PC-PT  PC-PT  PC-PT                                                PC-PT  PC-PT  PC-PT
2001:bd8:10::  2001:bd8:20::  2001:bd8:30::               2001:bd8:40::  2001:bd8:50::  2001:bd8:60::
```

---

## 📋 IP Addressing Table

| Site | Segment | Network | Router Interface | Router Address |
|------|----------|-----------------------|--------------------------|------------------------|
| Branch-A | VLAN 10 | `2001:bd8:10::/64` | Fa0/0.10 (dot1Q 10) | `2001:bd8:10::1` |
| Branch-A | VLAN 20 | `2001:bd8:20::/64` | Fa0/0.20 (dot1Q 20) | `2001:bd8:20::1` |
| Branch-A | VLAN 30 | `2001:bd8:30::/64` | Fa0/0.30 (dot1Q 30) | `2001:bd8:30::1` |
| Branch-A | Server LAN | `2001:bd8:100::/64` | FastEthernet0/1 | `2001:bd8:100::1` |
| Branch-A | Server | `2001:bd8:100::/64` | Server-PT (HTTP + DHCPv6) | `2001:bd8:100::2` |
| WAN | Serial Link | `2001:bd8:200::/64` | Router2 Se0/2/0 | `2001:bd8:200::1` |
| WAN | Serial Link | `2001:bd8:200::/64` | Router3 Se0/2/0 | `2001:bd8:200::2` |
| Branch-B | VLAN 40 | `2001:bd8:40::/64` | Fa0/0.40 (dot1Q 40) | `2001:bd8:40::1` |
| Branch-B | VLAN 50 | `2001:bd8:50::/64` | Fa0/0.50 (dot1Q 50) | `2001:bd8:50::1` |
| Branch-B | VLAN 60 | `2001:bd8:60::/64` | Fa0/0.60 (dot1Q 60) | `2001:bd8:60::1` |

**Router IDs:** Router2 → `1.1.1.1` | Router3 → `2.2.2.2`
**OSPFv3 Process:** 1 | **Area:** 0 (Backbone) | **Reference bandwidth:** 100 Mbps

---

## ✨ Design Highlights

- 🔹 **Pure IPv6 deployment** — no IPv4 anywhere; addressing, routing, and services are all v6-native
- 🔹 **Router-on-a-stick with 802.1Q sub-interfaces** — 3 VLANs per branch on a single physical link
- 🔹 **OSPFv3 single-area design** — simple, fast-converging backbone (Area 0) across both branches
- 🔹 **Stateful DHCPv6** — `ipv6 nd managed-config-flag` on every VLAN sub-interface, forcing full stateful assignment
- 🔹 **DHCPv6 relay** — each sub-interface points to `ipv6 dhcp server 2001:bd8:100::2`, meaning branches don't need a local DHCP server
- 🔹 **Manual Router-IDs** — set explicitly (`router-id 1.1.1.1` / `2.2.2.2`) for predictable OSPF adjacency and troubleshooting
- 🔹 **Centralized services** — one Server-PT instance serves both DHCPv6 leases and an HTTP page to all 6 VLANs

---

## ⚙️ Configuration

### Router2 (Branch-A) — Sub-interfaces + DHCPv6 relay
```cisco
interface FastEthernet0/0.10
 encapsulation dot1Q 10
 ipv6 address 2001:bd8:10::1/64
 ipv6 nd managed-config-flag
 ipv6 dhcp server 2001:bd8:100::2

interface FastEthernet0/0.20
 encapsulation dot1Q 20
 ipv6 address 2001:bd8:20::1/64
 ipv6 nd managed-config-flag
 ipv6 dhcp server 2001:bd8:100::2

interface FastEthernet0/0.30
 encapsulation dot1Q 30
 ipv6 address 2001:bd8:30::1/64
 ipv6 nd managed-config-flag
 ipv6 dhcp server 2001:bd8:100::2

interface Serial0/2/0
 clock rate 64000
 ipv6 address 2001:bd8:200::1/64
 no shutdown
 ipv6 ospf 1 area 0
```

### OSPFv3 Process (both routers)
```cisco
ipv6 router ospf 1
 router-id 1.1.1.1        ! 2.2.2.2 on Router3

interface FastEthernet0/1
 ipv6 ospf 1 area 0

interface FastEthernet0/0.10
 ipv6 ospf 1 area 0
interface FastEthernet0/0.20
 ipv6 ospf 1 area 0
interface FastEthernet0/0.30
 ipv6 ospf 1 area 0

interface Serial0/2/0
 ipv6 ospf 1 area 0
```

> Router3 mirrors this configuration for VLANs 40/50/60 on Fa0/0.40, Fa0/0.50, Fa0/0.60.

---

## ✅ Verification

### 1️⃣ OSPFv3 neighbor & routing table (Router2)
```
R-1#show ipv6 route
O   2001:bd8:40::/64  [110/65] via FE80::2D0:FFFF:FE7B:3A01, Serial0/2/0
O   2001:bd8:50::/64  [110/65] via FE80::2D0:FFFF:FE7B:3A01, Serial0/2/0
O   2001:bd8:60::/64  [110/65] via FE80::2D0:FFFF:FE7B:3A01, Serial0/2/0
```
Remote Branch-B VLANs learned via OSPFv3 with a consistent cost of **65** over the serial link — confirming successful adjacency and route propagation.

### 2️⃣ OSPFv3 process summary (Router2 & Router3)
```
Routing Process "ospfv3 1" with ID 1.1.1.1     (Router2)
Routing Process "ospfv3 1" with ID 2.2.2.2     (Router3)
Number of areas in this router is 1. 1 normal 0 stub 0 nssa
```

### 3️⃣ Cross-branch reachability (PC1 on VLAN10 → Branch-B)
```
C:\>ping 2001:bd8:40::2
Reply from 2001:BD8:40::2: bytes=32 time=1ms TTL=126   (4/4 received, 0% loss)

C:\>ping 2001:bd8:60::2
Reply from 2001:BD8:60::2: bytes=32 time=1ms TTL=126   (4/4 received, 0% loss)
```

### 4️⃣ Centralized HTTP over IPv6 (PC4)
```
URL: http://2001:bd8:100::2
Result: "Welcome to Cisco Packet Tracer" page loaded successfully
```

---

## 🎯 Results & Outcomes

| Test | Expected | Result |
|------|-----------|--------|
| OSPFv3 adjacency (Router2 ↔ Router3) | FULL state, routes exchanged | ✅ Passed |
| Cross-branch ping (VLAN10 → VLAN40/60) | 0% packet loss | ✅ Passed (0% loss) |
| DHCPv6 stateful address assignment | All 6 VLANs auto-addressed via relay | ✅ Passed |
| HTTP access to centralized server via IPv6 | Page loads via `http://2001:bd8:100::2` | ✅ Passed |
| Route cost verification | [110/65] on all inter-branch OSPFv3 routes | ✅ Passed |

**Bottom line:** A fully converged, IPv6-only, two-branch network with centralized DHCPv6 and HTTP — zero IPv4 dependency, zero manual addressing on end devices, and full inter-branch reachability confirmed at both the routing and application layer.

---

## 📚 Key Learnings

- OSPFv3 configuration differs from OSPFv2 mainly in being enabled **per-interface** (`ipv6 ospf 1 area 0`) rather than via network statements
- `ipv6 nd managed-config-flag` is essential to force **stateful** DHCPv6 rather than SLAAC-only autoconfiguration
- DHCPv6 relay (`ipv6 dhcp server <addr>`) removes the need for a DHCP server on every VLAN/branch — a single centralized server can serve the whole enterprise
- Router-ID must be set manually for OSPFv3 (no IPv4 addresses to auto-derive it from, since this is a pure IPv6 topology)
- Sub-interface trunking (802.1Q) works identically for IPv6 as it does for IPv4 — VLAN segmentation is transport-agnostic

---

## 🛠️ Tools Used

- Cisco Packet Tracer
- OSPFv3 (IPv6 native routing)
- DHCPv6 (Stateful, with Relay)
- 802.1Q VLAN Trunking
- Cisco IOS CLI

---

## 👤 Author

**Maaz Khan**
CCNA-Certified Network & NOC Engineer | Cisco ID: **CSCO15140445**

🔗 [LinkedIn](https://linkedin.com/in/maazkhanms)
📁 More labs in this series on GitHub

---

⭐ If you found this lab useful, consider starring the repo!
