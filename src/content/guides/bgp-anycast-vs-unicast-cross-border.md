---
title: "Anycast 还是单播？跨境网络选路中的 BGP 策略与真实延迟博弈"
description: "从 BGP 前缀宣告、AS Path 操纵、Local Preference 与 MED 属性出发，拆解 Anycast 就近接入的收益与路由抖动风险，对比单播专线在延迟稳定性与故障收敛上的优势，给出跨境选路优化、Looking Glass 验证与路由泄露排查的可落地框架。"
pubDate: 2026-12-05
updatedDate: 2026-12-05
category: "进阶指南"
tags: ["BGP Anycast","跨境路由","AS Path 操纵","Local Preference","MED 属性","路由抖动"]
author: "机场手册技术委员会"
pillar: "protocols"
intent: "informational"
difficulty: "advanced"
relatedSlugs: ["beginner-how-to-pick-first-airport","airport-latency-and-speed-guide","monthly-vs-yearly-subscription"]
answer: "Anycast 通过多 POP 宣告同一前缀，让用户按 BGP 最短路径就近接入，跨境场景下可降低 20-60ms 首包延迟，但依赖上游路由策略，易受 AS Path 长度变化、MED 比较与路由抖动影响，导致 5-15% 的会话漂移。单播专线延迟稳定在 ±3ms，故障收敛依赖 BFD 与预置备份，成本高 2-4 倍。工程上建议核心 API 用单播、静态资源用 Anycast，并以 Local Preference 主控出口、MED 辅助入向选路。"
nextStep:
  title: "使用 30 秒智能选型决策器"
  description: "根据你的预算、常用设备与核心需求，快速匹配经过客观核验的服务商"
  link: "/recommend/#selector"
  linkText: "启动智能选型 →"
faq:
  - q: "Anycast 在跨境场景下为什么会出现“就近不近”的现象？"
    a: "BGP 选路基于 AS Path 长度、Local Preference、MED 等属性，而非地理距离。跨境时上游 ISP 可能将流量引导至其国际出口再回传，导致实际路径绕行。例如欧洲用户被宣告至美国 POP，因上游与美西 peer 的 AS Path 更短。需通过 Looking Glass 查看各上游的 best path，并结合 RIPE Atlas 或 mtr 验证真实 RTT，必要时用 AS Path prepend 或 MED 调整入向流量。"
  - q: "Local Preference 和 MED 在跨境多出口选路中如何配合使用？"
    a: "Local Preference 用于控制本 AS 出向流量，值越高越优先，默认 100，建议主出口设 200、备份 150；MED 用于影响相邻 AS 的入向选路，值越低越优先，但仅在相同 AS 间比较。跨境场景下，先通过 Local Preference 锁定出向主链路，再对上游宣告不同 MED 引导回程流量。注意 MED 默认不跨 AS 传递，需确认上游是否启用 deterministic-med 与 always-compare-med。"
  - q: "如何检测和防范 BGP 前缀劫持与路由泄露？"
    a: "部署 RPKI 并启用 ROV（Route Origin Validation），丢弃 invalid 路由；配置前缀过滤与 max-prefix 限制，防止泄露扩散；使用 BGPmon、RIPE RIS 或 Cloudflare Radar 监控异常宣告。跨境链路建议对等体启用 TTL Security 与 MD5 认证。发现劫持后，立即通过上游 noc 提交 withdraw，并在 IRR 中更新 route object，必要时用 more-specific 前缀临时接管流量。"
  - q: "Anycast 路由抖动对 TCP 长连接有什么具体影响？"
    a: "路由抖动会导致同一五元组流量切换到不同 POP，若未启用 Anycast 一致性哈希或会话保持，TCP 连接会因源 IP 变化而重置，表现为 TLS 握手失败或 RST。实测中，AS Path 变化引发的抖动可使 5-15% 的长连接中断。缓解手段包括：在 POP 间启用 GRE 隧道回注、使用 BGP 社区标记并配合上游 no-export、以及将长连接业务迁移至单播专线。"
  - q: "跨境单播专线与 Anycast 的成本模型如何量化对比？"
    a: "单播专线通常按带宽计费，跨境 100Mbps 月费约 3000-8000 美元，另加 BGP 会话与 IP  Transit 费用；Anycast 依托多个 POP 与上游 peer，带宽成本可降至 1/3，但需承担多节点运维与路由策略调优人力。以 1Gbps 峰值、10% 均值流量估算，Anycast 年成本约 2-4 万美元，单播专线约 8-15 万美元。延迟稳定性方面，单播 ±3ms，Anycast 受路由变化影响可达 ±20ms。"
  - q: "没有 Looking Glass 权限时，如何验证跨境 BGP 选路是否合理？"
    a: "可使用公开 Looking Glass（如 bgp.he.net、lg.telia.net）查询目标前缀在各上游的 best path；用 RIPE Atlas 或 Ping.pe 从多地区发起 traceroute 与 mtr，观察 AS Path 与 RTT；结合 Hurricane Electric BGP 工具查看前缀宣告历史。若发现绕行，可通过调整 AS Path prepend 长度或申请上游社区（如 no-export、prepend 3 次）影响选路，并在变更后 24 小时内持续监控。"
---

## BGP 前缀宣告与 AS Path 操纵：跨境流量如何被引导至特定上游

