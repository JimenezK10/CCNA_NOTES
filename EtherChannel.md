# EtherChannel

## What Is EtherChannel?

**EtherChannel** combines multiple physical Ethernet interfaces into **one logical interface**.

Other names for EtherChannel include:

* **Port Channel**
* **LAG — Link Aggregation Group**

Instead of STP seeing four separate physical connections:

```text
SW1 ================= SW2
       4 physical links
```

EtherChannel logically bundles them:

```text
             Port-Channel
SW1 ========================== SW2
       |   |   |   |
       Gi0/0 - Gi0/3
```

The switches still physically use multiple cables/interfaces, but logically they operate as a single interface.

STP also treats the EtherChannel as **one logical interface** rather than treating every physical link independently. 

---

# Why Do We Need EtherChannel?

Consider an access switch connected to many end hosts:

```text
 PC   PC   PC   PC
  \   |    |   /
      ASW1
       |
       | 1 Gbps
       |
      DSW1
```

**ASW = Access Layer Switch**

A switch that end hosts connect to.

**DSW = Distribution Layer Switch**

A switch that access-layer switches connect to.

If the combined bandwidth available to the end hosts exceeds the bandwidth of the uplink toward the distribution switch, the link is **oversubscribed**.

Some oversubscription is normal.

Too much oversubscription can cause **congestion**. 

---

# Why Not Just Add More Links?

Suppose we add four Layer 2 links:

```text
       ┌─────────────┐
       ├─────────────┤
ASW1   ├─────────────┤   DSW1
       └─────────────┘
```

There's a problem.

Without EtherChannel, these are four separate Layer 2 paths between the same switches.

That creates the possibility of:

```text
Layer 2 Loop
      ↓
Broadcast Storm
      ↓
Network Failure
```

STP therefore blocks redundant paths.

Conceptually:

```text
ASW1                         DSW1

Gi0/0  ──────────────────── Gi0/0   Forwarding
Gi0/1  ──────────────────── Gi0/1   Blocking
Gi0/2  ──────────────────── Gi0/2   Blocking
Gi0/3  ──────────────────── Gi0/3   Blocking
```

The additional links provide redundancy, but you're not getting the full bandwidth benefit from them.

If the active link fails, STP can allow another link to forward. 

---

# EtherChannel Solves This Problem

Instead, bundle the interfaces together:

```text
          EtherChannel
       ┌───────────────┐
ASW1   │ Gi0/0 ─ Gi0/0 │   DSW1
       │ Gi0/1 ─ Gi0/1 │
       │ Gi0/2 ─ Gi0/2 │
       │ Gi0/3 ─ Gi0/3 │
       └───────────────┘
```

Logically:

```text
ASW1 ─────── Po1 ─────── DSW1
```

Where:

```text
Po1 = Port-Channel 1
```

This gives EtherChannel two major benefits:

```text
EtherChannel
     |
     +---- Increased bandwidth
     |
     +---- Redundancy
```

STP sees the entire bundle as one logical interface, so it doesn't independently block the member links as redundant Layer 2 paths.  

---

# Physical vs. Logical Interfaces

This distinction is extremely important.

Physically, you might have:

```text
Gi0/0
Gi0/1
Gi0/2
Gi0/3
```

Logically, those interfaces become:

```text
Port-Channel 1
```

Think:

```text
Physical

Gi0/0 ─────┐
Gi0/1 ─────┤
Gi0/2 ─────┼────> Logical Po1
Gi0/3 ─────┘
```

The physical links still exist and carry traffic.

The **Port-Channel interface represents the bundle logically**.

This physical-versus-logical distinction is an important concept to understand as a network engineer. 

---

# EtherChannel Bandwidth

The bandwidth of the physical connections contributes to the bandwidth available through the EtherChannel.

Your notes summarize this as:

```text
Aggregate physical connections
             ↓
      EtherChannel bandwidth
```



However, EtherChannel does **not** simply split every individual frame across all links.

That's where **load balancing** comes in.

---

# EtherChannel Load Balancing

EtherChannel distributes traffic across its physical member interfaces.

The important concept is:

> EtherChannel load balances based on **flows**.

Your notes define a flow as communication between two nodes in the network. 

For example:

```text
PC1 ---------------------- Server1
           Flow A

PC2 ---------------------- Server1
           Flow B
```

EtherChannel can choose different physical interfaces for these flows.

Example:

```text
                   ┌── Gi0/0 ── Flow A
PCs ── ASW1 ─ Po1 ─┼── Gi0/1 ── Flow B
                   ├── Gi0/2
                   └── Gi0/3
```

---

