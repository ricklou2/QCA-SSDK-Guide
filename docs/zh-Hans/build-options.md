# 构建与编译选项

**语言:** [English](../en/build-options.md) · 简体中文 · [繁體中文](../zh-Hant/build-options.md)

[返回 README](../../README.zh-Hans.md)

## 功能开关（IN_*）及默认值

| 开关 | 默认 | 说明 |
|--------|---------|-------------|
| `IN_ACL` | 开（TRUE） | 访问控制列表：规则列表、绑定、规则增删、UDF 匹配、计数器 |
| `IN_FDB` | 开（TRUE） | FDB 转发表：MAC 条目增删查、老化、学习控制、学习限制与保留/组播条目 |
| `IN_IGMP` | 开（TRUE） | IGMP/MLD 组播侦听：模式、静态组、join/leave、版本与组播组 |
| `IN_LEAKY` | 开（TRUE） | Leaky 泄漏控制：单播/组播/ARP 在拥塞时的强制转发 |
| `IN_LED` | 开（TRUE） | LED 指示灯控制模式 |
| `IN_MIB` | 开（TRUE） | MIB 统计：端口/万兆端口统计、计数器、状态与 CPU 保留 |
| `IN_MIRROR` | 开（TRUE） | 端口镜像：分析端口、入/出方向镜像与分析配置 |
| `IN_MISC` | 开（TRUE） | 杂项：ARP/PPPoE/EAPOL/LLDP、CPU 端口、中断、全局 MAC、未知帧过滤 |
| `IN_PORTCONTROL` | 开（TRUE） | 端口控制：双工/速率/自协商、流控、EEE 节能、环回与线缆诊断、上下电、WoL、帧长/MTU、源过滤、端口计数 |
| `IN_PORTVLAN` | 开（TRUE） | 端口 VLAN：入口/出口规则、默认 VID、QinQ、VLAN 转换、端口隔离、TPID 与标签传播 |
| `IN_QOS` | 开（TRUE） | 服务质量：调度模式、优先级映射、队列、缓冲、重标记与 QoS 模式 |
| `IN_RATE` | 开（TRUE） | 速率限制：端口/队列/ACL 限速、风暴抑制、policer 与 shaper |
| `IN_STP` | 开（TRUE） | 生成树协议（STP）端口状态 |
| `IN_VLAN` | 开（TRUE） | 802.1Q VLAN 表：创建/删除/更新、成员端口、FID、学习状态、LAN/WAN 配置 |
| `IN_REDUCED_ACL` | 关（FALSE） | 精简版 ACL |
| `IN_COSMAP` | 开（TRUE） | COS 优先级映射：DSCP/802.1p 到优先级/丢弃优先级/队列的映射与出口重标记 |
| `IN_IP` | 开（TRUE） | IP 协议：L3 接口、主机/网络路由、ARP、源防护、WCMP、MTU/MAC 与默认路由 |
| `IN_NAT` | 开（TRUE） | 网络地址转换：NAT/NAPT/流条目、状态、哈希、公私地址与会话 |
| `IN_TRUNK` | 开（TRUE） | 链路聚合：组配置、哈希模式、手动成员与故障切换 |
| `IN_QM` | 开（TRUE） | 队列管理：优先级分类、队列、哈希、CPU 代码、接纳控制与缓冲阈值 |
| `IN_FLOW` | 开（TRUE） | Flow 流表：流条目、老化、管理流、元组查询、主机流与计数 |
| `IN_SEC` | 开（TRUE） | 安全解析：L2/L3/L4 字段解析与暴露控制、隧道解析 |
| `IN_NAT_HELPER` | 条件性 | NAT 助手（仅 HNAT_FEATURE=enable 时打开） |
| `IN_INTERFACECONTROL` | 开（TRUE） | 接口控制：MAC/PHY 模式、FX100 控制与 MAC 06 交换 |
| `IN_MACBLOCK` | 关（FALSE） | MAC 阻断 |
| `IN_VSI` | 开（TRUE） | 虚拟交换接口：VSI ID 分配、端口/VLAN 绑定、成员、学习与计数 |
| `IN_CTRLPKT` | 开（TRUE） | 控制报文：以太网类型、FDB、应用 profile、隧道解封装 |
| `IN_SERVCODE` | 开（TRUE） | 服务代码：配置、环回检查、端口服务码与 AthTag |
| `IN_RSS_HASH` | 开（TRUE） | RSS 接收端哈希（IPv4/IPv6）配置 |
| `IN_PPPOE` | 开（TRUE） | PPPoE 支持 |
| `IN_BM` | 开（TRUE） | 缓冲管理：控制、端口组映射、组缓冲、保留缓冲、阈值与计数 |
| `IN_SHAPER` | 开（TRUE） | 整形器：端口/流/队列整形、时隙、令牌、IPG 补偿与控制 |
| `IN_POLICER` | 开（TRUE） | 策略器/警管：端口/ACL 条目、时隙、计数、FCS 补偿与优先级重映射 |
| `IN_PTP` | 开（TRUE） | 精确时间协议（IEEE 1588）：时钟、时间戳、主时钟模式、频率调整、PPS、触发与捕获 |
| `IN_SFP` | 开（TRUE） | SFP/SFP+ 光模块：标识、厂商、波长、诊断阈值与实时数据、告警 |
| `IN_VPORT` | 开（TRUE） | 虚拟端口：物理端口映射与状态检查 |
| `IN_TUNNEL` | 开（TRUE） | 隧道：接口、封装/解封装规则、隧道 ID、ECN、UDF、密钥与计数 |
| `IN_VXLAN` | 开（TRUE） | VXLAN / VXLAN-GPE 条目与 GPE 协议配置 |
| `IN_GENEVE` | 开（TRUE） | Geneve 隧道条目 |
| `IN_MAPT` | 开（TRUE） | MAP-T：解封装控制、规则条目与使能 |
| `IN_TUNNEL_PROGRAM` | 开（TRUE） | 隧道编程：条目、配置与 UDF |
| `IN_ATHTAG` | 开（TRUE） | Atheros 标签：优先级/端口映射与收发处理 |