跨境流量的走向，在绝大多数场景下不是由“谁离用户更近”决定的，而是由“谁的 AS Path 更短、谁的 community 更被上游认可”决定的。理解这一点，是理解 Anycast 与单播之争的前提。本章从 eBGP 前缀宣告的实际流程切入，落到 AS Path prepend 与 community 标记的工程用法，最后给出 IRR/RPKI 一致性检查的落地清单。

### 一、eBGP 前缀宣告的真实流程

一条前缀从本地 AS 65001 进入全球路由表，经历的是“本地产生 → 边界导出 → 上游导入 → 上游再导出”的链式过程。以本地同时接入 AS 174（Cogent）与 AS 6939（Hurricane Electric）为例，边界路由器上的宣告逻辑大致如下：

```mermaid
graph TD
    A[本地前缀 203.0.113.0/24] --> B[本地路由表 静态或IGP注入]
    B --> C[边界路由器 export policy]
    C --> D[对 AS174 的 export 策略]
    C --> E[对 AS6939 的 export 策略]
    D --> F[设置 community 174:21000]
    D --> G[AS Path prepend 决策]
    E --> H[设置 community 6939:2000]
    E --> I[AS Path prepend 决策]
    F --> J[AS174 入站策略 按 community 选路]
    G --> J
    H --> K[AS6939 入站策略 按 community 选路]
    I --> K
    J --> L[全球路由表]
    K --> L
```

关键点在于：**你导出的属性只是“建议”，最终选路权在上游的入站策略手里**。AS Path 长度是 BGP 选路中权重极高的属性（在 Local Preference、AS Path 长度、Origin、MED 的经典顺序中，AS Path 长度通常排在 MED 之前），因此 prepend 是最直接、最不依赖上游配合的手段；而 community 则是“请求上游按其策略调整”的软手段，效果取决于上游是否真的为这个 community 配置了动作。

### 二、AS Path prepend 的工程用法

生产环境里最常见的诉求是：主链路（AS 174）正常承载，备份链路（AS 6939）只在主链路故障时接管。做法是对备份链路 prepend 3–5 次，主链路 prepend 0 次。3 次是常见下限（足以让对端在多数路径比较中劣于主链路），5 次用于对端本身路径较长、需要更强压制的情形。prepend 过多（如 10 次以上）会触发部分上游的 max-as-path 限制或被视为异常路由，反而有害。

Cisco IOS-XR 风格配置片段（对 AS 6939 的 export 策略）：

```
route-policy EXPORT-TO-6939
  if destination in PREFIX-LIST-LOCAL then
    set community (6939:2000) additive
    prepend as-path 65001 65001 65001 65001
    pass
  else
    drop
  endif
end-policy
```

对 AS 174 的 export 策略则 prepend 0 次，仅打 community：

```
route-policy EXPORT-TO-174
  if destination in PREFIX-LIST-LOCAL then
    set community (174:21000) additive
    pass
  else
    drop
  endif
end-policy
```

注意 `additive` 关键字：不带它会把上游要求的其他 community 一并覆盖，导致上游策略失配。这是现场最常见的低级错误之一。

### 三、community 标记如何影响上游选路

AS 174 的 `174:21000` 属于其客户路由标记类 community，语义是“宣告此路由的客户，请按客户路由优先级处理”，实际效果是让 AS 174 在其入站策略中把该前缀视为直连客户路由，从而在与其他 peer 路由比较时获得更高 Local Preference。AS 6939 的 `6939:2000` 则常用于标记 customer route，配合其入站策略影响对等体选择。

需要清醒认识的是：community 是“协商性”的。上游是否支持、支持哪些值、是否在你的前缀上生效，必须以对方 NOC 文档或工单确认为准。把 community 当作 prepend 的替代品而不做验证，是跨境选路翻车的典型来源。实践中推荐“community + prepend 双保险”：community 争取上游策略倾斜，prepend 保证在 community 未生效时仍有确定性行为。

### 四、IRR route object 与 RPKI ROA 的一致性检查

前缀宣告的可信度直接决定它能否被上游接受。两套机制必须同时维护：

- **IRR route object**：在 RIPE/ARIN 等 IRR 中注册 `route: 203.0.113.0/24, origin: AS65001`，供上游做 prefix filter 生成。缺失或 origin 不匹配会导致前缀被过滤。
- **RPKI ROA**：签发 `203.0.113.0/24 → AS65001, maxLength 24`。ROA 的 origin 必须与 route object 的 origin 完全一致，maxLength 必须覆盖你实际宣告的所有更具体前缀。

一致性检查应纳入变更流程：每次新增或调整前缀宣告前，用 `whois -h whois.radb.net` 核对 route object，用 `rpki-client` 或上游提供的 RPKI 校验接口核对 ROA 状态，确认 `Valid` 而非 `NotFound` 或 `Invalid`。三者（实际宣告、IRR、ROA）不一致时，优先修复 ROA，再修 IRR，最后才动 BGP 配置——顺序反了，故障窗口会被放大。

AS Path 与 community 决定了流量“被引导到哪”，IRR/RPKI 决定了这条引导“是否被信任”。前者是策略，后者是准入，两者缺一不可。

## Anycast 就近接入原理与跨境路由抖动：收益、风险与探测手段

