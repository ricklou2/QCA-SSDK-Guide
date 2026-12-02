# 命令參考

**語言:** [English](../en/command-reference.md) · [简体中文](../zh-Hans/command-reference.md) · 繁體中文

[返回 README](../../README.zh-Hant.md)

## 模組導航

[port](#port) · [vlan](#vlan) · [portVlan](#portvlan) · [fdb](#fdb) · [acl](#acl) · [qos](#qos) · [igmp](#igmp) · [leaky](#leaky) · [mirror](#mirror) · [rate](#rate) · [sec](#sec) · [stp](#stp) · [mib](#mib) · [led](#led) · [cosmap](#cosmap) · [misc](#misc) · [ip](#ip) · [flow](#flow) · [nat](#nat) · [trunk](#trunk) · [interface](#interface) · [vsi](#vsi) · [qm](#qm) · [ctrlpkt](#ctrlpkt) · [servcode](#servcode) · [rsshash](#rsshash) · [policer](#policer) · [shaper](#shaper) · [bm](#bm) · [debug](#debug) · [device](#device) · [ptp](#ptp) · [sfp](#sfp) · [vport](#vport) · [tunnel](#tunnel) · [vxlan](#vxlan) · [geneve](#geneve) · [mapt](#mapt) · [tunnelprogram](#tunnelprogram) · [athtag](#athtag) · [help](#help) · [quit](#quit)

## port

*編譯開關：`IN_PORTCONTROL`*

`port` 是物件最多的模組，管理單個物理埠的全部屬性：速率與雙工、自協商及通告能力、MAC-PHY 介面與介質模式、Atheros 幀頭、流控與背壓、EEE 節能、各類環回與線纜診斷、上下電與復位、WoL 網路喚醒、幀長/MTU、混雜與源過濾以及埠計數。排查協商異常、強制速率雙工、開關 EEE、做環回和線纜檢測時使用。所有寫操作直接作用於硬體，立即生效但重啟後丟失，需持久化時應寫入開機指令碼。

**示例**

檢視 1 號埠鏈路是否接通：

```
port linkstatus get 1
```

檢視 1 號埠當前雙工模式：

```
port duplex get 1
```

檢視 1 號埠當前速率：

```
port speed get 1
```

一次性檢視所有埠鏈路：

```
port ptslinkstatus get
```

把 1 號埠強制為千兆全雙工：先設速率再設雙工：

```
port speed set 1 1000
```

（接上）設定全雙工：

```
port duplex set 1 full
```

重新觸發 1 號埠自協商：

```
port autoNeg restart 1
```

關閉 1 號埠 EEE 節能（排查節能導致的丟包）：

```
port Ieee8023az set 1 disable
```

開啟 1 號埠流控：

```
port flowCtrl set 1 enable
```

對 1 號埠做線纜診斷（0 通常表示全部線對）：

```
port cdt run 1 0
```

把 1 號埠最大幀長設為 9000：

```
port frameMaxSize set 1 9000
```

讀取 1 號埠計數器：

```
port counter get 1
```

**完整命令列表**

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

*編譯開關：`IN_VLAN`*

`vlan` 管理 802.1Q VLAN 表本身：建立或刪除 VLAN、更新成員點陣圖、查詢與遍歷、設定轉發資料庫 FID、新增/刪除成員埠並指定標籤方式（tagged/untagged/unmodified）、控制該 VLAN 的學習狀態以及 LAN/WAN 角色。它關注的是"VLAN 全域性表項"，而埠如何處理標籤則由 `portVlan` 負責。新建 VLAN 後通常還要配合成員埠和埠 VLAN 規則才能正常轉發。

**示例**

建立 VLAN 100：

```
vlan entry create 100
```

檢視 VLAN 100 是否存在及其內容：

```
vlan entry find 100
```

把 1 號埠以 tagged 方式加入 VLAN 100：

```
vlan member add 100 1 tagged
```

把 2 號埠以 untagged 方式加入 VLAN 100：

```
vlan member add 100 2 untagged
```

從 VLAN 100 移除 3 號埠：

```
vlan member del 100 3
```

關閉 VLAN 100 的地址學習：

```
vlan learnsts set 100 disable
```

列出全部 VLAN 表項：

```
vlan entry show
```

刪除 VLAN 100：

```
vlan entry del 100
```

**完整命令列表**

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

*編譯開關：`IN_PORTVLAN`*

`portVlan` 管理**埠側**的 VLAN 行為，是埠劃分與 QinQ/轉換的核心。入口方向可設檢查嚴格程度（disable/secure/check/fallback）和接納幀型別（all/tagged/untagged），出口方向決定標籤處理（unmodified/untagged/tagged/hybrid/untouched）。還包括預設 CVID/SVID、強制 VID、TPID、優先順序與標籤傳播、VLAN 轉換（含高階轉換）、QinQ 模式與角色、埠隔離（isol/isol_group）、入口/出口過濾以及虛擬埠組。做基於埠的 VLAN、雙層標籤、VLAN 對映和埠互訪隔離時使用。

**示例**

檢視 1 號埠入口 VLAN 檢查模式：

```
portVlan ingress get 1
```

把 1 號埠入口設為 secure 嚴格檢查：

```
portVlan ingress set 1 secure
```

檢視 1 號埠出口標籤模式：

```
portVlan egress get 1
```

把 1 號埠出口設為 untagged：

```
portVlan egress set 1 untagged
```

設定 1 號埠預設 CVID 為 100：

```
portVlan defaultCVid set 1 100
```

僅允許 1 號埠接納帶標籤幀：

```
portVlan invlan set 1 admit_tagged
```

把 1 號埠 QinQ 角色設為 edge：

```
portVlan qinqRole set 1 edge
```

檢視 1 號埠隔離控制：

```
portVlan isol get 1
```

檢視 1 號埠 VLAN 轉換未命中動作：

```
portVlan translationmissaction get 1
```

**完整命令列表**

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

*編譯開關：`IN_FDB`*

`fdb` 管理二層轉發資料庫（MAC 地址表）。可新增/刪除/查詢單條靜態或動態條目、清空整表或按埠清空、遍歷硬體與軟體表、設定老化時間與老化控制、控制埠學習與全域性學習、配置學習數量上限及超限動作、管理保留條目（resventry）、埠 MAC 限制以及 RFS 轉發表。排查 MAC 學不到、地址漂移、需要繫結靜態 MAC 或限制埠 MAC 數量時使用。條目結構體（fdbentry）會逐欄位互動輸入（MAC、FID、目的埠、靜態標誌等）。

**示例**

檢視整個 FDB 表（硬體表）：

```
fdb entry show 0
```

新增一條靜態 FDB 條目（隨後逐欄位輸入）：

```
fdb entry add
```

查詢指定 FDB 條目（逐欄位輸入匹配條件）：

```
fdb entry find
```

清空所有動態 FDB 條目（0=僅動態）：

```
fdb entry flush 0
```

清空 1 號埠的所有 FDB 條目：

```
fdb portEntry flush 1 1
```

檢視全域性老化時間：

```
fdb ageTime get
```

關閉 1 號埠的地址學習：

```
fdb portLearn set 1 disable
```

檢視 1 號埠學習數量上限：

```
fdb ptlearnlimit get 1
```

檢視 1 號埠學習超限後的動作：

```
fdb ptlearnexceedcmd get 1
```

**完整命令列表**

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

*編譯開關：`IN_ACL`*

`acl` 實現硬體訪問控制列表。先建立 ACL 列表（list，含優先順序）並把它繫結到埠/方向等物件，再向列表新增規則（rule，規則結構體逐欄位輸入匹配條件與動作），可啟用/停用規則、查詢命中。還支援 UDF（使用者自定義欄位）匹配：透過 udfprofile 配置基於 L2/L3/L4 偏移的提取欄位，以及源過濾狀態、MAC 條目和規則計數器。需要按五元組/報文欄位過濾、映象或上送 CPU 時使用。

**示例**

建立 ACL 列表 1，優先順序 10：

```
acl list create 1 10
```

把列表 1 繫結到物件（方向 0、物件型別 0、物件索引 1）：

```
acl list bind 1 0 0 1
```

向列表 1 新增規則（隨後逐欄位輸入）：

```
acl rule add 1 1 1
```

啟用列表 1 中的規則：

```
acl rule active 1 1 1
```

停用列表 1 中的規則：

```
acl rule deactive 1 1 1
```

檢視 ACL 全域性狀態：

```
acl status get
```

檢視 ACL 規則計數器（條目索引 1）：

```
acl counter get 1
```

銷燬 ACL 列表 1：

```
acl list destroy 1
```

**完整命令列表**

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

*編譯開關：`IN_QOS`*

`qos` 管理服務質量與佇列排程。可設定全域性/埠排程模式（sp 嚴格優先順序、wrr 加權輪詢、mix/mixplus 混合）、配置傳送緩衝區數量與 RED 丟棄、把 802.1p（up）或 DSCP 對映到佇列、選擇埠 QoS 優先順序來源（da/up/dscp/flow）及預設優先順序、配置佇列重標記、PCP/DSCP/flow 到 cosmap 的對映、層級排程器（qscheduler）、環形佇列與埠佇列資源。需要區分業務優先順序、保證低時延業務或限制某類流量頻寬時使用。

**示例**

檢視全域性排程模式：

```
qos schMode get
```

把全域性排程設為 WRR（佇列權重 0,1,2,3）：

```
qos schMode set wrr 0,1,2,3
```

把 802.1p 優先順序 5 對映到佇列 3：

```
qos up2q set 5 3
```

把 DSCP 46 對映到佇列 3：

```
qos dscp2q set 46 3
```

檢視 1 號埠 QoS 優先順序來源：

```
qos ptMode get 1 up
```

設定 1 號埠預設 802.1p 優先順序為 0：

```
qos ptDefaultUp set 1 0
```

檢視 1 號埠排程模式：

```
qos ptschMode get 1
```

檢視 1 號埠可用佇列：

```
qos portqueues get 1
```

**完整命令列表**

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

*編譯開關：`IN_IGMP`*

`igmp` 管理 IGMP/MLD 組播偵聽。可開關埠偵聽、設定組播報文動作（forward/drop/複製或重定向 CPU）、控制 join/leave 處理、指定路由埠（rp）、設定動態建立、靜態組、leaky 與 IGMPv3、組播佇列、埠學習限制及超限動作，並透過 multi 維護組播組條目。需要讓組播只分發到真正訂閱的埠、避免組播泛洪時使用。

**示例**

在 1 號埠開啟 IGMP 偵聽：

```
igmp mode set 1 enable
```

檢視 1 號埠偵聽狀態：

```
igmp mode get 1
```

檢視組播報文全域性動作：

```
igmp cmd get
```

把組播報文動作設為轉發：

```
igmp cmd set forward
```

指定路由埠為 0,1：

```
igmp rp set 0,1
```

開啟動態組建立：

```
igmp createStatus set enable
```

檢視所有組播組：

```
igmp multi show
```

開啟 IGMPv3 支援：

```
igmp version3 set enable
```

**完整命令列表**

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

*編譯開關：`IN_LEAKY`*

`leaky` 控制"洩漏"行為，即在緩衝擁塞時是否讓特定報文跳過正常流控強制轉發。可分別設定單播（ucMode）、組播（mcMode）的全域性洩漏維度（port 埠級或 fdb 表級），以及 ARP 洩漏和按埠的單播/組播洩漏開關。需要在擁塞時保證關鍵報文（如 ARP）不被丟棄，或反過來嚴格執行流控時使用。

**示例**

檢視全域性單播洩漏模式：

```
leaky ucMode get
```

把全域性單播洩漏設為埠級：

```
leaky ucMode set port
```

檢視全域性組播洩漏模式：

```
leaky mcMode get
```

在 1 號埠開啟 ARP 洩漏：

```
leaky arpMode set 1 enable
```

檢視 1 號埠 ARP 洩漏狀態：

```
leaky arpMode get 1
```

在 1 號埠開啟單播洩漏：

```
leaky ptUcMode set 1 enable
```

檢視 1 號埠組播洩漏狀態：

```
leaky ptMcMode get 1
```

**完整命令列表**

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

*編譯開關：`IN_MIRROR`*

`mirror` 配置埠映象。先設定分析埠（analyPt，即接抓包裝置的目標埠），再對被映象埠分別開啟入方向（ptIngress）和出方向（ptEgress）映象，並用 analyCfg 選擇整體映象方向（both/ingress/egress）。需要在不影響業務的前提下抓取某埠收發的報文進行分析時使用。

**示例**

檢視當前分析埠：

```
mirror analyPt get
```

把 5 號埠設為分析埠：

```
mirror analyPt set 5
```

在 1 號埠開啟入方向映象：

```
mirror ptIngress set 1 enable
```

在 1 號埠開啟出方向映象：

```
mirror ptEgress set 1 enable
```

檢視整體映象方向配置：

```
mirror analyCfg get
```

把整體映象方向設為雙向：

```
mirror analyCfg set both
```

檢視 1 號埠入方向映象狀態：

```
mirror ptIngress get 1
```

**完整命令列表**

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

*編譯開關：`IN_RATE`*

`rate` 管理各類速率限制與整形。可設定埠入/出方向限速（ptIngress/ptEgress，單位 kbps）、佇列出口限速（qEgress）、風暴抑制（stormCtrl 針對單播/組播/廣播，配合 stormCtrlRate 包每秒）、埠/佇列/ACL 的 policer 與 shaper，以及附加速率位元組和全域性流使能。需要限制埠頻寬、抑制廣播風暴或對特定佇列/ACL 流量限速時使用。

**示例**

檢視 1 號埠出口限速：

```
rate ptEgress get 1
```

把 1 號埠出口限速設為 100000 kbps 並使能：

```
rate ptEgress set 1 100000 enable
```

檢視 1 號埠入口限速：

```
rate ptIngress get 1
```

在 1 號埠開啟廣播風暴抑制：

```
rate stormCtrl set 1 broadcast enable
```

檢視 1 號埠廣播風暴抑制狀態：

```
rate stormCtrl get 1 broadcast
```

設定 1 號埠風暴抑制速率（包每秒）：

```
rate stormCtrlRate set 1 1000
```

檢視 1 號埠 0 佇列的出口限速：

```
rate qEgress get 1 0
```

檢視 1 號埠 shaper 狀態：

```
rate portshaper get 1
```

**完整命令列表**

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

*編譯開關：`IN_SEC`*

`sec` 管理報文安全解析與異常/攻擊檢測。可配置 MAC、IP/IPv4/IPv6、TCP、UDP、ICMPv4/v6 各欄位的合法性檢查（如非法版本、異常 TTL、非法分片、TCP 各種掃描標誌 Xmas/NULL/RST、UDP 校驗和、Ping 載荷等），設定 L3/L4 解析器（TTL、TCP flag 掩碼）、異常控制（excep）以及隧道報文的解析與異常控制。需要識別並處置埠掃描、畸形報文、分片攻擊或配置隧道安全檢查時使用。

**示例**

檢視 MAC 安全檢查項（保留 VID）：

```
sec mac get resv_vid
```

檢視 IP 層 TTL 檢查值：

```
sec ip get ttl_val
```

檢視 IPv4 非法源地址檢查：

```
sec ip4 get invalid_sip
```

檢視 IPv4 校驗和檢查：

```
sec ip4 get invalid_chksum
```

檢視 TCP Xmas 掃描檢測：

```
sec tcp get xmas_scan
```

檢視 TCP NULL 掃描檢測：

```
sec tcp get null_scan
```

檢視 UDP 校驗和檢查：

```
sec udp get invalid_chksum
```

檢視 L3 解析器（TTL/hop）：

```
sec l3parser get ttl
```

檢視 L4 異常控制：

```
sec expctrl get excep_type
```

**完整命令列表**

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

*編譯開關：`IN_STP`*

`stp` 管理生成樹協議的埠狀態。可針對指定生成樹例項（st_id）和埠設定/檢視狀態：disable（關閉）、block（阻塞）、listen（偵聽）、learn（學習）、forward（轉發）。用於在存在環路的網路中透過控制埠狀態防止二層環路，或在除錯時手動把某埠置為阻塞/轉發。

**示例**

檢視例項 0 中 1 號埠的 STP 狀態：

```
stp portState get 0 1
```

把例項 0 中 1 號埠設為轉發：

```
stp portState set 0 1 forward
```

把例項 0 中 2 號埠設為阻塞：

```
stp portState set 0 2 block
```

把例項 0 中 1 號埠設為學習狀態：

```
stp portState set 0 1 learn
```

關閉例項 0 中 1 號埠的 STP：

```
stp portState set 0 1 disable
```

**完整命令列表**

**portState**

- `stp portState set <st_id> <port_id> <disable|block|listen|learn|forward>` — set STP state of a port
- `stp portState get <st_id> <port_id>` — get STP state of a port

---

## mib

*編譯開關：`IN_MIB`*

`mib` 管理埠 MIB 統計資訊。可讀取普通埠（statistics）和萬兆埠（xgstatistics）的統計、檢視單個計數器（counter）、清零埠計數器（counters flush）、控制 MIB 統計使能狀態（status）以及是否讓 CPU 保留計數（cpuKeep）。需要檢視埠收發位元組/包數、各類錯誤與丟棄計數，或在測試前後清零統計做對比時使用。

**示例**

讀取 1 號埠 MIB 統計：

```
mib statistics get 1
```

讀取 1 號埠萬兆統計：

```
mib xgstatistics get 1
```

檢視 1 號埠單個計數器：

```
mib counter get 1
```

清零 1 號埠的計數器：

```
mib counters flush 1
```

檢視 MIB 統計使能狀態：

```
mib status get
```

開啟 MIB 統計：

```
mib status set enable
```

檢視 CPU 保留計數狀態：

```
mib cpuKeep get
```

**完整命令列表**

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

*編譯開關：`IN_LED`*

`led` 控制裝置 LED 指示燈的模式。可按 LED 組（group_id）和燈號（led_id）設定或檢視控制模式（ctrlpattern），用於自定義燈的亮滅/閃爍行為以反映鏈路、速率或活動狀態。

**示例**

檢視 0 組 0 號 LED 的控制模式：

```
led ctrlpattern get 0 0
```

設定 0 組 0 號 LED 的控制模式（隨後逐欄位輸入）：

```
led ctrlpattern set 0 0
```

檢視 0 組 1 號 LED 的控制模式：

```
led ctrlpattern get 0 1
```

**完整命令列表**

**ctrlpattern**

- `led ctrlpattern set <group_id> <led_id>` — set led control pattern
- `led ctrlpattern get <group_id> <led_id>` — get led control pattern

---

## cosmap

*編譯開關：`IN_COSMAP`*

`cosmap` 管理 Class of Service 對映表。可把 DSCP 或 802.1p（up）對映到內部優先順序（pri）、丟棄優先順序（dp）以及出口（eh）優先順序/丟棄優先順序，再把優先順序對映到佇列（q/ehq），並配置出口重標記（egRemark）。它決定了報文進入晶片後如何被分類、排隊和著色，是 QoS 排程的基礎。需要按 DSCP/PCP 區分業務等級或調整丟棄優先順序時使用。

**示例**

檢視 DSCP 46 對映到的優先順序：

```
cosmap dscp2pri get 46
```

把 DS 46 對映到優先順序 5：

```
cosmap dscp2pri set 46 5
```

檢視 802.1p 5 對映到的丟棄優先順序：

```
cosmap up2dp get 5
```

檢視優先順序 5 對映到的佇列：

```
cosmap pri2q get 5
```

把優先順序 5 對映到佇列 3：

```
cosmap pri2q set 5 3
```

檢視 802.1p 3 的出口優先順序對映：

```
cosmap up2ehpri get 3
```

檢視出口重標記表 0：

```
cosmap egRemark get 0
```

**完整命令列表**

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

*編譯開關：`IN_MISC`*

`misc` 是雜項模組，集中管理協議報文處理、全域性幀引數、CPU 埠與中斷。協議方面包括 ARP/ARP 命令、PPPoE（總開關、會話、擴充套件、介面、重定向）、EAPOL、DHCP、RIP、LLDP 的處理與上送 CPU 策略；埠過濾包括未知單播/組播/廣播過濾、未知源地址命令；還包括全域性最大幀長、CPU 埠與廣播上送、CPU VID、全域性 MAC、幀 CRC，以及中斷掩碼/狀態（含埠鏈路中斷和 MAC 鏈路變化中斷）。需要讓某類協議幀上送 CPU、抑制未知/廣播幀或檢視鏈路中斷時使用。

**示例**

檢視全域性 ARP 處理開關：

```
misc arp get
```

檢視 ARP 報文命令（上送策略）：

```
misc arpcmd get
```

檢視 PPPoE 總開關：

```
misc Pppoe get
```

檢視 PPPoE 報文命令：

```
misc PppoeCmd get
```

在 1 號埠開啟 DHCP 處理：

```
misc ptDhcp set 1 enable
```

檢視 1 號埠未知單播過濾狀態：

```
misc ptUnkUcFilter get 1
```

開啟 1 號埠廣播過濾：

```
misc ptBcFilter set 1 enable
```

檢視全域性最大幀長：

```
misc frameMaxSize get
```

檢視 LLDP 處理開關：

```
misc lldp get
```

檢視中斷掩碼：

```
misc intrmask get
```

檢視 1 號埠鏈路中斷狀態：

```
misc intrportlinkstatus get 1
```

檢視 CPU 埠狀態：

```
misc cpuPort get
```

**完整命令列表**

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

*編譯開關：`IN_IP`*

`ip` 是三層（L3）核心模組，管理 IP 介面、路由與鄰居。可配置 L3 介面（intf/intfentry，含 vsi/port 介面）、介面 MTU/MRU 與 MAC、介面目的 MAC 檢查；主機路由（hostentry，含 IPv4/IPv6 及多播表）與網路路由（networkroute）、預設路由、下一跳（nexthop）、WCMP 等價多路徑、VRF 基址與掩碼、公網 IP；ARP 學習與埠 ARP 學習、IP/ARP 源防護（srcguard，按 mac+ip+port+vlan 組合）、未知源/路由未命中處理、老化時間、預設流動作、RFS 轉發表、組播模式以及全域性控制。需要配置三層介面和路由、繫結靜態鄰居、做源防護或排查路由未命中時使用。

**示例**

顯示全部主機路由：

```
ip hostentry show
```

顯示 IPv4 主機路由：

```
ip hostipv4entry show
```

顯示全部 L3 介面：

```
ip intfentry show
```

新增一條 L3 介面（逐欄位輸入）：

```
ip intfentry add
```

檢視 0 號介面配置：

```
ip intf get 0
```

檢視 1 號埠 IP 源防護模式：

```
ip ptipsrcguard get 1
```

檢視 1 號埠 ARP 源防護模式：

```
ip ptarpsrcguard get 1
```

檢視路由使能狀態：

```
ip routestatus get
```

檢視路由未命中處理動作：

```
ip routemiss get
```

檢視 IP 老化時間：

```
ip ipagetime get
```

檢視 0 號介面 MTU/MRU：

```
ip intf_mtu_mru get 0
```

檢視下一跳 0：

```
ip nexthop get 0
```

**完整命令列表**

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

*編譯開關：`IN_FLOW`*

`flow` 管理硬體流表（L3 轉發/連線的硬體加速條目）。可設定流狀態、老化時間、管理流（mgmt）、新增/刪除/獲取流條目（結構體逐欄位輸入）、按 IPv4/IPv6 的 3 元組/5 元組查詢、管理主機流（host）、全域性配置、流計數器與使能、流 QoS。需要檢視硬體加速了哪些連線、手動下發流、排查流老化或為流指定 QoS 時使用。

**示例**

檢視流狀態：

```
flow status get
```

檢視流老化時間：

```
flow agetime get
```

檢視 IPv4 5 元組流：

```
flow flowipv45tuple show
```

檢視 IPv6 3 元組流：

```
flow flowipv63tuple show
```

新增一條流（逐欄位輸入）：

```
flow entry add 0
```

檢視流全域性配置：

```
flow global get
```

檢視 1 號流的計數器：

```
flow counter get 1
```

檢視 1 號流的 QoS：

```
flow qos get 1
```

**完整命令列表**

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

*編譯開關：`IN_NAT`*

`nat` 管理網路地址轉換。可增刪查/遍歷 NAT、NAPT 及流（flow）條目並繫結計數器，控制 NAT/NAPT 狀態、配置 NAT 雜湊、NAPT 模式（fullcone/strictcone/portstrict/synmatric）、私有地址基址與掩碼及地址模式、公網地址（pubaddr）、未知會話處理（natunksess）、全域性同步與埠點陣圖，以及流 cookie 和 RFS。需要檢視硬體 NAT 表、配置錐形 NAT、繫結公網地址或排查會話上送時使用。

**示例**

檢視 NAT 狀態：

```
nat natstatus get
```

檢視 NAPT 狀態：

```
nat naptstatus get
```

顯示全部 NAT 條目：

```
nat natentry show
```

顯示全部 NAPT 條目：

```
nat naptentry show
```

新增一條 NAT 條目（逐欄位輸入）：

```
nat natentry add
```

檢視 NAPT 模式：

```
nat naptmode get
```

把 NAPT 模式設為 full cone：

```
nat naptmode set fullcone
```

檢視公網地址：

```
nat pubaddr show
```

檢視私有地址基址：

```
nat prvbaseaddr get
```

檢視未知會話處理動作：

```
nat natunksess get
```

**完整命令列表**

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

*編譯開關：`IN_TRUNK`*

`trunk` 管理鏈路聚合組（LAG）。可設定/檢視聚合組的使能與成員埠點陣圖、配置雜湊模式（決定流量在成員鏈路上的分擔方式）、設定手動源 MAC（mansa）以及故障切換（failover）。需要把多條物理鏈路捆綁成一條邏輯鏈路以提升頻寬或做冗餘時使用。

**示例**

檢視 1 號聚合組配置：

```
trunk group get 1
```

建立 1 號聚合組並加入埠 1,2：

```
trunk group set 1 enable 1,2
```

檢視全域性雜湊模式：

```
trunk hashmode get
```

設定手動源 MAC（逐欄位輸入）：

```
trunk mansa set 00-03-7f-aa-bb-cc
```

檢視故障切換配置：

```
trunk failover get
```

關閉 1 號聚合組：

```
trunk group set 1 disable 0
```

**完整命令列表**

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

*編譯開關：`IN_INTERFACECONTROL`*

`interface` 管理介面的 MAC/PHY 工作模式。可設定/檢視 MAC 模式（macmode）、PHY 模式（phymode）、光纖 100FX 控制（fx100ctrl）與狀態（fx100status），以及 MAC 06 交換（mac06exch）。需要在底層調整介面工作模式或排查光纖 100M 介面時使用。

**示例**

檢視 1 號介面 MAC 模式：

```
interface macmode get 1
```

檢視 1 號 PHY 模式：

```
interface phymode get 1
```

檢視 100FX 控制配置：

```
interface fx100ctrl get
```

檢視 100FX 狀態：

```
interface fx100status get
```

檢視 MAC 06 交換狀態：

```
interface mac06exch get
```

**完整命令列表**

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

*編譯開關：`IN_VSI`*

`vsi` 管理虛擬交換介面（Virtual Switch Interface），用於把埠或 VLAN 對映到獨立的 VSI 域。可分配/釋放 VSI ID、配置基於埠（portbased）和基於 VLAN（vlanbased，含 SVID/CVID）的 VSI、檢視整表、設定學習控制與站點移動（station move）、管理成員埠、檢視/清零計數、配置橋接 VSI 以及無效 VSI 控制。需要做埠/VLAN 級別的虛擬隔離或多租戶二層域時使用。

**示例**

分配一個 VSI ID：

```
vsi vsiid alloc
```

把 1 號埠繫結到 VSI 2：

```
vsi portbasedvsi set 1 2
```

檢視 1 號埠的基於埠 VSI：

```
vsi portbasedvsi get 1
```

檢視 VSI 整表：

```
vsi table dump
```

檢視 VSI 2 的成員埠：

```
vsi member get 2
```

檢視 VSI 2 的學習控制：

```
vsi learnctrl get 2
```

檢視 VSI 2 的計數器：

```
vsi counter get 2
```

釋放 VSI 2：

```
vsi vsiid free 2
```

**完整命令列表**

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

*編譯開關：`IN_QM`*

`qm` 管理佇列與入隊/接納控制。可配置單播佇列基址與優先順序分類、組播優先順序分類、重新整理佇列、單播雜湊（RSS/佇列雜湊）與預設雜湊、組播 CPU 程式碼分類，以及接納控制（acctrl）、預緩衝、佇列組、靜態/動態閾值和組緩衝，還有佇列計數、入隊使能、源 profile 與入隊規則。需要調整報文如何分類入隊、設定擁塞接納閾值或排查佇列丟包時使用。

**示例**

檢視單播佇列基址：

```
qm ucastqbase get 0
```

檢視單播優先順序分類：

```
qm ucastpriclass get 0 0
```

檢視單播雜湊配置：

```
qm ucasthash get 0
```

檢視接納控制配置：

```
qm acctrl get 0
```

檢視佇列組配置：

```
qm acqgroup get 0
```

檢視 0 號佇列計數：

```
qm cnt get 0
```

檢視 1 號埠源 profile：

```
qm srcprofile get 1
```

檢視入隊規則：

```
qm enqueue_cfg get 0
```

**完整命令列表**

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

*編譯開關：`IN_CTRLPKT`*

`ctrlpkt` 管理控制報文的識別與上送。可配置乙太網型別（ethernettype）、保留 FDB（rfdb，匹配特定 MAC 上送）、應用 profile（appprofile，按 CPU 程式碼定義處理）、虛擬埠組（vpgroup）以及隧道解封裝上送控制（tunneldecap）。需要決定哪些報文/協議被識別為控制幀並上送 CPU，或配置隧道解封裝幀處理時使用。

**示例**

檢視 0 號 profile 的乙太網型別：

```
ctrlpkt ethernettype get 0
```

檢視 0 號 profile 的保留 FDB：

```
ctrlpkt rfdb get 0
```

檢視應用 profile 列表：

```
ctrlpkt appprofile show
```

新增一個應用 profile（逐欄位輸入）：

```
ctrlpkt appprofile add 0
```

檢視 1 號埠虛擬埠組：

```
ctrlpkt vpgroup get 1
```

檢視隧道解封裝上送控制：

```
ctrlpkt tunneldecap get 0
```

**完整命令列表**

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

*編譯開關：`IN_SERVCODE`*

`servcode` 管理服務程式碼（Service Code/Profile），即一組封裝在服務程式碼索引中的轉發處理動作。可設定/檢視服務程式碼配置、環回檢查（loopcheck）、埠到服務程式碼的對映（portServcode）以及服務程式碼與 AthTag 的關聯。需要讓某埠的流量套用一組預定義處理動作，或配合 Atheros 標籤做服務編排時使用。

**示例**

檢視 0 號服務程式碼配置：

```
servcode Config get 0
```

設定 0 號服務程式碼（逐欄位輸入）：

```
servcode Config set 0
```

檢視環回檢查狀態：

```
servcode Loopcheck get
```

檢視 1 號埠對映的服務程式碼：

```
servcode portServcode get 1
```

把 1 號埠對映到服務程式碼 0：

```
servcode portServcode set 1 0
```

檢視 0 號服務程式碼的 AthTag 關聯：

```
servcode athtag get 0
```

**完整命令列表**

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

*編譯開關：`IN_RSS_HASH`*

`rsshash` 管理接收端縮放（RSS）的雜湊配置，決定 IPv4/IPv6 報文在多佇列間的分發雜湊。可分別針對 ipv4、ipv6 或兩者（ipv4v6）設定/檢視配置（結構體逐欄位輸入）。需要讓接收流量按雜湊分散到不同佇列、避免單佇列瓶頸時使用。

**示例**

檢視 IPv4/IPv6 通用 RSS 雜湊配置：

```
rsshash Config get ipv4v6
```

檢視 IPv4 RSS 雜湊配置：

```
rsshash Config get ipv4
```

檢視 IPv6 RSS 雜湊配置：

```
rsshash Config get ipv6
```

設定 IPv4/IPv6 RSS 雜湊（逐欄位輸入）：

```
rsshash Config set ipv4v6
```

**完整命令列表**

**Config**

- `rsshash Config set <ipv4v6|ipv4|ipv6>` — set ipv4/ipv6 rss hash code
- `rsshash Config get <ipv4v6|ipv4|ipv6>` — get ipv4/ipv6 rss hash code

---

## policer

*編譯開關：`IN_POLICER`*

`policer` 管理入口策略器（警管，基於令牌桶的入口限速與超標處置）。可配置時隙（timeslot）、埠/ACL 條目（逐欄位輸入速率、突發與超標動作）、檢視埠/ACL/全域性計數器、設定 FCS 補償、特定幀型別繞過（bypass）、優先順序重對映（priremap）以及全域性控制。需要對入口流量做合約限速、統計超標包或對特定優先順序重新著色時使用。

**示例**

檢視策略器時隙：

```
policer timeslot get
```

檢視 1 號埠策略條目：

```
policer portentry get 1
```

設定 1 號埠策略條目（逐欄位輸入）：

```
policer portentry set 1
```

檢視 1 號埠策略計數器：

```
policer portcounter get 1
```

檢視 1 號埠 FCS 補償：

```
policer fcscompensation get 1
```

檢視某幀型別的繞過狀態：

```
policer bypass get 0
```

檢視優先順序 0 的重對映：

```
policer priremap get 0
```

**完整命令列表**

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

*編譯開關：`IN_SHAPER`*

`shaper` 管理出口整形器（基於令牌桶的平滑限速），覆蓋埠、流、佇列三個層級。可配置各自的時隙（timeslot）、令牌（token）、整形條目（shaper，逐欄位輸入速率/突發）、IPG 補償，以及佇列/流整形控制。需要把出口流量平滑整形到指定速率、消除突發，或對埠/流/佇列分別限速時使用。與入口 policer 的區別是：shaper 快取並延後傳送，而不是丟棄。

**示例**

檢視埠整形時隙：

```
shaper porttimeslot get
```

檢視 1 號埠令牌：

```
shaper porttoken get 1
```

檢視 1 號埠整形配置：

```
shaper portshaper get 1
```

設定 1 號埠整形（逐欄位輸入）：

```
shaper portshaper set 1
```

檢視 0 號佇列整形配置：

```
shaper queueshaper get 0
```

檢視 1 號流整形配置：

```
shaper flowshaper get 1
```

檢視 IPG 補償：

```
shaper ipgcompensation get
```

**完整命令列表**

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

*編譯開關：`IN_BM`*

`bm` 管理晶片緩衝（Buffer Management）。可設定埠緩衝控制、埠到緩衝組的對映（portgroupmap）、組緩衝數量、埠保留緩衝（含預分配與啟用數量）、埠靜態/動態閾值（sthresh/dthresh）以及埠緩衝計數器。需要調整緩衝分配、防止某埠占用過多緩衝、設定流控觸發閾值或排查緩衝耗盡丟包時使用。

**示例**

檢視 1 號埠緩衝控制：

```
bm ctrl get 1
```

檢視 1 號埠的緩衝組對映：

```
bm portgroupmap get 1
```

檢視 0 號緩衝組的緩衝數量：

```
bm groupbuff get 0
```

檢視 1 號埠保留緩衝：

```
bm portrsvbuff get 1
```

檢視 1 號埠靜態閾值：

```
bm portsthresh get 1
```

檢視 1 號埠緩衝計數器：

```
bm portcounter get 1
```

**完整命令列表**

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

`debug` 是底層除錯模組，直接讀寫暫存器與欄位。可讀寫 PHY 暫存器（phy）、交換機暫存器（reg）、PSGMII 暫存器（preg）、通用 PHY（uniphy），按組轉儲（dump）、按偏移/長度讀寫暫存器欄位（field）、轉儲 ACL 列表/規則/MAC 條目、裝置復位、檢視 SSDK 配置、PSGMII 自檢，以及 PHY 計數器控制與檢視。需要直接驗證暫存器值、定位硬體行為或做介面自檢時使用。暫存器操作風險較高，寫入前應確認地址和位含義。

**示例**

讀取 0 號 PHY 的 0 號暫存器：

```
debug phy get 0 0
```

向 0 號 PHY 的 0 號暫存器寫值：

```
debug phy set 0 0 0x1140
```

讀取交換機暫存器（地址 0x0）：

```
debug reg get 0x0 4
```

按組轉儲交換機暫存器（組 0）：

```
debug reg dump 0 0
```

讀取暫存器欄位（地址、偏移、長度）：

```
debug field get 0x0 0 4 4
```

轉儲除錯暫存器組：

```
debug dbgreg dump
```

執行 PSGMII 自檢（使能、次數 1）：

```
debug psgmii selftest enable 1
```

檢視 SSDK 配置：

```
debug ssdk config
```

復位裝置：

```
debug device reset
```

檢視 1 號埠 PHY 計數器：

```
debug phycounter show 1
```

**完整命令列表**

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

`device` 管理裝置級資訊。可設定當前操作的裝置 ID（dev_id，多裝置環境下切換目標），以及查詢 PPE（Packet Processing Engine）容量（ppe_capacity，瞭解硬體表項/引擎能力）。通常進入 Shell 後首先確認裝置 ID，再做其他配置。

**示例**

把當前裝置 ID 設為 0：

```
device id set 0
```

查詢 PPE 容量：

```
device ppe_capacity get
```

在系統 shell 中以單命令方式設定裝置 0：

```
ssdk_sh device id set 0
```

**完整命令列表**

**id**

- `device id set <dev_id>` — set device id

**ppe_capacity**

- `device ppe_capacity get` — get ppe capacity

---

## ptp

*編譯開關：`IN_PTP`*

`ptp` 管理精確時間協議（IEEE 1588 PTP）。可配置埠 PTP 與參考時鐘（local/synce/external）、接收時間戳模式（mdio/embed）、報文時間戳與時間戳引擎、主時鐘模式、當前時間（設定/讀取/清零）、時間與頻率調整、鏈路延遲、安全、PPS 訊號控制、CRC 重算、非對稱校正、波形、時間快照、UART ToD、增強時間戳引擎、觸發與捕獲、中斷以及 RTC 同步。需要硬體時間戳、時鐘同步、PPS 輸出或做時間觸發/捕獲時使用。

**示例**

檢視 1 號埠 PTP 配置：

```
ptp Config get 1
```

檢視 1 號埠參考時鐘：

```
ptp ReferenceClock get 1
```

把 1 號埠參考時鐘設為 external：

```
ptp ReferenceClock set 1 external
```

檢視 1 號埠接收時間戳模式：

```
ptp RxTimestampMode get 1
```

檢視 1 號埠當前時間：

```
ptp Time get 1
```

檢視 1 號埠 PPS 控制狀態：

```
ptp PPSSigCtrl get 1
```

檢視 1 號埠鏈路延遲：

```
ptp LinkDelay get 1
```

檢視 1 號埠時間戳（接收方向）：

```
ptp Timestamp get 1 RX
```

檢視 1 號埠 RTC 同步：

```
ptp RtcSync get 1
```

**完整命令列表**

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

*編譯開關：`IN_SFP`*

`sfp` 讀取 SFP/SFP+ 光模組的 EEPROM 標識與數字診斷（DDM/DOM）。可檢視裝置型別、收發器程式碼、速率編碼、鏈路長度、廠商資訊、鐳射波長、選項、控制速率、增強配置、診斷閾值、校準常量、實時診斷資料（溫度/電壓/收發功率等）、診斷控制狀態、告警告警標誌以及校驗碼（base/ext/dmi）。需要識別光模組規格、確認廠商相容性或檢視光功率與告警時使用。

**示例**

檢視 1 號埠光模組整體資料：

```
sfp Data get 1
```

檢視 1 號埠裝置型別：

```
sfp DevType get 1
```

檢視 1 號埠廠商資訊：

```
sfp VendorInfo get 1
```

檢視 1 號埠鐳射波長：

```
sfp LaserWaveLength get 1
```

檢視 1 號埠實時診斷資料：

```
sfp DiagRealTimeData get 1
```

檢視 1 號埠診斷閾值：

```
sfp DiagThreshold get 1
```

檢視 1 號埠告警告警標誌：

```
sfp DiagAlarmWarnFlag get 1
```

檢視 1 號埠基礎校驗碼：

```
sfp CheckCode get 1 base
```

**完整命令列表**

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

*編譯開關：`IN_VPORT`*

`vport` 管理虛擬埠（VPort）與物理埠的關係。可設定/檢視虛擬埠對應的物理埠（phyport），以及虛擬埠的狀態檢查（state_check）。在使用虛擬埠/埠組抽象的晶片上，需要把邏輯虛擬埠對映到實際物理口或檢查其狀態時使用。

**示例**

檢視 0 號虛擬埠對應的物理埠：

```
vport phyport get 0
```

把 0 號虛擬埠對映到 1 號物理埠：

```
vport phyport set 0 1
```

檢視 0 號虛擬埠狀態檢查：

```
vport state_check get 0
```

設定 0 號虛擬埠狀態（逐欄位輸入）：

```
vport state_check set 0 enable
```

**完整命令列表**

**phyport**

- `vport phyport set <port_id> <physical_port>` — set physical port of vport
- `vport phyport get <port_id>` — get physical port of vport

**state_check**

- `vport state_check set <port_id> <state>` — set check state of vport
- `vport state_check get <port_id>` — get check state of vport

---

## tunnel

*編譯開關：`IN_TUNNEL`*

`tunnel` 是隧道功能的主模組，管理隧道介面、封裝與解封裝。可配置隧道介面（intf）、封裝規則（encap_rule）、按 L3 介面/埠的隧道 ID、VLAN 介面、封裝/解封裝條目（逐欄位輸入隧道 ID、端點、協議等）、全域性配置、埠介面、封裝頭控制、隧道 UDF profile，以及解封裝/封裝的 ECN 處理、解封裝報文格式控制、解封裝金鑰、解封裝使能與動作、解封裝計數器。需要配置 IP 隧道的封裝/解封裝、ECN 或自定義匹配欄位時使用。

**示例**

檢視 0 號隧道介面配置：

```
tunnel intf get 0
```

檢視封裝規則 0：

```
tunnel encap_rule get 0
```

顯示全部封裝條目：

```
tunnel encap_entry show
```

顯示全部解封裝條目：

```
tunnel decap_entry show
```

新增一條解封裝條目（逐欄位輸入）：

```
tunnel decap_entry add 0 0
```

檢視隧道全域性配置：

```
tunnel global_cfg get
```

檢視解封裝 ECN 處理：

```
tunnel decap_ecn get 0
```

檢視 0 號隧道解封裝使能：

```
tunnel decap_en get 0
```

檢視 0 號隧道解封裝計數器：

```
tunnel decap_counter get 0
```

**完整命令列表**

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

*編譯開關：`IN_VXLAN`*

`vxlan` 管理 VXLAN 與 VXLAN-GPE 條目。可新增/刪除/遍歷（getfirst/getnext）條目並顯示整表（區分 vxlan 與 vxlan-gpe），以及配置 GPE 協議（gpeprotocfg）。需要建立 VXLAN 虛擬二層網路或使用 VXLAN-GPE 攜帶協議標識時使用。

**示例**

顯示全部 VXLAN 條目：

```
vxlan entry show 0
```

顯示全部 VXLAN-GPE 條目：

```
vxlan entry show 1
```

新增一條 VXLAN 條目（逐欄位輸入）：

```
vxlan entry add 0
```

檢視 GPE 協議配置：

```
vxlan gpeprotocfg get
```

刪除一條 VXLAN 條目（逐欄位輸入）：

```
vxlan entry del 0
```

**完整命令列表**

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

*編譯開關：`IN_GENEVE`*

`geneve` 管理 Geneve 隧道條目。可新增/刪除/遍歷（getfirst/getnext）條目並顯示整表。Geneve 是一種通用網路虛擬化封裝，可攜帶可變選項。需要配置 Geneve 隧道時使用。

**示例**

顯示全部 Geneve 條目：

```
geneve entry show
```

新增一條 Geneve 條目（逐欄位輸入）：

```
geneve entry add
```

遍歷第一條 Geneve 條目：

```
geneve entry getfirst
```

刪除一條 Geneve 條目（逐欄位輸入）：

```
geneve entry del
```

**完整命令列表**

**entry**

- `geneve entry add` — add a geneve entry
- `geneve entry del` — delete a geneve entry
- `geneve entry getfirst` — get first geneve entry
- `geneve entry getnext` — get next geneve entry
- `geneve entry show` — show all geneve entry

---

## mapt

*編譯開關：`IN_MAPT`*

`mapt` 管理 MAP-T（IPv6 與 IPv4 無狀態地址/埠轉換）的解封裝。可設定解封裝控制、規則條目（decap_rule_entry）、解封裝條目（逐欄位輸入）、使能狀態。需要讓裝置按 MAP-T 規則把 IPv6 報文轉換為 IPv4 並處理解封裝時使用。

**示例**

檢視 MAP-T 解封裝控制：

```
mapt decap_ctrl get
```

檢視 0 號解封裝規則條目：

```
mapt decap_rule_entry get 0
```

顯示全部解封裝條目：

```
mapt decap_entry show
```

新增一條解封裝條目（逐欄位輸入）：

```
mapt decap_entry add
```

檢視 0 號 MAP-T 使能狀態：

```
mapt decap_en get 0
```

**完整命令列表**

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

*編譯開關：`IN_TUNNEL_PROGRAM`*

`tunnelprogram` 管理隧道程式設計（Tunnel Program），即自定義的封裝處理程式。可新增/刪除/遍歷程式設計條目、顯示各程式（program0–5）、配置程式（cfg）以及管理程式的 UDF 欄位。需要自定義封裝流程或基於 UDF 靈活構造隧道處理時使用。

**示例**

顯示全部隧道程式（program0）：

```
tunnelprogram entry show 0
```

新增一條隧道程式（逐欄位輸入）：

```
tunnelprogram entry add 0
```

檢視 0 號程式配置：

```
tunnelprogram cfg get 0
```

檢視 0 號程式 UDF：

```
tunnelprogram udf show 0
```

刪除一條隧道程式（逐欄位輸入）：

```
tunnelprogram entry del 0
```

**完整命令列表**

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

*編譯開關：`IN_ATHTAG`*

`athtag` 管理 Atheros 標籤（AthTag）。可配置標籤優先順序對映（primapping，按入/出/雙向）、埠對映（portmapping），以及按埠的接收（rx）和傳送（tx）標籤處理。需要在 Atheros 幀頭中攜帶優先順序/埠資訊並在收發方向做對映時使用。

**示例**

檢視入口方向優先順序對映：

```
athtag primapping get ingress
```

檢視入口方向埠對映：

```
athtag portmapping get ingress
```

檢視 1 號埠接收標籤處理：

```
athtag rx get 1
```

檢視 1 號埠傳送標籤處理：

```
athtag tx get 1
```

設定入口方向優先順序對映（逐欄位輸入）：

```
athtag primapping set ingress
```

**完整命令列表**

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

`help` 是幫助入口。輸入 help 可列出全部頂層命令及其說明；在任意層級使用 `?` 可獲得上下文相關幫助（命令、物件、動作或引數格式）。

**示例**

列出全部頂層命令：

```
help
```

檢視某命令的物件（在命令後輸入 ?）：

```
port ?
```

檢視某物件的動作（在物件後輸入 ?）：

```
port duplex ?
```

**完整命令列表**


---

## quit

`quit` 用於退出 SSDK Shell（等價於 q）。退出時會清理資源並恢復終端設定。

**示例**

退出 Shell：

```
quit
```

用簡寫退出：

```
q
```

**完整命令列表**


---
