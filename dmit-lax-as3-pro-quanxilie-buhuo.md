# DMIT LAX AS3 全系列补货：Pro、Eyeball、Tier 1 洛杉矶 VPS 怎么选

DMIT 洛杉矶 LAX.AS3 系列这次补货范围比较完整，Premium Network、Eyeball Network、Tier 1 Network 三条线都能看到新库存。AS3 平台搭载 AMD EPYC 7003 Series 处理器，定价低于 AN5、AN4 新平台，适合想要 DMIT 洛杉矶节点、又没必要追高价硬件的用户。

选这批机器先分清三条网络的定位：Pro 主打中国大陆晚高峰访问质量；Eyeball 走折中路线，给中国方向做合理努力路由并放大流量配额；Tier 1 不含中国优化，面向国际互联、亚美、美国本土和大流量场景。此外，DMIT 每台机器每月可免费更换一次 IP，对看重 IP 状态、流媒体测试或防风控误伤的用户很实用。

[DMIT 官方入口](https://www.dmit.io/aff.php?aff=11524)

## 三条网络先看清楚

Premium Network（LAX.AS3.Pro）官方描述为 Tier 1 + Premium Transit，包含 DMIT backbone 和 China Telecom CN2 GIA。预算够且国内访问质量排第一，直接看 Pro。

Eyeball Network（LAX.AS3.EB）官方描述为 Tier 1 + Reasonable Effort For China Routing via CMIN2 or similar Chinese ISPs。它不承诺 Pro 那套 CN2 GIA 规格，但比纯国际线更照顾中国方向回程，适合既要更大高速流量、又不想放弃国内直连可用性的场景。

Tier 1 Network（LAX.AS3.T1）官方说明写明 Optimize Internet Routing, Latency for Asia-America, Intra-America, w/o China Optimization。这条线不做中国方向优化，重心放在亚美互联、美国本土和宽松流量上；传输额度按出入双向取高值统计，高速额度用完后仍带低速不计量部分。

## LAX.AS3.Pro 套餐

| 套餐 | CPU | 内存 | 硬盘 | 高速流量 / 端口 | 低速不限量 | 价格 |
| --- | --- | --- | --- | --- | --- | --- |
| LAX.AS3.Pro.TINY | 1 vCore | 2GB | 20GB SSD | 1000GB / 1Gbps | 4Mbps 不计量 | 10.90 USD/月 |
| LAX.AS3.Pro.Pocket | 2 vCore | 2GB | 40GB SSD | 1500GB / 4Gbps | 4Mbps 不计量 | 16.90 USD/月 |
| LAX.AS3.Pro.STARTER | 2 vCore | 2GB | 80GB SSD | 3000GB / 10Gbps | 4Mbps 不计量 | 34.90 USD/月 |

Pro 的溢价全部花在 Premium Network 回国链路上，适合建站、API 接口、跨境业务入口、远程开发环境和低负载自用节点。TINY 起步价最低；Pocket 比 TINY 每月多花 6 美元，换来双核、翻倍 SSD、多 500GB 高速流量和 4Gbps 端口，性价比最稳；STARTER 则留给明确吃得满 3TB 高速流量与 10Gbps 端口的业务。

## LAX.AS3.EB 套餐

| 套餐 | CPU | 内存 | 硬盘 | 高速流量 / 端口 | 低速不限量 | 价格 |
| --- | --- | --- | --- | --- | --- | --- |
| LAX.AS3.EB.TINY | 1 vCore | 2GB | 20GB SSD | 1500GB / 2Gbps | 4Mbps 不计量 | 10.90 USD/月 |
| LAX.AS3.EB.Pocket | 2 vCore | 2GB | 40GB SSD | 3000GB / 4Gbps | 4Mbps 不计量 | 16.90 USD/月 |
| LAX.AS3.EB.STARTER | 2 vCore | 2GB | 80GB SSD | 5000GB / 10Gbps | 4Mbps 不计量 | 34.90 USD/月 |

EB 三档月付定价与 Pro 完全一致，但高速流量显著放大——例如同为 34.90 USD/月、10Gbps 端口的 STARTER 档，EB 给到 5TB，Pro 则是 3TB。换取大流量的代价是回程定位差异：EB 经 CMIN2 或同类中国 ISP 提供合理努力路由，不等同于 Pro 的 CN2 GIA 保障。联通、移动宽带或流量消耗偏大的用户可以重点盯 EB，买前最好在晚高峰用本地网络跑一轮 Looking Glass 和 traceroute。

## LAX.AS3.T1 套餐

| 套餐 | CPU | 内存 | 硬盘 | 网络路由 | 传输额度 | 价格 |
| --- | --- | --- | --- | --- | --- | --- |
| LAX.AS3.T1.WEE | 1 vCore | 1GB | 20GB SSD | Tier 1 | 1000GB / 出入取高值，另有不计量部分 | 36.90 USD/年 |
| LAX.AS3.T1.TINY | 1 vCore | 1GB | 20GB SSD | Tier 1 | 2000GB / 出入取高值，另有不计量部分 | 6.90 USD/月 |
| LAX.AS3.T1.STARTER | 2 vCore | 2GB | 40GB SSD | Tier 1 | 4000GB / 出入取高值，另有不计量部分 | 12.90 USD/月 |

T1 胜在便宜、流量宽裕，WEE 年付 36.90 美元和 TINY 月付 6.90 美元都很适合低成本占一台洛杉矶落点。官方已明确标注 w/o China Optimization，适合面向海外访客的站点、监控探针、备份中转、美西本地及亚美轻量业务；主要服务中国大陆访客的话，别按优化线路的标准去买 T1。

## Pro、EB、T1 怎么选

选哪条线直接看访客和终端在哪里。大陆电信家宽或要求晚高峰稳，优先月付上 Pro；联通、移动用户或者每月流量超过 Pro 配额、又希望保留大陆直连可用性，选同价位的 EB 最划算；业务完全面向欧美亚太非大陆地区，或者只想花小钱留一台美西备用机，直接买 T1。拿不准本地运营商回程表现时，先月付开一台实测晚高峰，跑稳了再长持。

## 每月免费换 IP 的意义

DMIT 每个产品每月支持免费更换一次 IP。IP 偶发被目标站点风控、流媒体解锁状态变动或遇到邮件与远程登录声誉不佳时，不用重买套餐就能低成本换新。不过换 IP 并非一劳永逸，新分配的 IP 同样要重测路由和解锁，线上已有业务切记先改好 DNS 解析、TLS 证书、接口白名单和防火墙规则，别在生产环境直接盲换。

## 下单前要注意的点

DMIT 小规格优化机经常断货，先看购物车能否实际下单。测速务必放在晚高峰，白天低负载 ping 值参考意义有限，Pro 与 EB 在不同省份和运营商下表现差距不小。同时要分清峰值与兜底带宽：Pro 和 EB 超量后的 4Mbps 不计量仅够维持基础连接，不能当常规业务带宽规划；2GB 内存机型资源余量有限，哪怕给到 10Gbps 端口，单机堆太多容器也会先卡在 CPU 和内存上。

## 购买入口

Pro 入口可从官网依次选择 Los Angeles、Premium Network、AS3 generation：

[进入 DMIT 官网选择 LAX.AS3.Pro](https://www.dmit.io/aff.php?aff=11524)

Eyeball 可直接打开洛杉矶 AS3 EB 购物车筛选页：

[查看 LAX.AS3.EB 库存](https://www.dmit.io/cart.php?aff=11524&region=los-angeles&network=eyeball&generation=as3)

Tier 1 可直接打开洛杉矶 AS3 T1 购物车筛选页：

[查看 LAX.AS3.T1 库存](https://www.dmit.io/cart.php?aff=11524&region=los-angeles&network=tier-1&generation=as3)

## FAQ

### LAX.AS3.Pro 和 LAX.AS3.EB 有什么区别？

Pro 属于 Premium Network，包含电信 CN2 GIA，优先保障大陆晚高峰回程；EB 属于 Eyeball Network，经 CMIN2 或类似中国 ISP 做合理努力路由，同价位高速流量比 Pro 多出 50% 到 100%。

### T1 系列为什么便宜这么多？

T1 明确不做 China Optimization，只走国际、亚美与美国本土普通路由，省掉了昂贵的回国精品带宽成本，不能拿来平替 CN2 GIA。

### DMIT 每月免费换 IP 是自动轮换吗？

不是自动轮换。每个产品每月可在 DMIT 后台手动申请免费更换一次 IP，更换前先核对业务白名单、DNS 和证书配置。

### 这批机器能保证流媒体解锁吗？

不能写死保证。免费换 IP 只能降低遇到脏 IP 时的试错成本，各流媒体平台风控随时调整，开通后需自行跑脚本实测。

## 相关阅读

- [DMIT 洛杉矶 PRO & T1 套餐补货](https://obvps.com/posts/dmit洛杉矶pro-t1套餐补货/)
- [DMIT 洛杉矶 CN2 GIA / 9929 与日本东京 VPS推荐](https://obvps.com/posts/dmit美西日本中国大陆优化线路vps补货推荐/)
- [acck.io 美国洛杉矶 VPS 推荐：LAX9929-MINI 月付 19.99 元，1000G 流量入门套餐](https://obvps.com/posts/acck-io美国洛杉矶vps-lax9929-mini推荐/)
- [acck.io 美国洛杉矶 VPS 推荐：LAX PRO-MINI 三网优化线路，原生 IP + AMD EPYC 7452，月付 ¥54.99](https://obvps.com/posts/acck-io美国洛杉矶vps-lax-pro-mini三网优化推荐/)

> 本文基于 DMIT 官方公开页面与购物车筛选页信息整理。价格、库存、计费周期、换 IP 规则和线路说明可能随时变动，请以官网实时页面为准。
