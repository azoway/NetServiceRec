# DMIT 洛杉矶 PRO & T1 套餐补货

DMIT 洛杉矶 LAX.AS3 的 Premium Network（Pro）和 Tier 1 Network（T1）补了一批小规格库存，适合想占一台洛杉矶 AMD EPYC 7003 小鸡、又不想把全系大配置逐个翻一遍的用户。这轮补货最值得关注的是 LAX.AS3.Pro.TINY、LAX.AS3.Pro.Pocket 和年付特价档 LAX.AS3.T1.WEE：前两款走 Pro 回国优化线，T1.WEE 走纯国际路由，差价主要花在需不需要中国大陆方向优化上。

Pro 适合大陆访客占比高、晚高峰也要稳的站点和自用节点；T1 适合面向海外、美国本土或亚美互联的业务，以及只想花 $36.90/年留一台便宜洛杉矶备用机的场景。下单前先看清自家访客位置和流量消耗，别只盯着年付最低价盲冲。

[DMIT 官网入口](https://www.dmit.io/aff.php?aff=11524)

## Pro 和 T1 线路差在哪

套餐名里的 **AS3** 指硬件平台（AMD EPYC 7003），不是线路代号；能不能走电信 CN2 GIA 回程，取决于中间是 **Pro / EB / T1** 哪一段。DMIT 商店对 Premium（Pro）的说明是在 Tier 1 基础上叠加 Premium Transit，包含 DMIT backbone 与 China Telecom CN2 GIA；Tier 1（T1）则面向亚美和美国本土国际路由优化，明确写着 **w/o China Optimization**（不做中国优化）。

从 DMIT 公开状态页 [does.dmit.fail](https://does.dmit.fail) 也能直观看到两条线上游的差别：LAX Pro 监控列有电信 CN2 GIA 出入站、联通精品网入站和移动 CMIN2 入站；LAX T1 监控只列 DMIT backbone、Cogent、Arelion 等国际 transit，不含面向中国大陆的精品接入。需要大陆晚高峰访问质量就盯 Pro（流量需求更大可看 EB），业务用户在海外就选 T1，省下来的预算买不到 CN2 GIA 回程。

想连带对比同代 Eyeball（EB）方案可看站内 [DMIT LAX AS3 全系列补货](https://obvps.com/posts/dmit-lax-as3-pro-quanxilie-buhuo/)，美西与日本优化线的横向选型也可参考 [DMIT 美西日本中国大陆优化线路 VPS 补货推荐](https://obvps.com/posts/dmit美西日本中国大陆优化线路vps补货推荐/)。

## 本次三款套餐一览

| 套餐 | 月付 / 年付 | CPU / 内存 / 磁盘 | 高速流量 @ 端口 | 超量后 |
| --- | --- | --- | --- | --- |
| LAX.AS3.Pro.TINY | $11.90/月 | 1 vCPU / 2GB / 20GB SSD | 1000GB @ 1Gbps | 4Mbps |
| LAX.AS3.Pro.Pocket | $17.90/月 | 2 vCPU / 2GB / 40GB SSD | 1500GB @ 4Gbps | 4Mbps |
| LAX.AS3.T1.WEE | $36.90/年 | 1 vCPU / 1GB / 20GB SSD | 1000GB @ 4Gbps | 100Mbps |

### LAX.AS3.Pro.TINY

月付 $11.90，给到 1 核、2GB 内存、20GB SSD，每月高速流量 1000GB、端口 1Gbps，额度跑完后降速到 4Mbps 兜底。作为 Pro 线里的低门槛月付档，内存比 T1.WEE 多出 1GB，跑轻量 Web、API、远程开发或单机代理够稳。下单前可用官方 Looking Glass 测本地回程：`https://lg.dmit.sh/?server=lax-pro`。

[订购 LAX.AS3.Pro.TINY](https://www.dmit.io/aff.php?aff=11524&pid=253)

### LAX.AS3.Pro.Pocket

月付 $17.90，升级为 2 vCPU、2GB 内存、40GB SSD，高速流量 1500GB、端口 4Gbps，超量后同样限速 4Mbps。比 TINY 每月多花 $6，换来双核 CPU、翻倍磁盘、多 500GB 高速流量以及从 1Gbps 提到 4Gbps 的端口，价格比再往上跳一档 STARTER 友好得多；不过 2G 内存余量依然不算宽裕，别在单机硬塞太多重型容器。Looking Glass 同为 `https://lg.dmit.sh/?server=lax-pro`。

[订购 LAX.AS3.Pro.Pocket](https://www.dmit.io/aff.php?aff=11524&pid=254)

### LAX.AS3.T1.WEE

年付 $36.90（折合月均约 $3.08），1 核、内存只有 1GB、20GB SSD，每月流量 1000GB、价格带 4Gbps 端口标称，超量后限速 100Mbps。这档卖的是低价年付和国际带宽，不含回国优化。装完系统和基础组件后内存余量很紧，拿来跑海外站点、监控探针、备份中转或留个固定洛杉矶 IP 刚好合适。测速页：`https://lg.dmit.sh/?server=lax-t1`。

[订购 LAX.AS3.T1.WEE](https://www.dmit.io/aff.php?aff=11524&pid=270)

## 怎么在三款里选

大陆访客占大头、想先月付验证自家宽带晚高峰回程，直接选 Pro.TINY；月付 $11.90 买的是 CN2 GIA 所在的 Premium 线路，和 T1 本身不在一条赛道。已经确认需要 Pro 线路，同时嫌单核或 20GB 磁盘不够用、每月要多跑 500GB 高速流量，就加 $6 上 Pro.Pocket。

反过来，访客集中在欧美或亚太海外地区，或者只需要一台三十多美元年付的洛杉矶备用机，选 T1.WEE 最省钱。前提是接受 1GB 小内存和无中国方向优化。别买来赌回国质量。

## 下单前核对

DMIT 小规格补货去得很快，能顺利加入购物车再付款。规划业务带宽时要把超量限速算进去：Pro 两款高速流量用尽后降到 4Mbps，T1.WEE 降到 100Mbps，不能把 1Gbps 或 4Gbps 端口峰值当全天候保证带宽。流媒体解锁、邮件端口声誉和游戏 UDP 表现随 IP 段波动，开通后自行实测；需要对比美西原生 IP 流媒体机型也可看 [美国洛杉矶 VPS 推荐](https://obvps.com/posts/美国洛杉矶vps推荐完美解锁流媒体/)。

按产品线筛选洛杉矶 AS3 库存：

[洛杉矶 Pro（Premium）筛选](https://www.dmit.io/cart.php?aff=11524&region=los-angeles&network=premium&generation=as3)

[洛杉矶 T1 筛选](https://www.dmit.io/cart.php?aff=11524&region=los-angeles&network=tier-1&generation=as3)

## FAQ

### AS3 是不是就等于 CN2 GIA？

不是。AS3 代表洛杉矶宿主机采用的 AMD EPYC 7003 硬件代际；走不走 CN2 GIA 只看套餐名里的 **Pro / EB / T1**。LAX.AS3.T1.WEE 属于 T1 系列，不含中国大陆方向优化。

### Pro.TINY 和 T1.WEE 差价明显，能买 T1 平替 Pro 吗？

不能平替。T1 只优化国际与亚美路由，LAX.AS3.Pro.TINY 走包含 China Telecom CN2 GIA 的 Premium Network，面向大陆访客的业务选 T1 晚高峰容易丢包绕路。

### 超量后的 4Mbps 和 100Mbps 是什么意思？

指当月高速流量配额用尽后的端口限速值，Pro 两款降至 4Mbps，LAX.AS3.T1.WEE 降至 100Mbps，机器不会直接停机。单双向统计口径与低速段细则可在下单配置页查看。

### 测速链接怎么测才准？

打开对应 Looking Glass（Pro 用 `lax-pro`，T1 用 `lax-t1`），挑和自己家宽或手机卡同运营商的节点在晚高峰跑测速和路由追踪；LG 只能看大致回程方向，最终仍以本机业务实测为准。

### 第一次买 DMIT 选月付还是年付？

测回国线路优先月付开一台 Pro.TINY，确认本地运营商晚高峰表现稳定再长期续费。T1.WEE 本身仅提供年付档，适合明确跑海外业务、愿意一次付满一年的用户。

> 本文基于 2026-12-15 的官网公开页面整理。价格、库存、套餐和限制条件可能随时变动，请以官网实时页面为准。