Anycast 的工程本质是把同一个 `/24`（或 IPv6 的 `/48`）前缀从多个 POP 同时向全球 BGP 宣告，让互联网的分布式选路算法替你做“就近接入”。控制面看，各上游 AS 收到的是同一前缀的多条路径，BGP 依 `LOCAL_PREF`、`AS_PATH` 长度、`MED`、`ORIGIN` 等属性择优；数据面看，不同地区的递归解析器或终端最终落到各自“最优”的那个 POP。这里没有魔法：**“就近”是 BGP 视角的近，不是地理或时延的近**。一个欧洲用户被送到法兰克福还是弗吉尼亚，取决于其上游与各 POP 上游之间的 AS 路径博弈，而不是直线距离。

```mermaid
graph TD
    U1[用户 东南亚] --> ISP1[本地 ISP AS]
    U2[用户 欧洲] --> ISP2[欧洲 Tier1 AS]
    ISP1 --> P1[POP 新加坡 宣告 203.0.113.0/24]
    ISP2 --> P2[POP 法兰克福 宣告 203.0.113.0/24]
    ISP1 -. 备路径 .-> P2
    ISP2 -. 备路径 .-> P1
    P1 --> SVC[同一业务集群 状态需同步]
    P2 --> SVC
```

**收益要量化，别只讲概念。** 单播场景下，东南亚用户访问部署在弗吉尼亚的单一入口，跨境 RTT 常在 180–230ms；Anycast 把入口下沉到新加坡后，首包 RTT 通常压到 30–70ms，**净降幅 20–60ms 是常见区间**，TLS 握手与首字节时间（TTFB）随之受益。第二个收益是 DDoS 分散：攻击流量按 BGP 拓扑被切分到多个 POP，清洗容量从单点扩展到全网，且攻击者难以用单一流量源打满全部入口。但注意，Anycast 只分散“入口”，不自动分散“状态”。

**风险才是生产事故的来源。** 第一，**BGP 路由抖动导致会话漂移**：上游链路 flap、`AS_PATH` 变化、或某 POP 前缀被 withdraw 后重新宣告，会让一部分用户的后续报文落到另一个 POP。对无状态服务无感，对长连接就是灾难。第二，**POP 间状态不同步**：TCP 连接的四元组在 POP A 建立，漂移到 POP B 后，B 上没有该连接的 socket 与序列号状态，内核直接回 RST，表现为“连接莫名重置”。第三，**TCP 重置放大**：跨境链路本身有丢包与乱序，叠加漂移后的 RST，客户端重试又可能落到第三个 POP，形成抖动—重试—再抖动的恶性循环。真实环境里，这类问题往往只在特定运营商、特定时段复现，监控若只看单点可用性根本发现不了。

**探测手段必须多维度交叉验证。** 用 RIPE Atlas 在多地区发起 ping 与 traceroute，观察同一前缀在不同 probe 上的落地 POP 与 RTT 分布，识别“本该就近却绕远”的异常区域；用 `mtr` 对目标持续采样，重点看 `AS_PATH` 是否在会话期间发生变化，以及丢包是否集中在跨境段；控制面用 `bgpdump` 解析 MRT 更新日志，统计前缀的 announce/withdraw 频率与路径切换次数，定位抖动源头。三者结合，才能把“用户说卡”翻译成“某 AS 的路径在 14:00–14:20 间切换了 7 次”。

**POP 级调度靠 BGP 社区标记落地。** 典型做法是给每个 POP 分配社区值（如 `65000:100` 代表新加坡、`65000:200` 代表法兰克福），上游或路由反射器按社区执行 `LOCAL_PREF` 调整、`AS_PATH` prepend 或直接过滤。需要把某区域流量引导到指定 POP 时，对该 POP 的宣告加 prepend 或降 `LOCAL_PREF`，让 BGP 决策朝期望方向收敛；需要摘除故障 POP 时，直接 withdraw 其社区标记对应的宣告。这套机制的关键是**社区语义要在全网统一并写入变更流程**，否则一次手工 prepend 就可能把整个大洲的流量推到单点。

| 方案/参数 | 触发方式 | 对首包 RTT 影响 | 对长连接影响 | 运维复杂度 | 适用场景 |
|---|---|---|---|---|---|
| 纯 Anycast 多 POP 宣告 | BGP 自然选路 | 降低 20–60ms | 漂移即 RST 风险高 | 低 | 无状态 DNS、短连接 API |
| Anycast + 社区 prepend 调度 | 人工/自动化改社区 | 可定向优化 10–40ms | 可控但需灰度 | 中 | 区域流量引导、故障摘除 |
| Anycast + POP 间状态同步 | 会话复制/共享存储 | 不变 | 显著降低 RST | 高 | 长连接网关、游戏接入 |
| 单播 + GSLB/DNS 调度 | DNS 解析就近 | 降低 10–30ms | 切换依赖 TTL | 中 | 需精确控制落点的业务 |
| 单播 + 专线回源 | 固定路径 | 跨境段稳定 | 无漂移 | 高（成本） | 强合规、强 SLA 场景 |

选型上没有银弹：短连接与抗 D 场景优先 Anycast，长连接业务要么做状态同步，要么在边缘用单播 + 智能 DNS 兜底。真正决定成败的不是宣告了几个 POP，而是**你是否能持续观测 BGP 路径变化，并把社区标记纳入自动化变更**。

