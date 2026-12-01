---
title: "跨境隧道 MTU 失配与 PMTUD 黑洞：从 TCP MSS 钳制、ICMP 过滤到 QUIC 分片与分片缓存的系统化排障工程"
description: "跨境隧道 MTU 失配常引发 PMTUD 黑洞，表现为 TCP 握手成功但大包卡死、QUIC 连接随机超时。本文从封装开销逐层推导有效 MTU，定位 ICMP Type 3 Code 4 过滤链路，给出 MSS Clamping 配置、DPLPMTUD 探测与分片缓存回归验证清单。"
pubDate: 2026-12-01
updatedDate: 2026-12-01
category: "排障实战"
tags: ["MTU","PMTUD","MSS Clamping","QUIC","分片缓存","跨境隧道"]
author: "机场手册技术委员会"
pillar: "protocols"
intent: "troubleshooting"
difficulty: "advanced"
relatedSlugs: ["dns-leak-prevention-and-doh-dot","cheap-vs-premium-airport","iphone-ios-client-selection-guide"]
answer: "跨境隧道 MTU 失配的根因是封装开销叠加后有效 MTU 低于路径实际承载，且 ICMP Type 3 Code 4 被中间设备丢弃形成 PMTUD 黑洞。排障时先逐层计算 VLAN/PPPoE/WireGuard/IPsec/GRE/VXLAN 开销，再用 ping -M do 与 tracepath 逐跳探测，在隧道入口做 TCP MSS Clamping，对 QUIC 启用 DPLPMTUD 并验证分片缓存策略。"
nextStep:
  title: "使用 30 秒智能选型决策器"
  description: "根据你的预算、常用设备与核心需求，快速匹配经过客观核验的服务商"
  link: "/recommend/#selector"
  linkText: "启动智能选型 →"
faq:
  - q: "WireGuard 隧道下 TCP 能建连但大文件传输卡死，如何快速确认是 MTU 问题？"
    a: "在客户端执行 ping -M do -s 1420 <隧道对端IP>，若 1420 通而 1421 返回 Frag needed 或超时，说明路径 MTU 低于 1420。WireGuard 默认 MTU 1420，叠加 PPPoE 1492 后实际可用约 1400。用 tcpdump -ni wg0 'tcp[tcpflags] & tcp-syn != 0' 观察 SYN 的 MSS 值，若未钳制到 1360 以下，大包会在隧道出口被丢弃且 ICMP 不回传，形成黑洞。"
  - q: "ICMP Type 3 Code 4 被云安全组丢弃时，除了 MSS Clamping 还有哪些补救手段？"
    a: "可在隧道两端启用 TCP MSS Clamping（iptables -t mangle -A FORWARD -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu），并配合 nftables 的 tcp option maxseg size set rt mtu。对 UDP/QUIC 流量，启用 DPLPMTUD（如 quic-go 的 EnableDPLPMTUD）或手动将 QUIC 初始包限制在 1200 字节。若中间设备完全过滤 ICMP，需在应用层降低发送缓冲区或使用 PLPMTUD 主动探测。"
  - q: "跨境链路中 QUIC 频繁超时但 TCP 正常，与 MTU 有何关系？"
    a: "QUIC 默认使用 1200 字节初始 MTU，但部分跨境运营商对 UDP 分片缓存仅 512 字节或直接丢弃分片。当 QUIC 包超过路径 UDP 承载能力时，分片被丢弃且无 ICMP 反馈，表现为握手超时或随机重传。用 tcpdump -ni eth0 'udp port 443' 抓包观察分片标志，若大量 IP 分片且无重组，需在客户端将 QUIC 最大包长限制为 1200 或启用 DPLPMTUD 探测。"
  - q: "GRE over IPsec 叠加 VXLAN 后有效 MTU 如何精确计算？"
    a: "以物理口 1500 为基准：VLAN 标签 4 字节、PPPoE 8 字节、GRE 24 字节（含外层 IP）、IPsec ESP 约 50-73 字节（AES-GCM 含 IV/ICV）、VXLAN 50 字节（外层 UDP/IP + VXLAN 头）。逐层扣减后常见有效 MTU 在 1300-1360 之间。建议在隧道接口显式设置 mtu 1360 并同步钳制 MSS 至 1320，避免依赖 PMTUD。"
  - q: "分片缓存与重组攻击面在生产环境如何收敛？"
    a: "在边界设备限制 IP 分片重组队列（Linux net.ipv4.ipfrag_high_thresh 设为 4MB，ipfrag_time 30 秒），启用 nftables 的 frag 匹配丢弃异常小分片（offset < 8 且 MF=1）。对 QUIC 流量在负载均衡层做 UDP 分片丢弃策略，强制端点使用 DPLPMTUD。定期用 scapy 构造重叠分片测试重组行为，确保不触发 Teardrop 类漏洞。"
  - q: "生产环境回归验证 MTU 配置的标准化清单有哪些？"
    a: "1) 逐跳 ping -M do 从 1500 递减至 1200 记录最大通包尺寸；2) tracepath -n 观察 PMTU 变化点；3) tcpdump 验证 SYN 的 MSS 是否被钳制到预期值；4) 用 curl --http3 测试 QUIC 大文件下载是否稳定；5) 检查 nftables/iptables 计数器确认 ICMP Frag needed 未被丢弃；6) 在隧道两端抓包比对分片重组成功率；7) 记录变更前后 iperf3 TCP/UDP 吞吐与重传率。"
---

## 一、MTU/MSS 基础与跨境隧道封装开销逐层推导

以太网标准 MTU 1500 字节是绝大多数链路的默认值，但它只是 L2 载荷的上限，并非端到端可用的 IP 报文尺寸。跨境隧道场景中，原始报文在进入隧道前会被逐层加上封装头，每一层都蚕食有效载荷空间。排障的第一步不是抓包，而是把这条链路上每一层的开销算清楚。

