# QCA SSDK Shell Guide

**Language:** English · [简体中文](README.zh-Hans.md) · [繁體中文](README.zh-Hant.md)

> A complete, tri-lingual command reference and build guide for the Qualcomm SSDK interactive shell (`ssdk_sh`), shipped together with the kernel switch driver and shell source code.

**On this page:** [Command Reference](docs/en/command-reference.md) · [Build & Compile Options](docs/en/build-options.md)

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Repository Layout](#repository-layout)
- [Quick Start](#quick-start)
- [Command Syntax](#command-syntax)
- [Parameters and Data Types](#parameters-and-data-types)
- [Build](#build)
- [Persistence](#persistence)
- [Module Navigation](#module-navigation)

## Overview

`ssdk_sh` is the interactive command-line shell shipped with the Qualcomm Switch Software Development Kit (SSDK). It runs in user space and talks to the in-kernel SSDK switch driver through ioctl, so it can directly read and write hardware tables of the switch ASIC: ports, VLANs, the forwarding database, ACL, QoS, queues, tunnels, and more. It is mainly used for low-level debugging, register access and problem isolation.

It is not a one-shot Unix tool but a layered, interactive shell with its own prompt, help, completion and history. Commands are organized as **command → object → action → parameters**.

## Features

- 42 top-level commands and 1026 command actions
- Context-sensitive `?` help and Tab completion
- Interactive, one-shot and batch (`run`) modes
- Case-insensitive parsing; decimal and `0x` hex numbers
- Per-module detailed explanation and copy-paste examples
- Full feature/compile-option table with documented defaults
- Bundled kernel driver (`qca-ssdk`) and shell (`ssdk-shell`) source

## Repository Layout

```
qca-ssdk-shell-guide/
├── README.md / README.zh-Hans.md / README.zh-Hant.md   # tri-lingual entry pages
├── docs/
│   ├── en/        command-reference.md, build-options.md
│   ├── zh-Hans/   command-reference.md, build-options.md
│   └── zh-Hant/   command-reference.md, build-options.md
├── source/
│   ├── ssdk-shell/    # the ssdk_sh user-space shell source
│   └── qca-ssdk/      # the in-kernel switch driver source
├── LICENSE
└── NOTICE
```

## Quick Start

Start the interactive shell:

```
ssdk_sh
```

The banner and prompt look like:

```
SSDK Init OK!
 Welcome to SSDK Shell version: <version>, at <build_date>.
dev0@qca>
```

One-shot mode runs a single command and exits:

```
ssdk_sh port linkstatus get 1
```

Batch mode executes a command file and writes a result file:

```
run <cmd_file> <result_file>
```

Exit with `quit` or `q`.

## Command Syntax

Nearly all commands follow a fixed three-level structure:

```
<command> <object> <action> [parameters...]
```

- **command** — functional module, e.g. `port`, `vlan`, `fdb`.
- **object** — the configurable object inside the module, e.g. `duplex`, `speed`, `entry`.
- **action** — what to do with the object, e.g. `get`, `set`, `add`, `del`.
- **parameters** — positional arguments of the action.

Example: `port duplex set 1 full` sets port 1 to full duplex.

General rules:

- Tokens are separated by spaces; the command buffer holds up to 1024 bytes and 192 arguments.
- Command/object/action names and enum keywords are **case-insensitive**.
- Numbers are decimal by default; a leading `0x` selects hexadecimal (`16` == `0x10`).
- `?` gives context-sensitive help at any level; **Tab** completes the current word.
- The last 20 commands are kept in history, browsed with the up/down arrows.
- `Ctrl+C` clears the current line.

## Parameters and Data Types

- **port_id** — physical port number (decimal); the keyword `null` means unspecified.
- **portmap (pbmp)** — multiple ports separated by commas, e.g. `0,1,2,3`; a 32-bit bitmap value such as `0x1f` is also accepted; `null` means empty.
- **MAC address** — note the **hyphen** separator (not colons): `00-03-7f-12-34-56`.
- **VLAN ID** — decimal integer, typically 1–4094.
- **Boolean / confirmation** — `yes`/`y`, `no`/`n`; generic switches are `enable`/`disable`.
- **Structures** — when an argument is a structure, the shell prompts for each field as `name(default):`. Press Enter to accept the default, type a value, or use `help`/`quit`. In one-shot/batch mode the fields are read in order and the keyword `default` keeps a field's default value.

Common enum keywords:

| Type | Keywords |
|------|----------|
| duplex | `half` / `full` |
| speed | `10` `100` `1000` `2500` `5000` `10000` (Mbps) |
| scheduler | `sp` / `wrr` / `mix` / `mixplus` |
| QoS source | `da` / `up` / `dscp` / `port` / `flow` |
| storm | `unicast` / `multicast` / `broadcast` |
| STP state | `disable` `block` `listen` `learn` `forward` |
| MAC command | `forward` / `drop` / `cpycpu` / `rdtcpu` |
| 802.1Q mode | `disable` / `secure` / `check` / `fallback` |
| egress mode | `unmodified` `untagged` `tagged` `hybrid` `untouched` |
| mirror direction | `both` / `ingress` / `egress` |

## Build

The shell is built by the top-level `Makefile`, which includes `config` and the make fragments under `make/`. A native build:

```
cd source/ssdk-shell
make
```

For an OpenWrt/lean cross build, the package Makefile invokes the build with the toolchain and target variables:

```
make TOOL_PATH=<toolchain>/bin SYS_PATH=<linux-dir> TOOLPREFIX=<cross>- \
     KVER=<kernel-version> ARCH=<arch>
```

Key build variables and all feature switches (`IN_*`) with their defaults are documented on the
[Build & Compile Options](docs/en/build-options.md) page. Most features are enabled by default; `IN_REDUCED_ACL` and `IN_MACBLOCK` are off, and `IN_NAT_HELPER` is enabled only when `HNAT_FEATURE=enable`.

## Persistence

Writes through `ssdk_sh` program hardware registers and tables directly. They take effect immediately but are **lost after reboot**. To persist them, place the commands in a boot script or let the network management layer (e.g. netifd/DSA) apply them.

## Module Navigation

- [`port`](docs/en/command-reference.md#port) — Port control: duplex/speed/auto-negotiation, flow control, EEE, loopback and cable diagnostics, power on/off, WoL, frame size/MTU, source filtering and per-port counters
- [`vlan`](docs/en/command-reference.md#vlan) — 802.1Q VLAN table: create/delete/update, member ports, FID, learning status and LAN/WAN configuration
- [`portVlan`](docs/en/command-reference.md#portvlan) — Port-based VLAN: ingress/egress rules, default VID, QinQ, VLAN translation, port isolation, TPID and tag propagation
- [`fdb`](docs/en/command-reference.md#fdb) — FDB forwarding table: MAC entry add/delete/lookup, aging, learning control, learning limits and reserved/multicast entries
- [`acl`](docs/en/command-reference.md#acl) — Access control lists: rule lists, binding, rule add/delete, UDF matching and counters
- [`qos`](docs/en/command-reference.md#qos) — Quality of service: scheduling mode, priority mapping, queues, buffers, remarking and QoS mode
- [`igmp`](docs/en/command-reference.md#igmp) — IGMP/MLD multicast snooping: mode, static groups, join/leave, version and multicast groups
- [`leaky`](docs/en/command-reference.md#leaky) — Leaky control: forced forwarding of unicast/multicast/ARP under congestion
- [`mirror`](docs/en/command-reference.md#mirror) — Port mirroring: analyzer port, ingress/egress mirroring and analyzer configuration
- [`rate`](docs/en/command-reference.md#rate) — Rate control: port/queue/ACL rate limiting, storm suppression, policer and shaper
- [`sec`](docs/en/command-reference.md#sec) — Security parsing: L2/L3/L4 field parsing and exposure control, tunnel parsing
- [`stp`](docs/en/command-reference.md#stp) — Spanning Tree Protocol (STP) port state
- [`mib`](docs/en/command-reference.md#mib) — MIB statistics: port/10G port statistics, counters, status and CPU keep
- [`led`](docs/en/command-reference.md#led) — LED indicator control pattern
- [`cosmap`](docs/en/command-reference.md#cosmap) — COS mapping: DSCP/802.1p to priority/drop precedence/queue mapping and egress remarking
- [`misc`](docs/en/command-reference.md#misc) — Miscellaneous: ARP/PPPoE/EAPOL/LLDP, CPU port, interrupts, global MAC and unknown-frame filtering
- [`ip`](docs/en/command-reference.md#ip) — IP protocol: L3 interfaces, host/network routes, ARP, source guard, WCMP, MTU/MAC and default routes
- [`flow`](docs/en/command-reference.md#flow) — Flow table: flow entries, aging, management flows, tuple lookup, host flows and counters
- [`nat`](docs/en/command-reference.md#nat) — Network Address Translation: NAT/NAPT/flow entries, status, hash, public/private addresses and sessions
- [`trunk`](docs/en/command-reference.md#trunk) — Link aggregation: group configuration, hash mode, manual members and failover
- [`interface`](docs/en/command-reference.md#interface) — Interface control: MAC/PHY mode, FX100 control and MAC 06 exchange
- [`vsi`](docs/en/command-reference.md#vsi) — Virtual Switch Interface: VSI ID allocation, port/VLAN binding, members, learning and counters
- [`qm`](docs/en/command-reference.md#qm) — Queue management: priority classification, queues, hashing, CPU code, admission control and buffer thresholds
- [`ctrlpkt`](docs/en/command-reference.md#ctrlpkt) — Control packets: Ethernet type, FDB, application profiles and tunnel decapsulation
- [`servcode`](docs/en/command-reference.md#servcode) — Service code: configuration, loop check, port service code and AthTag
- [`rsshash`](docs/en/command-reference.md#rsshash) — RSS receive-side hash (IPv4/IPv6) configuration
- [`policer`](docs/en/command-reference.md#policer) — Policer: port/ACL entries, time slots, counters, FCS compensation and priority remapping
- [`shaper`](docs/en/command-reference.md#shaper) — Shaper: port/flow/queue shaping, time slots, tokens, IPG compensation and control
- [`bm`](docs/en/command-reference.md#bm) — Buffer management: control, port group mapping, group buffers, reserved buffers, thresholds and counters
- [`debug`](docs/en/command-reference.md#debug) — Debug: PHY/switch/PSGMII register read/write, fields, ACL dump, device reset and self-test
- [`device`](docs/en/command-reference.md#device) — Device ID and PPE capacity and other device-level information
- [`ptp`](docs/en/command-reference.md#ptp) — Precision Time Protocol (IEEE 1588): clock, timestamps, grandmaster mode, frequency adjustment, PPS, triggers and capture
- [`sfp`](docs/en/command-reference.md#sfp) — SFP/SFP+ modules: identity, vendor, wavelength, diagnostic thresholds and real-time data, alarms
- [`vport`](docs/en/command-reference.md#vport) — Virtual ports: physical port mapping and state check
- [`tunnel`](docs/en/command-reference.md#tunnel) — Tunnels: interfaces, encap/decap rules, tunnel IDs, ECN, UDF, keys and counters
- [`vxlan`](docs/en/command-reference.md#vxlan) — VXLAN / VXLAN-GPE entries and GPE protocol configuration
- [`geneve`](docs/en/command-reference.md#geneve) — Geneve tunnel entries
- [`mapt`](docs/en/command-reference.md#mapt) — MAP-T: decapsulation control, rule entries and enablement
- [`tunnelprogram`](docs/en/command-reference.md#tunnelprogram) — Tunnel programming: entries, configuration and UDF
- [`athtag`](docs/en/command-reference.md#athtag) — Atheros tag: priority/port mapping and RX/TX handling
- [`help`](docs/en/command-reference.md#help) — Help entry
- [`quit`](docs/en/command-reference.md#quit) — Exit the shell

---

## Donate

**English:** If you would like to donate to me:

**简体中文：** 如果你想捐赠支持我：

**繁體中文：** 如果你想捐贈支持我：

- USDT (BEP20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- USDT (TRC20): `TCcHxQaE9As3a2nUBPYXXgue4HsPeHot8s`
- USDT (ERC20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- HKD (FPS): Bank `930 EPAYLINKS TECHNOLOGY CO., LIMITED`; Account `ricklou2@outlook.com`