## 单播专线 vs Anycast：延迟稳定性、故障收敛与成本对比模型

把 Anycast 和单播专线的争论简化成“谁快”，基本等于没讨论。生产环境里真正决定选型的是三个可量化维度：延迟的**方差**、故障时的**收敛时间**、以及单位有效带宽的**综合成本**。三者互相拉扯，任何单点最优都会在另外两项上付出代价。

### 延迟稳定性：均值骗人，方差才是体验

单播专线的路径是确定的：从入口 POP 经固定跨境链路（如 CN2 GIA、IEPL）直达源站，物理跳数固定，排队主要发生在两端接入设备。实测同城到跨境源站的 RTT 抖动通常在 **±3ms** 以内，P99 与 P50 的差值往往不超过 10ms。

Anycast 的问题不在“平均延迟”，而在**路由的不确定性**。同一个 IP 在不同运营商、不同时段可能被 BGP 宣告到不同 POP，而 BGP 选路依据的是 AS Path 长度、Local Preference 等策略属性，**不是实时延迟**。结果是：用户上午连到香港 POP，下午骨干拥塞后流量被重收敛到新加坡，RTT 从 40ms 跳到 180ms。跨洲际的 Anycast 部署，P99 抖动做到 **±20ms** 已属优秀，遇到 BGP 抖动或 POP 故障切换时出现 100ms 以上的阶跃并不罕见。这也是为什么在评估代理线路时，光看标称延迟毫无意义，必须结合[机场延迟多少算正常？为什么低延迟不等于速度快与各地区正常延迟基准全景图](/guides/airport-latency-and-speed-guide/)里的方差视角一起看。

### 故障收敛：BFD 50ms vs BGP 180s 的量级差

这是最容易被忽视、却最致命的一项。BGP 默认 Keepalive 60s、Hold Time 180s，意味着对端静默失效后，路由器要等 **180 秒**才判定邻居 down 并切换。即便调优到 Hold Time 9s，也仍是秒级。

单播专线侧可以启用 **BFD**（Bidirectional Forwarding Detection），把检测间隔压到 50ms×3，链路故障在 **150ms 内**触发切换，配合预配置的备份隧道可实现近乎无损倒换。Anycast 依赖的是 BGP 层面的收敛，除非在 POP 内部署 BFD + 快速重路由，否则一次 POP 失联对终端用户就是分钟级的黑洞。

诊断上，先用 `mtr` 看路径是否稳定，再用 `curl` 抓时序：

```bash
# 观察 30 个包内每一跳的抖动与丢包
mtr -rwzbc 30 api.example.com

# 分离 DNS、TCP 握手、TLS、首字节各阶段耗时
curl -o /dev/null -s -w \
  "dns:%{time_namelookup} tcp:%{time_connect} tls:%{time_appconnect} ttfb:%{time_starttransfer} total:%{time_total}\n" \
  https://api.example.com/health
```

如果 `mtr` 显示某一跳 RTT 方差超过 30ms，或 `curl` 的 `ttfb` 多次采样标准差过大，基本可以判定当前 Anycast 落点不稳定，需要从策略层干预。

### 成本对比矩阵

| 维度 | 单播跨境专线 | Anycast 多 POP | 混合架构 |
|---|---|---|---|
| 延迟均值 | 低且可预期 | 视落点，可能更低 | 静态资源低，API 可预期 |
| 延迟抖动(P99-P50) | ±3ms | ±20ms 起，跨洲更差 | 分流量类型控制 |
| 故障检测 | BFD 50ms×3 | BGP Hold 180s（可调至秒级） | BFD + 健康检查 |
| 收敛时间 | <200ms | 数十秒至分钟级 | 静态容忍，API 快速切换 |
| 100Mbps 月成本 | 3000–8000 USD | 约为专线 1/3 | 介于两者之间 |
| 运维复杂度 | 低，链路单一 | 高，多 POP 一致性 | 高，需分流策略 |
| 适用负载 | 动态 API、事务型 | 静态资源、CDN 边缘 | 全场景 |

成本一项要算清楚：Anycast 多 POP 的带宽单价便宜，是因为它买的是**共享的、尽力而为的**骨干出口，且多 POP 分摊了峰值；专线贵在**独占 SLA 与固定路径**。100Mbps 专线月费 3000–8000 美元，本质是为确定性付费。至于便宜与高端线路的成本结构差异，可参考[性价比机场怎么选？便宜机场和高端机场区别深度拆解：线路、成本、超售比与避坑指南](/guides/cheap-vs-premium-airport/)。

### 真实案例：迁移后的数字

某跨境 API 服务原用 Anycast 覆盖亚太，监控显示 P99 长期在 **180ms** 徘徊，且每日有 2–3 次因 POP 重收敛导致的 300ms+ 尖峰。迁移至单播专线（香港入口 + IEPL 回源）后，P99 降至 **95ms**，抖动收敛到 ±5ms 内，但月成本从约 2000 美元升至 5000 美元，**上涨 2.5 倍**。这笔账划不划算，取决于 API 的调用频次与超时重试成本——对高频事务型接口，2.5 倍成本换来的稳定性通常回本很快。

