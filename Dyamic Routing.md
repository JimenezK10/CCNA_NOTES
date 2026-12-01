# CCNA — Introduction to Dynamic Routing

**Domain:** IP Connectivity (25% of CCNA Exam)\
**Topic:** Dynamic Routing Protocols, Metrics, Administrative Distance, and Floating Static Routes

---

## 1. Dynamic Routing Overview

### Purpose

Dynamic routing allows routers to automatically discover, advertise, and maintain routes to remote networks using routing protocols.

Instead of manually configuring static routes on every router, dynamic routing protocols exchange routing information and determine the best available paths.

### Why Dynamic Routing Exists

- **Automatic Route Discovery:** Routers learn about remote networks through routing advertisements.
- **Adaptability:** Routers update routing information when network topology changes.
- **Redundancy:** If a preferred route becomes unavailable, an alternative route can be selected.
- **Scalability:** Reduces manual route configuration and maintenance across larger networks.

### Static vs. Dynamic Routing

| Static Routing                                   | Dynamic Routing                                   |
| ------------------------------------------------ | ------------------------------------------------- |
| Routes configured manually                       | Routes learned through routing protocols          |
| Does not automatically discover topology changes | Reacts to topology changes                        |
| Minimal routing-protocol overhead                | Uses CPU, memory, and network resources           |
| Suitable for simple, predictable networks        | Suitable for larger or changing networks          |
| Backup routes require explicit configuration     | Can automatically select alternate learned routes |

**Key Concept:** Dynamic routing protocols maintain reachability information so routers can adapt when networks or paths become unavailable.

---

## 2. How Dynamic Routing Works

### Example Network Topology

```
            10.0.12.0/30
       R1 ---------------- R2
       |                    |
       |                    |
       |                    |
       R3 ---------------- R4
            10.0.34.0/30    |
                            |
                      192.168.4.0/24
```

### Route Advertisement Process

1. R4 advertises its connected network `192.168.4.0/24` to R2.
2. R2 learns the route and shares reachability information with R1.
3. R1 learns that the destination is reachable through R2.
4. R1 can share that reachability information with R3, depending on the routing protocol.

The precise information exchanged differs between distance-vector and link-state protocols.

### What Happens During a Failure?

If R4's connection becomes unavailable:

- The routing protocol detects or learns about the topology change.
- Routers update their routing information.
- Invalid routes are withdrawn or replaced.
- If an alternative path exists, routers can select it.

**Important:** Dynamic routing does not create redundancy. A physical or logical alternative path must exist for failover to occur.

---

## 3. Categories of Dynamic Routing Protocols

Dynamic routing protocols are classified into two primary categories.

### Interior Gateway Protocols (IGPs)

IGPs exchange routing information **within an Autonomous System (AS)**.

An AS is a network or group of networks operating under common routing administration.

Examples include:

- RIP
- EIGRP
- OSPF
- IS-IS

### Exterior Gateway Protocols (EGPs)

EGPs exchange routing information **between Autonomous Systems**.

BGP (Border Gateway Protocol) is the EGP used for inter-AS routing.

### Protocol Classification

| Protocol | Category | Algorithm                |
| -------- | -------- | ------------------------ |
| RIP      | IGP      | Distance Vector          |
| EIGRP    | IGP      | Advanced Distance Vector |
| OSPF     | IGP      | Link State               |
| IS-IS    | IGP      | Link State               |
| BGP      | EGP      | Path Vector              |

**CCNA Focus:** Understand these classifications and concentrate on OSPF for configuration and verification.

---

## 4. Distance Vector Routing Protocols

### Purpose

Distance vector protocols determine routes using information received from neighboring routers.

The term **distance vector** describes two pieces of information:

- **Distance:** The metric associated with reaching a destination.
- **Vector:** The direction or next-hop router used to reach that destination.

### How Distance Vector Works

Routers advertise their known destination networks and associated metrics to their neighbors.

A router relies on information received from neighbors rather than maintaining a complete link-state topology database.

This behavior is commonly referred to as **routing by rumor**.

### Distance Vector Examples

**RIP (Routing Information Protocol)**

- Uses hop count as its routing metric.
- Chooses routes with fewer router hops.
- Does not account for link bandwidth in its metric.

**EIGRP (Enhanced Interior Gateway Routing Protocol)**