从基准出发：标准以太网帧的 IP MTU 为 1500。若链路带 802.1Q VLAN Tag，帧头增加 4 字节，可承载 IP MTU 降为 1496。PPPoE 接入（常见于跨境宽带拨号）在以太网之上增加 8 字节 PPPoE 头（6 字节 PPPoE + 2 字节 PPP 协议字段），有效 MTU 降至 1492——这是国内宽带用户最熟悉的数字。

隧道封装的开销取决于外层协议族与加密方式。WireGuard 的封装为外层 IPv4 头 20 字节 + UDP 头 8 字节 + WireGuard 自身头 32 字节（含类型、保留、Receiver Index、Counter、认证标签等），合计 60 字节；若外层走 IPv6，则为 40+8+32=80 字节。IPsec ESP 隧道模式的开销为外层 IP 头 20 字节 + ESP 头 8 字节 + IV 8~16 字节 + 填充（对齐到 16 字节块，最多 15 字节）+ ESP 尾 2 字节 + 认证数据 12~16 字节，实际落在 50~73 字节区间，AES-GCM 通常取 50 字节左右。GRE 开销固定 24 字节（外层 IP 20 + GRE 4），但 GRE 本身不加密，常与 IPsec 叠加使用。VXLAN 开销为外层 IP 20 + UDP 8 + VXLAN 8 + 内层以太网头 14，合计 50 字节。

真实链路往往是多层叠加，必须逐层扣减。下表给出生产环境常见组合的有效 MTU：

| 链路组合 | 逐层扣减 | 有效 MTU |
|---|---|---|
| 纯以太网 | 1500 | 1500 |
| VLAN | 1500−4 | 1496 |
| PPPoE | 1500−8 | 1492 |
| PPPoE + WireGuard（IPv4 外层） | 1500−8−60 | 1432 |
| PPPoE + WireGuard（含 VLAN） | 1500−4−8−60 | 1428 |
| GRE + IPsec | 1500−24−50 | 1426 |
| VXLAN + IPsec | 1500−50−50 | 1400 |
| PPPoE + WireGuard + 内层 VLAN | 1500−8−60−4 | 1428 |

工程上常取保守值：PPPoE+WireGuard 设 1400，GRE+IPsec 设 1360，VXLAN+IPsec 设 1300，预留若干字节吸收对端实现差异与路径中继设备的额外限制。

MSS 由 MTU 推导：TCP 报文的有效载荷上限 = MTU − IP 头 − TCP 头。IPv4 下为 MTU−20−20=MTU−40，IPv6 下为 MTU−40−20=MTU−60（IPv6 固定 40 字节头）。因此 MTU 1400 的 IPv4 TCP 连接，MSS 应为 1360；若隧道内承载 IPv6，则 MSS 为 1340。MSS 钳制（clamp）通常在隧道接口或防火墙的 TCP SYN 方向上完成，把对端通告的 MSS 改写为本地可承受值，这是防止大包被丢弃的第一道闸。

关键原则：**隧道接口必须显式设置 MTU，不能依赖 PMTUD**。跨境路径上大量中间设备过滤 ICMP Type 3 Code 4（Fragmentation Needed），PMTUD 探测报文有去无回，发送端误以为 1500 可用，持续发送大包，形成黑洞——表现为 TCP 小包（握手、DNS、HTTP 头）正常，一旦传输大文件或 TLS 握手携带大证书就卡死。显式设置 MTU 让内核在分片前就知道上限，绕开对 PMTUD 的依赖。

配置方式存在差异。OpenWrt 的 UCI 配置写在 `/etc/config/network`：

```
config interface 'wg0'
    option proto 'wireguard'
    option mtu '1360'
```

UCI 的 `option mtu` 在接口 up 时由 netifd 下发，但部分老版本固件对 WireGuard 接口的 mtu 处理存在时序问题，需确认 `ip link show wg0` 实际生效值。原生 Linux 则直接：

```
ip link set dev wg0 mtu 1360
```

该命令立即生效但不持久，需写入 systemd-networkd、NetworkManager 或 rc.local。两者差异在于：UCI 是声明式、随接口生命周期重建；ip 命令是命令式、重启即失效。生产环境建议在 UCI/networkd 中固化，并用监控脚本校验实际 MTU 与预期一致，避免固件升级后配置被覆盖。

```mermaid
graph TD
    A[以太网 1500] --> B{是否有 VLAN}
    B -->|是| C[减 4 字节 1496]
    B -->|否| D[保持 1500]
    C --> E{是否 PPPoE}
    D --> E
    E -->|是| F[减 8 字节 1488/1492]
    E -->|否| G[保持当前值]
    F --> H{隧道类型}
    G --> H
    H -->|WireGuard| I[减 60 字节]
    H -->|GRE 加 IPsec| J[减 74 字节]
    H -->|VXLAN 加 IPsec| K[减 100 字节]
    I --> L[得到有效 MTU]
    J --> L
    K --> L
    L --> M[IPv4 TCP MSS 等于 MTU 减 40]
    L --> N[IPv6 TCP MSS 等于 MTU 减 60]
    M --> O[隧道接口显式设置 MTU]
    N --> O
    O --> P[不依赖 PMTUD 避免黑洞]
```

算清每一层开销、显式固化 MTU 与 MSS，是后续 ICMP 过滤排查与 QUIC 分片问题定位的基础。下一章将进入 PMTUD 黑洞的判定方法与 ICMP 过滤策略的取舍。

## 二、PMTUD 黑洞成因与 ICMP Type 3 Code 4 过滤链路定位

PMTUD 的运作前提极其脆弱：路径上任何一跳的 MTU 小于报文长度时，该跳路由器必须丢弃报文并回送 ICMP Destination Unreachable / Fragmentation Needed（Type 3 Code 4），且报文内需携带原始 IP 头及至少前 8 字节载荷，源端据此下调 PMTU 并重传。问题在于，这条“反向信令通道”在现代网络中几乎处处被掐断，而转发面依旧按“静默丢弃”处理超尺寸报文，于是形成典型黑洞：TCP 三次握手正常（小包），一旦进入大数据传输或 TLS 握手证书链较大时即卡死，表现为 `curl` 挂起、`ssh` 登录后执行 `ls` 卡住、数据库连接建立后查询超时。