### 混合架构：按流量性质分流

结论不是二选一，而是**按资源属性分流**：

- **静态资源**（图片、JS、字体、视频分片）：走 Anycast，就近命中，抖动对缓存命中率影响有限。
- **动态 API**（登录、支付、实时查询）：走单播专线，锁定路径与低抖动。

落地时在边缘做分流，Clash 侧可用规则把动态域名钉到专线出口：

```yaml
rules:
  - DOMAIN-SUFFIX,static.example.com,Anycast-Edge
  - DOMAIN-SUFFIX,api.example.com,Dedicated-Line
  - DOMAIN-KEYWORD,cdn,Anycast-Edge
  - GEOIP,CN,DIRECT
  - MATCH,Dedicated-Line
```

Sing-box 侧同理，用 `route.rules` 按域名集合分流到不同 `outbound`。分流策略一旦上线，务必用上面的 `curl` 时序脚本对两类出口分别做基线采样，确认动态流量确实落在专线、静态流量确实就近命中，否则混合架构只是把两套系统的缺点叠加在一起。

## Local Preference 与 MED 属性调优：多出口跨境选路的工程实践

跨境双出口场景里，最常被问的一句话是：“为什么流量全跑到 A 运营商去了？”答案通常藏在两个属性里：**Local Preference 管出向，MED 管入向**。这两者一个只在本 AS 内传播，一个跨 AS 传递但只在相邻 AS 之间比较，理解错任何一个，策略都会失效。

### 出向流量：Local Preference 做主备

Local Preference（下称 LP）是 IBGP 全 AS 传播的属性，值越大越优先，默认 100。跨境双出口的经典做法是主出口 200、备份 150，让所有出向流量走主链路，主链路故障时自动切备份。

Cisco 侧用 route-map 在入方向对邻居打标：

```
route-map FROM-ISP-A permit 10
 set local-preference 200
route-map FROM-ISP-B permit 10
 set local-preference 150

router bgp 65001
 neighbor 203.0.113.1 route-map FROM-ISP-A in
 neighbor 198.51.100.1 route-map FROM-ISP-B in
```

Juniper 侧等价写法：

```
policy-options {
    policy-statement FROM-ISP-A {
        term 10 { then { local-preference 200; accept; } }
    }
    policy-statement FROM-ISP-B {
        term 10 { then { local-preference 150; accept; } }
    }
}
protocols bgp group EBGP-UPSTREAM {
    neighbor 203.0.113.1 { import FROM-ISP-A; }
    neighbor 198.51.100.1 { import FROM-ISP-B; }
}
```

注意 LP 只在 IBGP 内有效，对 EBGP 邻居直接 set 会被丢弃（部分厂商会告警）。所以策略必须落在**接收方向**，由边界路由器打标后通过 IBGP 传给全 AS。

### 入向流量：MED 的坑远多于 LP

MED（Multi-Exit Discriminator）值越小越优先，但它有两个致命限制：**只在同一对 AS 之间比较**，且**默认只在来自同一邻居 AS 的多条路径间比较**。跨境场景里，上游 A 和上游 B 往往是不同 AS，MED 默认根本不生效。

工程上的折中做法是：对上游 A 宣告 MED 50、上游 B 宣告 MED 100，希望对方优选 A。但前提是这两条路径来自同一上游 AS，或者对方开启了 `always-compare-med`。多数 Tier-1 运营商并不会为你开这个开关，所以 MED 只能算“尽力而为”。

Cisco 宣告侧配置：

```
route-map TO-ISP-A permit 10
 set metric 50
route-map TO-ISP-B permit 10
 set metric 100

router bgp 65001
 neighbor 203.0.113.1 route-map TO-ISP-A out
 neighbor 198.51.100.1 route-map TO-ISP-B out
```

Juniper 侧：

```
policy-options {
    policy-statement TO-ISP-A {
        term 10 { then { metric 50; accept; } }
    }
    policy-statement TO-ISP-B {
        term 10 { then { metric 100; accept; } }
    }
}
```

### deterministic-med 与 always-compare-med

这两个开关经常被混用，实际差异很大：

- **deterministic-med**：Cisco 默认关闭。开启后，来自同一 AS 的多条路径按固定顺序比较 MED，避免路由抖动导致选路反复。它只影响**同 AS 内部**的比较顺序，不改变“跨 AS 不比 MED”的规则。
- **always-compare-med**：强制在所有路径间比较 MED，无视来源 AS。开启后 MED 才真正跨上游生效，但风险是：如果某个上游宣告了极低 MED（比如 0），可能把你所有流量吸过去，而它的实际链路质量未必好。

生产建议：**默认不开 always-compare-med**，因为你对上游的 MED 策略没有控制权。仅在确认所有上游都配合、且做过流量验证后再开。deterministic-med 可以常开，代价很小。

### MED 不生效时的兜底：AS Path prepend

这是跨境选路最容易被忽略的一环。当上游不比较 MED 时，唯一可靠的入向控制手段是 **AS Path prepend**——在备份路径上重复自己的 AS 号，让对端看到更长的 AS Path 而优选主路径。

```
route-map TO-ISP-B permit 10
 set metric 100
 set as-path prepend 65001 65001 65001
```

Juniper：