- Classified as an advanced distance-vector protocol.
- Uses bandwidth and delay in its default composite metric.
- Uses more sophisticated route calculation and loop-prevention mechanisms than RIP.

### Key Limitation

A low hop count does not necessarily indicate a high-performance path.

For example, a two-hop route over slow links might perform worse than a three-hop route over faster links.

---

## 5. Link-State Routing Protocols

### Purpose

Link-state protocols allow routers to construct a topology database describing the network and independently calculate the best paths.

### How Link State Works

1. Routers discover neighbors.
2. Routers exchange link-state information.
3. Link-state advertisements are flooded through the relevant routing area.
4. Routers build a link-state database (LSDB).
5. Routers calculate shortest paths using the Shortest Path First (SPF) algorithm.

### Link-State Characteristics

- Routers maintain a topology map of their routing area.
- Routers independently calculate their best routes.
- They generally converge quickly after network changes.
- Topology processing requires CPU and memory resources.

### Examples

- **OSPF:** Open Shortest Path First
- **IS-IS:** Intermediate System to Intermediate System

**CCNA Note:** OSPF is the primary link-state routing protocol to understand for the exam, particularly single-area OSPFv2.

---

## 6. Dynamic Routing Metrics

### Purpose

A routing metric is a numerical value that a routing protocol uses to evaluate candidate paths to the same destination.

Generally, **a lower metric represents a preferred route**.

Different protocols calculate metrics differently.

| Protocol | Metric           | Explanation                          |
| -------- | ---------------- | ------------------------------------ |
| RIP      | Hop Count        | Number of routers traversed          |
| EIGRP    | Composite Metric | Bandwidth and delay by default       |
| OSPF     | Cost             | Calculated using interface bandwidth |
| IS-IS    | Cost             | Assigned link cost values            |

### Example: OSPF Path Selection

A router learns two OSPF routes to `192.168.4.0/24`.

| Route  | OSPF Cost |
| ------ | --------- |
| Via R2 | 2         |
| Via R3 | 10        |

The router prefers the route through R2 because its cost is lower.

**Important Distinction:** Metrics are used to compare routes within the same routing protocol. Different protocols may use entirely different metric calculations.

---

## 7. Equal-Cost Multi-Path (ECMP)

### Purpose

Equal-Cost Multi-Path routing allows a router to install multiple routes to the same destination when they have equal eligible costs.

### Example

Suppose R1 learns the following OSPF routes:

```
O 192.168.4.0/24 [110/3] via 10.0.12.2
                  [110/3] via 10.0.13.2
```

Both routes have the same:

- Destination network
- Prefix length
- Routing protocol
- Metric

The router can install both paths and distribute traffic between them.

### ECMP Behavior

ECMP commonly uses a hash of packet header fields to assign traffic flows to available next hops.

The precise hashing behavior depends on the device and configuration.

This generally preserves packet ordering for individual flows while distributing different flows across paths.

ECMP can also be configured using equal-cost static routes.

---

## 8. Administrative Distance (AD)

### Purpose

Administrative Distance determines which route source a router prefers when multiple sources provide routes to the same destination prefix.

**A lower AD is preferred.**

### Why Administrative Distance Exists

Different routing protocols use different metrics.

For example:

- OSPF route metric: 30
- EIGRP route metric: 33280

These values cannot be compared directly because the protocols calculate their metrics differently.

Administrative Distance provides a common preference mechanism for selecting between these route sources.

### Common Cisco Administrative Distance Values

| Route Source        | AD  |
| ------------------- | --- |
| Directly Connected  | 0   |
| Static Route        | 1   |
| External BGP (eBGP) | 20  |
| Internal EIGRP      | 90  |
| IGRP (Legacy)       | 100 |
| OSPF                | 110 |
| IS-IS               | 115 |
| RIP                 | 120 |
| External EIGRP      | 170 |
| Internal BGP (iBGP) | 200 |
| Unusable Route      | 255 |

**CCNA Memorization Priority:** Connected (0), Static (1), EIGRP (90), OSPF (110), RIP (120), and AD 255.

### Example: OSPF vs. EIGRP

Suppose a router learns `192.168.4.0/24` through both protocols.

| Route Source | AD  | Metric |
| ------------ | --- | ------ |
| OSPF         | 110 | 20     |
| EIGRP        | 90  | 30720  |

The router prefers EIGRP because it has the lower administrative distance.

The OSPF route's smaller numerical metric does not override EIGRP's lower AD.

