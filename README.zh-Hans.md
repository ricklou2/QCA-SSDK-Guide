# QCA SSDK Shell 命令行完全指南

**语言:** [English](README.md) · 简体中文 · [繁體中文](README.zh-Hant.md)

> Qualcomm SSDK 交互式外壳（`ssdk_sh`）的完整三语命令参考与构建指南，并随附内核交换驱动与 Shell 源代码。

**本页目录:** [命令参考](docs/zh-Hans/command-reference.md) · [构建与编译选项](docs/zh-Hans/build-options.md)

## 目录

- [概述](#概述)
- [特性](#特性)
- [仓库目录](#仓库目录)
- [快速开始](#快速开始)
- [命令语法总则](#命令语法总则)
- [参数与数据类型](#参数与数据类型)
- [构建](#构建)
- [配置持久化](#配置持久化)
- [模块导航](#模块导航)

## 概述

`ssdk_sh` 是 Qualcomm SSDK（交换软件开发套件）自带的交互式命令行外壳。它运行在用户态，通过 ioctl 与内核 SSDK 交换驱动通信，可直接读写交换芯片的硬件表项：端口、VLAN、转发表、ACL、QoS、队列、隧道等，常用于底层调试、寄存器访问和问题定位。

它不是普通的单条命令工具，而是一个分层的交互式 Shell，有自己的提示符、帮助、补全和历史，命令按 **命令 → 对象 → 动作 → 参数** 的层级组织。

## 特性

- 42 个顶层命令、1026 个命令动作
- 上下文相关的 `?` 帮助与 Tab 补全
- 交互、单命令与批处理（`run`）三种模式
- 大小写不敏感解析；支持十进制与 `0x` 十六进制
- 逐模块详细讲解与可直接粘贴的示例
- 完整的功能/编译选项表，并标注默认开关
- 随附内核驱动（`qca-ssdk`）与 Shell（`ssdk-shell`）源代码

## 仓库目录

```
qca-ssdk-shell-guide/
├── README.md / README.zh-Hans.md / README.zh-Hant.md   # 三语入口页面
├── docs/
│   ├── en/        command-reference.md、build-options.md
│   ├── zh-Hans/   command-reference.md、build-options.md
│   └── zh-Hant/   command-reference.md、build-options.md
├── source/
│   ├── ssdk-shell/    # ssdk_sh 用户态 Shell 源码
│   └── qca-ssdk/      # 内核交换驱动源码
└── LICENSE
```

## 快速开始

启动交互式 Shell：

```
ssdk_sh
```

横幅与提示符如下：

```
SSDK Init OK!
 Welcome to SSDK Shell version: <version>, at <build_date>.
dev0@qca>
```

单命令模式执行一条命令后退出：

```
ssdk_sh port linkstatus get 1
```

批处理模式执行命令文件并写出结果文件：

```
run <cmd_file> <result_file>
```

用 `quit` 或 `q` 退出。

## 命令语法总则

几乎所有命令都遵循固定的三级结构：

```
<command> <object> <action> [parameters...]
```

- **command（命令）**：功能模块，如 `port`、`vlan`、`fdb`。
- **object（对象）**：模块内可配置的对象，如 `duplex`、`speed`、`entry`。
- **action（动作）**：对对象执行的操作，如 `get`、`set`、`add`、`del`。
- **parameters（参数）**：动作所需的位置参数。

示例：`port duplex set 1 full` 表示把 1 号端口设为全双工。

通用规则：

- 以空格分词；命令行缓冲区最多 1024 字节、192 个参数。
- 命令/对象/动作名及枚举关键字**大小写不敏感**。
- 数字默认十进制，以 `0x` 开头按十六进制（`16` 与 `0x10` 相等）。
- `?` 在任意层级提供上下文帮助；**Tab** 补全当前单词。
- 保存最近 20 条历史，用上下箭头浏览。
- `Ctrl+C` 清空当前行。

## 参数与数据类型

- **port_id（端口号）**：物理端口编号（十进制）；关键字 `null` 表示不指定。
- **portmap（端口位图）**：多个端口用逗号分隔，如 `0,1,2,3`；也接受 32 位位图值（如 `0x1f`）；`null` 表示空。
- **MAC 地址**：注意用**连字符**分隔（不是冒号）：`00-03-7f-12-34-56`。
- **VLAN ID**：十进制整数，通常 1–4094。
- **布尔/确认**：`yes`/`y`、`no`/`n`；通用开关为 `enable`/`disable`。
- **结构体**：当参数是结构体时，Shell 以 `名称(默认值):` 逐字段提示，回车取默认值，可输入值或用 `help`/`quit`。单命令/批处理模式下字段按顺序读取，关键字 `default` 表示取默认值。

常见枚举关键字：

| 类型 | 关键字 |
|------|--------|
| 双工 | `half` / `full` |
| 速率 | `10` `100` `1000` `2500` `5000` `10000`（Mbps） |
| 调度 | `sp` / `wrr` / `mix` / `mixplus` |
| QoS 来源 | `da` / `up` / `dscp` / `port` / `flow` |
| 风暴 | `unicast` / `multicast` / `broadcast` |
| STP 状态 | `disable` `block` `listen` `learn` `forward` |
| MAC 命令 | `forward` / `drop` / `cpycpu` / `rdtcpu` |
| 802.1Q 模式 | `disable` / `secure` / `check` / `fallback` |
| 出口模式 | `unmodified` `untagged` `tagged` `hybrid` `untouched` |
| 镜像方向 | `both` / `ingress` / `egress` |

## 构建

Shell 由顶层 `Makefile` 构建，它包含 `config` 与 `make/` 下的构建片段。本机构建：

```
cd source/ssdk-shell
make
```

在 OpenWrt/lean 交叉构建时，包 Makefile 会带上工具链与目标变量调用构建：

```
make TOOL_PATH=<工具链>/bin SYS_PATH=<内核目录> TOOLPREFIX=<交叉前缀>- \
     KVER=<内核版本> ARCH=<架构>
```

关键构建变量以及全部功能开关（`IN_*`）的默认值，见
[构建与编译选项](docs/zh-Hans/build-options.md) 页面。绝大多数功能默认打开；`IN_REDUCED_ACL` 与 `IN_MACBLOCK` 默认关闭，`IN_NAT_HELPER` 仅在 `HNAT_FEATURE=enable` 时打开。

## 配置持久化

通过 `ssdk_sh` 的写入直接作用于硬件寄存器和表项，立即生效但**重启后丢失**。如需持久化，应把命令放进开机脚本，或由网络管理层（如 netifd/DSA）统一下发。

## 模块导航

- [`port`](docs/zh-Hans/command-reference.md#port) — 端口控制：双工/速率/自协商、流控、EEE 节能、环回与线缆诊断、上下电、WoL、帧长/MTU、源过滤、端口计数
- [`vlan`](docs/zh-Hans/command-reference.md#vlan) — 802.1Q VLAN 表：创建/删除/更新、成员端口、FID、学习状态、LAN/WAN 配置
- [`portVlan`](docs/zh-Hans/command-reference.md#portvlan) — 端口 VLAN：入口/出口规则、默认 VID、QinQ、VLAN 转换、端口隔离、TPID 与标签传播
- [`fdb`](docs/zh-Hans/command-reference.md#fdb) — FDB 转发表：MAC 条目增删查、老化、学习控制、学习限制与保留/组播条目
- [`acl`](docs/zh-Hans/command-reference.md#acl) — 访问控制列表：规则列表、绑定、规则增删、UDF 匹配、计数器
- [`qos`](docs/zh-Hans/command-reference.md#qos) — 服务质量：调度模式、优先级映射、队列、缓冲、重标记与 QoS 模式
- [`igmp`](docs/zh-Hans/command-reference.md#igmp) — IGMP/MLD 组播侦听：模式、静态组、join/leave、版本与组播组
- [`leaky`](docs/zh-Hans/command-reference.md#leaky) — Leaky 泄漏控制：单播/组播/ARP 在拥塞时的强制转发
- [`mirror`](docs/zh-Hans/command-reference.md#mirror) — 端口镜像：分析端口、入/出方向镜像与分析配置
- [`rate`](docs/zh-Hans/command-reference.md#rate) — 速率限制：端口/队列/ACL 限速、风暴抑制、policer 与 shaper
- [`sec`](docs/zh-Hans/command-reference.md#sec) — 安全解析：L2/L3/L4 字段解析与暴露控制、隧道解析
- [`stp`](docs/zh-Hans/command-reference.md#stp) — 生成树协议（STP）端口状态
- [`mib`](docs/zh-Hans/command-reference.md#mib) — MIB 统计：端口/万兆端口统计、计数器、状态与 CPU 保留
- [`led`](docs/zh-Hans/command-reference.md#led) — LED 指示灯控制模式
- [`cosmap`](docs/zh-Hans/command-reference.md#cosmap) — COS 优先级映射：DSCP/802.1p 到优先级/丢弃优先级/队列的映射与出口重标记
- [`misc`](docs/zh-Hans/command-reference.md#misc) — 杂项：ARP/PPPoE/EAPOL/LLDP、CPU 端口、中断、全局 MAC、未知帧过滤
- [`ip`](docs/zh-Hans/command-reference.md#ip) — IP 协议：L3 接口、主机/网络路由、ARP、源防护、WCMP、MTU/MAC 与默认路由
- [`flow`](docs/zh-Hans/command-reference.md#flow) — Flow 流表：流条目、老化、管理流、元组查询、主机流与计数
- [`nat`](docs/zh-Hans/command-reference.md#nat) — 网络地址转换：NAT/NAPT/流条目、状态、哈希、公私地址与会话
- [`trunk`](docs/zh-Hans/command-reference.md#trunk) — 链路聚合：组配置、哈希模式、手动成员与故障切换
- [`interface`](docs/zh-Hans/command-reference.md#interface) — 接口控制：MAC/PHY 模式、FX100 控制与 MAC 06 交换
- [`vsi`](docs/zh-Hans/command-reference.md#vsi) — 虚拟交换接口：VSI ID 分配、端口/VLAN 绑定、成员、学习与计数
- [`qm`](docs/zh-Hans/command-reference.md#qm) — 队列管理：优先级分类、队列、哈希、CPU 代码、接纳控制与缓冲阈值
- [`ctrlpkt`](docs/zh-Hans/command-reference.md#ctrlpkt) — 控制报文：以太网类型、FDB、应用 profile、隧道解封装
- [`servcode`](docs/zh-Hans/command-reference.md#servcode) — 服务代码：配置、环回检查、端口服务码与 AthTag
- [`rsshash`](docs/zh-Hans/command-reference.md#rsshash) — RSS 接收端哈希（IPv4/IPv6）配置
- [`policer`](docs/zh-Hans/command-reference.md#policer) — 策略器/警管：端口/ACL 条目、时隙、计数、FCS 补偿与优先级重映射
- [`shaper`](docs/zh-Hans/command-reference.md#shaper) — 整形器：端口/流/队列整形、时隙、令牌、IPG 补偿与控制
- [`bm`](docs/zh-Hans/command-reference.md#bm) — 缓冲管理：控制、端口组映射、组缓冲、保留缓冲、阈值与计数
- [`debug`](docs/zh-Hans/command-reference.md#debug) — 调试：PHY/交换机/PSGMII 寄存器读写、字段、ACL 转储、设备复位与自检
- [`device`](docs/zh-Hans/command-reference.md#device) — 设备 ID 与 PPE 容量等设备级信息
- [`ptp`](docs/zh-Hans/command-reference.md#ptp) — 精确时间协议（IEEE 1588）：时钟、时间戳、主时钟模式、频率调整、PPS、触发与捕获
- [`sfp`](docs/zh-Hans/command-reference.md#sfp) — SFP/SFP+ 光模块：标识、厂商、波长、诊断阈值与实时数据、告警
- [`vport`](docs/zh-Hans/command-reference.md#vport) — 虚拟端口：物理端口映射与状态检查
- [`tunnel`](docs/zh-Hans/command-reference.md#tunnel) — 隧道：接口、封装/解封装规则、隧道 ID、ECN、UDF、密钥与计数
- [`vxlan`](docs/zh-Hans/command-reference.md#vxlan) — VXLAN / VXLAN-GPE 条目与 GPE 协议配置
- [`geneve`](docs/zh-Hans/command-reference.md#geneve) — Geneve 隧道条目
- [`mapt`](docs/zh-Hans/command-reference.md#mapt) — MAP-T：解封装控制、规则条目与使能
- [`tunnelprogram`](docs/zh-Hans/command-reference.md#tunnelprogram) — 隧道编程：条目、配置与 UDF
- [`athtag`](docs/zh-Hans/command-reference.md#athtag) — Atheros 标签：优先级/端口映射与收发处理
- [`help`](docs/zh-Hans/command-reference.md#help) — 帮助入口
- [`quit`](docs/zh-Hans/command-reference.md#quit) — 退出 Shell

---

## Donate

**English:** If you would like to donate to me:

**简体中文：** 如果你想捐赠支持我：

**繁體中文：** 如果你想捐贈支持我：

- USDT (BEP20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- USDT (TRC20): `TCcHxQaE9As3a2nUBPYXXgue4HsPeHot8s`
- USDT (ERC20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- HKD (FPS): Bank `930 EPAYLINKS TECHNOLOGY CO., LIMITED`; Account `ricklou2@outlook.com`