```
policy-statement TO-ISP-B {
    term 10 {
        then { metric 100; as-path-prepend "65001 65001 65001"; accept; }
    }
}
```

prepend 三次是常见折中：太少可能被对端的其他策略抵消，太多会影响故障切换速度。建议主备切换演练时用 `mtr` 验证：

```
mtr -rwzbc 100 198.51.100.10
```

观察回程路径是否真的走了预期上游。如果发现流量仍回切到备份，说明对端在做 best-path 时 MED 被忽略、prepend 也不够长，此时要么加长 prepend，要么直接和上游 NOC 沟通确认其选路策略。

### 落地检查清单

1. LP 策略落在 EBGP 接收方向，确认 IBGP 全 AS 生效（`show ip bgp 0.0.0.0` 看 LocPrf 列）。
2. MED 宣告前先确认上游是否 `always-compare-med`，不确定就默认它不生效。
3. 备份路径永远配 prepend，不要只依赖 MED。
4. 每次变更后用 `traceroute` 双向验证，出向看 LP、入向看 MED/prepend，两者分开排查。

跨境选路没有银弹，LP 和 MED 各管一半，prepend 是最后的保险。把这三层叠好，比追求单一属性的“完美配置”靠谱得多。

## 跨境 BGP 故障排查：路由泄露、前缀劫持与 Looking Glass 验证方法

跨境链路"突然变慢"或"绕地球一圈"，八成不是你的代理软件出了问题，而是 BGP 层面发生了路径变化。生产环境里排查这类问题，必须有一套固定的三步框架，否则很容易被表象带偏。

### 第一步：Looking Glass 锁定 best path