### 三类高频黑洞成因

**云安全组与网络 ACL 默认丢弃 ICMP。** 主流公有云安全组默认入方向仅放行显式声明的协议端口，ICMP 整体不在白名单内。更隐蔽的是部分云厂商的“状态化”实现只对已建立连接的返回流量放行，而 Type 3 Code 4 由中间路由器生成，其源地址并非连接对端，五元组不匹配即被丢弃。此类黑洞的特征是：同 VPC 内通信正常，跨 VPC 对等连接或跨地域专线后立即出现大包不通。

**运营商 ACL 与清洗设备过滤。** 骨干网为防 ICMP 扫描与放大攻击，常在 PE 侧对 ICMP 做速率限制甚至全类型丢弃，尤其是跨 AS 互联点。部分清洗中心在 DDoS 防护期间将 ICMP 全量牵引，导致正常 PMTUD 信令一并丢失。此类黑洞往往具有时段性，故障复现依赖具体路径。

**中间防火墙 stateful 检测未放行相关 ICMP。** 状态防火墙对 ICMP 错误报文做“关联会话”检查时，若未实现 RFC 5508 规定的 ICMP 载荷内嵌五元组反查，就会把合法的 Fragmentation Needed 判为非法并丢弃。IPsec/GRE 隧道场景更复杂：隧道封装后外层 MTU 减小，但内层 PMTUD 信令需经隧道解封装后才能回传源端，若隧道端点未做 ICMP 错误报文的内外层地址转换与转发，黑洞必然发生。

### 逐跳探测与定位方法

定位的核心是“二分逼近 + 信令抓包”两条线并行。

第一条线从源端发起 DF 置位的递增探测。Linux 下使用：

```bash
for s in 1400 1420 1440 1460 1472 1500; do
  ping -M do -s $s -c 2 -W 1 10.20.30.40 >/dev/null 2>&1 \
    && echo "size $s OK" || echo "size $s FAIL"
done
```

`-s` 为 ICMP 载荷长度，实际 IP 包长为 `-s + 28`（20 字节 IP 头 + 8 字节 ICMP 头）。找到首个失败尺寸后，用 `traceroute --mtu` 沿路径逐跳报告各跳 MTU，或 `tracepath -n` 直接输出 PMTU 变化点。两者差异在于：`traceroute --mtu` 依赖各跳回送的 ICMP 错误，若某跳本身过滤 ICMP，则显示为 `*`，此时需结合 `-I`（ICMP 探测）与 `-T`（TCP SYN 探测）交叉验证，排除探测包本身被策略丢弃的干扰。

第二条线在隧道两端同时抓包，确认信令是否到达：

```bash
tcpdump -ni any 'icmp and icmp[icmptype]==3 and icmp[icmpcode]==4' -vv
```

若源端侧抓到该报文而应用仍不降 MTU，问题在主机栈或本地防火墙；若仅在隧道远端抓到而近端没有，则黑洞位于隧道端点之间的转发设备；若两端均无，则上游某跳已静默丢弃，需回到逐跳探测锁定区间。

### 放行规则与验证

在 Linux 网关或隧道端点用 nftables 显式放行：

```bash
nft add rule inet filter input icmp type destination-unreachable \
  icmp code frag-needed accept
```

需注意该规则应置于 `ct state established,related accept` 之前或与之并列，避免被状态检测提前拦截；若使用 conntrack，还应确认 `nf_conntrack_icmp` 模块已加载以支持 ICMP 错误报文关联。放行后用 `ping -M do` 复测并再次抓包，确认信令双向可见。

下表汇总不同场景下的探测与处置组合：

| 场景特征 | 首选探测手段 | 信令抓包位置 | 典型处置 | 风险提示 |
|---|---|---|---|---|
| 跨云 VPC 对等连接大包不通 | `ping -M do -s 1400` 递增 | 两端实例网卡 | 安全组放行 ICMP Type 3 Code 4 | 放行范围应限定源网段，避免全开 |
| 跨运营商专线时段性故障 | `traceroute --mtu` + `tracepath -n` | 专线两端 PE 内侧 | 与运营商确认 ACL，申请信令放行 | 运营商可能仅承诺“尽力而为” |
| IPsec 隧道内 TCP 卡死 | 隧道内 `ping -M do` | 隧道内外层接口各抓一次 | 端点做 ICMP 错误报文地址转换转发 | 需同步调整隧道接口 MTU 与 MSS |
| 防火墙后应用握手后挂起 | `curl -v` 观察卡点 + 抓包 | 防火墙内外侧 | 关闭 ICMP 严格状态检测或加白 | 关闭检测会削弱防护，需评估 |
| 主机侧已收到信令仍不降 | 应用侧 `ss -ti` 看 MSS | 主机 lo 与物理网卡 | 检查 `net.ipv4.route.mtu_expires` 与路由缓存 | 内核版本差异导致行为不一致 |

实际排障中，PMTUD 黑洞极少单独出现，往往与 TCP MSS 钳制缺失、隧道封装开销计算错误叠加。定位到具体跳点后，优先在隧道端点做 MSS 钳制作为兜底，再逐步修复 ICMP 信令链路，二者不可互相替代：MSS 钳制只覆盖 TCP，对 UDP 与 QUIC 无效，而 PMTUD 信令修复才是面向全协议的根治手段。

## 三、TCP MSS Clamping 与 SYN/ACK 改写实践

MSS 钳制是整个 PMTUD 黑洞治理体系里成本最低、见效最快的一环，但也是最容易被配错的一环。它的原理并不复杂：TCP 三次握手时双方在 SYN 报文的 MSS option 里声明"我最多能收多大的 TCP 段"，钳制就是在报文经过网关时把这个值改小到不超过路径 MTU 减去 IP/TCP 头（IPv4 下即 MTU-40）。问题在于，**改哪个方向的报文、在哪台设备上改、改多大**，这三个决策一旦错位，就会制造出比原始黑洞更隐蔽的不对称故障。

