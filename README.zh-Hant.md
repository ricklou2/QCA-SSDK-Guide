# QCA SSDK Shell 命令列完全指南

**語言:** [English](README.md) · [简体中文](README.zh-Hans.md) · 繁體中文

> Qualcomm SSDK 互動式外殼（`ssdk_sh`）的完整三語命令參考與構建指南，並隨附核心交換驅動與 Shell 原始碼。

**本頁目錄:** [命令參考](docs/zh-Hant/command-reference.md) · [構建與編譯選項](docs/zh-Hant/build-options.md)

## 目錄

- [概述](#概述)
- [特性](#特性)
- [倉庫目錄](#倉庫目錄)
- [快速開始](#快速開始)
- [命令語法總則](#命令語法總則)
- [引數與資料型別](#引數與資料型別)
- [構建](#構建)
- [配置持久化](#配置持久化)
- [模組導航](#模組導航)

## 概述

`ssdk_sh` 是 Qualcomm SSDK（交換軟體開發套件）自帶的互動式命令列外殼。它執行在使用者態，透過 ioctl 與核心 SSDK 交換驅動通訊，可直接讀寫交換晶片的硬體表項：埠、VLAN、轉發表、ACL、QoS、佇列、隧道等，常用於底層除錯、暫存器訪問和問題定位。

它不是普通的單條命令工具，而是一個分層的互動式 Shell，有自己的提示符、幫助、補全和歷史，命令按 **命令 → 物件 → 動作 → 引數** 的層級組織。

## 特性

- 42 個頂層命令、1026 個命令動作
- 上下文相關的 `?` 幫助與 Tab 補全
- 互動、單命令與批處理（`run`）三種模式
- 大小寫不敏感解析；支援十進位制與 `0x` 十六進位制
- 逐模組詳細講解與可直接貼上的示例
- 完整的功能/編譯選項表，並標註預設開關
- 隨附核心驅動（`qca-ssdk`）與 Shell（`ssdk-shell`）原始碼

## 倉庫目錄

```
qca-ssdk-shell-guide/
├── README.md / README.zh-Hans.md / README.zh-Hant.md   # 三語入口頁面
├── docs/
│   ├── en/        command-reference.md、build-options.md
│   ├── zh-Hans/   command-reference.md、build-options.md
│   └── zh-Hant/   command-reference.md、build-options.md
├── source/
│   ├── ssdk-shell/    # ssdk_sh 使用者態 Shell 原始碼
│   └── qca-ssdk/      # 核心交換驅動原始碼
└── LICENSE
```

## 快速開始

啟動互動式 Shell：

```
ssdk_sh
```

橫幅與提示符如下：

```
SSDK Init OK!
 Welcome to SSDK Shell version: <version>, at <build_date>.
dev0@qca>
```

單命令模式執行一條命令後退出：

```
ssdk_sh port linkstatus get 1
```

批處理模式執行命令檔案並寫出結果檔案：

```
run <cmd_file> <result_file>
```

用 `quit` 或 `q` 退出。

## 命令語法總則

幾乎所有命令都遵循固定的三級結構：

```
<command> <object> <action> [parameters...]
```

- **command（命令）**：功能模組，如 `port`、`vlan`、`fdb`。
- **object（物件）**：模組內可配置的物件，如 `duplex`、`speed`、`entry`。
- **action（動作）**：對物件執行的操作，如 `get`、`set`、`add`、`del`。
- **parameters（引數）**：動作所需的位置引數。

示例：`port duplex set 1 full` 表示把 1 號埠設為全雙工。

通用規則：

- 以空格分詞；命令列緩衝區最多 1024 位元組、192 個引數。
- 命令/物件/動作名及列舉關鍵字**大小寫不敏感**。
- 數字預設十進位制，以 `0x` 開頭按十六進位制（`16` 與 `0x10` 相等）。
- `?` 在任意層級提供上下文幫助；**Tab** 補全當前單詞。
- 儲存最近 20 條歷史，用上下箭頭瀏覽。
- `Ctrl+C` 清空當前行。

## 引數與資料型別

- **port_id（埠號）**：物理埠編號（十進位制）；關鍵字 `null` 表示不指定。
- **portmap（埠點陣圖）**：多個埠用逗號分隔，如 `0,1,2,3`；也接受 32 位點陣圖值（如 `0x1f`）；`null` 表示空。
- **MAC 地址**：注意用**連字元**分隔（不是冒號）：`00-03-7f-12-34-56`。
- **VLAN ID**：十進位制整數，通常 1–4094。
- **布林/確認**：`yes`/`y`、`no`/`n`；通用開關為 `enable`/`disable`。
- **結構體**：當引數是結構體時，Shell 以 `名稱(預設值):` 逐欄位提示，回車取預設值，可輸入值或用 `help`/`quit`。單命令/批處理模式下欄位按順序讀取，關鍵字 `default` 表示取預設值。

常見列舉關鍵字：

| 型別 | 關鍵字 |
|------|--------|
| 雙工 | `half` / `full` |
| 速率 | `10` `100` `1000` `2500` `5000` `10000`（Mbps） |
| 排程 | `sp` / `wrr` / `mix` / `mixplus` |
| QoS 來源 | `da` / `up` / `dscp` / `port` / `flow` |
| 風暴 | `unicast` / `multicast` / `broadcast` |
| STP 狀態 | `disable` `block` `listen` `learn` `forward` |
| MAC 命令 | `forward` / `drop` / `cpycpu` / `rdtcpu` |
| 802.1Q 模式 | `disable` / `secure` / `check` / `fallback` |
| 出口模式 | `unmodified` `untagged` `tagged` `hybrid` `untouched` |
| 映象方向 | `both` / `ingress` / `egress` |

## 構建

Shell 由頂層 `Makefile` 構建，它包含 `config` 與 `make/` 下的構建片段。本機構建：

```
cd source/ssdk-shell
make
```

在 OpenWrt/lean 交叉構建時，包 Makefile 會帶上工具鏈與目標變數呼叫構建：

```
make TOOL_PATH=<工具鏈>/bin SYS_PATH=<核心目錄> TOOLPREFIX=<交叉字首>- \
     KVER=<核心版本> ARCH=<架構>
```

關鍵構建變數以及全部功能開關（`IN_*`）的預設值，見
[構建與編譯選項](docs/zh-Hant/build-options.md) 頁面。絕大多數功能預設開啟；`IN_REDUCED_ACL` 與 `IN_MACBLOCK` 預設關閉，`IN_NAT_HELPER` 僅在 `HNAT_FEATURE=enable` 時開啟。

## 配置持久化

透過 `ssdk_sh` 的寫入直接作用於硬體暫存器和表項，立即生效但**重啟後丟失**。如需持久化，應把命令放進開機指令碼，或由網路管理層（如 netifd/DSA）統一下發。

## 模組導航

- [`port`](docs/zh-Hant/command-reference.md#port) — 埠控制：雙工/速率/自協商、流控、EEE 節能、環回與線纜診斷、上下電、WoL、幀長/MTU、源過濾、埠計數
- [`vlan`](docs/zh-Hant/command-reference.md#vlan) — 802.1Q VLAN 表：建立/刪除/更新、成員埠、FID、學習狀態、LAN/WAN 配置
- [`portVlan`](docs/zh-Hant/command-reference.md#portvlan) — 埠 VLAN：入口/出口規則、預設 VID、QinQ、VLAN 轉換、埠隔離、TPID 與標籤傳播
- [`fdb`](docs/zh-Hant/command-reference.md#fdb) — FDB 轉發表：MAC 條目增刪查、老化、學習控制、學習限制與保留/組播條目
- [`acl`](docs/zh-Hant/command-reference.md#acl) — 訪問控制列表：規則列表、繫結、規則增刪、UDF 匹配、計數器
- [`qos`](docs/zh-Hant/command-reference.md#qos) — 服務質量：排程模式、優先順序對映、佇列、緩衝、重標記與 QoS 模式
- [`igmp`](docs/zh-Hant/command-reference.md#igmp) — IGMP/MLD 組播偵聽：模式、靜態組、join/leave、版本與組播組
- [`leaky`](docs/zh-Hant/command-reference.md#leaky) — Leaky 洩漏控制：單播/組播/ARP 在擁塞時的強制轉發
- [`mirror`](docs/zh-Hant/command-reference.md#mirror) — 埠映象：分析埠、入/出方向映象與分析配置
- [`rate`](docs/zh-Hant/command-reference.md#rate) — 速率限制：埠/佇列/ACL 限速、風暴抑制、policer 與 shaper
- [`sec`](docs/zh-Hant/command-reference.md#sec) — 安全解析：L2/L3/L4 欄位解析與暴露控制、隧道解析
- [`stp`](docs/zh-Hant/command-reference.md#stp) — 生成樹協議（STP）埠狀態
- [`mib`](docs/zh-Hant/command-reference.md#mib) — MIB 統計：埠/萬兆埠統計、計數器、狀態與 CPU 保留
- [`led`](docs/zh-Hant/command-reference.md#led) — LED 指示燈控制模式
- [`cosmap`](docs/zh-Hant/command-reference.md#cosmap) — COS 優先順序對映：DSCP/802.1p 到優先順序/丟棄優先順序/佇列的對映與出口重標記
- [`misc`](docs/zh-Hant/command-reference.md#misc) — 雜項：ARP/PPPoE/EAPOL/LLDP、CPU 埠、中斷、全域性 MAC、未知幀過濾
- [`ip`](docs/zh-Hant/command-reference.md#ip) — IP 協議：L3 介面、主機/網路路由、ARP、源防護、WCMP、MTU/MAC 與預設路由
- [`flow`](docs/zh-Hant/command-reference.md#flow) — Flow 流表：流條目、老化、管理流、元組查詢、主機流與計數
- [`nat`](docs/zh-Hant/command-reference.md#nat) — 網路地址轉換：NAT/NAPT/流條目、狀態、雜湊、公私地址與會話
- [`trunk`](docs/zh-Hant/command-reference.md#trunk) — 鏈路聚合：組配置、雜湊模式、手動成員與故障切換
- [`interface`](docs/zh-Hant/command-reference.md#interface) — 介面控制：MAC/PHY 模式、FX100 控制與 MAC 06 交換
- [`vsi`](docs/zh-Hant/command-reference.md#vsi) — 虛擬交換介面：VSI ID 分配、埠/VLAN 繫結、成員、學習與計數
- [`qm`](docs/zh-Hant/command-reference.md#qm) — 佇列管理：優先順序分類、佇列、雜湊、CPU 程式碼、接納控制與緩衝閾值
- [`ctrlpkt`](docs/zh-Hant/command-reference.md#ctrlpkt) — 控制報文：乙太網型別、FDB、應用 profile、隧道解封裝
- [`servcode`](docs/zh-Hant/command-reference.md#servcode) — 服務程式碼：配置、環回檢查、埠服務碼與 AthTag
- [`rsshash`](docs/zh-Hant/command-reference.md#rsshash) — RSS 接收端雜湊（IPv4/IPv6）配置
- [`policer`](docs/zh-Hant/command-reference.md#policer) — 策略器/警管：埠/ACL 條目、時隙、計數、FCS 補償與優先順序重對映
- [`shaper`](docs/zh-Hant/command-reference.md#shaper) — 整形器：埠/流/佇列整形、時隙、令牌、IPG 補償與控制
- [`bm`](docs/zh-Hant/command-reference.md#bm) — 緩衝管理：控制、埠組對映、組緩衝、保留緩衝、閾值與計數
- [`debug`](docs/zh-Hant/command-reference.md#debug) — 除錯：PHY/交換機/PSGMII 暫存器讀寫、欄位、ACL 轉儲、裝置復位與自檢
- [`device`](docs/zh-Hant/command-reference.md#device) — 裝置 ID 與 PPE 容量等裝置級資訊
- [`ptp`](docs/zh-Hant/command-reference.md#ptp) — 精確時間協議（IEEE 1588）：時鐘、時間戳、主時鐘模式、頻率調整、PPS、觸發與捕獲
- [`sfp`](docs/zh-Hant/command-reference.md#sfp) — SFP/SFP+ 光模組：標識、廠商、波長、診斷閾值與實時資料、告警
- [`vport`](docs/zh-Hant/command-reference.md#vport) — 虛擬埠：物理埠對映與狀態檢查
- [`tunnel`](docs/zh-Hant/command-reference.md#tunnel) — 隧道：介面、封裝/解封裝規則、隧道 ID、ECN、UDF、金鑰與計數
- [`vxlan`](docs/zh-Hant/command-reference.md#vxlan) — VXLAN / VXLAN-GPE 條目與 GPE 協議配置
- [`geneve`](docs/zh-Hant/command-reference.md#geneve) — Geneve 隧道條目
- [`mapt`](docs/zh-Hant/command-reference.md#mapt) — MAP-T：解封裝控制、規則條目與使能
- [`tunnelprogram`](docs/zh-Hant/command-reference.md#tunnelprogram) — 隧道程式設計：條目、配置與 UDF
- [`athtag`](docs/zh-Hant/command-reference.md#athtag) — Atheros 標籤：優先順序/埠對映與收發處理
- [`help`](docs/zh-Hant/command-reference.md#help) — 幫助入口
- [`quit`](docs/zh-Hant/command-reference.md#quit) — 退出 Shell

---

## Donate

**English:** If you would like to donate to me:

**简体中文：** 如果你想捐赠支持我：

**繁體中文：** 如果你想捐贈支持我：

- USDT (BEP20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- USDT (TRC20): `TCcHxQaE9As3a2nUBPYXXgue4HsPeHot8s`
- USDT (ERC20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- HKD (FPS): Bank `930 EPAYLINKS TECHNOLOGY CO., LIMITED`; Account `ricklou2@outlook.com`