拿到用户反馈的目标前缀（比如某个 Anycast 节点或落地 IP 段），先别急着 traceroute。打开 [bgp.he.net](https://bgp.he.net) 输入前缀，看全球各 AS 宣告的 origin AS 是否一致；再上 [lg.telia.net](https://lg.telia.net) 或 NTT、Cogent 的 LG，选择具体上游路由器发起 `show ip bgp <prefix>`。重点看两件事：**AS Path 长度与首跳 AS 是否符合预期**，以及**同一前缀在不同上游的 best path 是否分裂**。如果 Telia 视角下路径是 `3356 → 4837 → 目标`，而 Cogent 视角下多出一段陌生的 Tier-3 AS，基本可以判定路径被污染或泄露。

### 第二步：多地区 traceroute 比对 AS Path 与 RTT

LG 只能看到控制面，数据面要靠主动探测。用 RIPE Atlas 发起多地区 `traceroute`，或直接在 Ping.pe 上对目标 IP 做全球节点测试。关键动作是把 traceroute 每一跳反查 ASN，与第一步拿到的 AS Path 逐段对齐。真实延迟博弈的破绽往往在这里暴露：控制面显示走的是直连海缆，数据面 RTT 却从 40ms 跳到 280ms，说明中间存在**非对称路由或隐藏的转发环路**。命令行侧建议用 mtr 持续采样：

```bash
mtr -rwzbc 100 --aslookup 203.0.113.10
# -z 显示 ASN，-b 同时显示 IP 与域名，-c 100 采样 100 次
```

`--aslookup` 会把每一跳映射到 AS 号，肉眼即可判断是否出现"本该直达却绕经第三国"的异常跳。若某跳 RTT 突增且 ASN 与预期上游不符，问题定位到该 AS 的入向策略。

### 第三步：RPKI ROV 与 IRR 校验

控制面与数据面都异常时，回到源头验证合法性。查 RPKI：`whois -h whois.rpki.net <prefix>` 或直接在 [rpki-monitor.antd.nist.gov](https://rpki-monitor.antd.nist.gov) 看该前缀的 ROA 状态。若显示 `NotFound` 或 `Invalid`，说明 origin AS 与 ROA 不匹配——这既是劫持的典型特征，也可能是你自己漏配 ROA 导致被上游 ROV 丢弃。再查 IRR：`whois -h whois.radb.net <prefix>`，确认 route object 的 origin 与 mnt-by 正确。**RPKI 管的是"这个 AS 有没有资格宣告这个前缀"，IRR 管的是"这条 route 有没有登记在案"**，两者缺一不可。

### 路由泄露：max-prefix 与前缀过滤

路由泄露的根因通常是某台边界路由器把从上游学到的全表又宣告给了另一个上游，造成流量黑洞或次优路径。防御手段在配置层：

```yaml
# 以 BIRD 风格伪代码示意 max-prefix 与前缀过滤策略
protocol bgp upstream_a {
  ipv4 {
    import filter {
      if (net ~ [ 0.0.0.0/0 ]) then reject;   # 拒绝默认路由
      if (net.len > 24) then reject;           # 拒绝过细前缀
      accept;
    };
    export filter {
      if (net ~ [ 198.51.100.0/24 ]) then accept;  # 只宣告自有前缀
      reject;
    };
  };
  # max-prefix 限制：超过阈值自动 shutdown 会话
  max_prefix: 900000;
}
```

`max_prefix` 是最后一道保险：当对端突然向你灌入超过阈值的路由（典型泄露特征），会话自动断开，避免污染扩散。前缀过滤则从 export 侧掐死"我不该宣告的东西"。

### 前缀劫持：NOC 提权与 more-specific 接管

确认劫持后，动作要快且有序。第一步，向**劫持源的上游 NOC** 提交 abuse 工单，附上 RPKI 状态截图、LG 的 `show ip bgp` 输出、以及 traceroute 证据，要求对方 withdraw 非法宣告。第二步，在等待对方处理期间，向**你自己的上游**申请临时宣告一个 **more-specific 前缀**（比如原 /24 被劫持，就宣告 /25 或 /24 的子段）。BGP 选路中 more-specific 永远优先于 less-specific，这是业界公认的应急接管手段。操作时务必同步更新 ROA，否则 more-specific 会被 ROV 判为 Invalid 而丢弃。整个流程的时效性直接决定业务损失，建议提前在 runbook 里固化 NOC 联系人与工单模板。

补充一点：排查时若发现延迟异常集中在特定地区，可对照[机场延迟多少算正常？为什么低延迟不等于速度快与各地区正常延迟基准全景图](/guides/airport-latency-and-speed-guide/)里的基准数据，快速区分"BGP 绕路"与"本地接入问题"，避免把运营商侧故障误判为跨境选路故障。

## 可落地的选路优化框架：从策略设计到持续监控

前面几节把 Anycast 与单播在跨境场景下的延迟博弈拆得比较细了，但工程上真正难的不是理解原理，而是把原理固化成一套可执行、可审计、可回滚的流程。下面这套五步框架在我们几个跨境业务里跑过两年多，踩过的坑都揉进去了，直接照着改就能用。

### 第一步：业务分级，先定“谁走 Anycast”

不要一上来就配 BGP，先拿业务清单做分级。判据只有两条：**是否容忍连接重建**、**是否对 RTT 抖动敏感**。

- **实时 API / 长连接 / 交易类**：走单播。TCP 长连接在 Anycast 下遇到路由收敛会直接断，跨境链路上一次 BGP 抖动就是一批客户端重连风暴，重连时的 TLS 握手又把延迟放大 2~3 个 RTT，得不偿失。
- **静态内容 / 图片 / 软件分发 / DNS 递归**：走 Anycast。无状态、可重试，就近接入的收益远大于偶发切换成本。
- **混合型**：入口用 Anycast 做 DDoS 吸收和就近接入，回源用单播 + 专线，靠 SNI 或 Host 分流。

分级结果要落成一张表，写清楚每个 prefix 归属哪类、由哪个 AS 宣告、切换预案是什么。这张表是后面所有策略的输入，别省。

### 第二步：BGP 策略模板，三层控制

跨境选路的核心矛盾是“出口可控、入向不可控”。策略模板按三层设计：

**Local Preference 做主备**。同一 POP 内多上游时，用 LP 明确主备，主链路 LP=200、备链路 LP=100，避免等价多路径把流量随机撒到高延迟链路上。注意 LP 只在本地 AS 内有效，跨 AS 不传递，所以它管的是“我往哪出”，不是“别人往哪进”。

**MED 做入向引导**。对直连的对端 AS，用 MED 告诉对方“优先从这条链路回我”。MED 默认不跨 AS 传递，且对端是否尊重完全看对方策略，所以只对强关系对端（IX 对等、专线对端）用，公网对等别指望。MED 值建议留出梯度（如 50/100/150），方便后续微调。

**AS Path prepend 兜底**。当 MED 不被尊重、或需要影响多跳以外的选路时，用 prepend 拉长次优路径。经验值：prepend 2~3 次足够，超过 5 次容易触发对端的路径过滤或触发 max-as-limit。prepend 要配合监控，因为它对收敛时间有副作用——路径变长后 BGP 决策变化更频繁。

模板落地时用 route-map 固化，禁止手敲。每个 route-map 命名带业务标识和版本号，比如 `RM-API-PRIMARY-v3`，方便审计时对账。

### 第三步：监控部署，四个硬指标

监控不是“有就行”，要能回答“现在选路对不对、变了没有、变了多久”。最小集：

- **BGP session uptime**：任何 session 掉线超过 60 秒触发 P1。跨境链路 flap 是常态，但持续 flap（5 分钟内 3 次以上）要单独告警，这通常意味着物理层或对端策略问题。
- **prefix count**：按 peer 维度监控宣告/接收的 prefix 数量，突增突降 10% 以上告警。prefix 泄漏和 hijack 的第一信号往往就是数量异常。
- **AS Path 变化频率**：对关键 prefix 记录 AS Path 的变更次数，每小时超过阈值（比如 20 次）说明路径不稳定，要查是本地策略抖动还是上游收敛。
- **P99 RTT**：按 POP × 目标区域采集，P99 比均值更能反映真实用户体验。基线按周建立，偏离基线 30% 告警。

丢包率告警阈值定在 **1%**——跨境链路上 1% 丢包已经能让 TCP 吞吐掉一半，这个阈值是踩出来的，不是拍的。

### 第四步：变更流程，24 小时观察期

BGP 策略变更最怕“改完看着没事就收工”。强制流程：变更前导出当前 RIB 快照，变更后进入 **24 小时观察期**，期间盯上面四个指标 + 业务侧错误率。观察期内不允许叠加第二次变更，避免问题归因不清。观察期结束做一次 RIB diff，确认实际生效的路径符合预期——很多时候策略写了但被更具体的 route-map 覆盖，diff 是唯一能发现的手段。

### 第五步：季度审计，IRR/RPKI 一致性

每季度做一次路由资产审计：IRR 里的 route object / aut-num object 是否与实际宣告一致，RPKI ROA 的 maxLength 是否覆盖实际宣告的更长掩码。不一致的 prefix 在部分上游会被直接丢弃（RPKI invalid），这种问题平时不暴露，一旦上游收紧策略就是全量不可达。审计结果出报告，不一致项限期整改，整改前在宣告侧加监控。

这套框架的价值不在于每一步多新，而在于把“选路”从个人经验变成了可交接的流程。跨境网络没有银弹，只有把不确定性管住。

## 真实延迟博弈：从 BGP 属性到终端体验的量化分析

BGP 属性调优的最终裁判不是 `show ip bgp` 的输出，而是终端用户手里的 P99 延迟。很多团队在实验环境里把 AS Path 和 MED 调得“看起来很美”，上线后用户投诉依旧，原因往往是没有把控制平面属性和数据平面真实分布对应起来。这一节给出可落地的量化方法，并说明 Anycast 与单播在晚高峰的真实差距。

### 一跳 8-15ms：AS Path 的物理代价

跨境链路中，AS Path 每增加一跳，平均带来 8-15ms 的 RTT 增量。这个数字不是拍脑袋：一条典型的中美跨境路径，从国内出口到美西落地约 150-180ms，中间每经过一个 Tier-1 或 IXP 中转 AS，就多一次跨运营商互联的排队与传播延迟。8-15ms 的区间下限对应同城/同区域互联（如 HKIX 内交换），上限对应跨洋或拥塞互联点。

实操中要警惕两类“隐形跳数”：一是 AS Path 被 prepend 填充后，虽然选路被引导，但若填充方向错误，回程仍走原路径，形成非对称；二是 AS Set 聚合隐藏了实际经过的 AS 数量，`bgp show` 看到的跳数少于物理跳数。量化时应以 `mtr` 的逐跳 RTT 为准，而非仅看 AS Path 长度。

### MED 配置不当：30-50ms 的回程绕行

MED 只影响同一 AS 内的入口选择，且默认不跨 AS 传递。生产环境最常见的坑是：出方向用 local-preference 精心引导，回程 MED 未对齐，导致去程走优质专线、回程绕行拥塞的公共互联。这种非对称在跨境场景下可造成 30-50ms 的额外 RTT——去程 160ms、回程 200ms 以上，用户侧体感是“时快时慢”。

排查方法：在两端分别 `traceroute` 对比去回路径，确认回程是否经过预期上游。若回程绕行，需与对端 AS 协商 MED 或在己方入口用 `bgp bestpath` 策略修正。注意 MED 比较仅在来自同一邻居 AS 的多条路径间生效，跨 AS 的 MED 比较需要 `bgp always-compare-med`，但开启前务必确认全网策略一致，否则会引入新的震荡。

### 量化方法：24 小时 RTT 分布与 P50/P95/P99

单次 ping 的均值毫无意义。正确做法是用 `mtr --report --report-cycles 100` 对目标持续采集，脚本化每 5 分钟一轮、连续 24 小时，落库后计算分位数。参考站内《机场延迟多少算正常》的基准：跨境节点 P50 在 150-180ms 属正常，P95 超过 220ms 即需关注，P99 突破 280ms 说明存在周期性拥塞或路由抖动。

关键看 P95 与 P99 的差值：若 P50 稳定但 P99 飙升，通常是晚高峰互联拥塞或 BGP 收敛事件；若 P50 本身就漂移，则是选路不稳定。把 RTT 分布与 BGP 日志（`bgp updates` 时间戳）对齐，能直接定位某次路由变更对应的延迟劣化。

### 晚高峰丢包率：Anycast 1-3% vs 单播 0.1-0.5%

20:00-23:00 是跨境链路压力最大的窗口。Anycast 在此期间的丢包率普遍落在 1-3%，原因是同一 IP 前缀被多地宣告后，用户可能被 BGP 就近吸引到并非最优的 PoP，且 Anycast 节点间的流量调度依赖 DNS 与路由收敛，晚高峰互联拥塞时缺乏精细的路径控制手段。单播专线在该窗口可维持 0.1-0.5% 的丢包率，代价是带宽成本与单点风险。

这个差距对业务的影响是分层的：实时音视频、金融交易对 1% 以上的丢包极其敏感，Anycast 的抖动不可接受；而静态内容分发、非实时 API 对 1-3% 丢包有足够容忍度，Anycast 的就近接入收益更大。

### 选型决策树

- **延迟敏感型**（实时交互、交易、游戏）：优先单播专线，配合多线 BGP 与 explicit 回程策略，把 P99 压在 250ms 以内。
- **成本敏感型**（内容分发、非实时服务）：Anycast 为主，叠加 BFD 实现毫秒级故障收敛（BFD 可将 BGP 收敛从秒级压到 50ms 内），用多 PoP 冗余对冲单点风险。
- **混合型**：核心交易走单播，边缘静态资源走 Anycast，通过 DNS 按业务类型分流，避免“一刀切”选型。

无论哪种选型，决策依据都应是 24 小时 P95/P99 分布与晚高峰丢包率的实测数据，而非实验室里的 BGP 属性对比。