### 3.1 iptables 与 nftables 的两种写法

传统 iptables 依赖 `TCPMSS` target，典型规则挂在 FORWARD 链：

```bash
iptables -t mangle -A FORWARD -p tcp --tcp-flags SYN,RST SYN \
  -j TCPMSS --clamp-mss-to-pmtu
```

`--clamp-mss-to-pmtu` 会读取出接口的 PMTU（通常是接口 MTU），动态算出 MSS 上限。若要写死，则用 `--set-mss 1360`。注意 `--tcp-flags SYN,RST SYN` 的含义是"在 SYN 和 RST 两个标志位中，只匹配 SYN 置位而 RST 未置位"，即纯 SYN 报文——这同时覆盖了客户端 SYN 和服务端 SYN/ACK，是双向钳制的标准写法。

nftables 没有独立的 TCPMSS target，而是用 payload 表达式直接改写 option 字段：

```
table inet mangle {
  chain forward {
    type filter hook forward priority mangle; policy accept;
    tcp flags syn tcp option maxseg size set rt mtu
  }
}
```

`rt mtu` 是 nftables 的路由元数据表达式，取的是报文出方向路由查到的 MTU，语义上等价于 `--clamp-mss-to-pmtu`。要写死则用 `tcp option maxseg size set 1360`。相比 iptables，nftables 的写法更贴近报文结构本身，且能在一个规则集里同时处理 IPv4/IPv6（`table inet`），这是它在现代网关上的主要优势。

### 3.2 OpenWrt 的启用路径

OpenWrt 不建议手写 iptables 规则，因为 fw3/fw4 会在 reload 时清空自定义链。正确做法是在 `/etc/config/firewall` 的 zone 段里加一行：

```
config zone
    option name 'wan'
    ...
    option mtu_fix '1'
```

`mtu_fix` 打开后，fw3 会自动在 mangle 表生成 `TCPMSS --clamp-mss-to-pmtu` 规则；fw4（nftables 后端）则生成对应的 `maxseg size set rt mtu`。这是 OpenWrt 上唯一"官方支持"的 MSS clamping 入口，改完 `fw4 reload` 即生效。

### 3.3 隧道内核的 MTU 与 GSO 陷阱

真正让工程师翻车的是代理内核的 tun 接口配置。以 sing-box 为例：

```json
{
  "inbounds": [
    {
      "type": "tun",
      "tag": "tun-in",
      "interface_name": "singtun0",
      "address": ["172.19.0.1/30"],
      "mtu": 9000,
      "gso": true,
      "stack": "system",
      "auto_route": true
    }
  ]
}
```

`mtu: 9000` 配合 `gso: true` 是性能优化配置：内核把大段数据交给网卡/协议栈做 GSO 分段，减少 CPU 拷贝。但它带来一个副作用——**tun 接口的 MTU 是 9000，于是 `rt mtu` 在 tun 出接口上算出来的 MSS 上限接近 8960，钳制形同虚设**。真实路径 MTU 由底层物理链路（比如 1500 或 PPPoE 的 1492）决定，而 tun 接口对此一无所知。这就是为什么"在代理机上开 clamp"经常无效：clamp 规则读到的 PMTU 是虚拟接口的 9000，而不是隧道的真实瓶颈。

Clash Meta 系内核同理，`tun.mtu` 默认 9000，`gso` 默认开启。若在客户端本机做 clamp，必须显式把 tun MTU 调到与物理链路一致（如 1400），或干脆放弃在 tun 上 clamp，改在**隧道入口的物理网卡**上做。

### 3.4 钳制点应放在隧道入口

这是本章最核心的工程结论：**MSS 钳制必须执行在流量进入隧道的那一侧（入口），而不是离开隧道的那一侧（出口）**。

原因在于 MSS 是端到端协商的。假设客户端 A 经入口网关 G1 进入隧道，从出口网关 G2 落地访问服务器 S：

- 若只在 G2 上钳制，A→S 方向的 SYN 在 G2 才被改写，但 S 回给 A 的 SYN/ACK 里的 MSS 是 S 自己声明的，A 收到后仍会按大 MSS 发包，A→S 方向照样黑洞。
- 若只在 G1 上钳制，A→S 的 SYN 被改小，S 的 SYN/ACK 经 G2 原样回传，A 按小 MSS 发包——但 S→A 方向 S 声明的 MSS 未被约束，S 发大包仍会在隧道内被丢。

所以正确姿势是**两端入口都钳制**：G1 约束 A 的发包尺寸，G2 约束 S 的发包尺寸。单侧钳制必然造成双向不对称，表现为"能连上但下载卡死"或"上传正常下载断流"这类诡异现象。实践中若只能改一处，优先改**客户端侧入口**，因为绝大多数黑洞发生在客户端上行大包（如 TLS ClientHello 之后的证书链、HTTP POST body）。

### 3.5 多方案参数对比

| 方案 | 配置位置 | 钳制依据 | 适用场景 | 主要缺陷 |
|------|----------|----------|----------|----------|
| iptables `--clamp-mss-to-pmtu` | mangle FORWARD | 出接口 PMTU | 传统 Linux 网关 | 依赖接口 MTU 准确；IPv6 需另写 ip6tables |
| iptables `--set-mss 1360` | mangle FORWARD | 硬编码 | 路径 MTU 已知且稳定 | 路径变化即失效；对 IPv6 不友好 |
| nftables `maxseg size set rt mtu` | inet forward | 路由 MTU | 现代网关、双栈环境 | 语法门槛高；tun 接口上取值失真 |
| OpenWrt `mtu_fix '1'` | /etc/config/firewall | 出接口 PMTU | OpenWrt 家用/小型网关 | 仅覆盖 fw3/fw4 管理的 zone |
| sing-box tun `mtu: 1400` | inbound 配置 | 接口 MTU | 客户端本机兜底 | 与 gso 冲突；影响吞吐 |
| 隧道入口物理网卡 clamp | 入口网关 mangle | 物理口 MTU | 企业级跨境组网 | 需两端都配，运维成本翻倍 |

