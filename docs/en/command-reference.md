# Command Reference

**Language:** English · [简体中文](../zh-Hans/command-reference.md) · [繁體中文](../zh-Hant/command-reference.md)

[Back to README](../../README.md)

## Module navigation

[port](#port) · [vlan](#vlan) · [portVlan](#portvlan) · [fdb](#fdb) · [acl](#acl) · [qos](#qos) · [igmp](#igmp) · [leaky](#leaky) · [mirror](#mirror) · [rate](#rate) · [sec](#sec) · [stp](#stp) · [mib](#mib) · [led](#led) · [cosmap](#cosmap) · [misc](#misc) · [ip](#ip) · [flow](#flow) · [nat](#nat) · [trunk](#trunk) · [interface](#interface) · [vsi](#vsi) · [qm](#qm) · [ctrlpkt](#ctrlpkt) · [servcode](#servcode) · [rsshash](#rsshash) · [policer](#policer) · [shaper](#shaper) · [bm](#bm) · [debug](#debug) · [device](#device) · [ptp](#ptp) · [sfp](#sfp) · [vport](#vport) · [tunnel](#tunnel) · [vxlan](#vxlan) · [geneve](#geneve) · [mapt](#mapt) · [tunnelprogram](#tunnelprogram) · [athtag](#athtag) · [help](#help) · [quit](#quit)

## port

*Compile guard: `IN_PORTCONTROL`*

`port` is the module with the most objects. It manages every attribute of a physical port: speed and duplex, auto-negotiation and advertised abilities, MAC-PHY interface and media mode, the Atheros header, flow control and back pressure, EEE, loopbacks and cable diagnostics, power on/off and reset, WoL, frame size/MTU, promiscuous and source filtering, and per-port counters. Use it to troubleshoot negotiation, force speed/duplex, toggle EEE, or run loopback and cable tests. Writes hit the hardware directly and take effect immediately but are lost after reboot; persist them with a boot script if needed.

**Examples**

Check whether port 1 has link：

```
port linkstatus get 1
```

Show the current duplex mode of port 1：

```
port duplex get 1
```

Show the current speed of port 1：

```
port speed get 1
```

Show the link state of all ports at once：

```
port ptslinkstatus get
```

Force port 1 to 1G full duplex: set speed then duplex：

```
port speed set 1 1000
```

(cont.) set full duplex：

```
port duplex set 1 full
```

Restart auto-negotiation on port 1：

```
port autoNeg restart 1
```

Disable EEE on port 1 (when debugging EEE-related packet loss)：

```
port Ieee8023az set 1 disable
```

Enable flow control on port 1：

```
port flowCtrl set 1 enable
```

Run cable diagnostics on port 1 (0 usually means all pairs)：

```
port cdt run 1 0
```

Set the maximum frame size of port 1 to 9000：

```
port frameMaxSize set 1 9000
```

Read the counters of port 1：

```
port counter get 1
```

**Full command list**

**duplex**

- `port duplex get <port_id>` — get duplex mode of a port
- `port duplex set <port_id> <half|full>` — set duplex mode of a port

**speed**

- `port speed get <port_id>` — get speed mode of a port
- `port speed set <port_id> <10|100|1000|2500|5000|10000>` — set speed mode of a port

**autoAdv**

- `port autoAdv get <port_id>` — get auto-negotiation advertisement of a port
- `port autoAdv set <port_id> <cap_bitmap>` — set auto-negotiation advertisement of a port

**autoNeg**

- `port autoNeg get <port_id>` — get auto-negotiation status of a port
- `port autoNeg enable <port_id>` — enable auto-negotiation of a port
- `port autoNeg restart <port_id>` — restart auto-negotiation process of a port

**header**

- `port header set <port_id> <enable|disable>` — set atheros header/tag status of a port
- `port header get <port_id>` — get atheros header/tag status of a port

**txhdr**

- `port txhdr set <port_id> <noheader|onlymanagement|allframe>` — set tx frame atheros header/tag status of a port
- `port txhdr get <port_id>` — get tx frame atheros header/tag status of a port

**rxhdr**

- `port rxhdr set <port_id> <noheader|onlymanagement|allframe>` — set rx frame atheros header/tag status of a port
- `port rxhdr get <port_id>` — get rx frame atheros header/tag status of a port

**hdrtype**

- `port hdrtype set <enable|disable> <type 0x-0xffff>` — set atheros header/tag type
- `port hdrtype get` — get atheros header/tag type

**flowCtrl**

- `port flowCtrl set <port_id> <enable|disable>` — set flow control status of a port
- `port flowCtrl get <port_id>` — get flow control status of a port

**flowCtrlforcemode**

- `port flowCtrlforcemode set <port_id> <enable|disable>` — set flow control force mode of a port
- `port flowCtrlforcemode get <port_id>` — get flow control force mode of a port

**powersave**

- `port powersave set <port_id> <enable|disable>` — set powersave status of a port
- `port powersave get <port_id>` — get powersave status of a port

**hibernate**

- `port hibernate set <port_id> <enable|disable>` — set hibernate status of a port
- `port hibernate get <port_id>` — get hibernate status of a port

**cdt**

- `port cdt run <port_id> <mdi_pair>` — run cable diagnostic test of a port

**txmacstatus**

- `port txmacstatus set <port_id> <enable|disable>` — set txmac status of a port
- `port txmacstatus get <port_id>` — get txmac status of a port

**rxmacstatus**

- `port rxmacstatus set <port_id> <enable|disable>` — set rxmac status of a port
- `port rxmacstatus get <port_id>` — get rxmac status of a port

**txfcstatus**

- `port txfcstatus set <port_id> <enable|disable>` — set tx flow control status of a port
- `port txfcstatus get <port_id>` — get tx flow control status of a port

**rxfcstatus**

- `port rxfcstatus set <port_id> <enable|disable>` — set rx flow control status of a port
- `port rxfcstatus get <port_id>` — get rx flow control status of a port

**bpstatus**

- `port bpstatus set <port_id> <enable|disable>` — set back pressure status of a port
- `port bpstatus get <port_id>` — get back pressure status of a port

**linkforcemode**

- `port linkforcemode set <port_id> <enable|disable>` — set link force mode of a port
- `port linkforcemode get <port_id>` — get link force mode of a port

**linkstatus**

- `port linkstatus get <port_id>` — get link status of a port

**macLoopback**

- `port macLoopback set <port_id> <enable|disable>` — set mac level loop back mode of port
- `port macLoopback get <port_id>` — get mac level loop back mode of port

**ptslinkstatus**

- `port ptslinkstatus get` — get link status of all ports

**congedrop**

- `port congedrop set <port_id> <queue_id> <enable|disable>` — set congestion drop of port queue
- `port congedrop get <port_id> <queue_id>` — get congestion drop of port queue

**ringfcthres**

- `port ringfcthres set <ring_id:0-7 for port0, 8-15 for port5> <on_thres> <off_thres>` — set ring flow ctrl threshold
- `port ringfcthres get <ring_id:0-7 for port0, 8-15 for port5>` — get ring flow ctrl threshold

**ptfcthres**

- `port ptfcthres set <port_id> <on_thres> <off_thres>` — set port flow ctrl threshold
- `port ptfcthres get <port_id>` — get port flow ctrl threshold

**ringfcstatus**

- `port ringfcstatus get <ring_id:0-7 for port0, 8-15 for port5>` — get ring backpressure status

**ringunion**

- `port ringunion set <enable/disable>` — set ring union for port0 and port5
- `port ringunion get` — get ring union for port0 and port5

**ringfcen**

- `port ringfcen set <ring_id:0-7 for port0, 8-15 for port5> <enable/disable>` — set ring flow contrl config for port0 and port5
- `port ringfcen get <ring_id:0-7 for port0, 8-15 for port5>` — get ring flow contrl config for port0 and port5

**Ieee8023az**

- `port Ieee8023az set <port_id> <enable|disable>` — set 8023az status of a port
- `port Ieee8023az get <port_id>` — get 8023az status of a port

**crossover**

- `port crossover set <port_id> <auto|mdi|mdix>` — set crossover mode of a port
- `port crossover get <port_id>` — get crossover mode of a port
- `port crossover status <port_id>` — get current crossover status of a port

**preferMedium**

- `port preferMedium set <port_id> <copper|fiber>` — set prefer medium of a combo port
- `port preferMedium get <port_id>` — get prefer medium of a combo port

**mediumType**

- `port mediumType get <port_id>` — get current medium status of a combo port

**fiberMode**

- `port fiberMode set <port_id> <100fx|1000bx |10g_r>` — set fiber mode of a combo fiber port
- `port fiberMode get <port_id>` — get fiber mode of a combo fiber port

**localLoopback**

- `port localLoopback set <port_id> <enable|disable>` — set local loopback of a port
- `port localLoopback get <port_id>` — get local loopback of a port

**remoteLoopback**

- `port remoteLoopback set <port_id> <enable|disable>` — set remote loopback of a port
- `port remoteLoopback get <port_id>` — get remote loopback of a port

**reset**

- `port reset set <port_id>` — reset phy of a port

**poweroff**

- `port poweroff set <port_id>` — power off phy of a port

**poweron**

- `port poweron set <port_id>` — power on phy of a port

**magicFrameMac**

- `port magicFrameMac set <port_id> <mac_address>` — set magic frame mac address  of a port
- `port magicFrameMac get <port_id>` — get magic frame mac address  of a port

**phyId**

- `port phyId get <port_id>` — get phy id of a port

**wolstatus**

- `port wolstatus set <port_id> <enable|disable>` — set wol status of a port
- `port wolstatus get <port_id>` — get wol status of a port

**interfaceMode**

- `port interfaceMode set <port_id> <psgmii_baset|psgmii_bx1000|psgmii_fx100|psgmii_amdet|sgmii_baset|qsgmii"
            "|usxgmii|sgmii_plus|10gbase_r |sgmii_fiber|psgmii_fiber|auto|interfacemode_max>` — set interface mode of phy
- `port interfaceMode get <port_id>` — get interface mode of phy
- `port interfaceMode apply` — apply interface mode
- `port interfaceMode status <port_id>` — get current interface mode of phy

**interface3az**

- `port interface3az set <port_id> <enable/disable>` — set interface and phy 3az info
- `port interface3az get <port_id>` — get interface and phy 3az info

**promiscmode**

- `port promiscmode set <port_id> <enable|disable>` — set port promisc mode
- `port promiscmode get <port_id>` — get port promisc mode

**mtu**

- `port mtu set` — set port mtu value
- `port mtu get` — get port mtu value

**mru**

- `port mru set` — set port mru value
- `port mru get` — get port mru value

**mtucfg**

- `port mtucfg set` — set port mtu cfg
- `port mtucfg get` — get port mtu cfg

**mrumtu**

- `port mrumtu set` — set port mru and mtu
- `port mrumtu get` — get port mru and mtu

**srcfilter**

- `port srcfilter set <port_id> <enable|disable>` — set port source filter bypass
- `port srcfilter get <port_id>` — get port source filter bypass

**frameMaxSize**

- `port frameMaxSize get <port_id>` — get port frame max size
- `port frameMaxSize set <port_id> <frame_max_size>` — set port frame max size

**eeecfg**

- `port eeecfg set <port_id>` — set interface eee info
- `port eeecfg get <port_id>` — get interface eee info

**srcfiltercfg**

- `port srcfiltercfg set <port_id>` — set port source filter configure
- `port srcfiltercfg get <port_id>` — get port source filter configure

**switchportloopback**

- `port switchportloopback set <port_id>` — set switch port loopback
- `port switchportloopback get <port_id>` — get switch port loopback

**port8023ah**

- `port port8023ah set <port_id>` — set port 8023ah
- `port port8023ah get <port_id>` — get port 8023ah

**cnt_cfg**

- `port cnt_cfg set <port_id> <cnt_cfg>` — set counter config of port
- `port cnt_cfg get <port_id>` — get counter config of port

**counter**

- `port counter get <port_id>` — get counter of port
- `port counter flush <port_id>` — flush counter of port

**combolinkstatus**

- `port combolinkstatus get <port_id>` — get link status of a combo port

**erppowermode**

- `port erppowermode set <port_id> <0:active|1:low_power>` — set port erp power mode

---

## vlan

*Compile guard: `IN_VLAN`*

`vlan` manages the 802.1Q VLAN table itself: create or delete a VLAN, update the member bitmap, find and iterate entries, set the forwarding database ID (FID), add/remove member ports with a tag mode (tagged/untagged/unmodified), control per-VLAN learning, and set the LAN/WAN role. It deals with the global VLAN entries, while how a port handles tags is handled by `portVlan`. After creating a VLAN you usually also need member ports and port-VLAN rules for traffic to flow.

**Examples**

Create VLAN 100：

```
vlan entry create 100
```

Check whether VLAN 100 exists and view its content：

```
vlan entry find 100
```

Add port 1 to VLAN 100 as tagged：

```
vlan member add 100 1 tagged
```

Add port 2 to VLAN 100 as untagged：

```
vlan member add 100 2 untagged
```

Remove port 3 from VLAN 100：

```
vlan member del 100 3
```

Disable address learning on VLAN 100：

```
vlan learnsts set 100 disable
```

List all VLAN entries：

```
vlan entry show
```

Delete VLAN 100：

```
vlan entry del 100
```

**Full command list**

**entry**

- `vlan entry create <vlan_id>` — create a VLAN entry
- `vlan entry del <vlan_id>` — delete a VLAN entry
- `vlan entry update <vlan_id> <member_bitmap> <0>` — update port member of a VLAN entry
- `vlan entry find <vlan_id>` — find a VLAN entry by VLAN id
- `vlan entry next <vlan_id>` — find next VLAN entry by VLAN id
- `vlan entry append` — append a VLAN entry
- `vlan entry flush` — flush all VLAN entries
- `vlan entry show` — show whole VLAN entries

**fid**

- `vlan fid set <vlan_id> <fid>` — set VLAN entry fid
- `vlan fid get <vlan_id>` — get VLAN entry fid

**member**

- `vlan member add <vlan_id> <port_id> <unmodified|untagged|tagged>` — add VLAN entry member
- `vlan member del <vlan_id> <port_id>` — del VLAN entry member

**learnsts**

- `vlan learnsts set <vlan_id> <enable|disable>` — set VLAN entry learn status
- `vlan learnsts get <vlan_id>` — get VLAN entry learn status

**lan_wan_cfg**

- `vlan lan_wan_cfg set` — set lan & wan configuration
- `vlan lan_wan_cfg get` — get lan & wan configuration

---

## portVlan

*Compile guard: `IN_PORTVLAN`*

`portVlan` manages VLAN behavior on the port side and is the core of port partitioning, QinQ and translation. On ingress you set the check strictness (disable/secure/check/fallback) and the admitted frame types (all/tagged/untagged); on egress you decide tag handling (unmodified/untagged/tagged/hybrid/untouched). It also covers default CVID/SVID, forced VID, TPID, priority and tag propagation, VLAN translation (including advanced translation), QinQ mode and roles, port isolation (isol/isol_group), ingress/egress filters and virtual port groups. Use it for port-based VLANs, double tags, VLAN mapping and port isolation.

**Examples**

Show the ingress VLAN check mode of port 1：

```
portVlan ingress get 1
```

Set ingress of port 1 to secure checking：

```
portVlan ingress set 1 secure
```

Show the egress tag mode of port 1：

```
portVlan egress get 1
```

Set egress of port 1 to untagged：

```
portVlan egress set 1 untagged
```

Set the default CVID of port 1 to 100：

```
portVlan defaultCVid set 1 100
```

Admit only tagged frames on port 1：

```
portVlan invlan set 1 admit_tagged
```

Set the QinQ role of port 1 to edge：

```
portVlan qinqRole set 1 edge
```

Show the isolation control of port 1：

```
portVlan isol get 1
```

Show the VLAN translation miss action of port 1：

```
portVlan translationmissaction get 1
```

**Full command list**

**ingress**

- `portVlan ingress get <port_id>` — get ingress VLAN mode of a port
- `portVlan ingress set <port_id> <disable|secure|check|fallback>` — set ingress VLAN mode of a port

**egress**

- `portVlan egress get <port_id>` — get egress VLAN mode of a port
- `portVlan egress set <port_id> <unmodified|untagged|tagged|hybrid|untouched>` — set egress VLAN mode of a port

**member**

- `portVlan member add <port_id> <memport_id>` — add a member to the port based VLAN of a port
- `portVlan member del <port_id> <memport_id>` — delete a member from the port based VLAN of a port
- `portVlan member update <port_id> <port_bitmap>` — update members of the port based VLAN of a port
- `portVlan member get <port_id>` — get members of the port based VLAN of a port

**forceVid**

- `portVlan forceVid set <port_id> <enable|disable>` — set VLAN id enforcement status of a port
- `portVlan forceVid get <port_id>` — get VLAN id enforcement status of a port

**forceMode**

- `portVlan forceMode set <port_id> <enable|disable>` — set port based VLAN enforcement status of a port
- `portVlan forceMode get <port_id>` — get port based VLAN enforcement status of a port

**sVlanTPID**

- `portVlan sVlanTPID set <tpid>` — set service VLAN tpid
- `portVlan sVlanTPID get` — get service VLAN tpid

**invlan**

- `portVlan invlan set <port_id> <admit_all|admit_tagged|admit_untagged>` — set port invlan mode
- `portVlan invlan get <port_id>` — get port invlan mode

**tlsMode**

- `portVlan tlsMode set <port_id> <enable|disable>` — set TLS mode
- `portVlan tlsMode get <port_id>` — get TLS mode

**priPropagation**

- `portVlan priPropagation set <port_id> <enable|disable>` — set priority propagation
- `portVlan priPropagation get <port_id>` — get priority propagation

**defaultSVid**

- `portVlan defaultSVid set <port_id> <vlan_id>` — set default SVID
- `portVlan defaultSVid get <port_id>` — get default SVID

**defaultCVid**

- `portVlan defaultCVid set <port_id> <vlan_id>` — set default CVID
- `portVlan defaultCVid get <port_id>` — get default CVID

**vlanPropagation**

- `portVlan vlanPropagation set <port_id> <disable|clone|replace>` — set vlan propagation
- `portVlan vlanPropagation get <port_id>` — get vlan propagation

**translation**

- `portVlan translation add <port_id>` — add vlan translation
- `portVlan translation del <port_id>` — del vlan translation
- `portVlan translation get <port_id>` — get vlan translation
- `portVlan translation iterate <port_id> <iterator>` — iterate vlan translation tables

**qinqMode**

- `portVlan qinqMode set <ctag|stag>` — set qinq mode
- `portVlan qinqMode get` — get qinq mode

**qinqRole**

- `portVlan qinqRole set <port_id> <edge|core>` — set qinq role
- `portVlan qinqRole get <port_id>` — get qinq role

**macvlanxlt**

- `portVlan macvlanxlt set <port_id> <enable|disable>` — set mac vlan xlt status
- `portVlan macvlanxlt get <port_id>` — set mac vlan xlt status

**netiso**

- `portVlan netiso set <enable|disable>` — enable public/private net isolate
- `portVlan netiso get` — get public/private net isolate status

**egbypass**

- `portVlan egbypass set <enable|disable>` — enable egress translation filter bypass
- `portVlan egbypass get` — get the status of egress translation filter bypass

**ptvrfid**

- `portVlan ptvrfid set <port_id> <vrf_id>` — set port VRF ID
- `portVlan ptvrfid get <port_id>` — get port VRF ID

**globalqinqmode**

- `portVlan globalqinqmode set` — set global qinq mode
- `portVlan globalqinqmode get` — get global qinq mode

**ptqinqmode**

- `portVlan ptqinqmode set <port_id>` — set port qinq mode
- `portVlan ptqinqmode get <port_id>` — get port qinq mode

**intpid**

- `portVlan intpid set` — set ingress tpid
- `portVlan intpid get` — get ingress tpid

**egtpid**

- `portVlan egtpid set` — set egress tpid
- `portVlan egtpid get` — get egress tpid

**ingressfilter**

- `portVlan ingressfilter set <port_id>` — set port ingress filter
- `portVlan ingressfilter get <port_id>` — get port ingress filter

**defaultvlantag**

- `portVlan defaultvlantag set <port_id> <all|ingress|egress>` — set port default vlan tag
- `portVlan defaultvlantag get <port_id> <all|ingress|egress>` — get port default vlan tag

**tagpropagation**

- `portVlan tagpropagation set <port_id> <all|ingress|egress>` — set port tag propagation
- `portVlan tagpropagation get <port_id> <all|ingress|egress>` — get port tag propagation

**egmode**

- `portVlan egmode set <port_id>` — set port egress vlan mode
- `portVlan egmode get <port_id>` — get port egress vlan mode

**translationmissaction**

- `portVlan translationmissaction set <port_id> <forward|drop|cpycpu|rdtcpu>` — set port xlt miss command
- `portVlan translationmissaction get <port_id>` — get port xlt miss command

**vsiegmode**

- `portVlan vsiegmode set <vsi> <port_id> <untagged/tagged/unmodified/untouched>` — set a vsi port egress tag
- `portVlan vsiegmode get <vsi> <port_id>` — get a vsi port egress tag

**vsiegmodeen**

- `portVlan vsiegmodeen set <port_id> <enable|disable>` — set port vlan tag vsi egress mode enable or not
- `portVlan vsiegmodeen get <port_id>` — get port vlan tag vsi egress mode enable or not

**translationAdv**

- `portVlan translationAdv add <port_id> <ingress|egress>` — add a vlan translation entry based on port and direction
- `portVlan translationAdv del <port_id> <ingress|egress>` — del a vlan translation entry based on port and direction
- `portVlan translationAdv getfirst <port_id> <ingress|egress>` — get first vlan entry based on port and direction
- `portVlan translationAdv getnext <port_id> <ingress|egress>` — get next vlan entry based on port and direction
- `portVlan translationAdv show <port_id> <1:ingress|2:egress>` — get all vlan entries based on port and direction

**counter**

- `portVlan counter set <cnt_index>` — clean up port vlan counter
- `portVlan counter get <cnt_index>` — get port vlan counter

**vpgroup**

- `portVlan vpgroup set <port_id> <ingress|egress> <vpgroup>` — set vpgroup of vport
- `portVlan vpgroup get <port_id> <ingress|egress>` — get vpgroup of vport

**isol**

- `portVlan isol set <port_id> <isol_ctrl>` — set isolation control of port
- `portVlan isol get <port_id>` — get isolation control of port

**isol_group**

- `portVlan isol_group set <group_id> <group_bmp>` — set isolation group member
- `portVlan isol_group get <group_id>` — get isolation group member

**egressfilter**

- `portVlan egressfilter set <port_id> <filter_cmd>` — set port egress filter
- `portVlan egressfilter get <port_id>` — get port egress filter

---

## fdb

*Compile guard: `IN_FDB`*

`fdb` manages the Layer-2 forwarding database (MAC address table). You can add/delete/find a single static or dynamic entry, flush the whole table or by port, iterate the hardware and software tables, set aging time and aging control, control per-port and global learning, configure learning limits and the exceed action, manage reserved entries (resventry), per-port MAC limits and the RFS table. Use it when a MAC cannot be learned, addresses move unexpectedly, you need a static MAC binding, or you want to limit MAC counts on a port. The fdbentry structure is entered field by field (MAC, FID, destination port, static flag, etc.).

**Examples**

Show the whole FDB table (hardware table)：

```
fdb entry show 0
```

Add a static FDB entry (then fill fields one by one)：

```
fdb entry add
```

Find a specific FDB entry (enter match fields)：

```
fdb entry find
```

Flush all dynamic FDB entries (0 = dynamic only)：

```
fdb entry flush 0
```

Flush all FDB entries on port 1：

```
fdb portEntry flush 1 1
```

Show the global aging time：

```
fdb ageTime get
```

Disable address learning on port 1：

```
fdb portLearn set 1 disable
```

Show the learning limit of port 1：

```
fdb ptlearnlimit get 1
```

Show the exceed action of port 1 learning：

```
fdb ptlearnexceedcmd get 1
```

**Full command list**

**entry**

- `fdb entry add` — add a FDB entry
- `fdb entry del` — delete a FDB entry
- `fdb entry flush <0:dynamic only|1:dynamic and static>` — flush all FDB entries
- `fdb entry show <0:hardware table, 1: software table>` — show whole FDB entries
- `fdb entry find` — find a FDB entry
- `fdb entry iterate <iterator>` — iterate all FDB entries
- `fdb entry extendnext` — find next FDB entry in extend mode
- `fdb entry extendfirst` — find first FDB entry in extend mode
- `fdb entry transfer <old port_id> <new port_id> <fid>` — transfer port info in FDB entry

**portEntry**

- `fdb portEntry flush <port_id> <0:dynamic only|1:dynamic and static>` — flush all FDB entries by a port

**firstEntry**

- `fdb firstEntry find` — find the first FDB entry

**nextEntry**

- `fdb nextEntry find` — find next FDB entry

**portLearn**

- `fdb portLearn set <port_id> <enable|disable>` — set FDB entry learning status of a port
- `fdb portLearn get <port_id>` — get FDB entry learning status of a port

**ptLearnCtrl**

- `fdb ptLearnCtrl set <port_id> <enable|disable> <forward|drop|cpycpu|rdtcpu>` — set new address learning and forward
- `fdb ptLearnCtrl get <port_id>` — get new address learning and forward

**ptStationMove**

- `fdb ptStationMove set <port_id> <enable|disable> <forward|drop|cpycpu|rdtcpu>` — set station move learning and forward
- `fdb ptStationMove get <port_id>` — get station move learning and forward

**ageCtrl**

- `fdb ageCtrl set <enable|disable>` — set FDB entry aging status
- `fdb ageCtrl get` — get FDB entry aging status

**learnCtrl**

- `fdb learnCtrl set <enable|disable>` — set FDB entry learn status
- `fdb learnCtrl get` — get FDB entry learn status

**vlansmode**

- `fdb vlansmode set <ivl|svl>` — set FDB vlan search mode
- `fdb vlansmode get` — get FDB vlan search mode

**ageTime**

- `fdb ageTime set <time:s>` — set FDB entry aging time
- `fdb ageTime get` — get FDB entry aging time

**ptlearncounter**

- `fdb ptlearncounter get <port_id>` — get port FDB entry learn counter

**ptlearnlimit**

- `fdb ptlearnlimit set <port_id> <enable|disable> <limitcounter>` — set port FDB entry learn limit
- `fdb ptlearnlimit get <port_id>` — get port FDB entry learn limit

**ptlearnexceedcmd**

- `fdb ptlearnexceedcmd set <port_id> <forward|drop|cpycpu|rdtcpu>` — set port forwarding cmd when exceed learn limit
- `fdb ptlearnexceedcmd get <port_id>` — get port forwarding cmd when exceed learn limit

**learnlimit**

- `fdb learnlimit set <enable|disable> <limitcounter>` — set FDB entry learn limit
- `fdb learnlimit get` — get FDB entry learn limit

**learnexceedcmd**

- `fdb learnexceedcmd set <forward|drop|cpycpu|rdtcpu>` — set forwarding cmd when exceed learn limit
- `fdb learnexceedcmd get` — get forwarding cmd when exceed learn limit

**resventry**

- `fdb resventry add` — add a reserve FDB entry
- `fdb resventry del` — delete reserve a FDB entry
- `fdb resventry find` — find a reserve FDB entry
- `fdb resventry iterate <iterator>` — iterate all reserve FDB entries
- `fdb resventry show` — show whole resv FDB entries

**ptLearnstatic**

- `fdb ptLearnstatic set <port_id> <enable|disable>` — set FDB entry learning static status of a port

**ptLearnStatic**

- `fdb ptLearnStatic get <port_id>` — get FDB entry learning static status of a port

**port**

- `fdb port add <fid> <macaddr> <port_id>` — add one port to a FDB entry
- `fdb port del <fid> <macaddr> <port_id>` — del one port from a FDB entry

**fdbrfs**

- `fdb fdbrfs set` — add a FDB rfs
- `fdb fdbrfs del` — delete a FDB rfs

**ptmaclimitctrl**

- `fdb ptmaclimitctrl set <port_id>` — set port maclimit ctrl
- `fdb ptmaclimitctrl get <port_id>` — get port maclimit ctrl

**fidEntry**

- `fdb fidEntry flush <fid> <0:dynamic only|1:dynamic and static>` — flush all FDB entries by a fid

---

## acl

*Compile guard: `IN_ACL`*

`acl` implements hardware access control lists. First create an ACL list (with a priority) and bind it to an object such as a port and direction, then add rules to the list (the rule structure is entered field by field for match conditions and actions); you can activate/deactivate rules and query hits. It also supports UDF (user-defined field) matching: use udfprofile to configure extraction based on L2/L3/L4 offsets, plus source-filter status, MAC entries and rule counters. Use it to filter, mirror or send frames to the CPU by five-tuple or packet fields.

**Examples**

Create ACL list 1 with priority 10：

```
acl list create 1 10
```

Bind list 1 (direction 0, object type 0, object index 1)：

```
acl list bind 1 0 0 1
```

Add a rule to list 1 (then enter fields)：

```
acl rule add 1 1 1
```

Activate a rule in list 1：

```
acl rule active 1 1 1
```

Deactivate a rule in list 1：

```
acl rule deactive 1 1 1
```

Show the global ACL status：

```
acl status get
```

Show the ACL rule counter (entry index 1)：

```
acl counter get 1
```

Destroy ACL list 1：

```
acl list destroy 1
```

**Full command list**

**list**

- `acl list create <list_id> <priority>` — create an ACL list
- `acl list destroy <list_id>` — destroy an ACL list
- `acl list bind <list_id> <0-0:direction> <0-0:objtype> <objindex>` — bind an ACL list to a port
- `acl list unbind <list_id> <0-0:direction> <0-0:objtype> <objindex>` — unbind an ACL list from a port

**rule**

- `acl rule add <list_id> <rule_id> <rule_nr>` — add ACL rules to an ACL list
- `acl rule del <list_id> <rule_id> <rule_nr>` — delete ACL rules from an ACL list
- `acl rule query <list_id> <rule_id>` — query a ACL rule
- `acl rule active <list_id> <rule_id> <rule_nr>` — active ACL rules in an ACL list
- `acl rule deactive <list_id> <rule_id> <rule_nr>` — deactive ACL rules in an ACL list

**srcfiltersts**

- `acl srcfiltersts set <rule_id> <enable|disable>` — set status of ACL rules source filter
- `acl srcfiltersts get <rule_id>` — get status of ACL rules source filter

**status**

- `acl status set <enable|disable>` — set status of ACL engine
- `acl status get` — get status of ACL engine

**udfprofile**

- `acl udfprofile set <port_id> <l2/l2snap/l3/l3plus/l4> <offset> <length>` — set port udf profile
- `acl udfprofile get <port_id> <l2/l2snap/l3/l3plus/l4>` — get port udf profile

**udf**

- `acl udf set <non-ip/ipv4/ipv6> <0-3> <l2/l3/l4> <offset>` — set udf
- `acl udf get <non-ip/ipv4/ipv6> <0-3>` — get udf

**udfprofileEntry**

- `acl udfprofileEntry add <profile_id>` — add a udf profile entry
- `acl udfprofileEntry del <profile_id>` — del a udf profile entry
- `acl udfprofileEntry getfirst <profile_id>` — get first udf profile entry
- `acl udfprofileEntry getnext <profile_id>` — get next udf profile entry
- `acl udfprofileEntry show <profile_id>` — show all acl udfprofile entry

**udfprofilecfg**

- `acl udfprofilecfg set <profile_id> <0-3> <l2/l3/l4> <offset>` — set udfprofile cfg
- `acl udfprofilecfg get <profile_id> <0-3>` — get udfprofile cfg

**vpgroup**

- `acl vpgroup set <vport_id> <vport_type> <vpgroup_id>` — set vpgroup
- `acl vpgroup get <vport_id> <vport_type>` — get vpgroup

**macentry**

- `acl macentry set <entry>` — set mac entry

**counter**

- `acl counter get <entry_index>` — get acl counter

---

## qos

*Compile guard: `IN_QOS`*

`qos` manages quality of service and queue scheduling. You can set the global/port scheduling mode (sp strict priority, wrr weighted round robin, mix/mixplus hybrid), configure transmit buffer counts and RED drop, map 802.1p (up) or DSCP to queues, choose the port QoS priority source (da/up/dscp/flow) and default priority, configure queue remarking, map PCP/DSCP/flow to cosmap, and use hierarchical schedulers (qscheduler), ring queues and port queue resources. Use it to differentiate traffic priority, guarantee low-latency services or shape a traffic class.

**Examples**

Show the global scheduling mode：

```
qos schMode get
```

Set global scheduling to WRR (queue weights 0,1,2,3)：

```
qos schMode set wrr 0,1,2,3
```

Map 802.1p priority 5 to queue 3：

```
qos up2q set 5 3
```

Map DSCP 46 to queue 3：

```
qos dscp2q set 46 3
```

Show the QoS priority source of port 1：

```
qos ptMode get 1 up
```

Set the default 802.1p priority of port 1 to 0：

```
qos ptDefaultUp set 1 0
```

Show the scheduling mode of port 1：

```
qos ptschMode get 1
```

Show the available queues of port 1：

```
qos portqueues get 1
```

**Full command list**

**schMode**

- `qos schMode set <sp|wrr|mix|mix_plus> <q0,q1,q3,q4>` — set traffic scheduling mode
- `qos schMode get` — get traffic scheduling mode

**qTxBufSts**

- `qos qTxBufSts set <port_id> <enable|disable>` — set queue tx buffer counting status of a port
- `qos qTxBufSts get <port_id>` — get queue tx buffer counting status of a port

**qTxBufNr**

- `qos qTxBufNr set <port_id> <queueid:0-3> <number:0-120>` — set queue tx buffer number
- `qos qTxBufNr get <port_id> <queueid:0-3>` — get queue tx buffer number

**ptTxBufSts**

- `qos ptTxBufSts set <port_id> <enable|disable>` — set port tx buffer counting status of a port
- `qos ptTxBufSts get <port_id>` — get port tx buffer counting status of a port

**ptRedEn**

- `qos ptRedEn set <port_id> <enable|disable>` — set status of port wred of a port
- `qos ptRedEn get <port_id>` — get status of port wred of a port

**ptTxBufNr**

- `qos ptTxBufNr set <port_id> <number:0-504>` — set port tx buffer number
- `qos ptTxBufNr get <port_id>` — get port tx buffer number

**ptRxBufNr**

- `qos ptRxBufNr set <port_id> <number:0-120> <react_num:0-64>` — set port rx buffer number
- `qos ptRxBufNr get <port_id>` — get port rx buffer number

**up2q**

- `qos up2q set <up:0-7> <queueid:0-3>` — set user priority to queue mapping
- `qos up2q get <up:0-7>` — get user priority to queue mapping

**dscp2q**

- `qos dscp2q set <dscp:0-63> <queueid:0-3>` — set dscp to queue mapping
- `qos dscp2q get <dscp:0-63>` — get dscp to queue mapping

**ptMode**

- `qos ptMode set <port_id> <da|up|dscp| flow> <enable|disable>` — set Qos mode of a port
- `qos ptMode get <port_id> <da|up|dscp| flow>` — get Qos mode of a port

**ptModePri**

- `qos ptModePri set <port_id> <da|up|dscp| flow> <priority:0-3>` — set the priority of Qos modes of a port
- `qos ptModePri get <port_id> <da|up|dscp| flow>` — get the priority of Qos modes of a port

**ptDefaultUp**

- `qos ptDefaultUp set <port_id> <up:0-7>` — set default user priority for received frames of a port
- `qos ptDefaultUp get <port_id>` — get default user priority for received frames of a port

**ptschMode**

- `qos ptschMode set <port_id> <sp|wrr|mix|mixplus> <q0,q1,q2,q3,q4,q5>` — set port traffic scheduling mode
- `qos ptschMode get <port_id>` — get port traffic scheduling mode

**ptDefaultSpri**

- `qos ptDefaultSpri set <port_id> <spri:0-7>` — set default stag priority for received frames of a port
- `qos ptDefaultSpri get <port_id>` — get default stag priority for received frames of a port

**ptDefaultCpri**

- `qos ptDefaultCpri set <port_id> <cpri:0-7>` — set default ctag priority for received frames of a port
- `qos ptDefaultCpri get <port_id>` — get default ctag priority for received frames of a port

**ptFSpriSts**

- `qos ptFSpriSts set <port_id> <enable|disable>` — set port force Stag priority status for received frames of a port
- `qos ptFSpriSts get <port_id>` — get port force Stag priority status for received frames of a port

**ptFCpriSts**

- `qos ptFCpriSts set <port_id> <enable|disable>` — set port force Ctag priority status for received frames of a port
- `qos ptFCpriSts get <port_id>` — get port force Ctag priority status for received frames of a port

**ptQuRemark**

- `qos ptQuRemark set <port_id> <queue_id> <table_id> <enable|disable>` — set egress queue based remark
- `qos ptQuRemark get <port_id> <queue_id>` — get egress queue based remark

**ptgroup**

- `qos ptgroup set <port_id> <group>` — set port group
- `qos ptgroup get <port_id>` — get port group

**ptpriprece**

- `qos ptpriprece set <port_id>` — set port priority precedence

**ptPriprece**

- `qos ptPriprece get <port_id>` — get port priority precedence

**ptremark**

- `qos ptremark set <port_id> <remark>` — set port remark
- `qos ptremark get <port_id>` — get port remark

**pcpmap**

- `qos pcpmap set <group_id> <pcp> <cosmap>` — set pcp map
- `qos pcpmap get <group_id> <pcp>` — get pcp map

**flowmap**

- `qos flowmap set <group_id> <flow> <cosmap>` — set flow map
- `qos flowmap get <group_id> <flow>` — get flow map

**dscpmap**

- `qos dscpmap set <group_id> <dscp> <cosmap>` — set dscp map
- `qos dscpmap get <group_id> <dscp>` — get dscp map

**qscheduler**

- `qos qscheduler set <node_id> <level> <port_id> <scheduler>` — set queue scheduler
- `qos qscheduler get <node_id> <level>` — get queue scheduler

**ringqueue**

- `qos ringqueue set <ring_id> <queue_bmp>` — set ring queue map
- `qos ringqueue get <ring_id>` — get ring queue map

**portqueues**

- `qos portqueues get <port_id>` — get queues belong to port

**dequeue**

- `qos dequeue get <queue_id>` — dequeue control get
- `qos dequeue set <queue_id> <ctrl>` — dequeue control set

**portscheduler**

- `qos portscheduler reset <port_id>` — reset queue scheduler config

**schedulerresource**

- `qos schedulerresource get <port_id>` — get port scheduler resource

---

## igmp

*Compile guard: `IN_IGMP`*

`igmp` manages IGMP/MLD multicast snooping. You can enable per-port snooping, set the multicast packet action (forward/drop/copy or redirect to CPU), control join/leave handling, specify router ports (rp), set dynamic creation, static groups, leaky and IGMPv3, multicast queues, per-port learning limits and exceed actions, and maintain multicast group entries with multi. Use it to deliver multicast only to subscribed ports and avoid multicast flooding.

**Examples**

Enable IGMP snooping on port 1：

```
igmp mode set 1 enable
```

Show the snooping status of port 1：

```
igmp mode get 1
```

Show the global multicast packet action：

```
igmp cmd get
```

Set the multicast packet action to forward：

```
igmp cmd set forward
```

Set router ports to 0,1：

```
igmp rp set 0,1
```

Enable dynamic group creation：

```
igmp createStatus set enable
```

Show all multicast groups：

```
igmp multi show
```

Enable IGMPv3 support：

```
igmp version3 set enable
```

**Full command list**

**mode**

- `igmp mode set <port_id> <enable|disable>` — set IGMP/MLD snooping status of a port
- `igmp mode get <port_id>` — get port IGMP/MLD snooping status

**cmd**

- `igmp cmd set <forward|drop|cpycpu|rdtcpu>` — set IGMP/MLD frames forwarding command
- `igmp cmd get` — get IGMP/MLD frames forwarding command

**portJoin**

- `igmp portJoin set <port_id> <enable|disable>` — set IGMP/MLD hardware joining status
- `igmp portJoin get <port_id>` — get IGMP/MLD hardware joining status

**portLeave**

- `igmp portLeave set <port_id> <enable|disable>` — set IGMP/MLD hardware leaving status
- `igmp portLeave get <port_id>` — get IGMP/MLD hardware leaving status

**rp**

- `igmp rp set <port_bit_map>` — set IGMP/MLD router ports
- `igmp rp get` — get IGMP/MLD router ports

**createStatus**

- `igmp createStatus set <enable|disable>` — set IGMP/MLD ability for creating entry
- `igmp createStatus get` — get IGMP/MLD ability for creating entry

**static**

- `igmp static set <enable|disable>` — set IGMP/MLD static status for creating entry
- `igmp static get` — get IGMP/MLD static status for creating entry

**leaky**

- `igmp leaky set <enable|disable>` — set IGMP/MLD leaky status for creating entry
- `igmp leaky get` — get IGMP/MLD leaky status for creating entry

**version3**

- `igmp version3 set <enable|disable>` — set IGMP v3/MLD v2 status for creating entry
- `igmp version3 get` — get IGMP v3/MLD v2 status for creating entry

**queue**

- `igmp queue set <enable|disable> <queue_id>` — set IGMP/MLD queue status for creating entry
- `igmp queue get` — get IGMP/MLD queue status for creating entry

**ptlearnlimit**

- `igmp ptlearnlimit set <port_id> <enable|disable> <limitcounter>` — set port Multicast entry learn limit
- `igmp ptlearnlimit get <port_id>` — get port Multicast entry learn limit

**ptlearnexceedcmd**

- `igmp ptlearnexceedcmd set <port_id> <forward|drop|cpycpu|rdtcpu>` — set port forwarding cmd when exceed multicast learn limit
- `igmp ptlearnexceedcmd get <port_id>` — get port forwarding cmd when exceed multicast learn limit

**multi**

- `igmp multi set <entry>` — set igmp/mld entry
- `igmp multi clear <entry>` — clear igmp/mld entry
- `igmp multi show` — show all igmp/mld entry

---

## leaky

*Compile guard: `IN_LEAKY`*

`leaky` controls leaky behavior, i.e. whether certain packets bypass normal flow control and are forced through when buffers are congested. You can set the global leaky dimension (port-level or fdb-level) for unicast (ucMode) and multicast (mcMode), plus ARP leaky and per-port unicast/multicast leaky switches. Use it to ensure key packets (such as ARP) are not dropped under congestion, or conversely to enforce strict flow control.

**Examples**

Show the global unicast leaky mode：

```
leaky ucMode get
```

Set global unicast leaky to port level：

```
leaky ucMode set port
```

Show the global multicast leaky mode：

```
leaky mcMode get
```

Enable ARP leaky on port 1：

```
leaky arpMode set 1 enable
```

Show the ARP leaky status of port 1：

```
leaky arpMode get 1
```

Enable unicast leaky on port 1：

```
leaky ptUcMode set 1 enable
```

Show the multicast leaky status of port 1：

```
leaky ptMcMode get 1
```

**Full command list**

**ucMode**

- `leaky ucMode set <port|fdb>` — set unicast packets leaky mode
- `leaky ucMode get` — get unicast packets leaky mode

**mcMode**

- `leaky mcMode set <port|fdb>` — set multicast packets leaky mode
- `leaky mcMode get` — get multicast packets leaky mode

**arpMode**

- `leaky arpMode set <port_id> <enable|disable>` — set arp packets leaky mode
- `leaky arpMode get <port_id>` — get arp packets leaky mode

**ptUcMode**

- `leaky ptUcMode set <port_id> <enable|disable>` — set unicast packets leaky status of a port
- `leaky ptUcMode get <port_id>` — get unicast packets leaky status of a port

**ptMcMode**

- `leaky ptMcMode set <port_id> <enable|disable>` — set multicast packets leaky status of a port
- `leaky ptMcMode get <port_id>` — get multicast packets leaky status of a port

---

## mirror

*Compile guard: `IN_MIRROR`*

`mirror` configures port mirroring. First set the analyzer port (the destination port connected to the capture device), then enable ingress (ptIngress) and egress (ptEgress) mirroring on the mirrored ports, and use analyCfg to select the overall mirror direction (both/ingress/egress). Use it to capture frames sent and received on a port for analysis without affecting traffic.

**Examples**

Show the current analyzer port：

```
mirror analyPt get
```

Set port 5 as the analyzer port：

```
mirror analyPt set 5
```

Enable ingress mirroring on port 1：

```
mirror ptIngress set 1 enable
```

Enable egress mirroring on port 1：

```
mirror ptEgress set 1 enable
```

Show the overall mirror direction configuration：

```
mirror analyCfg get
```

Set the overall mirror direction to both：

```
mirror analyCfg set both
```

Show the ingress mirroring status of port 1：

```
mirror ptIngress get 1
```

**Full command list**

**analyPt**

- `mirror analyPt set <port_id>` — set mirror analysis port
- `mirror analyPt get` — get mirror analysis port

**ptIngress**

- `mirror ptIngress set <port_id> <enable|disable>` — set ingress mirror status of a port
- `mirror ptIngress get <port_id>` — get ingress mirror status of a port

**ptEgress**

- `mirror ptEgress set <port_id> <enable|disable>` — set egress mirror status of a port
- `mirror ptEgress get <port_id>` — get egress mirror status of a port

**analyCfg**

- `mirror analyCfg set <both|ingress|egress>` — set analysis configure
- `mirror analyCfg get <both|ingress|egress>` — get analysis configure

---

## rate

*Compile guard: `IN_RATE`*

`rate` manages rate limiting and shaping. You can set per-port ingress/egress limits (ptIngress/ptEgress, in kbps), queue egress limits (qEgress), storm suppression (stormCtrl for unicast/multicast/broadcast with stormCtrlRate in packets per second), port/queue/ACL policers and shapers, plus added rate bytes and global flow enablement. Use it to cap port bandwidth, suppress broadcast storms or rate-limit specific queue/ACL traffic.

**Examples**

Show the egress limit of port 1：

```
rate ptEgress get 1
```

Set the egress limit of port 1 to 100000 kbps and enable it：

```
rate ptEgress set 1 100000 enable
```

Show the ingress limit of port 1：

```
rate ptIngress get 1
```

Enable broadcast storm suppression on port 1：

```
rate stormCtrl set 1 broadcast enable
```

Show the broadcast storm suppression status of port 1：

```
rate stormCtrl get 1 broadcast
```

Set the storm suppression rate of port 1 (packets/s)：

```
rate stormCtrlRate set 1 1000
```

Show the egress limit of queue 0 on port 1：

```
rate qEgress get 1 0
```

Show the shaper status of port 1：

```
rate portshaper get 1
```

**Full command list**

**qEgress**

- `rate qEgress set <port_id> <queueid:0-3> <speed:(kbps)> <enable|disable>` — set egress rate limit of a queue
- `rate qEgress get <port_id> <queueid:0-3>` — get egress rate limit of a queue

**ptEgress**

- `rate ptEgress set <port_id> <speed:(kbps)> <enable|disable>` — set egress rate limit of a port
- `rate ptEgress get <port_id>` — get egress rate limit of a port

**ptIngress**

- `rate ptIngress set <port_id> <speed:(kbps)> <enable|disable>` — set ingress rate limit of a port
- `rate ptIngress get <port_id>` — get ingress rate limit of a port

**stormCtrl**

- `rate stormCtrl set <port_id> <unicast|multicast|broadcast> <enable|disable>` — set storm control status of a particular frame type
- `rate stormCtrl get <port_id> <unicast|multicast|broadcast>` — get storm control status of a particular frame type

**stormCtrlRate**

- `rate stormCtrlRate set <port_id> <rate:(packets/s)>` — set storm ctrl rate
- `rate stormCtrlRate get <port_id>` — get storm ctrl rate

**portpolicer**

- `rate portpolicer set <port_id>` — set port policer
- `rate portpolicer get <port_id>` — get port policer

**portshaper**

- `rate portshaper set <port_id> <enable|disable>` — set port egress shaper
- `rate portshaper get <port_id>` — get port egress shaper

**queueshaper**

- `rate queueshaper set <port_id> <queue_id> <enable|disable>` — set queue egress shaper
- `rate queueshaper get <port_id> <queue_id>` — get queue egress shaper

**aclpolicer**

- `rate aclpolicer set <policer_id>` — set acl policer
- `rate aclpolicer get <policer_id>` — get acl policer

**ptAddRateByte**

- `rate ptAddRateByte set <port_id> <number:0-255>` — set add_rate_byte when cal rate 
- `rate ptAddRateByte get <port_id>` — get add_rate_byte when cal rate 

**ptgolflowen**

- `rate ptgolflowen set <port_id> <enable|disable>` — set status of port globle flow control
- `rate ptgolflowen get <port_id>` — get status of port globle flow control

---

## sec

*Compile guard: `IN_SEC`*

`sec` manages packet security parsing and anomaly/attack detection. You can configure validity checks for MAC, IP/IPv4/IPv6, TCP, UDP and ICMPv4/v6 fields (invalid version, abnormal TTL, invalid fragments, TCP scan flags such as Xmas/NULL/RST, UDP checksum, ping payload, etc.), set the L3/L4 parsers (TTL, TCP flag mask), exception control, and tunnel packet parsing and exception control. Use it to detect and handle port scans, malformed packets, fragment attacks, or to configure tunnel security checks.

**Examples**

Show the MAC security item (reserved VID)：

```
sec mac get resv_vid
```

Show the IP-layer TTL check value：

```
sec ip get ttl_val
```

Show the IPv4 invalid source address check：

```
sec ip4 get invalid_sip
```

Show the IPv4 checksum check：

```
sec ip4 get invalid_chksum
```

Show TCP Xmas scan detection：

```
sec tcp get xmas_scan
```

Show TCP NULL scan detection：

```
sec tcp get null_scan
```

Show the UDP checksum check：

```
sec udp get invalid_chksum
```

Show the L3 parser (TTL/hop)：

```
sec l3parser get ttl
```

Show the L4 exception control：

```
sec expctrl get excep_type
```

**Full command list**

**mac**

- `sec mac set <resv_vid/invalid_src_addr> <value>` — set MAC layer related security
- `sec mac get <resv_vid/invalid_src_addr>` — get MAC layer related security

**ip**

- `sec ip set <invalid_ver/same_addr/ttl_change_status/ttl_val> <value>` — set IP layer related security
- `sec ip get <invalid_ver/same_addr/ttl_change_status/ttl_val>` — get IP layer related security

**ip4**

- `sec ip4 set <invalid_hl/hdr_opts/invalid_df/frag_offset_min_len/frag_offset_min_size/frag_offset_max_len/invalid_frag_offset/invalid_sip/invalid_dip/invalid_chksum/invalid_pl/df_clear_status/ipid_random_status> <value>` — set IP4 related security
- `sec ip4 get <invalid_hl/hdr_opts/invalid_df/frag_offset_min_len/frag_offset_min_size/frag_offset_max_len/invalid_frag_offset/invalid_sip/invalid_dip/invalid_chksum/invalid_pl/df_clear_status/ipid_random_status>` — get IP4 related security

**ip6**

- `sec ip6 set <invalid_dip/invalid_sip/invalid_pl> <value>` — set IP6 related security
- `sec ip6 get <invalid_dip/invalid_sip/invalid_pl>` — get IP6 related security

**tcp**

- `sec tcp set <blat/invalid_hl/min_hdr_size/invalid_syn/su_block/sp_block/sap_block/xmas_scan/null_scan/sr_block/sf_block/sar_block/rst_scan/rst_with_data/syn_with_data/fa_block/pa_block/ua_block/invalid_chksum/invalid_urgptr/invalid_opts> <value>` — set TCP related security
- `sec tcp get <blat/invalid_hl/min_hdr_size/invalid_syn/su_block/sp_block/sap_block/xmas_scan/null_scan/sr_block/sf_block/sar_block/rst_scan/rst_with_data/syn_with_data/fa_block/pa_block/ua_block/invalid_chksum/invalid_urgptr/invalid_opts>` — get TCP related security

**udp**

- `sec udp set <blat/invalid_len/invalid_chksum> <value>` — set UDP related security
- `sec udp get <blat/invalid_len/invalid_chksum>` — get UDP related security

**icmp4**

- `sec icmp4 set <ping_pl_exceed/ping_frag/ping_max_pl> <value>` — set ICMP4 related security
- `sec icmp4 get <ping_pl_exceed/ping_frag/ping_max_pl>` — get ICMP4 related security

**icmp6**

- `sec icmp6 set <ping_pl_exceed/ping_frag/ping_max_pl> <value>` — set ICMP6 related security
- `sec icmp6 get <ping_pl_exceed/ping_frag/ping_max_pl>` — get ICMP6 related security

**l3parser**

- `sec l3parser get <ttl> <hop>` — get l3 parser ctrl
- `sec l3parser set <ttl> <hop>` — set l3 parser ctrl

**l4parser**

- `sec l4parser get <tcp_flag> <tcp_flag_mask>` — get l4 parser ctrl
- `sec l4parser set <tcp_flag> <tcp_flag_mask>` — set l4 parser ctrl

**expctrl**

- `sec expctrl get <excep_type>` — get l3 exp ctrl
- `sec expctrl set <excep_type>` — set l3 exp ctrl

**l2expctrl**

- `sec l2expctrl set <l2_excep_type>` — set l2 exp ctrl
- `sec l2expctrl get <l2_excep_type>` — get l2 exp ctrl

**tunnelexpctrl**

- `sec tunnelexpctrl set <tunnel_excep_type>` — set tunnel exp ctrl
- `sec tunnelexpctrl get <tunnel_excep_type>` — get tunnel exp ctrl

**tunnell3parser**

- `sec tunnell3parser set <ttl> <hop>` — set tunnel l3 parser ctrl
- `sec tunnell3parser get <ttl> <hop>` — get tunnel l3 parser ctrl

**tunnell4parser**

- `sec tunnell4parser set <tcp_flag> <tcp_flag_mask>` — set tunnel l4 parser ctrl
- `sec tunnell4parser get <tcp_flag> <tcp_flag_mask>` — get tunnel l4 parser ctrl

**tunnelflagsparser**

- `sec tunnelflagsparser set <entry_index:0~15> <entry_valid> <comp_mode> <tunnel_hdr_type> <flags> <mask>` — set tunnel header flags parser ctrl
- `sec tunnelflagsparser get <entry_index>` — get tunnel header flags parser ctrl

---

## stp

*Compile guard: `IN_STP`*

`stp` manages the port state of the Spanning Tree Protocol. For a given STP instance (st_id) and port you can set/get the state: disable, block, listen, learn or forward. It is used to prevent Layer-2 loops by controlling port states in a network with loops, or to manually place a port into blocking/forwarding during debugging.

**Examples**

Show the STP state of port 1 in instance 0：

```
stp portState get 0 1
```

Set port 1 in instance 0 to forwarding：

```
stp portState set 0 1 forward
```

Set port 2 in instance 0 to blocking：

```
stp portState set 0 2 block
```

Set port 1 in instance 0 to the learning state：

```
stp portState set 0 1 learn
```

Disable STP on port 1 in instance 0：

```
stp portState set 0 1 disable
```

**Full command list**

**portState**

- `stp portState set <st_id> <port_id> <disable|block|listen|learn|forward>` — set STP state of a port
- `stp portState get <st_id> <port_id>` — get STP state of a port

---

## mib

*Compile guard: `IN_MIB`*

`mib` manages port MIB statistics. You can read statistics for normal ports (statistics) and 10G ports (xgstatistics), view a single counter, flush port counters, control the MIB status (enable/disable) and whether the CPU keeps counting (cpuKeep). Use it to inspect received/transmitted bytes and packets, error and drop counts, or to clear counters before and after a test for comparison.

**Examples**

Read the MIB statistics of port 1：

```
mib statistics get 1
```

Read the 10G statistics of port 1：

```
mib xgstatistics get 1
```

Show a single counter of port 1：

```
mib counter get 1
```

Flush the counters of port 1：

```
mib counters flush 1
```

Show the MIB statistics enable status：

```
mib status get
```

Enable MIB statistics：

```
mib status set enable
```

Show the CPU keep status：

```
mib cpuKeep get
```

**Full command list**

**statistics**

- `mib statistics get <port_id>` — get statistics information of a port

**status**

- `mib status set <enable|disable>` — set mib status
- `mib status get` — get mib status

**counters**

- `mib counters flush <port_id>` — flush counters of a port

**cpuKeep**

- `mib cpuKeep set <enable|disable>` — set cpu keep bit
- `mib cpuKeep get` — get cpu keep bit

**xgstatistics**

- `mib xgstatistics get <port_id>` — get statistics information of a xg_port

**counter**

- `mib counter get <port_id>` — get counter information of a port

---

## led

*Compile guard: `IN_LED`*

`led` controls the device LED indicators. For an LED group and LED id you can set or get the control pattern, customizing on/off/blink behavior to reflect link, speed or activity.

**Examples**

Show the control pattern of LED 0 in group 0：

```
led ctrlpattern get 0 0
```

Set the control pattern of LED 0 in group 0 (then enter fields)：

```
led ctrlpattern set 0 0
```

Show the control pattern of LED 1 in group 0：

```
led ctrlpattern get 0 1
```

**Full command list**

**ctrlpattern**

- `led ctrlpattern set <group_id> <led_id>` — set led control pattern
- `led ctrlpattern get <group_id> <led_id>` — get led control pattern

---

## cosmap

*Compile guard: `IN_COSMAP`*

`cosmap` manages the Class of Service mapping tables. It maps DSCP or 802.1p (up) to internal priority, drop precedence (dp) and egress priority/drop precedence, then maps priority to queues, and configures egress remarking. It determines how packets are classified, queued and colored once they enter the chip, and is the foundation of QoS scheduling. Use it to differentiate service classes by DSCP/PCP or adjust drop precedence.

**Examples**

Show the priority mapped from DSCP 46：

```
cosmap dscp2pri get 46
```

Map DSCP 46 to priority 5：

```
cosmap dscp2pri set 46 5
```

Show the drop precedence mapped from 802.1p 5：

```
cosmap up2dp get 5
```

Show the queue mapped from priority 5：

```
cosmap pri2q get 5
```

Map priority 5 to queue 3：

```
cosmap pri2q set 5 3
```

Show the egress priority mapping of 802.1p 3：

```
cosmap up2ehpri get 3
```

Show egress remarking table 0：

```
cosmap egRemark get 0
```

**Full command list**

**dscp2pri**

- `cosmap dscp2pri set <dscp> <priority>` — set dscp to priority map table
- `cosmap dscp2pri get <dscp>` — get dscp to priority map table

**dscp2dp**

- `cosmap dscp2dp set <dscp> <dp>` — set dscp to dp map table
- `cosmap dscp2dp get <dscp>` — get dscp to dp map table

**up2pri**

- `cosmap up2pri set <up> <priority>` — set dot1p to priority map table
- `cosmap up2pri get <up>` — get dot1p to priority map table

**up2dp**

- `cosmap up2dp set <up> <dp>` — set dot1p to dp map table
- `cosmap up2dp get <up>` — get dot1p to dp map table

**dscp2ehpri**

- `cosmap dscp2ehpri set <dscp> <priority>` — set dscp to priority map table for WAN port
- `cosmap dscp2ehpri get <dscp>` — get dscp to priority map table for WAN port

**dscp2ehdp**

- `cosmap dscp2ehdp set <dscp> <dp>` — set dscp to dp map table for WAN port
- `cosmap dscp2ehdp get <dscp>` — get dscp to dp map table for WAN port

**up2ehpri**

- `cosmap up2ehpri set <up> <priority>` — set dot1p to priority map table for WAN port
- `cosmap up2ehpri get <up>` — get dot1p to priority map table for WAN port

**up2ehdp**

- `cosmap up2ehdp set <up> <dp>` — set dot1p to dp map table for WAN port
- `cosmap up2ehdp get <up>` — get dot1p to dp map table for WAN port

**pri2q**

- `cosmap pri2q set <priority> <queueid>` — set priority to queue mapping
- `cosmap pri2q get <priority>` — get priority to queue mapping

**pri2ehq**

- `cosmap pri2ehq set <priority> <queueid>` — set priority to enhanced queue mapping
- `cosmap pri2ehq get <priority>` — get priority to enhanced queue mapping

**egRemark**

- `cosmap egRemark set <tableid>` — set egress remark table
- `cosmap egRemark get <tableid>` — get egress remark table

---

## misc

*Compile guard: `IN_MISC`*

`misc` is the miscellaneous module, centralizing protocol packet handling, global frame parameters, the CPU port and interrupts. On the protocol side it covers ARP/ARP commands, PPPoE (master switch, sessions, extension, interfaces, redirect), EAPOL, DHCP, RIP and LLDP handling and the copy-to-CPU policy; port filters cover unknown unicast/multicast/broadcast filtering and unknown source address commands; it also includes the global maximum frame size, the CPU port and broadcast-to-CPU, CPU VID, global MAC and frame CRC, plus interrupt masks/status (including port link and MAC link-change interrupts). Use it to send a protocol frame type to the CPU, suppress unknown/broadcast frames or inspect link interrupts.

**Examples**

Show the global ARP handling switch：

```
misc arp get
```

Show the ARP packet command (copy-to-CPU policy)：

```
misc arpcmd get
```

Show the PPPoE master switch：

```
misc Pppoe get
```

Show the PPPoE packet command：

```
misc PppoeCmd get
```

Enable DHCP handling on port 1：

```
misc ptDhcp set 1 enable
```

Show the unknown unicast filter status of port 1：

```
misc ptUnkUcFilter get 1
```

Enable broadcast filtering on port 1：

```
misc ptBcFilter set 1 enable
```

Show the global maximum frame size：

```
misc frameMaxSize get
```

Show the LLDP handling switch：

```
misc lldp get
```

Show the interrupt mask：

```
misc intrmask get
```

Show the link interrupt status of port 1：

```
misc intrportlinkstatus get 1
```

Show the CPU port status：

```
misc cpuPort get
```

**Full command list**

**arp**

- `misc arp set <enable|disable>` — set arp packets hardware identification status
- `misc arp get` — get arp packets hardware identification status

**frameMaxSize**

- `misc frameMaxSize set <size:byte>` — set the maximal received frame size of the device
- `misc frameMaxSize get` — get the maximal received frame size of the device

**ptUnkSaCmd**

- `misc ptUnkSaCmd set <port_id> <forward|drop|cpycpu|rdtcpu>` — set forwarding command for frames with unknown source address
- `misc ptUnkSaCmd get <port_id>` — get forwarding command for frames with unknown source address

**ptUnkUcFilter**

- `misc ptUnkUcFilter set <port_id> <enable|disable>` — set flooding status of unknown unicast frames
- `misc ptUnkUcFilter get <port_id>` — get flooding status of unknown unicast frames

**ptUnkMcFilter**

- `misc ptUnkMcFilter set <port_id> <enable|disable>` — set flooding status of unknown multicast frames
- `misc ptUnkMcFilter get <port_id>` — get flooding status of unknown multicast frames

**ptBcFilter**

- `misc ptBcFilter set <port_id> <enable|disable>` — set flooding status of broadcast frames
- `misc ptBcFilter get <port_id>` — get flooding status of broadcast frames

**cpuPort**

- `misc cpuPort set <enable|disable>` — set cpu port status
- `misc cpuPort get` — get cpu port status

**bctoCpu**

- `misc bctoCpu set <enable|disable>` — set broadcast frames to Cpu port status
- `misc bctoCpu get` — get broadcast frames to Cpu port status

**PppoeCmd**

- `misc PppoeCmd set <forward|rdtcpu>` — set pppoe frames forwarding command
- `misc PppoeCmd get` — get pppoe frames forwarding command

**Pppoe**

- `misc Pppoe set <enable|disable>` — set pppoe frames hardware identification status
- `misc Pppoe get` — get pppoe frames hardware identification status

**ptDhcp**

- `misc ptDhcp set <port_id> <enable|disable>` — set dhcp frames hardware identification status
- `misc ptDhcp get <port_id>` — get dhcp frames hardware identification status

**arpcmd**

- `misc arpcmd set <forward|cpycpu|rdtcpu>` — set arp packets forwarding command
- `misc arpcmd get` — get arp packets forwarding command

**eapolcmd**

- `misc eapolcmd set <cpycpu|rdtcpu>` — set eapol packets forwarding command
- `misc eapolcmd get` — get eapol packets forwarding command

**pppoesession**

- `misc pppoesession add <session_id> <enable|disable>` — add a pppoe session entry
- `misc pppoesession del <session_id>` — del a pppoe session entry
- `misc pppoesession get <session_id>` — get a pppoe session entry

**eapolstatus**

- `misc eapolstatus set <port_id> <enable|disable>` — set eapol frames hardware identification status
- `misc eapolstatus get <port_id>` — get eapol frames hardware identification status

**rip**

- `misc rip set <enable|disable>` — set rip packets hardware identification status
- `misc rip get` — get rip packets hardware identification status

**ptarpreq**

- `misc ptarpreq set <port_id> <enable|disable>` — set arp request packets hardware identification status
- `misc ptarpreq get <port_id>` — get arp request packets hardware identification status

**ptarpack**

- `misc ptarpack set <port_id> <enable|disable>` — set arp ack packets hardware identification status
- `misc ptarpack get <port_id>` — get arp ack packets hardware identification status

**extendpppoe**

- `misc extendpppoe add` — add a pppoe session entry
- `misc extendpppoe del` — del a pppoe session entry
- `misc extendpppoe get` — get a pppoe session entry

**pppoeid**

- `misc pppoeid set <index> <id>` — set a pppoe session id entry
- `misc pppoeid get <index>` — get a pppoe session id entry

**intrmask**

- `misc intrmask set <intr_mask>` — set switch interrupt mask
- `misc intrmask get` — get switch interrupt mask

**intrstatus**

- `misc intrstatus get` — get switch interrupt status
- `misc intrstatus clear <intr_mask>` — clear switch interrupt status

**intrportlinkmask**

- `misc intrportlinkmask set <port_id> <intr_mask>` — set link interrupt mask of a port
- `misc intrportlinkmask get <port_id>` — get link interrupt mask of a port

**intrportlinkstatus**

- `misc intrportlinkstatus get <port_id>` — get link interrupt status of a port

**intrmaskmaclinkchg**

- `misc intrmaskmaclinkchg set <port_id> <enable | disable>` — set switch interrupt mask for mac link change
- `misc intrmaskmaclinkchg get <port_id>` — get switch interrupt mask for mac link change

**intrstatusmaclinkchg**

- `misc intrstatusmaclinkchg get` — get switch interrupt status for mac link change
- `misc intrstatusmaclinkchg clear` — clear switch interrupt status for mac link change

**cpuVid**

- `misc cpuVid set <enable|disable>` — set to_cpu vid status
- `misc cpuVid get` — get to_cpu vid status

**rtdPppoe**

- `misc rtdPppoe set <enable|disable>` — set RM_RTD_PPPOE_EN status
- `misc rtdPppoe get` — get RM_RTD_PPPOE_EN status

**pppoeen**

- `misc pppoeen set <l3if_index> <enable|disable>` — set a l3 interface pppoe status
- `misc pppoeen get <l3if_index>` — get a l3 interface pppoe status

**glomacaddr**

- `misc glomacaddr set <macaddr>` — set global macaddr
- `misc glomacaddr get` — get global macaddr

**lldp**

- `misc lldp set <enable|disable>` — set lldp frames hardware identification status
- `misc lldp get` — get lldp frames hardware identification status

**framecrc**

- `misc framecrc set <enable|disable>` — set frame crc reserve enable
- `misc framecrc get` — get frame crc reserve enable

**pppoe_intf**

- `misc pppoe_intf set <entry_index> <intf_type> <intf_entry>` — set pppoe l3 intf
- `misc pppoe_intf get <entry_index> <intf_type>` — get pppoe l3 intf

**pppoe_ctrl**

- `misc pppoe_ctrl set <pppoe_contrl>` — set pppoe control
- `misc pppoe_ctrl get` — get pppoe control

---

## ip

*Compile guard: `IN_IP`*

`ip` is the core Layer-3 module, managing IP interfaces, routes and neighbors. You can configure L3 interfaces (including vsi/port interfaces), interface MTU/MRU and MAC, and interface destination-MAC checks; host routes (including IPv4/IPv6 and multicast tables) and network routes, default routes, next hops, WCMP equal-cost multipath, VRF base address and mask, and public IPs; ARP learning and per-port ARP learning, IP/ARP source guard (by mac+ip+port+vlan combinations), unknown-source/route-miss handling, aging time, default flow actions, RFS tables, multicast mode and global control. Use it to configure L3 interfaces and routes, bind static neighbors, set source guard or debug route misses.

**Examples**

Show all host routes：

```
ip hostentry show
```

Show IPv4 host routes：

```
ip hostipv4entry show
```

Show all L3 interfaces：

```
ip intfentry show
```

Add an L3 interface (enter fields)：

```
ip intfentry add
```

Show the configuration of interface 0：

```
ip intf get 0
```

Show the IP source guard mode of port 1：

```
ip ptipsrcguard get 1
```

Show the ARP source guard mode of port 1：

```
ip ptarpsrcguard get 1
```

Show the routing status：

```
ip routestatus get
```

Show the route-miss action：

```
ip routemiss get
```

Show the IP aging time：

```
ip ipagetime get
```

Show the MTU/MRU of interface 0：

```
ip intf_mtu_mru get 0
```

Show next hop 0：

```
ip nexthop get 0
```

**Full command list**

**hostentry**

- `ip hostentry add` — add host entry
- `ip hostentry del <del_mode>` — del host entry
- `ip hostentry get <get_mode>` — get host entry
- `ip hostentry next <next_mode>` — next host entry
- `ip hostentry show` — show whole host entries
- `ip hostentry bindcnt <host entry id> <cnt id> <enable|disable>` — bind counter to host entry
- `ip hostentry bindpppoe <host entry id> <pppoe id> <enable|disable>` — bind pppoe to host entry

**hostipv4entry**

- `ip hostipv4entry show` — show whole ipv4U host entries

**hostipv6entry**

- `ip hostipv6entry show` — show whole ipv6u host entries

**hostipv4Mentry**

- `ip hostipv4Mentry show` — show whole ipv4M host entries

**hostipv6Mentry**

- `ip hostipv6Mentry show` — show whole ipv6M host entries

**ptarplearn**

- `ip ptarplearn set <port_id> <flag>` — set port arp learn flag, bit0 req bit1 ack
- `ip ptarplearn get <port_id>` — get port arp learn flag, bit0 req bit1 ack

**arplearn**

- `ip arplearn set <learnlocal|learnall>` — set arp learn mode
- `ip arplearn get` — get arp learn mode

**ptipsrcguard**

- `ip ptipsrcguard set <port_id> <mac_ip|mac_ip_port|mac_ip_vlan|mac_ip_port_vlan|no_guard>` — set ip source guard mode
- `ip ptipsrcguard get` — get ip source guard mode

**ptarpsrcguard**

- `ip ptarpsrcguard set <port_id> <mac_ip|mac_ip_port|mac_ip_vlan|mac_ip_port_vlan|no_guard>` — set arp source guard mode
- `ip ptarpsrcguard get` — get arp source guard mode

**routestatus**

- `ip routestatus set <enable|disable>` — set ip route status
- `ip routestatus get` — get ip route status

**intfentry**

- `ip intfentry add` — add interface mac address
- `ip intfentry del` — del interface mac address
- `ip intfentry show` — show whole interface mac entries

**ipunksrc**

- `ip ipunksrc set <forward|drop|cpycpu|rdtcpu>` — set ip unkown source command
- `ip ipunksrc get` — get ip unkown source command

**arpunksrc**

- `ip arpunksrc set <forward|drop|cpycpu|rdtcpu>` — set arp unkown source command
- `ip arpunksrc get` — get arp unkown source command

**ipagetime**

- `ip ipagetime set <time>` — set dynamic ip entry age time
- `ip ipagetime get` — get dynamic ip entry age time

**wcmphashmode**

- `ip wcmphashmode set <hashmode>` — set wcmp hash mode
- `ip wcmphashmode get` — get wcmp hash mode

**vrfbaseaddr**

- `ip vrfbaseaddr set <ip4 addr>` — set vrf prv base address
- `ip vrfbaseaddr get` — get vrf prv base address

**vrfbasemask**

- `ip vrfbasemask set <ip4 addr>` — set vrf prv base mask
- `ip vrfbasemask get` — get vrf prv base mask

**defaultroute**

- `ip defaultroute set` — set default route entry
- `ip defaultroute get` — get default route entry

**hostroute**

- `ip hostroute set` — set host route entry
- `ip hostroute get` — get host route entry

**wcmpentry**

- `ip wcmpentry set` — set wcmp entry
- `ip wcmpentry get` — get wcmp entry

**rfsip4**

- `ip rfsip4 set` — set rfs ip4
- `ip rfsip4 del` — del rfs ip4

**rfsip6**

- `ip rfsip6 set` — set rfs ip6
- `ip rfsip6 del` — del rfs ip6

**defaultflowcmd**

- `ip defaultflowcmd set <vrf id> <lan2lan|wan2lan|lan2wan|wan2wan> <forward|drop|rdtcpu|admit_all>` — set default flow command
- `ip defaultflowcmd get <vrf id> <lan2lan|wan2lan|lan2wan|wan2wan>` — get default flow command

**defaultrtflowcmd**

- `ip defaultrtflowcmd set <vrf id> <lan2lan|wan2lan|lan2wan|wan2wan> <forward|drop|rdtcpu|admit_all>` — set default route flow command
- `ip defaultrtflowcmd get <vrf id> <lan2lan|wan2lan|lan2wan|wan2wan>` — get default route flow command

**vsiarpsg**

- `ip vsiarpsg set <vsi>` — set vsi arp sg
- `ip vsiarpsg get <vsi>` — get vsi arp sg

**networkroute**

- `ip networkroute add <index>` — add network route
- `ip networkroute get <index> <type>` — get network route
- `ip networkroute del <index> <type>` — del network route

**intf**

- `ip intf set <index>` — set l3 intf
- `ip intf get <index>` — get l3 intf

**vsiintf**

- `ip vsiintf set <vsi>` — set vsi l3 intf
- `ip vsiintf get <vsi>` — get vsi l3 intf

**portintf**

- `ip portintf set <port_id>` — set port l3 intf
- `ip portintf get <port_id>` — get port l3 intf

**nexthop**

- `ip nexthop set <index>` — set nexthop
- `ip nexthop get <index>` — get nexthop

**pubip**

- `ip pubip set <index> <ip>` — set pub ip
- `ip pubip get <index>` — get pub ip

**vsisg**

- `ip vsisg set <vsi>` — set vsi sg
- `ip vsisg get <vsi>` — get vsi sg

**portsg**

- `ip portsg set <port_id>` — set port sg
- `ip portsg get <port_id>` — get port sg

**portmac**

- `ip portmac set <port_id>` — set portmac
- `ip portmac get <port_id>` — get portmac

**routemiss**

- `ip routemiss get` — get route miss cmd
- `ip routemiss set <forward|drop|cpycpu|rdtcpu>` — set route miss cmd

**portarpsg**

- `ip portarpsg set <port_id>` — set port arp sg
- `ip portarpsg get <port_id>` — get port arp sg

**mcmode**

- `ip mcmode get <vsi>` — get mc mode
- `ip mcmode set <vsi>` — set mc mode

**globalctrl**

- `ip globalctrl set` — set global
- `ip globalctrl get` — get global

**intf_mtu_mru**

- `ip intf_mtu_mru set <intf> <mtu> <mru>` — set intf ipv4 mtu, mru
- `ip intf_mtu_mru get <intf>` — get intf ipv4 mtu, mru

**intf6_mtu_mru**

- `ip intf6_mtu_mru set <intf> <mtu> <mru>` — set intf ipv6 mtu, mru
- `ip intf6_mtu_mru get <intf>` — get intf ipv6 mtu, mru

**intf_mac**

- `ip intf_mac add <intf> <mac_entry>` — add intf mac entry
- `ip intf_mac del <intf> <mac_entry>` — del intf mac entry
- `ip intf_mac get_first <intf>` — get the first intf mac entry
- `ip intf_mac get_next <intf> <mac_entry>` — get the next intf mac entry

**intf_dmac_check**

- `ip intf_dmac_check set <intf> <enable>` — set intf dmac check
- `ip intf_dmac_check get <intf>` — get intf dmac check

---

## flow

*Compile guard: `IN_FLOW`*

`flow` manages the hardware flow table (hardware-accelerated entries for L3 forwarding/connections). You can set flow status, aging time, management flows, add/delete/get flow entries (structures entered field by field), query by IPv4/IPv6 3-tuple/5-tuple, manage host flows, global configuration, flow counters and enablement, and flow QoS. Use it to see which connections are hardware-accelerated, install a flow manually, debug flow aging or assign QoS to a flow.

**Examples**

Show the flow status：

```
flow status get
```

Show the flow aging time：

```
flow agetime get
```

Show IPv4 5-tuple flows：

```
flow flowipv45tuple show
```

Show IPv6 3-tuple flows：

```
flow flowipv63tuple show
```

Add a flow (enter fields)：

```
flow entry add 0
```

Show the global flow configuration：

```
flow global get
```

Show the counter of flow 1：

```
flow counter get 1
```

Show the QoS of flow 1：

```
flow qos get 1
```

**Full command list**

**status**

- `flow status set <status>` — set flow status
- `flow status get` — get flow status

**agetime**

- `flow agetime set` — set flow aging time
- `flow agetime get` — get flow aging time

**mgmt**

- `flow mgmt set <type> <dir>` — set flow mgmt
- `flow mgmt get <type> <dir>` — get flow mgmt

**entry**

- `flow entry add <add_mode>` — add flow entry
- `flow entry del <del_mode>` — del flow entry
- `flow entry get <get_mode>` — get flow entry

**flowipv43tuple**

- `flow flowipv43tuple show` — show flow ipv4 3 tuple entries

**flowipv45tuple**

- `flow flowipv45tuple show` — show flow ipv4 5 tuple entries

**flowipv63tuple**

- `flow flowipv63tuple show` — show flow ipv6 3 tuple entries

**flowipv65tuple**

- `flow flowipv65tuple show` — show flow ipv6 5 tuple entries

**host**

- `flow host add <add_mode>` — add flow host entry
- `flow host del <del_mode>` — del flow host entry
- `flow host get <get_mode>` — get flow host entry

**global**

- `flow global get` — get flow global cfg
- `flow global set` — set flow global cfg

**counter**

- `flow counter get <flow_index>` — get flow counter
- `flow counter cleanup <flow_index>` — clean up flow counter

**entry_en**

- `flow entry_en set <flow_index> <en>` — set flow entry status
- `flow entry_en get <flow_index>` — get flow entry status

**qos**

- `flow qos set <flow_index> <qos>` — set flow qos
- `flow qos get <flow_index>` — get flow qos

---

## nat

*Compile guard: `IN_NAT`*

`nat` manages Network Address Translation. You can add/delete/get/iterate NAT, NAPT and flow entries and bind counters, control NAT/NAPT status, configure the NAT hash, NAPT mode (fullcone/strictcone/portstrict/synmatric), the private base address and mask and address mode, public addresses, unknown-session handling, global sync and port bitmap, plus flow cookies and RFS. Use it to inspect the hardware NAT table, configure cone NAT, bind public addresses or debug session handling.

**Examples**

Show the NAT status：

```
nat natstatus get
```

Show the NAPT status：

```
nat naptstatus get
```

Show all NAT entries：

```
nat natentry show
```

Show all NAPT entries：

```
nat naptentry show
```

Add a NAT entry (enter fields)：

```
nat natentry add
```

Show the NAPT mode：

```
nat naptmode get
```

Set the NAPT mode to full cone：

```
nat naptmode set fullcone
```

Show public addresses：

```
nat pubaddr show
```

Show the private base address：

```
nat prvbaseaddr get
```

Show the unknown-session action：

```
nat natunksess get
```

**Full command list**

**natentry**

- `nat natentry add` — add nat entry
- `nat natentry del <del_mode>` — del nat entry
- `nat natentry get <get_mode>` — get nat entry
- `nat natentry next <next_mode>` — next nat entry
- `nat natentry show` — show whole nat entries
- `nat natentry bindcnt <nat entry id> <cnt id> <enable|disable>` — bind counter to nat entry

**naptentry**

- `nat naptentry add` — add napt entry
- `nat naptentry del <del_mode>` — del napt entry
- `nat naptentry get <get_mode>` — get napt entry
- `nat naptentry next <next_mode>` — next napt entry
- `nat naptentry show` — show whole napt entries
- `nat naptentry bindcnt <napt entry id> <cnt id> <enable|disable>` — bind counter to napt entry

**flowentry**

- `nat flowentry add` — add flow entry
- `nat flowentry del <del_mode>` — del flow entry
- `nat flowentry get <get_mode>` — get flow entry
- `nat flowentry next <next_mode>` — next flow entry
- `nat flowentry show` — show whole flow entries
- `nat flowentry bindcnt <flow entry id> <cnt id> <enable|disable>` — bind counter to flow entry

**natstatus**

- `nat natstatus set <enable|disable>` — set nat status
- `nat natstatus get` — get nat status

**naptstatus**

- `nat naptstatus set <enable|disable>` — set napt status
- `nat naptstatus get` — get napt status

**nathash**

- `nat nathash set <flag>` — set nat hash mode
- `nat nathash get` — get nat hash mode

**naptmode**

- `nat naptmode set <fullcone|strictcone|portstrict|synmatric>` — set napt mode
- `nat naptmode get` — get napt mode

**prvbaseaddr**

- `nat prvbaseaddr set <ip4 addr>` — set nat prv base address
- `nat prvbaseaddr get` — get nat prv base address

**prvaddrmode**

- `nat prvaddrmode set <enable|disable>` — set nat prv address map mode
- `nat prvaddrmode get` — get nat prv address map mode

**pubaddr**

- `nat pubaddr add` — add pub address
- `nat pubaddr del <del_mode>` — del pub address
- `nat pubaddr show` — show whole pub address entries

**natunksess**

- `nat natunksess set <forward|drop|cpycpu|rdtcpu>` — set nat unkown session command
- `nat natunksess get` — get nat unkown session command

**prvbasemask**

- `nat prvbasemask set <ip4 mask>` — set nat prv base mask
- `nat prvbasemask get` — get nat prv base mask

**global**

- `nat global set <enable|disable> <enable:sync counter|disable:unsync counter> <portbmp>` — set global nat function

**flowcookie**

- `nat flowcookie set` — set flow cookie

**flowrfs**

- `nat flowrfs set <action>` — set flow rfs

---

## trunk

*Compile guard: `IN_TRUNK`*

`trunk` manages link aggregation groups (LAG). You can set/get a group enablement and member port bitmap, configure the hash mode (which determines how traffic is distributed across member links), set a manual source MAC (mansa) and failover. Use it to bundle several physical links into one logical link for higher bandwidth or redundancy.

**Examples**

Show the configuration of trunk group 1：

```
trunk group get 1
```

Create trunk group 1 with members 1,2：

```
trunk group set 1 enable 1,2
```

Show the global hash mode：

```
trunk hashmode get
```

Set the manual source MAC (enter fields)：

```
trunk mansa set 00-03-7f-aa-bb-cc
```

Show the failover configuration：

```
trunk failover get
```

Disable trunk group 1：

```
trunk group set 1 disable 0
```

**Full command list**

**group**

- `trunk group set <trunk_id> <disable|enable> <port_bitmap>` — set trunk group member info
- `trunk group get <trunk_id>` — get trunk group member info

**hashmode**

- `trunk hashmode set <hash_mode>` — set trunk hash mode
- `trunk hashmode get` — get trunk hash mode

**mansa**

- `trunk mansa set <macaddr>` — set trunk manipulable sa
- `trunk mansa get` — get trunk manipulable sa

**failover**

- `trunk failover set <failover> <enable|disable>` — set failover status of trunk
- `trunk failover get` — get failover status of trunk

---

## interface

*Compile guard: `IN_INTERFACECONTROL`*

`interface` manages the MAC/PHY operating mode of an interface. You can set/get the MAC mode and PHY mode, the fiber 100FX control and status, and MAC 06 exchange. Use it to adjust the interface operating mode at a low level or to troubleshoot a fiber 100M interface.

**Examples**

Show the MAC mode of interface 1：

```
interface macmode get 1
```

Show the mode of PHY 1：

```
interface phymode get 1
```

Show the 100FX control configuration：

```
interface fx100ctrl get
```

Show the 100FX status：

```
interface fx100status get
```

Show the MAC 06 exchange status：

```
interface mac06exch get
```

**Full command list**

**macmode**

- `interface macmode set <port_id>` — set mac mode info
- `interface macmode get <port_id>` — get mac mode info

**phymode**

- `interface phymode set <phy_id>` — set phy mode info
- `interface phymode get <phy_id>` — get phy mode info

**fx100ctrl**

- `interface fx100ctrl set` — set fx100 config
- `interface fx100ctrl get` — get fx100 config

**fx100status**

- `interface fx100status get` — get fx100 status

**mac06exch**

- `interface mac06exch set <enable/disable>` — set mac0 and mac6 exchange status
- `interface mac06exch get` — get mac0 and mac6 exchange status

---

## vsi

*Compile guard: `IN_VSI`*

`vsi` manages the Virtual Switch Interface, used to map ports or VLANs to independent VSI domains. You can allocate/free VSI IDs, configure port-based and VLAN-based (with SVID/CVID) VSI, dump the table, set learning control and station move, manage member ports, view/clear counters, configure bridge VSI and invalid-VSI control. Use it for port/VLAN-level virtual isolation or multi-tenant Layer-2 domains.

**Examples**

Allocate a VSI ID：

```
vsi vsiid alloc
```

Bind port 1 to VSI 2：

```
vsi portbasedvsi set 1 2
```

Show the port-based VSI of port 1：

```
vsi portbasedvsi get 1
```

Dump the VSI table：

```
vsi table dump
```

Show the member ports of VSI 2：

```
vsi member get 2
```

Show the learning control of VSI 2：

```
vsi learnctrl get 2
```

Show the counters of VSI 2：

```
vsi counter get 2
```

Free VSI 2：

```
vsi vsiid free 2
```

**Full command list**

**vsiid**

- `vsi vsiid alloc` — Alloc new vsi
- `vsi vsiid free <vsi>` — Free vsi

**portbasedvsi**

- `vsi portbasedvsi set <port_id> <vsi>` — Set port based vsi
- `vsi portbasedvsi get <port_id>` — Get port based vsi

**vlanbasedvsi**

- `vsi vlanbasedvsi set <port_id> <stag_vid> <ctag_vid> <vsi>` — Set vlan vsi
- `vsi vlanbasedvsi get <port_id> <stag_vid> <ctag_vid>` — Get vlan vsi

**table**

- `vsi table dump` — Dump VSI SW and HW table

**learnctrl**

- `vsi learnctrl set <vsi> <lrn_en> <action>` — Set vsi based new address learn
- `vsi learnctrl get <vsi>` — Get vsi based new address learn

**stationmove**

- `vsi stationmove set <vsi> <stamove_en> <action>` — Set vsi based station move
- `vsi stationmove get <vsi>` — Get vsi based station move

**member**

- `vsi member set <vsi> <member_ports>` — Set vsi based member ports
- `vsi member get <vsi>` — Get vsi based member ports

**counter**

- `vsi counter get <vsi>` — Get vsi based counter
- `vsi counter cleanup <vsi>` — Cleanup vsi based counter

**bridgevsi**

- `vsi bridgevsi get <vsi>` — get bridge vsi
- `vsi bridgevsi set <vsi>` — set bridge vsi

**invalidvsi_ctrl**

- `vsi invalidvsi_ctrl get <port_id>` — get invalidvsi ctrl
- `vsi invalidvsi_ctrl set <port_id>` — set invalidvsi ctrl

---

## qm

*Compile guard: `IN_QM`*

`qm` manages queues and enqueue/admission control. You can configure unicast queue bases and priority classification, multicast priority classification, flush queues, unicast hashing (RSS/queue hash) and default hashing, multicast CPU code classification, as well as admission control, pre-buffering, queue groups, static/dynamic thresholds and group buffers, queue counters, enqueue enablement, source profiles and enqueue rules. Use it to adjust how packets are classified into queues, set congestion admission thresholds or debug queue drops.

**Examples**

Show the unicast queue base：

```
qm ucastqbase get 0
```

Show unicast priority classification：

```
qm ucastpriclass get 0 0
```

Show the unicast hash configuration：

```
qm ucasthash get 0
```

Show the admission control configuration：

```
qm acctrl get 0
```

Show the queue group configuration：

```
qm acqgroup get 0
```

Show the counters of queue 0：

```
qm cnt get 0
```

Show the source profile of port 1：

```
qm srcprofile get 1
```

Show the enqueue rules：

```
qm enqueue_cfg get 0
```

**Full command list**

**ucastqbase**

- `qm ucastqbase set <queue_dst> <queue_base> <profile>` — set unicast queue base and profile
- `qm ucastqbase get <queue_dst>` — get unicast queue base and profile

**ucastpriclass**

- `qm ucastpriclass set <profile> <priority> <class>` — set unicast pri class
- `qm ucastpriclass get <profile> <priority>` — get unicast pri class

**mcastpriclass**

- `qm mcastpriclass set <port> <priority> <class>` — set mcast pri class
- `qm mcastpriclass get <port> <priority>` — get mcast pri class

**queue**

- `qm queue flush <port_id> <queue_id>` — flush queue

**ucasthash**

- `qm ucasthash set <profile> <rss_hash> <queue_hash>` — set unicast queue hash
- `qm ucasthash get <profile> <rss_hash>` — get unicast queue hash

**ucastdflthash**

- `qm ucastdflthash set <queue_hash>` — set unicast queue dflt hash
- `qm ucastdflthash get` — get unicast queue dflt hash

**mcastcpucode**

- `qm mcastcpucode set <cpu_code> <class>` — set mcast cpucode map
- `qm mcastcpucode get <cpu_code>` — get mcast cpucode map

**acctrl**

- `qm acctrl set <obj> <cfg>` — set ac ctrl
- `qm acctrl get <obj>` — get ac ctrl

**acprebuffer**

- `qm acprebuffer set <obj> <num>` — set ac prealloc
- `qm acprebuffer get <obj>` — get ac prealloc

**acqgroup**

- `qm acqgroup set <queue_id> <group_id>` — set ac queue group
- `qm acqgroup get <queue_id>` — get ac queue group

**acstaticthresh**

- `qm acstaticthresh set <obj> <cfg>` — set ac static thresh
- `qm acstaticthresh get <obj>` — get ac static thresh

**acdynamicthresh**

- `qm acdynamicthresh set <queue_id> <cfg>` — set ac dynamic thresh
- `qm acdynamicthresh get <queue_id>` — get ac dynamic thresh

**acgroupbuff**

- `qm acgroupbuff set <group_id> <cfg>` — set ac group buffer
- `qm acgroupbuff get <group_id>` — get ac group buffer

**cntctrl**

- `qm cntctrl get <status>` — get queue counter enable flag
- `qm cntctrl set` — set queue counter enable flag

**cnt**

- `qm cnt get <queue_id>` — get queue counter
- `qm cnt cleanup <queue_id>` — cleanup queue counter

**enqueue**

- `qm enqueue set <queue_id> <enable>` — set enqueue control
- `qm enqueue get <queue_id>` — get enqueue control

**srcprofile**

- `qm srcprofile set <port_id> <src_profile>` — set source profile
- `qm srcprofile get <port_id>` — get source profile

**enqueue_cfg**

- `qm enqueue_cfg get <enqueue_rule>` — get enqueue config
- `qm enqueue_cfg set <enqueue_rule>` — set enqueue config

---

## ctrlpkt

*Compile guard: `IN_CTRLPKT`*

`ctrlpkt` manages control-packet identification and delivery. You can configure Ethernet types, the reserved FDB (matching specific MACs for delivery), application profiles (defining handling by CPU code), virtual port groups and tunnel-decapsulation delivery control. Use it to decide which packets/protocols are recognized as control frames and sent to the CPU, or to configure tunnel-decapsulated frame handling.

**Examples**

Show the Ethernet type of profile 0：

```
ctrlpkt ethernettype get 0
```

Show the reserved FDB of profile 0：

```
ctrlpkt rfdb get 0
```

Show the application profiles：

```
ctrlpkt appprofile show
```

Add an application profile (enter fields)：

```
ctrlpkt appprofile add 0
```

Show the virtual port group of port 1：

```
ctrlpkt vpgroup get 1
```

Show tunnel-decapsulation delivery control：

```
ctrlpkt tunneldecap get 0
```

**Full command list**

**ethernettype**

- `ctrlpkt ethernettype set <profile_id> <ethernettype>` — set ethernet type profile
- `ctrlpkt ethernettype get <profile_id>` — get ethernet type profile

**rfdb**

- `ctrlpkt rfdb set <profile_id> <rfdb_macaddr>` — set rfdb profile
- `ctrlpkt rfdb get <profile_id>` — get rfdb profile

**appprofile**

- `ctrlpkt appprofile add <app_entry>` — add app profile entry
- `ctrlpkt appprofile del <app_entry>` — del app profile entry
- `ctrlpkt appprofile getfirst` — get first app profile entry
- `ctrlpkt appprofile getnext <app_entry>` — get next app profile entry
- `ctrlpkt appprofile show` — show whole app profile entries

**vpgroup**

- `ctrlpkt vpgroup set <port_id> <vpgroup_id>` — set the vpgroup
- `ctrlpkt vpgroup get <port_id>` — get the vpgroup

**tunneldecap**

- `ctrlpkt tunneldecap set <cpu_code> <enable>` — set tunnel decap
- `ctrlpkt tunneldecap get <cpu_code>` — get tunnel decap

---

## servcode

*Compile guard: `IN_SERVCODE`*

`servcode` manages service codes/profiles, i.e. a set of forwarding actions encapsulated in a service-code index. You can set/get the service-code configuration, loop check, the port-to-service-code mapping, and the association between a service code and the AthTag. Use it to apply a predefined set of processing actions to traffic on a port, or for service orchestration with the Atheros tag.

**Examples**

Show the configuration of service code 0：

```
servcode Config get 0
```

Set service code 0 (enter fields)：

```
servcode Config set 0
```

Show the loop check status：

```
servcode Loopcheck get
```

Show the service code mapped to port 1：

```
servcode portServcode get 1
```

Map port 1 to service code 0：

```
servcode portServcode set 1 0
```

Show the AthTag association of service code 0：

```
servcode athtag get 0
```

**Full command list**

**Config**

- `servcode Config set <servcode_index>` — set a servcode config by index
- `servcode Config get <servcode_index>` — get a servcode config by index

**Loopcheck**

- `servcode Loopcheck set <enable|disable>` — set servcode loopcheck status
- `servcode Loopcheck get` — get servcode loopcheck status

**portServcode**

- `servcode portServcode set <port_id> <servcode_id>` — set port servcode
- `servcode portServcode get <port_id>` — get port servcode

**athtag**

- `servcode athtag set <servcode_index>` — set a servcode athtag by index
- `servcode athtag get <servcode_index>` — get a servcode athtag by index

---

## rsshash

*Compile guard: `IN_RSS_HASH`*

`rsshash` manages Receive Side Scaling (RSS) hash configuration, deciding how IPv4/IPv6 packets are hashed across multiple queues. You can set/get the configuration for IPv4, IPv6 or both (the structure is entered field by field). Use it to spread received traffic across queues by hash and avoid a single-queue bottleneck.

**Examples**

Show the combined IPv4/IPv6 RSS hash configuration：

```
rsshash Config get ipv4v6
```

Show the IPv4 RSS hash configuration：

```
rsshash Config get ipv4
```

Show the IPv6 RSS hash configuration：

```
rsshash Config get ipv6
```

Set the IPv4/IPv6 RSS hash (enter fields)：

```
rsshash Config set ipv4v6
```

**Full command list**

**Config**

- `rsshash Config set <ipv4v6|ipv4|ipv6>` — set ipv4/ipv6 rss hash code
- `rsshash Config get <ipv4v6|ipv4|ipv6>` — get ipv4/ipv6 rss hash code

---

## policer

*Compile guard: `IN_POLICER`*

`policer` manages ingress policers (token-bucket based ingress rate limiting and out-of-profile handling). You can configure the time slot, port/ACL entries (enter rate, burst and exceed actions field by field), view port/ACL/global counters, set FCS compensation, bypass certain frame types, remap priorities and use global control. Use it for ingress traffic contracts, counting out-of-profile packets or recoloring a priority.

**Examples**

Show the policer time slot：

```
policer timeslot get
```

Show the policer entry of port 1：

```
policer portentry get 1
```

Set the policer entry of port 1 (enter fields)：

```
policer portentry set 1
```

Show the policer counter of port 1：

```
policer portcounter get 1
```

Show the FCS compensation of port 1：

```
policer fcscompensation get 1
```

Show the bypass status of a frame type：

```
policer bypass get 0
```

Show the remap of priority 0：

```
policer priremap get 0
```

**Full command list**

**timeslot**

- `policer timeslot set  <value>` — Set timeslot value
- `policer timeslot get` — Get timeslot value

**portcounter**

- `policer portcounter get <port_id>` — Get port policer statistics

**aclcounter**

- `policer aclcounter get <index>` — Get acl policer statistics

**fcscompensation**

- `policer fcscompensation set <port_id> <value>` — Set port policer compensation byte
- `policer fcscompensation get <port_id>` — Get port policer compensation byte

**portentry**

- `policer portentry set <port_id>` — Set port policer entry
- `policer portentry get <port_id>` — Get port policer entry

**aclentry**

- `policer aclentry set <index>` — Set acl policer entry
- `policer aclentry get <index>` — Get acl policer entry

**globalcounter**

- `policer globalcounter get` — Get policer global counter

**bypass**

- `policer bypass set <frame_type> <enable>` — Set policer bypass drop packet
- `policer bypass get <frame_type>` — Get policer bypass drop packet

**priremap**

- `policer priremap set <priority> <remap>` — Set acl policer priority remap
- `policer priremap get <priority>` — Get acl policer priority remap

**ctrl**

- `policer ctrl set  <ctrl>` — Set policer ctrl
- `policer ctrl get  <ctrl>` — Get policer ctrl

---

## shaper

*Compile guard: `IN_SHAPER`*

`shaper` manages egress shapers (token-bucket based smooth rate limiting) across port, flow and queue levels. You can configure their time slots, tokens, shaping entries (enter rate/burst field by field), IPG compensation, and queue/flow shaping control. Use it to smoothly shape egress traffic to a target rate and remove bursts, or to rate-limit port/flow/queue separately. Unlike an ingress policer, a shaper buffers and delays rather than drops.

**Examples**

Show the port shaping time slot：

```
shaper porttimeslot get
```

Show the tokens of port 1：

```
shaper porttoken get 1
```

Show the shaper configuration of port 1：

```
shaper portshaper get 1
```

Set the shaper of port 1 (enter fields)：

```
shaper portshaper set 1
```

Show the shaper configuration of queue 0：

```
shaper queueshaper get 0
```

Show the shaper configuration of flow 1：

```
shaper flowshaper get 1
```

Show IPG compensation：

```
shaper ipgcompensation get
```

**Full command list**

**porttimeslot**

- `shaper porttimeslot set  <value>` — Set port shaper timeslot value
- `shaper porttimeslot get` — Get port shaper timeslot value

**flowtimeslot**

- `shaper flowtimeslot set  <value>` — Set flow shaper timeslot value
- `shaper flowtimeslot get` — Get flow shaper timeslot value

**queuetimeslot**

- `shaper queuetimeslot set  <value>` — Set queue shaper timeslot value
- `shaper queuetimeslot get` — Get queue shaper timeslot value

**porttoken**

- `shaper porttoken set  <port_id> <token value>` — Set port shaper token value
- `shaper porttoken get <port_id>` — Get port shaper token value

**flowtoken**

- `shaper flowtoken set  <flow_id> <token value>` — Set flow shaper token value
- `shaper flowtoken get <flow_id>` — Get flow shaper token value

**queuetoken**

- `shaper queuetoken set  <queue_id> <token value>` — Set queue shaper token value
- `shaper queuetoken get <queue_id>` — Get queue shaper token value

**portshaper**

- `shaper portshaper set  <port_id>` — Set port shaper entry
- `shaper portshaper get  <port_id>` — Get port shaper entry

**flowshaper**

- `shaper flowshaper set  <flow_id>` — Set flow shaper entry
- `shaper flowshaper get  <flow_id>` — Get flow shaper entry

**queueshaper**

- `shaper queueshaper set  <queue_id>` — Set queue shaper entry
- `shaper queueshaper get  <queue_id>` — Get queue shaper entry

**ipgcompensation**

- `shaper ipgcompensation set  <value>` — Set shaper IPG and Preamble value
- `shaper ipgcompensation get` — Get port shaper IPG and Preamble value

**queueshaperctrl**

- `shaper queueshaperctrl set  <ctrl>` — Set queue shaper ctrl
- `shaper queueshaperctrl get  <ctrl>` — Get queue shaper ctrl

**flowshaperctrl**

- `shaper flowshaperctrl set  <ctrl>` — Set flow shaper ctrl
- `shaper flowshaperctrl get  <ctrl>` — Get flow shaper ctrl

---

## bm

*Compile guard: `IN_BM`*

`bm` manages chip buffers. You can set per-port buffer control, the port-to-buffer-group mapping, group buffer counts, per-port reserved buffers (pre-allocated and activation counts), per-port static/dynamic thresholds and per-port buffer counters. Use it to tune buffer allocation, prevent one port from consuming too many buffers, set flow-control trigger thresholds or debug buffer-exhaustion drops.

**Examples**

Show the buffer control of port 1：

```
bm ctrl get 1
```

Show the buffer group mapping of port 1：

```
bm portgroupmap get 1
```

Show the buffer count of group 0：

```
bm groupbuff get 0
```

Show the reserved buffers of port 1：

```
bm portrsvbuff get 1
```

Show the static threshold of port 1：

```
bm portsthresh get 1
```

Show the buffer counter of port 1：

```
bm portcounter get 1
```

**Full command list**

**ctrl**

- `bm ctrl set <port_id> <status>` — set flowctrl mode
- `bm ctrl get <port_id>` — get flowctrl mode

**portgroupmap**

- `bm portgroupmap set <port_id> <group_id>` — set port group mapping
- `bm portgroupmap get <port_id>` — get port group mapping

**groupbuff**

- `bm groupbuff set <group_id> <buff_num>` — set group buffer
- `bm groupbuff get <group_id>` — get group buffer

**portrsvbuff**

- `bm portrsvbuff set <port_id> <prealloc_num> <react_num>` — set port reserved buffer
- `bm portrsvbuff get <port_id>` — get port reserved buffer

**portsthresh**

- `bm portsthresh set <port_id>` — set port static threshold
- `bm portsthresh get <port_id>` — get port static threshold

**portdthresh**

- `bm portdthresh set <port_id>` — set port dynamic threshold
- `bm portdthresh get <port_id>` — get port dynamic threshold

**portcounter**

- `bm portcounter get <port_id>` — get port counter

---

## debug

`debug` is the low-level debug module that reads and writes registers and fields directly. You can read/write PHY registers, switch registers, PSGMII registers and universal PHY registers, dump by group, read/write register fields by offset/length, dump ACL lists/rules/MAC entries, reset the device, view the SSDK configuration, run the PSGMII self-test, and control/view PHY counters. Use it to verify register values directly, locate hardware behavior or run an interface self-test. Register operations are risky; confirm the address and bit meaning before writing.

**Examples**

Read register 0 of PHY 0：

```
debug phy get 0 0
```

Write a value to register 0 of PHY 0：

```
debug phy set 0 0 0x1140
```

Read a switch register (address 0x0)：

```
debug reg get 0x0 4
```

Dump switch register group 0：

```
debug reg dump 0 0
```

Read a register field (address, offset, length)：

```
debug field get 0x0 0 4 4
```

Dump the debug register group：

```
debug dbgreg dump
```

Run the PSGMII self-test (enable, once)：

```
debug psgmii selftest enable 1
```

View the SSDK configuration：

```
debug ssdk config
```

Reset the device：

```
debug device reset
```

Show the PHY counters of port 1：

```
debug phycounter show 1
```

**Full command list**

**phy**

- `debug phy get <ph_id> <reg_addr>` — read phy register
- `debug phy set <ph_id> <reg_addr> <value>` — write phy register
- `debug phy dump <ph_id> <group id> <0-4>` — dump phy register group

**reg**

- `debug reg get <reg_addr> <4>` — read switch register
- `debug reg set <reg_addr> <value> <4>` — write switch register
- `debug reg dump <group id> <0-6>` — dump switch register group

**dbgreg**

- `debug dbgreg dump` — dump switch dbg register group

**psgmii**

- `debug psgmii selftest <enable> <times>` — ess switch psgmii self test

**preg**

- `debug preg get <reg_addr> <4>` — read psgmii register
- `debug preg set <reg_addr> <value> <4>` — write psgmii register

**field**

- `debug field get <reg_addr> <offset> <len> <4>` — read switch register field
- `debug field set <reg_addr> <offset> <len> <value> <4>` — write switch register field

**aclList**

- `debug aclList dump` — dump all acl list

**aclRule**

- `debug aclRule dump` — dump all acl rule

**aclMacEntry**

- `debug aclMacEntry dump` — dump all acl mac entry

**device**

- `debug device reset` — reset device

**ssdk**

- `debug ssdk config` — show ssdk configuration

**phycounter**

- `debug phycounter set <port_id> <enable|disable>` — set counter status of a port
- `debug phycounter get <port_id>` — get counter status of a port
- `debug phycounter show <port_id>` — show counter of a port

**uniphy**

- `debug uniphy get <uniphy_index> <reg_addr> <4>` — read uniphy register
- `debug uniphy set <uniphy_index> <reg_addr> <value> <4>` — write uniphy register

---

## device

`device` manages device-level information. You can set the current device ID (to switch targets in a multi-device environment) and query the PPE (Packet Processing Engine) capacity to learn hardware table/engine capabilities. Usually you confirm the device ID first after entering the shell, then do other configuration.

**Examples**

Set the current device ID to 0：

```
device id set 0
```

Query the PPE capacity：

```
device ppe_capacity get
```

Set device 0 in one-shot mode from the system shell：

```
ssdk_sh device id set 0
```

**Full command list**

**id**

- `device id set <dev_id>` — set device id

**ppe_capacity**

- `device ppe_capacity get` — get ppe capacity

---

## ptp

*Compile guard: `IN_PTP`*

`ptp` manages the Precision Time Protocol (IEEE 1588). You can configure per-port PTP and reference clocks (local/synce/external), receive timestamp modes (mdio/embed), packet timestamps and the timestamp engine, grandmaster mode, current time (set/get/clear), time and frequency adjustment, link delay, security, PPS signal control, CRC recalculation, asymmetric correction, waveform, time snapshots, UART ToD, the enhanced timestamp engine, triggers and capture, interrupts, and RTC sync. Use it for hardware timestamping, clock synchronization, PPS output, or time triggers/capture.

**Examples**

Show the PTP configuration of port 1：

```
ptp Config get 1
```

Show the reference clock of port 1：

```
ptp ReferenceClock get 1
```

Set the reference clock of port 1 to external：

```
ptp ReferenceClock set 1 external
```

Show the receive timestamp mode of port 1：

```
ptp RxTimestampMode get 1
```

Show the current time of port 1：

```
ptp Time get 1
```

Show the PPS control status of port 1：

```
ptp PPSSigCtrl get 1
```

Show the link delay of port 1：

```
ptp LinkDelay get 1
```

Show the timestamp of port 1 (RX)：

```
ptp Timestamp get 1 RX
```

Show the RTC sync of port 1：

```
ptp RtcSync get 1
```

**Full command list**

**Config**

- `ptp Config set <port_id>` — set PTP config
- `ptp Config get <port_id>` — get PTP config

**ReferenceClock**

- `ptp ReferenceClock set <port_id> <local|synce|external>` — set PTP reference clock
- `ptp ReferenceClock get <port_id>` — get PTP reference clock

**RxTimestampMode**

- `ptp RxTimestampMode set <port_id> <mdio|embed>` — set PTP RX side timestamp mode
- `ptp RxTimestampMode get <port_id>` — get PTP RX side timestamp mode

**Timestamp**

- `ptp Timestamp get <port_id> <RX|TX>` — get PTP RX/TX side timestamp
- `ptp Timestamp show <port_id> <0:ingress|1:egress>` — show all PTP RX/TX side timestamps

**PktTimestamp**

- `ptp PktTimestamp set <port_id>` — set PTP packet received timestamp
- `ptp PktTimestamp get <port_id>` — get PTP packet received timestamp

**GrandmasterMode**

- `ptp GrandmasterMode set <port_id>` — set PTP grandmaster mode
- `ptp GrandmasterMode get <port_id>` — get PTP grandmaster mode

**Time**

- `ptp Time set <port_id>` — set PTP local RTC time
- `ptp Time get <port_id>` — get PTP local RTC time
- `ptp Time clear <port_id>` — clear PTP local RTC time

**AdjustTime**

- `ptp AdjustTime set <port_id>` — set adjust time to PTP local RTC time

**AdjustFreq**

- `ptp AdjustFreq set <port_id>` — set adjust frequency of PTP local RTC time
- `ptp AdjustFreq get <port_id>` — get adjust frequency of PTP local RTC time

**LinkDelay**

- `ptp LinkDelay set <port_id>` — set PTP link delay value
- `ptp LinkDelay get <port_id>` — get PTP link delay value

**Security**

- `ptp Security set <port_id>` — set PTP security value
- `ptp Security get <port_id>` — get PTP security value

**PPSSigCtrl**

- `ptp PPSSigCtrl set <port_id>` — set PTP PPS Signal Control
- `ptp PPSSigCtrl get <port_id>` — get PTP PPS Signal Control

**CRCRecalc**

- `ptp CRCRecalc set <port_id> <enable|disable>` — set PTP RX CRC recalculate status
- `ptp CRCRecalc get <port_id>` — get PTP RX CRC recalculate status

**AsymCorrection**

- `ptp AsymCorrection set <port_id>` — set PTP Asymmetry correction
- `ptp AsymCorrection get <port_id>` — get PTP Asymmetry correction

**Waveform**

- `ptp Waveform set <port_id>` — set PTP output waveform
- `ptp Waveform get <port_id>` — get PTP output waveform

**TimeSnapshot**

- `ptp TimeSnapshot set <port_id> <enable|disable>` — set PTP RTC Time Snapshot
- `ptp TimeSnapshot get <port_id>` — get PTP RTC Time Snapshot

**IncrementSyncFromClock**

- `ptp IncrementSyncFromClock set <port_id> <enable|disable>` — set PTP RTC increment Sync from clock
- `ptp IncrementSyncFromClock get <port_id>` — get PTP RTC increment Sync from clock

**ToDUart**

- `ptp ToDUart set <port_id>` — set PTP TOD UART configuration
- `ptp ToDUart get <port_id>` — get PTP TOD UART configuration

**EnhancedTimestampEngine**

- `ptp EnhancedTimestampEngine set <port_id> <RX|TX>` — set PTP Enhanced Timestamp Engine
- `ptp EnhancedTimestampEngine get <port_id> <RX|TX>` — get PTP Enhanced Timestamp Engine

**Trigger**

- `ptp Trigger set <port_id> <trigger_id>` — set PTP Trigger configuration
- `ptp Trigger get <port_id> <trigger_id>` — get PTP Trigger configuration

**Capture**

- `ptp Capture set <port_id> <capture_id>` — set PTP Capture configuration
- `ptp Capture get <port_id> <capture_id>` — get PTP Capture configuration

**Interrupt**

- `ptp Interrupt set <port_id>` — set PTP Interrupt mask
- `ptp Interrupt get <port_id>` — get PTP Interrupt mask

**RtcSync**

- `ptp RtcSync set <port_id> <rtc_src_type> <src_id>` — set PTP RTC sync config
- `ptp RtcSync get <port_id>` — get PTP RTC sync config

---

## sfp

*Compile guard: `IN_SFP`*

`sfp` reads the EEPROM identity and digital diagnostics (DDM/DOM) of SFP/SFP+ modules. You can view the device type, transceiver code, rate encoding, link length, vendor info, laser wavelength, options, control rate, enhanced configuration, diagnostic thresholds, calibration constants, real-time diagnostic data (temperature/voltage/TX-RX power), diagnostic control status, alarm flags and check codes (base/ext/dmi). Use it to identify module specs, confirm vendor compatibility or view optical power and alarms.

**Examples**

Show the overall module data of port 1：

```
sfp Data get 1
```

Show the device type of port 1：

```
sfp DevType get 1
```

Show the vendor info of port 1：

```
sfp VendorInfo get 1
```

Show the laser wavelength of port 1：

```
sfp LaserWaveLength get 1
```

Show real-time diagnostic data of port 1：

```
sfp DiagRealTimeData get 1
```

Show diagnostic thresholds of port 1：

```
sfp DiagThreshold get 1
```

Show alarm flags of port 1：

```
sfp DiagAlarmWarnFlag get 1
```

Show the base check code of port 1：

```
sfp CheckCode get 1 base
```

**Full command list**

**Data**

- `sfp Data get <port_id>` — get sfp data
- `sfp Data set <port_id>` — set sfp data

**DevType**

- `sfp DevType get <port_id>` — get sfp device type

**TransceiverCode**

- `sfp TransceiverCode get <port_id>` — get sfp transceiver code

**RateEncode**

- `sfp RateEncode get <port_id>` — get sfp rate encode

**LinkLength**

- `sfp LinkLength get <port_id>` — get sfp link length

**VendorInfo**

- `sfp VendorInfo get <port_id>` — get sfp vendor info

**LaserWaveLength**

- `sfp LaserWaveLength get <port_id>` — get sfp laser wavelength

**Option**

- `sfp Option get <port_id>` — get sfp option

**CtrlRate**

- `sfp CtrlRate get <port_id>` — get sfp control rate limit

**EnhancedCfg**

- `sfp EnhancedCfg get <port_id>` — get sfp enhanced config

**DiagThreshold**

- `sfp DiagThreshold get <port_id>` — get sfp diagnostic threshold

**DiagCalConst**

- `sfp DiagCalConst get <port_id>` — get sfp diagnostic calibration constants

**DiagRealTimeData**

- `sfp DiagRealTimeData get <port_id>` — get sfp diagnostic monitor data

**DiagCtrlStatue**

- `sfp DiagCtrlStatue get <port_id>` — get sfp diagnostic control & status bits

**DiagAlarmWarnFlag**

- `sfp DiagAlarmWarnFlag get <port_id>` — get sfp diagnostic alarm warning flag

**CheckCode**

- `sfp CheckCode get <port_id> <base|ext|dmi>` — get sfp check code

---

## vport

*Compile guard: `IN_VPORT`*

`vport` manages the relationship between virtual ports and physical ports. You can set/get the physical port corresponding to a virtual port, and its state check. On chips that use virtual ports/port-group abstraction, use it to map a logical virtual port to an actual physical port or to check its state.

**Examples**

Show the physical port of virtual port 0：

```
vport phyport get 0
```

Map virtual port 0 to physical port 1：

```
vport phyport set 0 1
```

Show the state check of virtual port 0：

```
vport state_check get 0
```

Set the state of virtual port 0 (enter fields)：

```
vport state_check set 0 enable
```

**Full command list**

**phyport**

- `vport phyport set <port_id> <physical_port>` — set physical port of vport
- `vport phyport get <port_id>` — get physical port of vport

**state_check**

- `vport state_check set <port_id> <state>` — set check state of vport
- `vport state_check get <port_id>` — get check state of vport

---

## tunnel

*Compile guard: `IN_TUNNEL`*

`tunnel` is the main tunneling module, managing tunnel interfaces, encapsulation and decapsulation. You can configure tunnel interfaces, encap rules, tunnel IDs per L3 interface/port, VLAN interfaces, encap/decap entries (enter tunnel ID, endpoints, protocol field by field), global configuration, port interfaces, encap header control, tunnel UDF profiles, decap/encap ECN handling, decap format control, decap keys, decap enablement and actions, and decap counters. Use it to configure IP tunnel encap/decap, ECN or custom match fields.

**Examples**

Show tunnel interface 0 configuration：

```
tunnel intf get 0
```

Show encap rule 0：

```
tunnel encap_rule get 0
```

Show all encap entries：

```
tunnel encap_entry show
```

Show all decap entries：

```
tunnel decap_entry show
```

Add a decap entry (enter fields)：

```
tunnel decap_entry add 0 0
```

Show the global tunnel configuration：

```
tunnel global_cfg get
```

Show decap ECN handling：

```
tunnel decap_ecn get 0
```

Show decap enablement of tunnel 0：

```
tunnel decap_en get 0
```

Show the decap counter of tunnel 0：

```
tunnel decap_counter get 0
```

**Full command list**

**intf**

- `tunnel intf set <tlif_index> <intf>` — set intf of tunnel
- `tunnel intf get <tlif_index>` — get intf of tunnel

**encap_rule**

- `tunnel encap_rule set <rule_id> <encap_rule_entry>` — set encap_rule_entry of tunnel
- `tunnel encap_rule get <rule_id>` — get encap_rule_entry of tunnel
- `tunnel encap_rule del <rule_id>` — delete encap_rule_entry of tunnel

**encap_intf_tunnelid**

- `tunnel encap_intf_tunnelid set <l3if_index> <encap_intf_tunnelid>` — set encap_intf_tunnelid of tunnel
- `tunnel encap_intf_tunnelid get <l3if_index>` — get encap_intf_tunnelid of tunnel

**vlan_intf**

- `tunnel vlan_intf add  <vlan_intf>` — add vlan_intf of tunnel
- `tunnel vlan_intf getfirst` — get the first vlan_intf of tunnel
- `tunnel vlan_intf getnext <vlan_intf>` — get the next vlan_intf of tunnel
- `tunnel vlan_intf del <vlan_intf>` — delete vlan_intf of tunnel
- `tunnel vlan_intf show` — show decap vlan entries

**encap_port_tunnelid**

- `tunnel encap_port_tunnelid set <port_id> <encap_port_tunnelid>` — set encap_port_tunnelid of tunnel
- `tunnel encap_port_tunnelid get <port_id>` — get encap_port_tunnelid of tunnel

**decap_entry**

- `tunnel decap_entry add <mode> <decap_entry>` — add decap_entry of tunnel
- `tunnel decap_entry get <mode> <decap_entry>` — get the decap_entry of tunnel
- `tunnel decap_entry getnext <mode> <decap_entry>` — get the next decap_entry of tunnel
- `tunnel decap_entry del <mode>` — delete decap_entry of tunnel
- `tunnel decap_entry show` — show decap entries
- `tunnel decap_entry flush` — flush decap entries

**encap_entry**

- `tunnel encap_entry add <tunnel_id> <encap_entry>` — add encap_entry of tunnel
- `tunnel encap_entry get <tunnel_id>` — get the encap_entry of tunnel
- `tunnel encap_entry getnext <tunnel_id>` — show the encap_entry of tunnel
- `tunnel encap_entry del <tunnel_id>` — del the encap_entry of tunnel
- `tunnel encap_entry show` — show encap entries

**global_cfg**

- `tunnel global_cfg set <global_cfg>` — set global_cfg of tunnel
- `tunnel global_cfg get` — get global_cfg of tunnel

**port_intf**

- `tunnel port_intf set <port_id> <port_intf>` — set port_intf of tunnel
- `tunnel port_intf get <port_id>` — get port_intf of tunnel

**encap_header_ctrl**

- `tunnel encap_header_ctrl set <encap_header_ctrl>` — set global encap header control of tunnel
- `tunnel encap_header_ctrl get` — get global encap header control of tunnel

**udfprofileEntry**

- `tunnel udfprofileEntry add <profile_id>` — add a udf profile entry
- `tunnel udfprofileEntry del <profile_id>` — del a udf profile entry
- `tunnel udfprofileEntry getfirst <profile_id>` — get first udf profile entry
- `tunnel udfprofileEntry getnext <profile_id>` — get next udf profile entry
- `tunnel udfprofileEntry show <profile_id>` — show all tunnel udfprofile entry

**udfprofilecfg**

- `tunnel udfprofilecfg set <profile_id> <0-3> <l2/l3/l4/overlay/program/payload> <offset>` — set udfprofile cfg
- `tunnel udfprofilecfg get <profile_id> <0-3>` — get udfprofile cfg

**decap_ecn**

- `tunnel decap_ecn set <ecn_rule> <ecn_action>` — set decap ecn of tunnel
- `tunnel decap_ecn get <ecn_rule>` — get decap ecn of tunnel

**encap_ecn**

- `tunnel encap_ecn set <ecn_rule> <ecn_value>` — set encap ecn of tunnel
- `tunnel encap_ecn get <ecn_rule>` — get encap ecn of tunnel

**decap_exp_fmt_ctrl**

- `tunnel decap_exp_fmt_ctrl set <port_id> <enable/disable>` — set excep format control of tunnel decap
- `tunnel decap_exp_fmt_ctrl get <port_id>` — get excep format control of tunnel decap

**decap_key**

- `tunnel decap_key set <tunnel_type> <tunnel_key>` — set decap key generation
- `tunnel decap_key get <tunnel_type>` — get decap key generation

**decap_en**

- `tunnel decap_en set <tunnel_index> <enable>` — set decap enable
- `tunnel decap_en get <tunnel_index>` — get decap enable

**decap_action**

- `tunnel decap_action update <tunnel_index> <tunnel_aciton>` — update decap action

**decap_counter**

- `tunnel decap_counter get <tunnel_index>` — get decap counter

---

## vxlan

*Compile guard: `IN_VXLAN`*

`vxlan` manages VXLAN and VXLAN-GPE entries. You can add/delete/iterate entries and show the whole table (distinguishing vxlan vs vxlan-gpe), and configure the GPE protocol. Use it to build a VXLAN virtual Layer-2 network or to carry protocol identifiers with VXLAN-GPE.

**Examples**

Show all VXLAN entries：

```
vxlan entry show 0
```

Show all VXLAN-GPE entries：

```
vxlan entry show 1
```

Add a VXLAN entry (enter fields)：

```
vxlan entry add 0
```

Show the GPE protocol configuration：

```
vxlan gpeprotocfg get
```

Delete a VXLAN entry (enter fields)：

```
vxlan entry del 0
```

**Full command list**

**entry**

- `vxlan entry add <vxlan_type>` — add a vxlan entry
- `vxlan entry del <vxlan_type>` — delete a vxlan entry
- `vxlan entry getfirst <vxlan_type>` — get first vxlan entry
- `vxlan entry getnext <vxlan_type>` — get next vxlan entry
- `vxlan entry show <0:vxlan|1:vxlan-gpe>` — show all vxlan entry

**gpeprotocfg**

- `vxlan gpeprotocfg set` — set vxlan-gpe proto cfg
- `vxlan gpeprotocfg get` — get vxlan-gpe proto cfg

---

## geneve

*Compile guard: `IN_GENEVE`*

`geneve` manages Geneve tunnel entries. You can add/delete/iterate entries and show the whole table. Geneve is a generic network virtualization encapsulation that can carry variable options. Use it to configure Geneve tunnels.

**Examples**

Show all Geneve entries：

```
geneve entry show
```

Add a Geneve entry (enter fields)：

```
geneve entry add
```

Get the first Geneve entry：

```
geneve entry getfirst
```

Delete a Geneve entry (enter fields)：

```
geneve entry del
```

**Full command list**

**entry**

- `geneve entry add` — add a geneve entry
- `geneve entry del` — delete a geneve entry
- `geneve entry getfirst` — get first geneve entry
- `geneve entry getnext` — get next geneve entry
- `geneve entry show` — show all geneve entry

---

## mapt

*Compile guard: `IN_MAPT`*

`mapt` manages the decapsulation of MAP-T (stateless IPv6/IPv4 address and port translation). You can set decapsulation control, rule entries, decap entries (entered field by field) and enablement. Use it when the device translates IPv6 to IPv4 according to MAP-T rules and handles decapsulation.

**Examples**

Show MAP-T decapsulation control：

```
mapt decap_ctrl get
```

Show decap rule entry 0：

```
mapt decap_rule_entry get 0
```

Show all decap entries：

```
mapt decap_entry show
```

Add a decap entry (enter fields)：

```
mapt decap_entry add
```

Show the enablement of MAP-T index 0：

```
mapt decap_en get 0
```

**Full command list**

**decap_ctrl**

- `mapt decap_ctrl set  <decap_ctrl>` — set decap_ctrl of mapt
- `mapt decap_ctrl get` — get decap_ctrl of mapt

**decap_rule_entry**

- `mapt decap_rule_entry set <rule_id> <decap_rule_entry>` — set decap_rule_entry of mapt
- `mapt decap_rule_entry get <rule_id>` — get decap_rule_entry of mapt
- `mapt decap_rule_entry del <rule_id>` — get decap_rule_entry of mapt

**decap_entry**

- `mapt decap_entry add  <decap_entry>` — add decap_entry of mapt
- `mapt decap_entry del  <decap_entry>` — delete decap_entry of mapt
- `mapt decap_entry getfirst` — get first decap_entry of mapt
- `mapt decap_entry getnext <decap_entry>` — get next decap_entry of mapt
- `mapt decap_entry show` — show mapt decap entries

**decap_en**

- `mapt decap_en set <mapt_index> <enable>` — set decap enable
- `mapt decap_en get <mapt_index>` — get decap enable

---

## tunnelprogram

*Compile guard: `IN_TUNNEL_PROGRAM`*

`tunnelprogram` manages tunnel programs, i.e. custom encapsulation handlers. You can add/delete/iterate program entries, show each program (program0-5), configure the program and manage its UDF fields. Use it to customize encapsulation flows or flexibly build tunnel handling based on UDF.

**Examples**

Show all tunnel programs (program0)：

```
tunnelprogram entry show 0
```

Add a tunnel program entry (enter fields)：

```
tunnelprogram entry add 0
```

Show the configuration of program 0：

```
tunnelprogram cfg get 0
```

Show the UDF of program 0：

```
tunnelprogram udf show 0
```

Delete a tunnel program entry (enter fields)：

```
tunnelprogram entry del 0
```

**Full command list**

**entry**

- `tunnelprogram entry add <program_type>` — add a tunnel program entry
- `tunnelprogram entry del <program_type>` — delete a tunnel program entry
- `tunnelprogram entry getfirst <program_type>` — get first tunnel program entry
- `tunnelprogram entry getnext <program_type>` — get next tunnel program entry
- `tunnelprogram entry show <0:program0|...|5:program5>` — show all program entry

**cfg**

- `tunnelprogram cfg set <program_type>` — set tunnel program configuration
- `tunnelprogram cfg get <program_type>` — get tunnel program configuration

**udf**

- `tunnelprogram udf add <program_type>` — add a tunnel program udf entry
- `tunnelprogram udf del <program_type>` — delete a tunnel program udf entry
- `tunnelprogram udf getfirst <program_type>` — get first tunnel program udf entry
- `tunnelprogram udf getnext <program_type>` — get next tunnel program udf entry
- `tunnelprogram udf show <0:program0|...|5:program5>` — show all program udf rules

---

## athtag

*Compile guard: `IN_ATHTAG`*

`athtag` manages the Atheros tag. You can configure the tag priority mapping (ingress/egress/both), port mapping, and per-port receive/transmit tag handling. Use it to carry priority/port information in the Atheros header and map it in the RX/TX directions.

**Examples**

Show the ingress priority mapping：

```
athtag primapping get ingress
```

Show the ingress port mapping：

```
athtag portmapping get ingress
```

Show the RX tag handling of port 1：

```
athtag rx get 1
```

Show the TX tag handling of port 1：

```
athtag tx get 1
```

Set the ingress priority mapping (enter fields)：

```
athtag primapping set ingress
```

**Full command list**

**primapping**

- `athtag primapping set <ingress|egress|both>` — set athtag priority mapping base on direction
- `athtag primapping get <ingress|egress>` — get athtag priority mapping base on direction

**portmapping**

- `athtag portmapping set <ingress|egress|both>` — set athtag port mapping base on direction
- `athtag portmapping get <ingress|egress>` — get athtag port mapping base on direction

**rx**

- `athtag rx set <port_id>` — set athtag rx configuration base on port
- `athtag rx get <port_id>` — get athtag rx configuration base on port

**tx**

- `athtag tx set <port_id>` — set athtag tx configuration base on port
- `athtag tx get <port_id>` — get athtag tx configuration base on port

---

## help

`help` is the help entry. Typing help lists all top-level commands and their descriptions; use `?` at any level for context-sensitive help (commands, objects, actions or parameter formats).

**Examples**

List all top-level commands：

```
help
```

View the objects of a command (type ? after the command)：

```
port ?
```

View the actions of an object (type ? after the object)：

```
port duplex ?
```

**Full command list**


---

## quit

`quit` exits the SSDK Shell (equivalent to q). On exit it cleans up resources and restores the terminal settings.

**Examples**

Exit the shell：

```
quit
```

Exit using the short form：

```
q
```

**Full command list**


---