---

## 9. How Routers Select Routes

Three principles must be distinguished.

### 1. Longest Prefix Match

The router forwards packets using the most specific matching route in its installed routing table.

For example:

```
192.168.0.0/16
192.168.1.0/24
192.168.1.128/25
```

A packet destined for `192.168.1.150` matches all three routes.

The router selects `192.168.1.128/25` because it has the longest matching prefix.

### 2. Administrative Distance

When selecting between eligible route sources advertising the same prefix, the router prefers the route with the lowest AD.

### 3. Routing Metric

Within the selected routing protocol, the router prefers the route with the lowest metric.

### Route Selection vs. Packet Forwarding

**Route Installation:**

1. Evaluate candidate routes to the same prefix.
2. Prefer the route source with the lowest AD.
3. Use routing protocol metrics to determine the best path within that source.
4. Install eligible routes into the routing table.

**Packet Forwarding:**

1. Examine the packet's destination IP address.
2. Perform Longest Prefix Match against installed routes.
3. Forward the packet using the selected next hop or outgoing interface.

### Route Table Example

```
O 192.168.4.0/24 [110/3] via 10.0.12.2
```

| Field            | Meaning                 |
| ---------------- | ----------------------- |
| `O`              | Learned through OSPF    |
| `192.168.4.0/24` | Destination network     |
| `110`            | Administrative Distance |
| `3`              | OSPF metric             |
| `10.0.12.2`      | Next-hop address        |

General format:

```
[Administrative Distance / Metric]
```

---

## 10. Floating Static Routes

### Purpose

A floating static route is a manually configured backup route with an administrative distance higher than the preferred route.

It becomes eligible for installation when the preferred route is no longer available.

### Example

Assume OSPF advertises a route to `10.0.0.0/8`.

OSPF's default AD is 110.

Configure a backup static route:

```
R1(config)# ip route 10.0.0.0 255.0.0.0 10.0.13.2 120
```

### Command Breakdown

| Field       | Meaning                     |
| ----------- | --------------------------- |
| `ip route`  | Configure static IPv4 route |
| `10.0.0.0`  | Destination network         |
| `255.0.0.0` | Subnet mask                 |
| `10.0.13.2` | Backup next hop             |
| `120`       | Administrative Distance     |

### Expected Behavior

**When the OSPF route is available:**

- OSPF AD = 110
- Static route AD = 120
- OSPF is preferred.

**When the OSPF route is withdrawn:**

- The floating static route can become active.
- Traffic is forwarded through `10.0.13.2`, provided the next hop is reachable.

**Important:** Floating static routes provide a backup routing mechanism, but successful failover still depends on route withdrawal, next-hop reachability, and network topology.

---

## 11. Essential Cisco IOS Commands

| Command                        | Purpose                              |
| ------------------------------ | ------------------------------------ |
| `show ip route`                | Display the IPv4 routing table       |
| `show ip route ospf`           | Display installed OSPF routes        |
| `show ip protocols`            | Display routing protocol information |
| `show ip ospf neighbor`        | Verify OSPF neighbor relationships   |
| `show ip ospf interface brief` | Display OSPF-enabled interfaces      |

### Static Route Configuration

```
ip route <network> <mask> <next-hop> <AD>
```

### Routing Verification

```
show ip route
show ip protocols
```

Use the routing table to identify route sources, administrative distances, metrics, and next-hop addresses.

---

## 12. Key Takeaways

- **Dynamic Routing:** Routers automatically exchange and maintain routing information.
- **IGP vs. EGP:** IGPs operate within an autonomous system; BGP exchanges routing information between autonomous systems.
- **Distance Vector:** RIP and EIGRP learn routing information through neighboring routers.
- **Link State:** OSPF and IS-IS maintain topology databases and calculate shortest paths.
- **Routing Metrics:** Determine preferred paths within the same routing protocol.
- **Administrative Distance:** Determines preference between route sources advertising the same prefix.
- **ECMP:** Allows multiple equal-cost paths to be installed and used for load balancing.
- **Floating Static Routes:** Provide backup routes by using a higher administrative distance.
- **Longest Prefix Match:** Determines the most specific matching installed route for a packet's destination.
- **CCNA Focus:** Understand routing protocol classifications, metric comparisons, administrative distance, route selection, and basic route verification.

Correct the route selection orderAdd a route decision flowchart