### 3.6 验证：抓 SYN 看 MSS 字段

配置完必须验证，最直接的办法是抓握手包看 MSS option 是否被改写：

```bash
tcpdump -ni eth0 'tcp[tcpflags] & tcp-syn != 0' -v
```

输出里关注 `options [mss 1360,...]` 这一段。若客户端原始声明是 1460，经过钳制后应变为 1360（对应 MTU 1400）或 1412（对应 MTU 1452）。若仍显示 1460，说明规则没命中——常见原因是规则挂在了错误的链（比如挂在 INPUT 而非 FORWARD）、或者报文走了 `raw` 表被提前放行、或者 tun 接口 MTU 未修正导致 `rt mtu` 取值过大。

进一步可用 `ss -ti` 观察已建立连接的 `mss` 实际值，或用 `mtr --tcp --port 443` 结合大包 ping 交叉验证路径 MTU。若发现 SYN 已被改写但连接仍卡顿，问题往往不在 MSS 而在 ICMP 过滤或 QUIC 分片，这需要回到 PMTUD 黑洞的整体排查框架。顺带一提，若你的客户端是 iOS 上的 Shadowrocket/Stash，其 tun 实现与桌面端差异较大，选型时可参考 [iPhone 用户机场客户端怎么选？Shadowrocket、Stash、Loon 与 Surge 苹果 iOS 深度横评](/guides/iphone-ios-client-selection-guide/)，其中对各客户端 tun MTU 默认值的对比能帮你预判钳制点该放哪里。

## 四、QUIC/HTTP3 场景下的 UDP 分片、DPLPMTUD 与黑洞检测

QUIC 把可靠性从内核 TCP 挪到了用户态，MTU 问题并没有因此消失，只是换了一副面孔。RFC 9000 规定初始包必须填充到至少 1200 字节，这个数字不是随手拍的——它保证握手首包在绝大多数路径上不会被 IP 分片。但 1200 只是**下限**，一旦握手成功，QUIC 会通过 DPLPMTUD（RFC 8899）向上探测更大的包长以提升吞吐。跨境链路上，正是这个"向上探测"的过程最容易撞上黑洞。

DPLPMTUD 与传统的 PMTUD 有本质区别：它不依赖 ICMP "Fragmentation Needed" 报文，而是自己在应用层构造 PADDING 帧把探测包撑到目标尺寸，发送后等待 ACK。收到 ACK 就确认该尺寸可用，连续超时就回退到更小的基线。这套机制对 ICMP 被过滤的跨境环境天然友好，但它有一个致命前提——**探测包本身不能被中间设备悄悄丢弃**。现实是，很多跨境出口的 UDP 分片缓存只有几十 KB，QUIC 探测包一旦触发 IP 分片（当探测尺寸超过路径 MTU 时），碎片在缓存里排队，稍一拥塞就整组丢弃，且不产生任何 ICMP 回传。发送端只看到"探测超时"，于是反复重试，缓存进一步被填满，形成正反馈式的黑洞。

定位这类问题，第一步是确认路径真实 MTU。用 `ping` 带 DF 标志二分逼近是最朴素也最可靠的手段：

```bash
# 从 1472（1500-20-8）开始，逐步下调，找到不分片的最大 payload
ping -M do -s 1472 -c 3 203.0.113.10
# 若返回 "Message too long" 或直接无响应，下调到 1400、1372、1300……
ping -M do -s 1372 -c 3 203.0.113.10
```

注意跨境场景下"无响应"和"Frag needed"要分开看：前者多半是 ICMP 被墙或分片被丢，后者才是真正的 MTU 不足。接着用 `mtr` 看丢包发生在哪一跳：

```bash
mtr -n -c 100 --report-wide 203.0.113.10
```

如果丢包集中出现在出口运营商某一跳且呈周期性，基本可以判定是分片缓存溢出而非固定 MTU 限制。

更贴近 QUIC 的探测可以直接用 scapy 构造带 DF 的 UDP 包，观察 ICMP 回传：

```python
from scapy.all import *
pkt = IP(dst="203.0.113.10", flags="DF")/UDP(sport=40000, dport=443)/Raw(b"X"*1400)
sr1(pkt, timeout=2, verbose=1)  # 观察是否收到 ICMP type 3 code 4
```

服务端侧，quic-go 提供了 DPLPMTUD 的调试日志。开启 `QUIC_GO_ENABLE_DPLPMTUD=1` 并设置 `qlog` 输出后，日志里会明确打印每次探测的包尺寸与结果：

```bash
QUIC_GO_ENABLE_DPLPMTUD=1 QUIC_GO_QLOG_DIR=/tmp/qlog ./server
# qlog 中搜索 "pmtud" 事件，观察 probe_size 与 ack 的对应关系
```

如果日志显示探测尺寸长期卡在 1200 附近反复回退，而 `ping -M do` 测出的路径 MTU 明明有 1400，那问题就在中间设备对 UDP 分片的处理上。

工程上最稳妥的规避手段，是在客户端主动把 QUIC 最大包长钳制到 1200，彻底放弃向上探测。以 Sing-box 为例，可在出站配置里限制 UDP 的 MSS 行为，并配合 `tcp_fast_open` 无关的 UDP 处理：

```json
{
  "outbounds": [
    {
      "type": "vless",
      "tag": "proxy",
      "server": "203.0.113.10",
      "server_port": 443,
      "uuid": "xxxx",
      "transport": { "type": "quic" },
      "multiplex": { "enabled": false }
    }
  ],
  "route": {
    "rules": [
      { "protocol": "quic", "outbound": "proxy" }
    ]
  }
}
```

