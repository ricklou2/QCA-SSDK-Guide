# 構建與編譯選項

**語言:** [English](../en/build-options.md) · [简体中文](../zh-Hans/build-options.md) · 繁體中文

[返回 README](../../README.zh-Hant.md)

## 功能開關（IN_*）及預設值

| 開關 | 預設 | 說明 |
|--------|---------|-------------|
| `IN_ACL` | 開（TRUE） | 訪問控制列表：規則列表、繫結、規則增刪、UDF 匹配、計數器 |
| `IN_FDB` | 開（TRUE） | FDB 轉發表：MAC 條目增刪查、老化、學習控制、學習限制與保留/組播條目 |
| `IN_IGMP` | 開（TRUE） | IGMP/MLD 組播偵聽：模式、靜態組、join/leave、版本與組播組 |
| `IN_LEAKY` | 開（TRUE） | Leaky 洩漏控制：單播/組播/ARP 在擁塞時的強制轉發 |
| `IN_LED` | 開（TRUE） | LED 指示燈控制模式 |
| `IN_MIB` | 開（TRUE） | MIB 統計：埠/萬兆埠統計、計數器、狀態與 CPU 保留 |
| `IN_MIRROR` | 開（TRUE） | 埠映象：分析埠、入/出方向映象與分析配置 |
| `IN_MISC` | 開（TRUE） | 雜項：ARP/PPPoE/EAPOL/LLDP、CPU 埠、中斷、全域性 MAC、未知幀過濾 |
| `IN_PORTCONTROL` | 開（TRUE） | 埠控制：雙工/速率/自協商、流控、EEE 節能、環回與線纜診斷、上下電、WoL、幀長/MTU、源過濾、埠計數 |
| `IN_PORTVLAN` | 開（TRUE） | 埠 VLAN：入口/出口規則、預設 VID、QinQ、VLAN 轉換、埠隔離、TPID 與標籤傳播 |
| `IN_QOS` | 開（TRUE） | 服務質量：排程模式、優先順序對映、佇列、緩衝、重標記與 QoS 模式 |
| `IN_RATE` | 開（TRUE） | 速率限制：埠/佇列/ACL 限速、風暴抑制、policer 與 shaper |
| `IN_STP` | 開（TRUE） | 生成樹協議（STP）埠狀態 |
| `IN_VLAN` | 開（TRUE） | 802.1Q VLAN 表：建立/刪除/更新、成員埠、FID、學習狀態、LAN/WAN 配置 |
| `IN_REDUCED_ACL` | 關（FALSE） | 精簡版 ACL |
| `IN_COSMAP` | 開（TRUE） | COS 優先順序對映：DSCP/802.1p 到優先順序/丟棄優先順序/佇列的對映與出口重標記 |
| `IN_IP` | 開（TRUE） | IP 協議：L3 介面、主機/網路路由、ARP、源防護、WCMP、MTU/MAC 與預設路由 |
| `IN_NAT` | 開（TRUE） | 網路地址轉換：NAT/NAPT/流條目、狀態、雜湊、公私地址與會話 |
| `IN_TRUNK` | 開（TRUE） | 鏈路聚合：組配置、雜湊模式、手動成員與故障切換 |
| `IN_QM` | 開（TRUE） | 佇列管理：優先順序分類、佇列、雜湊、CPU 程式碼、接納控制與緩衝閾值 |
| `IN_FLOW` | 開（TRUE） | Flow 流表：流條目、老化、管理流、元組查詢、主機流與計數 |
| `IN_SEC` | 開（TRUE） | 安全解析：L2/L3/L4 欄位解析與暴露控制、隧道解析 |
| `IN_NAT_HELPER` | 條件性 | NAT 助手（僅 HNAT_FEATURE=enable 時開啟） |
| `IN_INTERFACECONTROL` | 開（TRUE） | 介面控制：MAC/PHY 模式、FX100 控制與 MAC 06 交換 |
| `IN_MACBLOCK` | 關（FALSE） | MAC 阻斷 |
| `IN_VSI` | 開（TRUE） | 虛擬交換介面：VSI ID 分配、埠/VLAN 繫結、成員、學習與計數 |
| `IN_CTRLPKT` | 開（TRUE） | 控制報文：乙太網型別、FDB、應用 profile、隧道解封裝 |
| `IN_SERVCODE` | 開（TRUE） | 服務程式碼：配置、環回檢查、埠服務碼與 AthTag |
| `IN_RSS_HASH` | 開（TRUE） | RSS 接收端雜湊（IPv4/IPv6）配置 |
| `IN_PPPOE` | 開（TRUE） | PPPoE 支援 |
| `IN_BM` | 開（TRUE） | 緩衝管理：控制、埠組對映、組緩衝、保留緩衝、閾值與計數 |
| `IN_SHAPER` | 開（TRUE） | 整形器：埠/流/佇列整形、時隙、令牌、IPG 補償與控制 |
| `IN_POLICER` | 開（TRUE） | 策略器/警管：埠/ACL 條目、時隙、計數、FCS 補償與優先順序重對映 |
| `IN_PTP` | 開（TRUE） | 精確時間協議（IEEE 1588）：時鐘、時間戳、主時鐘模式、頻率調整、PPS、觸發與捕獲 |
| `IN_SFP` | 開（TRUE） | SFP/SFP+ 光模組：標識、廠商、波長、診斷閾值與實時資料、告警 |
| `IN_VPORT` | 開（TRUE） | 虛擬埠：物理埠對映與狀態檢查 |
| `IN_TUNNEL` | 開（TRUE） | 隧道：介面、封裝/解封裝規則、隧道 ID、ECN、UDF、金鑰與計數 |
| `IN_VXLAN` | 開（TRUE） | VXLAN / VXLAN-GPE 條目與 GPE 協議配置 |
| `IN_GENEVE` | 開（TRUE） | Geneve 隧道條目 |
| `IN_MAPT` | 開（TRUE） | MAP-T：解封裝控制、規則條目與使能 |
| `IN_TUNNEL_PROGRAM` | 開（TRUE） | 隧道程式設計：條目、配置與 UDF |
| `IN_ATHTAG` | 開（TRUE） | Atheros 標籤：優先順序/埠對映與收發處理 |