# Why Keep a Flow on the Same Link?

Frames belonging to the same flow are forwarded through the same physical interface.

Why?

Imagine:

```text
Frame 1 → Gi0/0
Frame 2 → Gi0/2
Frame 3 → Gi0/1
Frame 4 → Gi0/3
```

Different physical paths could potentially result in frames arriving out of order.

Instead:

```text
Flow A
  |
  ├── Frame 1
  ├── Frame 2
  ├── Frame 3
  └── Frame 4
        ↓
      Gi0/1
```

The same flow stays associated with the selected physical interface.

Your notes specifically identify avoiding out-of-order delivery as the reason for maintaining this behavior. 

---

# How Does EtherChannel Choose a Link?

The switch uses an algorithm to determine which physical interface a flow uses.

Depending on the switch model, the calculation can use information such as:

```text
Source MAC
Destination MAC
Source + Destination MAC

Source IP
Destination IP
Source + Destination IP
```

Some switches can also use Layer 4 information such as:

```text
TCP port
UDP port
```

Available options depend on the switch model. 

---

# Source + Destination Example

Suppose load balancing uses:

```text
src-dst-ip
```

Traffic between:

```text
10.0.0.1 → 10.0.0.2
```

will consistently be mapped to a particular physical member of the EtherChannel according to the switch's calculation. 

The key idea isn't memorizing the hashing algorithm.

Remember:

```text
Selected fields
     ↓
Load-balancing calculation
     ↓
Physical member interface
```

---

# Configure EtherChannel Load Balancing

Example from your notes:

```text
Switch(config)# port-channel load-balance src-dst-mac
```

This configures the switch to use:

```text
Source MAC + Destination MAC
```

for the load-balancing calculation.

Verify it with:

```text
Switch# show etherchannel load-balance
```



---

# Three Ways to Configure EtherChannel

Your notes identify three methods:

```text
EtherChannel
    |
    +---- PAgP
    |
    +---- LACP
    |
    +---- Static ("on")
```



For CCNA, **LACP is the important one**.

---

# PAgP — Port Aggregation Protocol

**PAgP** is Cisco proprietary.

It dynamically negotiates the creation and maintenance of an EtherChannel.

Its two negotiation modes are:

```text
Desirable
Auto
```

### Desirable

Actively attempts to form a PAgP EtherChannel.

### Auto

Waits for the other side to initiate PAgP negotiation.

Therefore:

| Side A    | Side B    | EtherChannel? |
| --------- | --------- | ------------- |
| Desirable | Desirable | Yes           |
| Desirable | Auto      | Yes           |
| Auto      | Auto      | **No**        |

Why doesn't this work?

```text
Auto ←→ Auto
```

Neither side is actively trying to form the EtherChannel.



---

# LACP — Link Aggregation Control Protocol

**LACP** is the preferred method in your notes and is the EtherChannel negotiation protocol emphasized for CCNA.

LACP is an **industry-standard protocol**.

Your notes associate LACP with IEEE **802.3ad**. 

Its negotiation modes are:

```text
Active
Passive
```

### Active

Actively attempts to form an LACP EtherChannel.

### Passive

Waits for the other side to initiate LACP negotiation.

Therefore:

| Side A  | Side B  | EtherChannel? |
| ------- | ------- | ------------- |
| Active  | Active  | Yes           |
| Active  | Passive | Yes           |
| Passive | Passive | **No**        |

Again:

```text
Passive ←→ Passive

Nobody initiates
      ↓
No EtherChannel
```



---

# Easy Way to Remember LACP

Think of asking someone to shake hands.

### Active + Active

```text
"Let's shake hands."
        ↕
"Let's shake hands."

✓ EtherChannel
```

### Active + Passive

```text
"Let's shake hands."
        ↕
"Okay."

✓ EtherChannel
```

### Passive + Passive

```text
"..."
 ↕
"..."

✗ Nothing happens
```

---

# Static EtherChannel — `on`

Static EtherChannel does not use a negotiation protocol.

The interfaces are manually configured to form the EtherChannel.

Mode:

```text
on
```

Your notes recommend avoiding static EtherChannel when possible. 

Another important rule:

```text
on + on = works
```

But:

```text
on + active     = does not work
on + desirable  = does not work
```

`on` expects the other side to also use static configuration. 

---

# LACP Interface Limits

Your notes state that up to **8 interfaces can actively participate** in a single EtherChannel.

For LACP, up to 16 interfaces can be associated with the channel:

```text
8 Active
+
8 Standby
```

The standby interfaces wait for an active member to fail. 

---

# Configuring a Layer 2 LACP EtherChannel