## 全局构建变量

| 变量 | 默认 | 说明 |
|----------|---------|-------------|
| `KERNEL_MODE` | `TRUE` | 内核模式；OpenWrt 下若 SWITCH_SSDK_MODE=user 则切用户态（注意源码中拼写为 FLASE） |
| `FAL` | `TRUE` | 包含 FAL（Forwarding Adaptation Layer）抽象层 |
| `CHIP_TYPE` | `ISISC` | 目标芯片类型，可选 ATHENA/GARUDA/SHIVA/HORUS/ISIS/ISISC/ALL_CHIP；OpenWrt 按 SoC 传 HPPE/CPPE/MP |
| `UK_IF` | `TRUE` | 用户态-内核态接口 |
| `UK_IOCTL` | `TRUE` | 基于 ioctl 的用户态-内核态通信 |
| `UK_MINOR_DEV` | `254` | 用户态-内核态设备次设备号 |
| `API_LOCK` | `FALSE` | API 加锁（启用后链接 pthread） |
| `REG_ACCESS_SPEEDUP` | `FALSE` | 寄存器访问加速（仅 ISIS 支持） |
| `DEBUG_ON` | `FALSE` | 调试开关，打开后编译加 -g |
| `OS` | `linux` | 目标操作系统 |
| `VERSION` | `3.1.0` | Shell 版本号 |

## 如何修改选项

编辑 `config` 文件（或在 `make` 命令行覆盖变量）。设置 `IN_X=TRUE` 后，`make/linux_opt.mk` 会向编译器传入 `-DIN_X`，从而启用对应的 `#ifdef IN_X` 代码块；设为 `FALSE`（或不定义）则不包含该功能。在 OpenWrt/lean 构建中，可通过包 Makefile 或目标 make 参数传入这些变量。
