# RSTP — Rapid Spanning Tree Protocol

## STP Versions

There are several versions of Spanning Tree Protocol.

### Classic STP — IEEE 802.1D

* Original Spanning Tree Protocol.
* All VLANs share one STP instance.
* Prevents Layer 2 loops by placing redundant ports into a blocking state.
* Does not provide per-VLAN load balancing.
* Convergence can take **30–50 seconds** depending on the topology change.

### PVST+ — Per-VLAN Spanning Tree Plus

* Cisco implementation of classic STP.
* Each VLAN has its own STP instance.
* Allows load balancing by selecting different root bridges and blocking different ports for different VLANs.

### RSTP — IEEE 802.1w

* Rapid Spanning Tree Protocol.
* Improves significantly on the convergence speed of classic 802.1D STP.
* Uses mechanisms such as switch-to-switch handshakes instead of relying primarily on timers to transition ports.
* Forms the basis of Cisco's Rapid PVST+.

### Rapid PVST+ — Rapid Per-VLAN Spanning Tree Plus

* Cisco implementation based on IEEE 802.1w RSTP.
* Each VLAN has its own STP instance.
* Can perform load balancing by using different root bridges and forwarding/blocking paths for different VLANs.
* Common in small and medium Cisco networks where the number of VLANs is manageable.

### MSTP — IEEE 802.1s

* Multiple Spanning Tree Protocol.
* Uses RSTP mechanics.
* Allows multiple VLANs to be grouped into the same STP instance.

Example:

```text
VLANs 1–5   → MST Instance 1
VLANs 6–10  → MST Instance 2
```

This reduces the number of STP instances while still allowing load balancing.

MSTP is especially useful in larger networks with many VLANs.

---

# Why RSTP Is Faster

Classic 802.1D STP relies heavily on timers when transitioning ports through:

```text
Blocking → Listening → Learning → Forwarding
```

This can result in convergence times of 30 seconds or more.

RSTP improves convergence by introducing a **proposal/agreement handshake mechanism** between switches.

This allows eligible ports to transition to forwarding much faster instead of waiting through the traditional STP timers.

---

# Similarities Between STP and RSTP

RSTP serves the same fundamental purpose as STP:

> Prevent Layer 2 switching loops while maintaining redundant paths.

RSTP also uses essentially the same rules for determining the Layer 2 topology.

## Root Bridge Election

The switch with the **lowest Bridge ID (BID)** becomes the root bridge.

The BID is determined using:

```text
Bridge Priority + Extended System ID (VLAN) + MAC Address
```

Election logic:

1. Lowest bridge priority wins.
2. If priorities tie, the lowest MAC address wins.

---

# Root Port Election

Every non-root switch selects **one root port**.

The root port is the port that provides the **best path toward the root bridge**.

The primary factor is:

```text
Lowest total Root Path Cost
```

If there is a tie, STP/RSTP uses additional BPDU information as tie-breakers, including:

1. Lowest sender Bridge ID
2. Lowest sender Port ID
3. Lowest local Port ID

The root bridge itself **does not have a root port**.

---

# Designated Port Election

Each Ethernet segment has **one designated port**.

The port advertising the **best BPDU onto that segment** becomes the designated port.

Generally, the switch with the lowest path cost to the root wins.

Tie-breakers include:

1. Lowest Root Path Cost
2. Lowest Bridge ID
3. Lowest Port ID

All ports on the root bridge are designated ports.

---

# STP vs. RSTP Port States

Classic STP uses five port states:

```text
Disabled
Blocking
Listening
Learning
Forwarding
```

RSTP simplifies these into three states:

```text
Discarding
Learning
Forwarding
```

## Discarding

The RSTP **discarding** state combines several classic STP states.

For example:

```text
Administratively disabled port → Discarding

Port blocking traffic to prevent a Layer 2 loop → Discarding
```

A discarding port does not forward normal user traffic or learn MAC addresses.

---

# RSTP Port Roles

RSTP uses the following port roles:

* Root Port
* Designated Port
* Alternate Port
* Backup Port

The **root** and **designated** roles operate similarly to classic STP.

RSTP splits the classic non-designated/blocking role into **alternate** and **backup** roles.

---

# Root Port

The root port is the port on a non-root switch with the best path toward the root bridge.

"Closest" means the path with the **lowest total Root Path Cost**.

```text
Switch
   |
   | Root Port
   ↓
Best path toward Root Bridge
```

Every non-root switch has one root port.

The root bridge has no root port.

---

# Designated Port

Each network segment has one designated port.

The port that sends the **best BPDU onto that segment** becomes the designated port.

There can only be **one designated port per Layer 2 segment**.

---

# Alternate Port

An **alternate port** is a discarding port that receives a superior BPDU from **another switch**.

It represents an alternate path toward the root bridge.

Therefore, it effectively functions as a:

> **Backup to the root port.**

Example:

```text
        Root
       /    \
      /      \
    SW1 ---- SW2
     RP      RP
       \    /
       Alternate
```

If the root port fails, RSTP can rapidly transition the best alternate port toward forwarding.

This provides functionality similar to the old Cisco STP enhancement **UplinkFast**.

Because this behavior is built into RSTP, UplinkFast does not need to be configured when using RSTP/Rapid PVST+.

---

# Backup Port

A **backup port** is a discarding port that receives a superior BPDU from **another interface on the same switch**.

This normally requires two switch interfaces to be connected to the same shared collision domain.

Example:

```text
       Switch
       /    \
     DP    Backup
       \    /
         Hub
```

The backup port functions as a backup for a **designated port**.

When selecting between the two interfaces, the superior Port ID determines which becomes designated.