Suppose we want:

```text
Gi0/0
Gi0/1
Gi0/2
Gi0/3
```

to become one EtherChannel.

First select the interfaces:

```text
Switch(config)# interface range g0/0 - 3
```

Then create the channel group:

```text
Switch(config-if-range)# channel-group 1 mode active
```

Break that command down:

```text
channel-group 1 mode active
      |       |      |
      |       |      └── Use LACP active mode
      |       |
      |       └───────── Channel group number
      |
      └───────────────── Add interfaces to EtherChannel
```

This creates the logical Port-Channel interface associated with the group.

---

# Channel-Group Numbers

An important detail from your notes:

The channel-group number must match for the interfaces belonging to the EtherChannel **on the local switch**.

However, the number does **not** have to match the neighboring switch.

This can work:

```text
ASW1                         DSW1

Channel-group 1  ←──────→  Channel-group 2
      Po1                       Po2
```

The numbers are locally significant.

You can also have multiple EtherChannels on the same switch. 

---

# Configuring the Logical Port-Channel

Once the EtherChannel exists, you can configure the logical interface.

```text
Switch(config)# interface port-channel 1
```

Or:

```text
Switch(config)# interface po1
```

For example, your notes configure the Port-Channel as a trunk:

```text
Switch(config)# interface port-channel 1
Switch(config-if)# switchport trunk encapsulation dot1q
Switch(config-if)# switchport mode trunk
```

The trunk configuration applied to the logical Port-Channel applies to the member interfaces. 

Conceptually:

```text
Configure Po1
     ↓
Logical configuration
     ↓
Member interfaces participate as the bundle
```

---

# EtherChannel Member Interfaces Must Match

This is extremely important for configuration and troubleshooting.

Member interfaces must have compatible configurations.

Your notes list:

```text
Same duplex
Same speed
Same switchport mode
Same allowed VLANs
Same native VLAN
```

For example, don't try:

```text
Gi0/0 → trunk
Gi0/1 → access
Gi0/2 → trunk
Gi0/3 → trunk
```

The interfaces aren't configured consistently.

If an interface's configuration doesn't match the others, it can be excluded from the EtherChannel. 

---

# Verify EtherChannel

One of the most important commands:

```text
Switch# show etherchannel summary
```

This displays information including:

```text
Group number
Port-Channel
Protocol
Member ports
Status flags
```



Example conceptually:

```text
Group  Port-channel  Protocol   Ports
-----  ------------  --------   ----------------
1      Po1(SU)       LACP       Gi0/0 Gi0/1 Gi0/2
```

The flags tell you the state of the Port-Channel and its interfaces.

---

# Additional Verification Command

Another useful command:

```text
Switch# show etherchannel port-channel
```

This provides additional information about the channel group and its member ports. 

You can also check trunking:

```text
Switch# show interfaces trunk
```

When the EtherChannel is configured as a trunk, you'll see the logical Port-Channel representing the bundle rather than treating every member as an independent trunk. 

---

# EtherChannel and Spanning Tree

This connects directly to the RSTP material.

Without EtherChannel:

```text
SW1 ═════════ SW2
    4 L2 links

STP sees:
Link 1
Link 2
Link 3
Link 4
```

Some redundant links may need to be blocked.

With EtherChannel:

```text
SW1 ═════════ SW2
        Po1

STP sees:
      Po1
```

Running:

```text
show spanning-tree
```

shows the **Port-Channel** as the interface participating in STP.

The individual physical members are treated as part of that logical interface. 

This is the key connection between your last two topics:

```text
RSTP
 |
 | "I need to prevent redundant Layer 2
 |  links from creating loops."
 |
 ↓

EtherChannel
 |
 | "Treat these parallel physical links
 |  as ONE logical link."
 |
 ↓

STP sees one logical interface.
```

---

# Layer 3 EtherChannel

EtherChannel isn't limited to Layer 2 switchports.

You can also create a **Layer 3 EtherChannel** using routed interfaces.

Your notes point out that modern designs can use Layer 3 connections between switches, avoiding Layer 2 STP requirements on those routed links. 

Instead of:

```text
Layer 2

SW1 ======== SW2

STP involved
```

you can have:

```text
Layer 3

SW1 ======== SW2

Routing involved
```

A routed port is created using:

```text
no switchport
```

---

# Configuring a Layer 3 EtherChannel

Select the physical interfaces:

```text
Switch(config)# interface range g0/0 - 3
```

Convert them into routed ports:

```text
Switch(config-if-range)# no switchport
```

Create the LACP EtherChannel:

```text
Switch(config-if-range)# channel-group 1 mode active
```

Then enter the logical interface:

```text
Switch(config)# interface port-channel 1
```

Assign the IP address to the **logical Port-Channel**:

```text
Switch(config-if)# ip address <IP> <MASK>
```

Your notes specifically place the IP address on the Port-Channel after creating the Layer 3 bundle.  

---

# Layer 2 vs. Layer 3 EtherChannel

```text
Layer 2 EtherChannel
        |
        ├── switchports
        ├── access/trunk
        ├── VLANs
        └── STP sees Port-Channel


Layer 3 EtherChannel
        |
        ├── routed ports
        ├── no switchport
        ├── IP on Port-Channel
        └── routing instead of STP on that link
```

---

# Important EtherChannel Commands

### Create an LACP EtherChannel

```text
Switch(config)# interface range g0/0 - 3
Switch(config-if-range)# channel-group 1 mode active
```

### Enter the Logical Interface

```text
Switch(config)# interface port-channel 1
```

or:

```text
Switch(config)# interface po1
```

### Configure as a Trunk

```text
Switch(config-if)# switchport mode trunk
```

### Configure Load Balancing

```text
Switch(config)# port-channel load-balance src-dst-mac
```

### Check Load-Balancing Method

```text
Switch# show etherchannel load-balance
```

### Verify EtherChannel

```text
Switch# show etherchannel summary
```

### Detailed Port-Channel Information

```text
Switch# show etherchannel port-channel
```

### Check STP

```text
Switch# show spanning-tree
```

### Layer 3 Physical Members

```text
Switch(config-if-range)# no switchport
```

### Layer 3 Port-Channel

```text
Switch(config)# interface po1
Switch(config-if)# ip address <IP> <MASK>
```

---

# EtherChannel Mental Model

Start with the problem:

```text
Need more bandwidth + redundancy
             ↓
Add multiple physical links
             ↓
Layer 2 loops become possible
             ↓
STP blocks redundant paths
             ↓
Extra bandwidth isn't fully utilized
```

EtherChannel changes the situation:

```text
Multiple Physical Links
         ↓
     EtherChannel
         ↓
One Logical Port-Channel
         ↓
 ┌───────────────┐
 │               │
Bandwidth     Redundancy
 │               │
 └───────┬───────┘
         ↓
STP treats bundle as one interface
```

Traffic is then:

```text
Flow
 ↓
Load-balancing calculation
 ↓
Selected physical member
 ↓
Traffic crosses EtherChannel
```

---

# LACP Mental Model

For CCNA, burn this one in:

```text
ACTIVE  + ACTIVE  = YES

ACTIVE  + PASSIVE = YES

PASSIVE + PASSIVE = NO
```

Why?

```text
Active  = "I'll initiate."
Passive = "I'll respond."
```

At least **one side has to initiate**.

---

# EtherChannel + RSTP Big Picture

Now your Layer 2 topics start fitting together.

```text
                  Layer 2 Switching
                         |
            ┌────────────┴────────────┐
            ↓                         ↓
           RSTP                  EtherChannel
            |                         |
     Prevent L2 loops          Bundle physical
            |                  links together
     Select forwarding               |
       topology               Increase bandwidth
            |                  + redundancy
            └────────────┬────────────┘
                         ↓
                 Loop-free redundant
                  Layer 2 network
```

RSTP answers:

> **Which logical paths should be forwarding?**

EtherChannel answers:

> **Can several physical links behave as one logical path?**

That's the relationship worth remembering.

---

# CCNA Core Takeaway

If you're reviewing this from your phone before a lab or exam, these are the concepts I'd make sure you can explain without looking:

```text
EtherChannel = multiple physical links → one logical link

Port-Channel = logical interface representing the bundle

LAG = another name for a link aggregation group

STP sees the EtherChannel as one logical interface

EtherChannel provides:
    → Increased bandwidth
    → Redundancy

Load balancing occurs across flows

Same flow → same selected physical member

LACP:
    Active + Active  = YES
    Active + Passive = YES
    Passive + Passive = NO

PAgP:
    Desirable + Desirable = YES
    Desirable + Auto      = YES
    Auto + Auto            = NO

Static:
    On + On = YES

Member interfaces need compatible configurations

Layer 2 EtherChannel:
    switchports
    VLANs/trunks
    STP involved

Layer 3 EtherChannel:
    no switchport
    IP address on Port-Channel
    routing
```

And for troubleshooting, your first command should be one you already captured in the notes:

```text
show etherchannel summary
```

That gives you the quickest high-level view of the group, Port-Channel, protocol, and participating ports. 
