<div align="center">

# 🔗 EtherChannel with LACP — Four Links, One Logical Trunk

### Cisco Packet Tracer · Switching Series · IEEE 802.3ad Link Aggregation, Trunking and VTP

![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Protocol](https://img.shields.io/badge/Protocol-LACP%20(802.3ad)-orange?style=for-the-badge)
![Links](https://img.shields.io/badge/Bundled%20Links-4%20x%20FastEthernet-success?style=for-the-badge)
![Trunk](https://img.shields.io/badge/Trunk-802.1Q%20Native%2099-blueviolet?style=for-the-badge)
![VTP](https://img.shields.io/badge/VTP-Server%20%2B%20Client-yellow?style=for-the-badge)
![Switches](https://img.shields.io/badge/Switches-2%20x%20Catalyst%203560--24PS-informational?style=for-the-badge)
![Status](https://img.shields.io/badge/Lab-Completed%20%E2%9C%85-brightgreen?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-CCNA%20%2F%20CCNP%20SWITCH-darkred?style=for-the-badge)

**In the STP labs, parallel links between two switches meant one forwarding link and the rest blocked.**
EtherChannel bundles them into **one logical link**, so all four ports forward and STP sees a single link.

</div>

---

## 📑 Table of Contents

1. [Lab Objective](#-lab-objective)
2. [Topology](#-topology)
3. [Addressing and VLANs](#-addressing-and-vlans)
4. [Configuration](#-configuration)
5. [Verification Stage by Stage](#-verification-stage-by-stage)
6. [LACP Mode Matrix](#-lacp-mode-matrix)
7. [How LACP Works](#-how-lacp-works)
8. [Why EtherChannel](#-why-etherchannel)
9. [Commands Reference](#-commands-reference)
10. [Troubleshooting Guide](#-troubleshooting-guide)
11. [Key Takeaways](#-key-takeaways)
12. [Next Labs](#-next-labs)
13. [Author](#-author)

---

## 🎯 Lab Objective

| # | Question | Evidence |
|---|----------|----------|
| 1 | Do hosts in both VLANs communicate across the bundle? | `ping` tests |
| 2 | Did LACP form the bundle, and which side is active? | `show etherchannel port-channel` on S-1 and S-2 |
| 3 | Are all four ports bundled? | `show etherchannel summary` (flags `SU` and `P`) |
| 4 | Does the port-channel work as one trunk? | `show interfaces trunk` on Po1 |
| 5 | Did VTP carry the VLANs to the client switch? | `show vtp status` and `show vlan` |

---

## 🗺️ Topology

```text
   VLAN 10                                                      VLAN 10
 ┌──────────┐                                                 ┌──────────┐
 │   PC0    │                                                 │   PC2    │
 │ 10.1.1.3 │                                                 │ 10.1.1.2 │
 └────┬─────┘                                                 └────┬─────┘
      │ Fa0/1-10                                              Fa0/1-10 │
 ┌────┴──────────┐   ══ Fa0/21 ══════════════ Fa0/21 ══   ┌──────────┴────┐
 │      S-1      │   ══ Fa0/22 ══════════════ Fa0/22 ══   │      S-2      │
 │  3560-24PS    │   ══ Fa0/23 ══════════════ Fa0/23 ══   │  3560-24PS    │
 │ LACP ACTIVE   │   ══ Fa0/24 ══════════════ Fa0/24 ══   │ LACP PASSIVE  │
 │ VTP SERVER    │          Port-channel 1 (Po1)          │ VTP CLIENT    │
 └────┬──────────┘          802.1Q trunk, native 99       └──────────┬────┘
      │ Fa0/11-20                                           Fa0/11-20 │
 ┌────┴─────┐                                                 ┌──────┴───┐
 │   PC1    │                                                 │   PC3    │
 │ 20.1.1.3 │                                                 │ 20.1.1.2 │
 └──────────┘                                                 └──────────┘
   VLAN 20                                                      VLAN 20
```

> 📸 `![Topology](images/00-topology.png)`

| Device | Model | LACP Mode | VTP Mode |
|--------|-------|:---------:|:--------:|
| **S-1** | Catalyst 3560-24PS | **Active** | Server |
| **S-2** | Catalyst 3560-24PS | **Passive** | Client |

---

## 📋 Addressing and VLANs

| Host | VLAN | IP Address | Switch Ports |
|------|:----:|------------|:------------:|
| PC0 | 10 | 10.1.1.3 | S-1 Fa0/1-10 range |
| PC2 | 10 | 10.1.1.2 | S-2 Fa0/1-10 range |
| PC1 | 20 | 20.1.1.3 | S-1 Fa0/11-20 range |
| PC3 | 20 | 20.1.1.2 | S-2 Fa0/11-20 range |

| VLAN | Name | Access ports |
|:----:|------|--------------|
| 10 | `cisco` | Fa0/1 to Fa0/10 |
| 20 | `MS` | Fa0/11 to Fa0/20 |

---

## ⚙️ Configuration

### S-1 (LACP active, VTP server)

```bash
Switch(config)# hostname S-1

S-1(config)# vtp mode server
S-1(config)# vtp domain cisco
S-1(config)# vtp version 2

S-1(config)# vlan 10
S-1(config-vlan)# name cisco
S-1(config)# vlan 20
S-1(config-vlan)# name MS

S-1(config)# interface range fastEthernet 0/1-10
S-1(config-if-range)# switchport mode access
S-1(config-if-range)# switchport access vlan 10

S-1(config)# interface range fastEthernet 0/11-20
S-1(config-if-range)# switchport mode access
S-1(config-if-range)# switchport access vlan 20

S-1(config)# interface range fastEthernet 0/21-24
S-1(config-if-range)# channel-group 1 mode active

S-1(config)# interface port-channel 1
S-1(config-if)# switchport trunk encapsulation dot1q
S-1(config-if)# switchport mode trunk
S-1(config-if)# switchport trunk native vlan 99
S-1(config-if)# switchport trunk allowed vlan 1,10,20
```

### S-2 (LACP passive, VTP client)

```bash
Switch(config)# hostname S-2

S-2(config)# vtp mode client

S-2(config)# interface range fastEthernet 0/1-10
S-2(config-if-range)# switchport mode access
S-2(config-if-range)# switchport access vlan 10

S-2(config)# interface range fastEthernet 0/11-20
S-2(config-if-range)# switchport mode access
S-2(config-if-range)# switchport access vlan 20

S-2(config)# interface range fastEthernet 0/21-24
S-2(config-if-range)# channel-group 1 mode passive

S-2(config)# interface port-channel 1
S-2(config-if)# switchport trunk encapsulation dot1q
S-2(config-if)# switchport mode trunk
S-2(config-if)# switchport trunk native vlan 99
S-2(config-if)# switchport trunk allowed vlan 1,10,20
```

> The trunk settings are applied to the **port-channel interface**. The member ports inherit them, so you configure the trunk once per switch.

---

## 🔍 Verification Stage by Stage

### ✅ Stage 1 — Connectivity Across the Bundle

```text
C:\> ping 10.1.1.2                                  (from PC0, VLAN 10)
Reply from 10.1.1.2: bytes=32 time<1ms TTL=128   (x4)
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)

C:\> ping 20.1.1.2                                  (VLAN 20 test)
Reply from 20.1.1.2: bytes=32 time=4ms TTL=128
Reply from 20.1.1.2: bytes=32 time=7ms TTL=128
Reply from 20.1.1.2: bytes=32 time=8ms TTL=128
Reply from 20.1.1.2: bytes=32 time=6ms TTL=128
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

| Test | Result | Meaning |
|------|:------:|---------|
| VLAN 10, PC0 → PC2 | 0% loss, `<1ms` | VLAN 10 passes through the port-channel |
| VLAN 20, → PC3 | 0% loss | VLAN 20 passes through the port-channel |
| TTL 128 | unchanged | Layer 2 only, no routing involved |

> 💬 The topology shows **Active** on S-1 and **passive** on S-2.

> 📸 `![Stage 1a](images/01-ping-vlan10.png)` `![Stage 1b](images/02-ping-vlan20.png)`

---

### ✅ Stage 2 — S-1: Port-Channel Detail

```text
S-1# show etherchannel port-channel
                Channel-group listing:
Group: 1
----------
Port-channel: Po1    (Primary Aggregator)

Age of the Port-channel   = 00d:00h:16m:50s
Logical slot/port   = 2/1       Number of ports = 4
GC                  = 0x00000000      HotStandBy port = null
Port state          = Port-channel
Protocol            =   LACP
Port Security       = Disabled

Ports in the Port-channel:

Index   Load   Port     EC state        No of bits
------+------+------+------------------+-----------
  0     00     Fa0/22   Active             0
  0     00     Fa0/24   Active             0
  0     00     Fa0/23   Active             0
  0     00     Fa0/21   Active             0
Time since last port bundled:    00d:00h:08m:03s    Fa0/21
```

**🔎 Analysis**

| Field | Value | Meaning |
|-------|-------|---------|
| Protocol | **LACP** | The open IEEE standard (802.3ad) negotiated the bundle |
| Number of ports | **4** | Fa0/21, 22, 23, 24 are all in the bundle |
| EC state | **Active** | S-1 initiates LACP negotiation on every member |
| HotStandBy port | null | No spare link, all four carry traffic |

> 📸 `![Stage 2](images/03-s1-etherchannel-detail.png)`

---

### ✅ Stage 3 — S-1: Summary with Flags

```text
S-1# show etherchannel summary
Flags:  D - down        P - in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator
        ...
Number of channel-groups in use: 1
Number of aggregators:           1

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------
1      Po1(SU)           LACP   Fa0/21(P) Fa0/22(P) Fa0/23(P) Fa0/24(P)
```

| Flag | Meaning |
|:----:|---------|
| **S** (in `SU`) | Layer 2 port-channel |
| **U** (in `SU`) | In use |
| **P** (next to each port) | The port is bundled in the port-channel |

✅ `Po1(SU)` with all four ports marked `(P)` is the healthy result to look for.

> 📸 `![Stage 3](images/04-s1-etherchannel-summary.png)`

---

### ✅ Stage 4 — S-2: Port-Channel Detail

```text
S-2# show etherchannel port-channel
Port-channel: Po1    (Primary Aggregator)

Age of the Port-channel   = 00d:00h:18m:23s
Logical slot/port   = 2/1       Number of ports = 4
Port state          = Port-channel
Protocol            =   LACP

Index   Load   Port     EC state        No of bits
  0     00     Fa0/22   Passive            0
  0     00     Fa0/24   Passive            0
  0     00     Fa0/23   Passive            0
  0     00     Fa0/21   Passive            0
Time since last port bundled:    00d:00h:10m:06s    Fa0/21
```

**🔎 Analysis**

- **S-1 shows `Active`, S-2 shows `Passive`.** S-2 waits for LACP packets from S-1 and replies.
- One side being active is enough for the bundle to form.
- The same four ports (Fa0/21 to Fa0/24) are bundled on both switches.

> 📸 `![Stage 4](images/05-s2-etherchannel-detail.png)`

---

### ✅ Stage 5 — S-2: Summary with Flags

```text
S-2# show etherchannel summary
Number of channel-groups in use: 1
Number of aggregators:           1

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------
1      Po1(SU)           LACP   Fa0/21(P) Fa0/22(P) Fa0/23(P) Fa0/24(P)
```

✅ Both ends agree: **Po1 is a Layer 2 bundle, in use, running LACP, with all four ports bundled.**

> 📸 `![Stage 5](images/06-s2-etherchannel-summary.png)`

---

### ✅ Stage 6 — The Port-Channel Works as a Single Trunk

```text
S-1# show interfaces trunk                      S-2# show interfaces trunk
Port   Mode  Encapsulation  Status    Native    Port   Mode  Encapsulation  Status    Native
Po1    on    802.1q         trunking  99        Po1    on    802.1q         trunking  99

Port   Vlans allowed on trunk                   Port   Vlans allowed on trunk
Po1    10,20                                    Po1    10,20

Port   Vlans allowed and active in mgmt domain  Port   Vlans allowed and active in mgmt domain
Po1    10,20                                    Po1    10,20

Port   Vlans in spanning tree forwarding state  Port   Vlans in spanning tree forwarding state
Po1    10,20                                    Po1    10,20
```

**🔎 Analysis**

| Check | S-1 | S-2 | Meaning |
|-------|:---:|:---:|---------|
| Interface | Po1 | Po1 | **One** trunk interface instead of four |
| Encapsulation | 802.1q | 802.1q | Same on both ends |
| Native VLAN | 99 | 99 | Matches on both ends (a mismatch would cause STP and CDP errors) |
| VLANs forwarding | 10, 20 | 10, 20 | Both VLANs are in the forwarding state |

> 📸 `![Stage 6a](images/07-s1-trunk.png)` `![Stage 6b](images/08-s2-trunk.png)`

---

### ✅ Stage 7 — VTP: VLANs Created Once, Learned by the Client

```text
S-1# show vtp status                          S-2# show vtp status
VTP version running : 2                       VTP version running : 2
VTP Domain Name     : cisco                   VTP Domain Name     : cisco
VTP Operating Mode  : Server                  VTP Operating Mode  : Client
Existing VLANs      : 7                       Existing VLANs      : 7
Config Revision     : 5                       Config Revision     : 5
MD5 digest : 0x5D 0x40 0x13 0xFE ...          MD5 digest : 0x5D 0x40 0x13 0xFE ...
             0x93 0xE9 0x0B 0x72 ...                       0x93 0xE9 0x0B 0x72 ...
```

```text
S-1# show vlan  (same output on S-2)
VLAN Name       Status    Ports
1    default    active    Gig0/1, Gig0/2
10   cisco      active    Fa0/1 - Fa0/10
20   MS         active    Fa0/11 - Fa0/20
1002-1005       default VLANs
```

| Check | Result | Meaning |
|-------|:------:|---------|
| Domain, version, revision | identical | Both switches are in the same VTP state |
| MD5 digest | identical | **The VLAN database is the same** |
| VLAN 10 `cisco`, VLAN 20 `MS` | on both | Created on S-1, learned by S-2 |

> 📸 `![Stage 7a](images/09-s1-vtp.png)` `![Stage 7b](images/10-s2-vtp.png)` `![Stage 7c](images/11-s1-vlan.png)` `![Stage 7d](images/12-s2-vlan.png)`

---

## 🔀 LACP Mode Matrix

| S-1 | S-2 | Bundle forms? | Why |
|:---:|:---:|:-------------:|-----|
| **active** | **passive** | ✅ **Yes (this lab)** | Active side starts, passive side answers |
| active | active | ✅ Yes | Both start negotiation |
| passive | passive | ❌ No | Nobody starts, both wait |
| on | on | ✅ Yes | Static bundle, no protocol, no safety checks |
| on | active or passive | ❌ No | `on` does not speak LACP |

> ⚠️ Never mix `on` with a protocol mode. Also do not mix LACP (`active` and `passive`) with PAgP (`desirable` and `auto`): they are different protocols and will not form a bundle together.

---

## 🧠 How LACP Works

1. 📨 Switches exchange **LACPDUs** over every member port (default: every 30 seconds, or every 1 second in fast mode).
2. 🪪 Each LACPDU carries the **system priority and system MAC**, the **port priority and port number**, and the **operational key** that describes the port's settings.
3. 🤝 Ports with the same key on both ends are bundled together into one aggregator.
4. ⚖️ Traffic is **distributed per flow** across the member links using a hash (by default of source or destination MAC or IP). One flow stays on one link, so frames are never reordered.
5. 🔁 If a member link fails, LACP removes it from the bundle and the others carry on without an STP change.

**Requirements for a port to join the bundle**

| Setting | Must match on all members |
|---------|---------------------------|
| Speed and duplex | ✅ |
| Access VLAN or trunk mode | ✅ |
| Native VLAN and allowed VLANs | ✅ |
| Switchport mode (L2 or L3) | ✅ |

---

## 🚀 Why EtherChannel

| Without EtherChannel | With EtherChannel |
|----------------------|-------------------|
| STP sees 4 parallel links and **blocks 3** | STP sees **one** logical link, nothing is blocked |
| Usable bandwidth: 100 Mbps | Aggregate bandwidth: up to **4 x 100 Mbps** |
| A link failure forces STP to recalculate | A member failure is absorbed by the bundle |
| Four trunks to configure | **One** port-channel to configure |

> ℹ️ Each *single* flow is still limited to the speed of one member link (100 Mbps here). The extra bandwidth benefits many flows at once.

---

## 🛠️ Commands Reference

```bash
! ---- Build the bundle ----
interface range fastEthernet 0/21-24
 channel-group 1 mode active          ! or: passive
interface port-channel 1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 1,10,20

! ---- Verify ----
show etherchannel summary
show etherchannel port-channel
show etherchannel detail
show etherchannel load-balance
show interfaces port-channel 1
show interfaces trunk
show spanning-tree
show vtp status
show vlan brief

! ---- Tune ----
port-channel load-balance src-dst-mac
lacp system-priority 100
```

---

## 🧯 Troubleshooting Guide

| Symptom | Likely cause | Check |
|---------|--------------|-------|
| Ports show `(I)` stand-alone | Other side not configured, or both sides `passive` | `show etherchannel summary` on both |
| Ports show `(s)` suspended | Mismatch in speed, duplex, VLAN or trunk settings | `show etherchannel detail`, compare member ports |
| Po1 shows `(SD)` | Port-channel down | Check cabling and member status |
| Trunk does not carry a VLAN | Missing in the allowed list or not created | `show interfaces trunk`, `show vlan` |
| Native VLAN mismatch messages | Different native VLAN on the two ends | `show interfaces trunk` on both |

---

## 🎓 Key Takeaways

1. 🔗 **EtherChannel bundles several physical links into one logical link.** Here Fa0/21 to Fa0/24 became Po1.
2. 🌐 **LACP is the open standard (IEEE 802.3ad).** It works between different vendors, unlike Cisco-only PAgP.
3. 🤝 **Active + passive is enough.** S-1 started the negotiation and S-2 answered.
4. ✅ **Read the flags:** `Po1(SU)` and `(P)` on every member means a healthy bundle.
5. 🛠️ **Configure the trunk on the port-channel interface**, not on each member port.
6. 🧩 **Settings must match on both ends:** native VLAN 99 and allowed VLANs were the same on S-1 and S-2.
7. 🌳 **STP sees one link.** No member port is blocked, so you use all the bandwidth.
8. 📡 **VTP and EtherChannel work together.** The VLANs were created once on the server and learned by the client over the bundle.

---

## 🚀 Next Labs

- [ ] **PAgP** (Cisco proprietary) with `desirable` and `auto`
- [ ] Static EtherChannel with `mode on`, and what happens when it is mixed with LACP
- [ ] **Failure test:** shut down one member port and watch the ping and `show etherchannel summary`
- [ ] **Load balancing:** compare `src-mac`, `src-dst-ip` and others with `show etherchannel load-balance`
- [ ] Capture **`show spanning-tree`** to prove that no member port is blocked
- [ ] **Layer 3 EtherChannel** between multilayer switches

---

## 👨‍💻 Author

<div align="center">

**Maaz Khan**
CCNA-Certified Network and NOC Engineer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-maazkhanms-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/maazkhanms)
[![GitHub](https://img.shields.io/badge/GitHub-maazkhanms-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/maazkhanms)

⭐ If this lab helped you, give the repo a star!

`#CCNA` `#CCNP` `#EtherChannel` `#LACP` `#LinkAggregation` `#VTP` `#Switching` `#CiscoPacketTracer`

</div>