Clash.Meta 侧则可通过 `sniffer` 与 `udp-over-tcp` 规避分片，或在规则层直接把 QUIC 流量降级到 TCP：

```yaml
rules:
  - AND,((NETWORK,udp),(DST-PORT,443)),REJECT  # 强制浏览器回落 HTTP/2
```

最后一招是直接用 `curl` 观察握手包尺寸，验证钳制是否生效：

```bash
curl --http3 -v https://example.com/ -o /dev/null 2>&1 | grep -iE "quic|mtu|packet"
```

输出中若能看到 `Initial packet` 的尺寸稳定在 1200 附近、且没有后续大包探测，说明 DPLPMTUD 已被有效抑制。反之，若观察到 1350、1450 之类的探测尺寸反复出现又消失，就该回到前面的 scapy 与 mtr 流程，去出口设备上找那个吞分片的缓存了。

## 五、分片缓存与重组攻击面收敛

跨境隧道里，MTU 失配的后果往往不是“丢一个包”这么简单，而是把分片重组队列推到了攻击者手里。Linux 的 IP 分片重组是一个全局资源池，由 `net.ipv4.ipfrag_high_thresh`、`ipfrag_low_thresh`、`ipfrag_time` 三个参数共同约束。理解它们的联动关系，是收敛攻击面的前提。

`ipfrag_high_thresh` 是重组队列的内存上限，达到该值后内核开始丢弃新到的分片；`ipfrag_low_thresh` 是回收水位，内存回落到该值以下才恢复接收；`ipfrag_time` 则是单个不完整分片队列的存活时间。三者构成一个滞回（hysteresis）系统：高水位触发丢弃，低水位解除，超时清理僵尸队列。默认值通常偏保守（high 约 4MB、low 约 3MB、time 30s 在多数发行版上已是合理区间），但在跨境网关这种高并发、长 RTT 的场景下，需要显式固化：

```bash
# 生产网关建议值，写入 /etc/sysctl.d/99-frag.conf
net.ipv4.ipfrag_high_thresh = 4194304   # 4MB
net.ipv4.ipfrag_low_thresh  = 3145728   # 3MB
net.ipv4.ipfrag_time        = 30        # 30s

# 生效并观察
sysctl --system
cat /proc/net/snmp | grep -A1 '^Ip:'
# 关注 ReasmReqds / ReasmFails / ReasmTimeout 三项的增速
```

`ReasmFails` 持续攀升而 `ReasmReqds` 同步暴涨，基本可以判定有人在用碎片洪水冲刷队列。此时若 `ipfrag_time` 设得过长（比如默认 60s 甚至更高），半成品队列会长期占用内存，放大攻击效果；设得过短，则正常的长 RTT 分片（跨境链路 RTT 动辄 200ms+）还没凑齐就被清掉，表现为“大包必丢、小包正常”的诡异现象。30s 是在跨境场景下兼顾两者的经验值。

真正的攻击面在于**重叠分片**与 **Teardrop 类攻击**。攻击者构造偏移重叠的碎片，诱导重组逻辑产生歧义，历史上大量 IDS 绕过与内核崩溃都源于此。现代内核已对重叠分片做了严格校验，但边缘设备与老旧中间件未必。在 nftables 层做前置过滤是最经济的防线——直接丢弃偏移异常的分片：

```bash
# 丢弃偏移量落在危险区间、或偏移非 8 字节对齐的分片
nft add rule inet filter input ip frag-off & 0x1fff != 0 ip frag-off < 8 drop
# 更严格：首个分片之后偏移必须 8 字节对齐（低 3 位为 0）
nft add rule inet filter input ip frag-off & 0x1fff != 0 ip frag-off & 0x7 != 0 drop
```

第一条规则的含义是：只要该包是分片（`frag-off & 0x1fff != 0`，即偏移非零），且偏移小于 8 字节，直接丢弃。这精准拦截了 Teardrop 构造的“微小偏移重叠”特征包，而对正常分片零误伤。注意 `frag-off` 字段在 nftables 中已包含 MF 标志位，掩码 `0x1fff` 取的是纯偏移部分，写规则时务必用对掩码，否则会把首片也误杀。

到了 QUIC 场景，问题性质变了。QUIC 在用户态自行做分片与重组，理论上不依赖 IP 层分片；但一旦路径 MTU 探测失效，端点可能退化为发送 UDP 分片。负载均衡层（L4/L7 网关、四层转发器）如果对 UDP 分片做缓存重组，就等于给攻击者开了一个无状态放大入口——伪造源地址的碎片洪水可以轻易打爆 LB 的重组表。正确做法是**在 LB 层直接丢弃所有 UDP 分片**，强制端点走 DPLPMTUD（Datagram Packetization Layer PMTU Discovery）：

```bash
# LB 前置：丢弃所有 UDP 分片（偏移非零或 MF 置位）
nft add rule inet filter input ip protocol udp ip frag-off & 0x3fff != 0 drop
```

掩码 `0x3fff` 同时覆盖 MF 标志与偏移，任何分片化 UDP 一律丢弃。端点收到 ICMP Fragmentation Needed（或 QUIC 自身的 DPLPMTUD 探测反馈）后，会自动下调报文尺寸，回归不分片的正常路径。这一步的关键在于：**LB 不做重组，只做丢弃**，把 MTU 协商的责任完全交还给端点，从根上消除分片缓存被滥用的可能。

排查时可用 `mtr` 结合 `ping -M do` 定位分片发生点，再对照网关的 `ReasmFails` 曲线确认是否被攻击：

```bash
# 探测路径上首个触发分片的跳数
ping -M do -s 1400 -c 3 <tunnel-endpoint>
mtr --report --psize 1400 <tunnel-endpoint>
```

