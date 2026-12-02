# Build & Compile Options

**Language:** English · [简体中文](../zh-Hans/build-options.md) · [繁體中文](../zh-Hant/build-options.md)

[Back to README](../../README.md)

## Feature switches (IN_*) and defaults

| Switch | Default | Description |
|--------|---------|-------------|
| `IN_ACL` | On (TRUE) | Access control lists: rule lists, binding, rule add/delete, UDF matching and counters |
| `IN_FDB` | On (TRUE) | FDB forwarding table: MAC entry add/delete/lookup, aging, learning control, learning limits and reserved/multicast entries |
| `IN_IGMP` | On (TRUE) | IGMP/MLD multicast snooping: mode, static groups, join/leave, version and multicast groups |
| `IN_LEAKY` | On (TRUE) | Leaky control: forced forwarding of unicast/multicast/ARP under congestion |
| `IN_LED` | On (TRUE) | LED indicator control pattern |
| `IN_MIB` | On (TRUE) | MIB statistics: port/10G port statistics, counters, status and CPU keep |
| `IN_MIRROR` | On (TRUE) | Port mirroring: analyzer port, ingress/egress mirroring and analyzer configuration |
| `IN_MISC` | On (TRUE) | Miscellaneous: ARP/PPPoE/EAPOL/LLDP, CPU port, interrupts, global MAC and unknown-frame filtering |
| `IN_PORTCONTROL` | On (TRUE) | Port control: duplex/speed/auto-negotiation, flow control, EEE, loopback and cable diagnostics, power on/off, WoL, frame size/MTU, source filtering and per-port counters |
| `IN_PORTVLAN` | On (TRUE) | Port-based VLAN: ingress/egress rules, default VID, QinQ, VLAN translation, port isolation, TPID and tag propagation |
| `IN_QOS` | On (TRUE) | Quality of service: scheduling mode, priority mapping, queues, buffers, remarking and QoS mode |
| `IN_RATE` | On (TRUE) | Rate control: port/queue/ACL rate limiting, storm suppression, policer and shaper |
| `IN_STP` | On (TRUE) | Spanning Tree Protocol (STP) port state |
| `IN_VLAN` | On (TRUE) | 802.1Q VLAN table: create/delete/update, member ports, FID, learning status and LAN/WAN configuration |
| `IN_REDUCED_ACL` | Off (FALSE) | Reduced ACL |
| `IN_COSMAP` | On (TRUE) | COS mapping: DSCP/802.1p to priority/drop precedence/queue mapping and egress remarking |
| `IN_IP` | On (TRUE) | IP protocol: L3 interfaces, host/network routes, ARP, source guard, WCMP, MTU/MAC and default routes |
| `IN_NAT` | On (TRUE) | Network Address Translation: NAT/NAPT/flow entries, status, hash, public/private addresses and sessions |
| `IN_TRUNK` | On (TRUE) | Link aggregation: group configuration, hash mode, manual members and failover |
| `IN_QM` | On (TRUE) | Queue management: priority classification, queues, hashing, CPU code, admission control and buffer thresholds |
| `IN_FLOW` | On (TRUE) | Flow table: flow entries, aging, management flows, tuple lookup, host flows and counters |
| `IN_SEC` | On (TRUE) | Security parsing: L2/L3/L4 field parsing and exposure control, tunnel parsing |
| `IN_NAT_HELPER` | Conditional | NAT helper (enabled only when HNAT_FEATURE=enable) |
| `IN_INTERFACECONTROL` | On (TRUE) | Interface control: MAC/PHY mode, FX100 control and MAC 06 exchange |
| `IN_MACBLOCK` | Off (FALSE) | MAC block |
| `IN_VSI` | On (TRUE) | Virtual Switch Interface: VSI ID allocation, port/VLAN binding, members, learning and counters |
| `IN_CTRLPKT` | On (TRUE) | Control packets: Ethernet type, FDB, application profiles and tunnel decapsulation |
| `IN_SERVCODE` | On (TRUE) | Service code: configuration, loop check, port service code and AthTag |
| `IN_RSS_HASH` | On (TRUE) | RSS receive-side hash (IPv4/IPv6) configuration |
| `IN_PPPOE` | On (TRUE) | PPPoE support |
| `IN_BM` | On (TRUE) | Buffer management: control, port group mapping, group buffers, reserved buffers, thresholds and counters |
| `IN_SHAPER` | On (TRUE) | Shaper: port/flow/queue shaping, time slots, tokens, IPG compensation and control |
| `IN_POLICER` | On (TRUE) | Policer: port/ACL entries, time slots, counters, FCS compensation and priority remapping |
| `IN_PTP` | On (TRUE) | Precision Time Protocol (IEEE 1588): clock, timestamps, grandmaster mode, frequency adjustment, PPS, triggers and capture |
| `IN_SFP` | On (TRUE) | SFP/SFP+ modules: identity, vendor, wavelength, diagnostic thresholds and real-time data, alarms |
| `IN_VPORT` | On (TRUE) | Virtual ports: physical port mapping and state check |
| `IN_TUNNEL` | On (TRUE) | Tunnels: interfaces, encap/decap rules, tunnel IDs, ECN, UDF, keys and counters |
| `IN_VXLAN` | On (TRUE) | VXLAN / VXLAN-GPE entries and GPE protocol configuration |
| `IN_GENEVE` | On (TRUE) | Geneve tunnel entries |
| `IN_MAPT` | On (TRUE) | MAP-T: decapsulation control, rule entries and enablement |
| `IN_TUNNEL_PROGRAM` | On (TRUE) | Tunnel programming: entries, configuration and UDF |
| `IN_ATHTAG` | On (TRUE) | Atheros tag: priority/port mapping and RX/TX handling |

## Global build variables

| Variable | Default | Description |
|----------|---------|-------------|
| `KERNEL_MODE` | `TRUE` | Kernel mode; in OpenWrt it switches to user mode when SWITCH_SSDK_MODE=user (note the source typo "FLASE") |
| `FAL` | `TRUE` | Include the Forwarding Adaptation Layer |
| `CHIP_TYPE` | `ISISC` | Target chip: ATHENA/GARUDA/SHIVA/HORUS/ISIS/ISISC/ALL_CHIP; OpenWrt passes HPPE/CPPE/MP by SoC |
| `UK_IF` | `TRUE` | User-kernel interface |
| `UK_IOCTL` | `TRUE` | User-kernel communication based on ioctl |
| `UK_MINOR_DEV` | `254` | User-kernel device minor number |
| `API_LOCK` | `FALSE` | API locking (links pthread when enabled) |
| `REG_ACCESS_SPEEDUP` | `FALSE` | Register access speedup (ISIS only) |
| `DEBUG_ON` | `FALSE` | Debug switch; adds -g when enabled |
| `OS` | `linux` | Target operating system |
| `VERSION` | `3.1.0` | Shell version |

## How to change options

Edit the `config` file (or override variables on the `make` command line). Setting `IN_X=TRUE` makes `make/linux_opt.mk` pass `-DIN_X` to the compiler, which enables the matching `#ifdef IN_X` blocks. Setting it to `FALSE` (or leaving it undefined) excludes the feature. In an OpenWrt/lean build, pass the variables through the package Makefile or the target make flags.