## 全域性構建變數

| 變數 | 預設 | 說明 |
|----------|---------|-------------|
| `KERNEL_MODE` | `TRUE` | 核心模式；OpenWrt 下若 SWITCH_SSDK_MODE=user 則切使用者態（注意原始碼中拼寫為 FLASE） |
| `FAL` | `TRUE` | 包含 FAL（Forwarding Adaptation Layer）抽象層 |
| `CHIP_TYPE` | `ISISC` | 目標晶片型別，可選 ATHENA/GARUDA/SHIVA/HORUS/ISIS/ISISC/ALL_CHIP；OpenWrt 按 SoC 傳 HPPE/CPPE/MP |
| `UK_IF` | `TRUE` | 使用者態-核心態介面 |
| `UK_IOCTL` | `TRUE` | 基於 ioctl 的使用者態-核心態通訊 |
| `UK_MINOR_DEV` | `254` | 使用者態-核心態裝置次裝置號 |
| `API_LOCK` | `FALSE` | API 加鎖（啟用後連結 pthread） |
| `REG_ACCESS_SPEEDUP` | `FALSE` | 暫存器訪問加速（僅 ISIS 支援） |
| `DEBUG_ON` | `FALSE` | 除錯開關，開啟後編譯加 -g |
| `OS` | `linux` | 目標作業系統 |
| `VERSION` | `3.1.0` | Shell 版本號 |

## 如何修改選項

編輯 `config` 檔案（或在 `make` 命令列覆蓋變數）。設定 `IN_X=TRUE` 後，`make/linux_opt.mk` 會向編譯器傳入 `-DIN_X`，從而啟用對應的 `#ifdef IN_X` 程式碼塊；設為 `FALSE`（或不定義）則不包含該功能。在 OpenWrt/lean 構建中，可透過包 Makefile 或目標 make 引數傳入這些變數。