若某跳后开始 100% 丢包而小包正常，即为 PMTUD 黑洞点；此时若网关 `ReasmFails` 同步飙升，说明分片缓存正在被冲刷，需立即上线上述 nftables 规则并收紧 `ipfrag_high_thresh`。这类链路层的分片异常与 DNS 解析层的污染问题常常同源——都源于中间设备对异常报文的处理策略，关于后者可参考 [DNS泄露成因深度剖析与DoH/DoT加密递归解析：Clash Verge Rev与Sing-box的fake-ip/redir-host分流防污染工程实战](/guides/dns-leak-prevention-and-doh-dot/)，两者在“中间件行为不可信”这一判断上是相通的。

最后给一组可直接落地的收敛清单：`ipfrag_high_thresh=4MB`、`ipfrag_low_thresh=3MB`、`ipfrag_time=30s` 固化到 sysctl；nftables 前置丢弃异常偏移分片与全部 UDP 分片；LB 层禁用 UDP 重组、强制 DPLPMTUD；监控 `ReasmFails`、`ReasmTimeout` 增速并设阈值告警。分片缓存不是不能用，而是必须假设它随时会被攻击者当成弹药库，用最小化暴露面换取稳定性。

## 六、路径 MTU 探测工具链与生产环境回归验证清单

排障和验证是两件事。排障是找到断点，验证是证明修复在真实路径上稳定成立。跨境隧道场景里，PMTU 是动态的，隧道封装、运营商策略路由、中间设备 ICMP 限速都会让“刚才还通”的路径在几分钟后失效。所以工具链要能重复执行，结论要能落到基线数据上。

### 6.1 工具链的分工与用法

**tracepath -n** 是第一把尺子。它沿路径逐跳发送逐渐增大的 UDP 包并依赖 ICMP “fragmentation needed” 回包报告 PMTU，输出里 `pmtu` 列的变化点就是嫌疑设备。跨境链路上常见现象是：出口网关 pmtu 1500，进入 IPsec/GRE 隧道后骤降到 1400 甚至 1360，再往后某跳又掉到 1280。`-n` 关掉反解避免 DNS 拖慢节奏，长路径建议加 `-l` 指定包长初值，减少探测轮次。

**ping -M do -s N** 是逐跳定尺的基准工具。`-M do` 强制 DF 置位，`-s` 指定 ICMP 载荷长度，实际 IP 包长为 N+28（IPv4）。对每一跳做二分：从 1472 起，不通就降，直到找到最大通包尺寸。注意 `-s` 超过 65507 会直接报错；跨隧道时先在隧道内口打，再在隧道外口打，两组数字的差值就是封装开销的实测值，和理论值（GRE 24、IPsec ESP 视算法 50~73 不等）对不上就说明中间还有额外封装或策略。

**scapy 构造 DF 包** 用于 ping 覆盖不到的场景：需要指定 TCP/UDP 载荷、需要伪造特定 DSCP、或者要验证“只有带 DF 的大包才触发黑洞”。一段够用的脚本：

```python
from scapy.all import *
p = IP(dst="10.20.30.40", flags="DF")/TCP(dport=443, flags="S")
for size in range(1500, 1200, -10):
    pkt = p/Raw(b"x"*(size-40))
    ans = sr1(pkt, timeout=2, verbose=0)
    print(size, "OK" if ans else "DROP")
```

关键点是 `flags="DF"` 必须显式设置，否则内核可能替你分片，测出来的“通”毫无意义。

**tcpdump** 负责取证。抓 ICMP 要看 type 3 code 4（fragmentation needed and DF set），同时确认回包里携带的 next-hop MTU 字段——很多设备回的是 0 或过时值，不能盲信。抓分片看 `ip[6:2] & 0x1fff != 0` 或 `ip[6] & 0x20 != 0`（MF 位），能区分“对端在分片发送”和“中间设备在重组”。MSS 钳制验证则抓 SYN/SYN-ACK：`tcpdump -ni eth0 'tcp[tcpflags] & tcp-syn != 0' -vv`，看 option 里的 MSS 是否已被网关改写为 1360/1240 之类的值。

### 6.2 回归验证清单

每次隧道配置变更（改 MTU、换加密算法、加策略路由、动安全组）后，按顺序跑完以下六项，缺一项都不算验证完成：

1. **逐跳 ping 定尺**：对路径上每个可 ping 的跳，用 `ping -M do -s` 二分出最大通包尺寸，记录到表格。重点比对隧道入口前后两跳的差值是否等于预期封装开销。
2. **tracepath 观察 PMTU 变化点**：确认 pmtu 下降的位置与第 1 步的定尺结果一致；若 tracepath 显示某跳 pmtu 正常但实际大包不通，说明该设备 ICMP 被过滤或限速，进入第 5 项排查。
3. **tcpdump 验证 MSS 钳制**：在隧道两端同时抓 SYN，确认 MSS 已被钳到 `隧道 MTU - 40`（IPv4 TCP）以下，且两端钳制值一致。只钳一端是常见配置遗漏。
4. **curl --http3 大文件测试**：`curl --http3 -o /dev/null -w '%{size_download} %{time_total}\n' https://target/large.bin`，下载 50MB 以上文件。QUIC 的 PMTUD 行为与 TCP 不同，且对 ICMP 黑洞更敏感（依赖 PTO 探测），这一步能暴露 TCP 测不出来的问题。
5. **nftables 计数器确认 ICMP 未丢**：在隧道网关的 forward/input 链上给 `icmp type destination-unreachable` 和 `icmp type packet-too-big`（IPv6）挂计数器，跑完前四项后读计数。计数为 0 而路径确实有 MTU 下降，说明规则在更前面就把包丢了，或者 conntrack 状态导致回包被 invalid 丢弃。
6. **iperf3 对比吞吐与重传**：`iperf3 -c target -t 60 -P 4`，同时用 `ss -tin` 或 `nstat` 采集 `TcpRetransSegs`。变更前后的吞吐差超过 5%、或重传率从 <0.1% 跳到 >1%，都视为回归失败，必须回滚或继续定位。

### 6.3 基线数据必须落盘