Because hubs are rarely used in modern Ethernet networks, encountering an RSTP backup port is uncommon.

### Remember

```text
Alternate = backup path toward the root

Backup = backup for a designated port on the same shared segment
```

---

# UplinkFast and BackboneFast

Classic Cisco STP had optional features designed to improve convergence.

### UplinkFast

Allowed a backup path toward the root bridge to rapidly become active when the root port failed.

Equivalent functionality is built into RSTP through the **alternate port** mechanism.

### BackboneFast

Helped switches react more quickly to indirect topology failures rather than waiting for the normal Max Age timer to expire.

Equivalent rapid convergence behavior is incorporated into RSTP.

Therefore:

> UplinkFast and BackboneFast do not need to be separately configured when using RSTP.

---

# STP vs. RSTP Path Costs

RSTP supports a much larger path-cost range than the original STP cost system.

| Link Speed | Classic STP Cost | RSTP Long Cost |
| ---------- | ---------------: | -------------: |
| 10 Mbps    |              100 |      2,000,000 |
| 100 Mbps   |               19 |        200,000 |
| 1 Gbps     |                4 |         20,000 |
| 10 Gbps    |                2 |          2,000 |
| 100 Gbps   |                — |            200 |
| 1 Tbps     |                — |             20 |

Lower cost represents a more desirable path.

Example:

```text
20,000 < 200,000
```

Therefore, a 1-Gbps path is preferred over a 100-Mbps path when other factors are equal.

---

# RSTP BPDUs

RSTP changes how switches generate BPDUs.

## Classic STP

In classic STP:

* The root bridge originates configuration BPDUs.
* Other switches receive and relay information based on those BPDUs.

## RSTP

In RSTP:

* **Every switch generates its own BPDUs.**
* Switches send BPDUs from their designated ports.
* This allows switches to detect neighboring failures much faster.

RSTP BPDUs are sent approximately every **2 seconds** by default.

---

# BPDU Version Differences

Classic STP:

```text
Protocol Version ID: 0
BPDU Type: 0
```

RSTP:

```text
Protocol Version ID: 2
BPDU Type: 2
```

RSTP also makes greater use of the BPDU **flags field** to communicate port roles, states, topology changes, and proposal/agreement information.

---

# RSTP Compatibility With Classic STP

RSTP is backward-compatible with classic 802.1D STP.

If an RSTP-enabled switch connects to a switch operating classic STP, the RSTP interface can fall back to behavior compatible with classic STP.

That link therefore loses many of RSTP's rapid-convergence benefits and uses traditional STP behavior.

---

# RSTP Link Types

RSTP recognizes three major link types:

1. Edge
2. Point-to-Point
3. Shared

---

## Edge Port

An **edge port** connects to an end device rather than another switch.

Examples:

```text
PC
Server
Printer
IP Phone
```

An edge port can move directly into the forwarding state without performing the normal RSTP proposal/agreement process.

This is essentially the RSTP equivalent of **PortFast**.

Cisco configuration:

```text
Switch(config-if)# spanning-tree portfast
```

Do not configure a port as an edge/PortFast port when it may create a switching loop.

---

## Point-to-Point Link

A point-to-point link is typically a direct **full-duplex connection between two switches**.

RSTP can use its rapid proposal/agreement handshake on these links.

RSTP normally automatically determines a full-duplex link to be point-to-point.

Manual configuration:

```text
Switch(config-if)# spanning-tree link-type point-to-point
```

---

## Shared Link

A shared link is typically associated with a **half-duplex shared Ethernet segment**, such as one using a hub.

Example:

```text
SW1 ── Hub ── SW2
```

Shared links cannot use the same rapid proposal/agreement behavior as point-to-point links.

Manual configuration:

```text
Switch(config-if)# spanning-tree link-type shared
```

Because modern Ethernet networks generally use full-duplex switched links, shared links are uncommon.

---

# Important Rapid PVST+ Commands

Set a switch as the primary root for VLAN 1:

```text
Switch(config)# spanning-tree vlan 1 root primary
```

Enable Rapid PVST+ globally:

```text
Switch(config)# spanning-tree mode rapid-pvst
```

Verify spanning-tree information:

```text
Switch# show spanning-tree
```

Check a specific VLAN:

```text
Switch# show spanning-tree vlan 10
```

---

# RSTP Mental Model

The most important thing to remember is that **RSTP did not reinvent what STP is trying to accomplish.**

Both protocols:

```text
Elect Root Bridge
       ↓
Choose Root Ports
       ↓
Choose Designated Ports
       ↓
Discard redundant paths
       ↓
Maintain loop-free Layer 2 topology
```

The major improvement is **how quickly RSTP can react when that topology changes.**

Classic STP relies heavily on:

```text
Timers + Port State Transitions
```

RSTP relies much more on:

```text
Neighbor communication
        +
Proposal/Agreement
        +
Pre-calculated alternate paths
        ↓
Rapid Convergence
```

## CCNA Core Takeaway

If you understand these concepts, you have the important RSTP foundation:

* **Root Bridge** = lowest Bridge ID.
* **Root Port** = best path toward the root bridge.
* **Designated Port** = best port for a particular network segment.
* **Alternate Port** = backup path toward the root.
* **Backup Port** = backup designated port on the same shared segment.
* **Discarding / Learning / Forwarding** = RSTP's three states.
* **Edge** = end-host connection.
* **Point-to-Point** = normally full-duplex switch-to-switch connection.
* **Shared** = normally half-duplex shared segment.
* **Proposal/Agreement** = major mechanism behind rapid convergence.
* **Rapid PVST+** = Cisco's per-VLAN implementation based on RSTP.
* **MSTP** = groups multiple VLANs into spanning-tree instances.