清单跑完不是结束，是把当次结果写进基线库：每跳最大通包尺寸、tracepath 的 pmtu 序列、MSS 钳制值、HTTP/3 下载耗时、ICMP 计数器快照、iperf3 吞吐与重传率。跨境链路会随运营商调度漂移，只有和历史基线对比，才能区分“这次变更引入的问题”和“链路本身在劣化”。建议把上述命令封装成脚本，输出 JSON 存档，变更工单里附上 diff。没有基线的“验证通过”只是一次性快照，下次故障时毫无参照价值。

## 七、跨境机场场景下的 MTU 调优与客户端选型联动

机场线路的封装方式直接决定有效 MTU 的天花板，而这条天花板往往比用户以为的低得多。把《性价比机场怎么选》里的线路成本分析摊开看，结论很直白：IPLC 专线每兆带宽成本是普通 BGP 中转的 5～8 倍，直连线路介于两者之间但受制于国际出口拥塞。低价机场为了把成本压到月付十元级别，几乎必然在传输层做“叠加”——外层 GRE 或 IPsec 隧道套内层代理协议，再跑一层 TLS。每套一层封装就吃掉 20～60 字节头部，1500 的标准以太网 MTU 经过 GRE(24B) + IPsec ESP(50～73B) + 内层代理握手后，落到用户侧的可用 MTU 常常只剩 1280～1360。1280 这个数字不是巧合，它是 IPv6 的最小 MTU 强制值，也是很多隧道实现默认兜底的下限——一旦路径上出现 PMTUD 黑洞，内核回退到的就是这个值。

问题在于，客户端 tun 接口的 MTU 默认值往往还是 1500 或 9000。tun 设备把 1500 字节的包交给代理核心，核心封装后变成 1500+60=1560 字节，超过物理链路 MTU，触发分片或直接丢弃。如果路径中间有防火墙过滤了 ICMP type 3 code 4（Fragmentation Needed），PMTUD 就彻底失效，表现为：小包（ping、DNS）正常，大包（TLS ClientHello、HTTP 响应头）卡死，浏览器转圈直到超时。这就是典型的 PMTUD 黑洞，跨境场景下发生率远高于国内，因为国际段中间设备策略更激进。

**客户端侧的配置建议要按线路类型分档。** 对于 IPLC 专线机场，封装通常只有一层（WireGuard 或轻量 TLS），有效 MTU 能到 1420 左右，tun MTU 设 1420、MSS 钳制到 1380 即可，留 40 字节余量。BGP 中转机场常见双层封装，tun MTU 建议 1360，MSS 钳 1320。而低价叠加型机场（GRE/IPsec 套娃），有效 MTU 实测常在 1280 上下，此时 tun MTU 必须压到 1280，并在客户端主动把 TCP MSS 钳到 1240——1240 = 1280 - 40（IPv4 头 20 + TCP 头 20），这个值能保证 SYN 协商阶段就避开分片，不依赖路径上的 ICMP 反馈。

具体到客户端：

- **Shadowrocket**：tun 模式下在“设置 → 高级 → MTU”直接填 1280，MSS 钳制依赖其内置的 `tcp-mss` 规则，可在配置文件的 `[General]` 段加 `tcp-mss=1240`。注意 Shadowrocket 的 tun 实现走的是 NEPacketTunnelProvider，MTU 改动需重连生效。
- **Clash Meta (mihomo)**：`tun: { mtu: 1280, stack: system }`，MSS 通过 `sniffer` 或全局 `tcp-mss` 字段设置。Meta 内核支持 `tun.mtu` 与 `tun.gso` 联动，开启 GSO 时 MTU 需额外减 12 字节（GSO 头开销），即填 1268。
- **sing-box**：`inbound.tun.mtu = 1280`，MSS 钳制用 `route.rules` 里的 `sniff` + `override` 不方便，推荐在 `outbound` 的 `tcp_fast_open` 旁配 `mss` 字段（1.9+ 版本支持），或直接在 tun 层用 `tun.mtu` 压住，让内核在 SYN-ACK 时按接口 MTU 自动协商。

**QUIC 超时的排查路径要单独拎出来。** ChatGPT/Claude 的 Web 端大量走 HTTP/3（QUIC over UDP 443），QUIC 的分片策略与 TCP 完全不同——它在用户态做包大小探测，默认初始包 1200 字节，但探测上限会尝试冲到路径 MTU。跨境链路上如果 UDP 被 QoS 限速或中间设备对 QUIC 大包做静默丢弃，表现是：TCP 回退正常但延迟高，QUIC 连接反复 handshake 超时，页面加载卡在“正在验证”。排查顺序：先在客户端禁用 QUIC（Chrome `chrome://flags` 关 Experimental QUIC，或 Clash Meta 规则里 `REJECT` udp 443 强制回退 TCP），确认 TCP 路径通；再用 `ping -M do -s 1240` 逐级探测实际可用 MTU；最后对照《AI 工具网络优化》里的链路架构建议——该文指出 AI 工具流量应走低延迟直连或优质中转，避免绕行高丢包节点，QUIC 对丢包极度敏感（一个包丢失即触发拥塞窗口减半），链路 RTT 超过 200ms 或丢包率 >2% 时，QUIC 的收益反而不如 TCP。

实操中还有一个容易忽略的点：tun MTU 改小后，本机到代理核心的本地回环不受影响，但代理核心到远端服务器的外层连接仍需保证不分片。如果机场服务端下发的配置里 `mtu` 字段是 1500，客户端 tun 压到 1280 只解决了“用户侧到核心”这一段，核心到服务端那段仍可能分片。所以完整的钳制链条是：tun MTU 1280 → 核心封装后 ≤ 路径 MTU → 服务端解封装后回程同理。这也是为什么单纯改客户端 tun MTU 有时不生效——得确认机场服务端的入站 MTU 配置是否匹配。选型时优先挑那些在订阅信息里明确标注 MTU 或支持 `mtu` 参数下发的机场，省去一半排障时间。
