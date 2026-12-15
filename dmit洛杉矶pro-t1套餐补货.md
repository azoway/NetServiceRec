# DMIT 洛杉矶 PRO & T1 套餐补货

DMIT 洛杉矶 LAX.AS3 的 Premium Network（Pro）和 Tier 1 Network（T1）又有一批小规格有货，适合想占一台洛杉矶 AMD EPYC 7003 小鸡、但不用一上来就把 EB 全系列翻一遍的用户。这次补货里和选购最直接相关的三款是 **LAX.AS3.Pro.TINY**、**LAX.AS3.Pro.Pocket** 和年付档 **LAX.AS3.T1.WEE**：前两档走 Pro 优化线路，T1 不做中国方向优化，价格差主要就在「要不要为回国路由付钱」。

Pro 适合大陆访客占比高、晚高峰也要能用的网站和自用节点；T1 适合面向海外、美国本土或亚美之间的业务，以及只想低成本留一台洛杉矶机做测试。三款规格、价格和高速流量额度都不一样，下单前对照自己的用户所在地和流量用量，别只看年付最便宜那一档。

[DMIT 官网入口](https://www.dmit.io/aff.php?aff=11524)

## Pro 和 T1 线路差在哪

名字里的 **AS3** 是硬件平台（AMD EPYC 7003），**不是**线路代号。能不能走电信 CN2 GIA 一类回程，看的是 **Pro / EB / T1** 这一段。DMIT 商店里 Premium（Pro）的说明是：在 Tier 1 基础上叠加 Premium Transit，包含 DMIT backbone 与 **China Telecom CN2 GIA**。Tier 1（T1）的洛杉矶说明则是优化亚美、美国本土等国际路由，并写明 **w/o China Optimization**（不做中国优化）。

DMIT 状态页 [does.dmit.fail](https://does.dmit.fail) 对各系列监控的上游与具体路由会因方向、时段变化，但可作为「各线大致接哪些网」的公开依据：LAX **Pro** 侧列有电信 CN2 GIA（出入站）、联通精品网入站、移动 CMIN2 入站等；LAX **T1** 侧列的是 DMIT backbone、Cogent、Arelion 等国际 transit，**不列**面向中国大陆的优化接入。因此 Pro 和 T1 不是「同一台机器快慢之别」，而是产品线定位不同——需要大陆访问质量就盯 Pro（或流量更大时的 EB），主要用户不在大陆就选 T1，省下来的钱别指望买来 CN2 GIA。

更多 AS3 全系列（含 EB）的对比可看站内 [DMIT LAX AS3 全系列补货](https://obvps.com/posts/dmit-lax-as3-pro-quanxilie-buhuo)；美西优化线路的整体背景也可参考 [DMIT 美西日本中国大陆优化线路 VPS 补货推荐](https://obvps.com/posts/dmit美西日本中国大陆优化线路vps补货推荐)。

## 本次三款套餐一览

| 套餐 | 月付 / 年付 | CPU / 内存 / 磁盘 | 高速流量 @ 端口 | 超量后 |
| --- | --- | --- | --- | --- |
| LAX.AS3.Pro.TINY | $11.90/月 | 1 vCPU / 2GB / 20GB SSD | 1000GB @ 1Gbps | 4Mbps |
| LAX.AS3.Pro.Pocket | $17.90/月 | 2 vCPU / 2GB / 40GB SSD | 1500GB @ 4Gbps | 4Mbps |
| LAX.AS3.T1.WEE | $36.90/年 | 1 vCPU / 1GB / 20GB SSD | 1000GB @ 4Gbps | 100Mbps |

表内价格、流量与限速规则均按当前补货信息整理；结算页、库存与计费细节以 [DMIT 官网](https://www.dmit.io/aff.php?aff=11524) 实时显示为准。

### LAX.AS3.Pro.TINY

月付 **$11.90**，1 核 2G 内存、20GB SSD，每月 **1000GB** 高速流量、端口 **1Gbps**，用完后降至 **4Mbps** 继续跑（低速不限量部分以下单页表述为准）。

这是 Pro 里门槛较低的一档，内存比 T1.WEE 多 1GB，更适合轻量 Web、API、远程开发或自用代理，且需要 Premium Network 回国路由的场景。测速与路由预览可用官方 Looking Glass：`https://lg.dmit.sh/?server=lax-pro`。

[订购 LAX.AS3.Pro.TINY](https://www.dmit.io/aff.php?aff=11524&pid=253)

### LAX.AS3.Pro.Pocket

月付 **$17.90**，**2 vCPU**、2GB 内存、**40GB** SSD，高速流量 **1500GB**、端口 **4Gbps**，超量后同样 **4Mbps**。

比 TINY 多一倍 CPU、双倍磁盘和 500GB 高速流量，端口也从 1Gbps 提到 4Gbps。适合已经确定要 Pro 线路、又希望并发稍高一点或磁盘多装点依赖的用户；2GB 内存仍偏小，不建议在单机上堆太多重型服务。Looking Glass 同 Pro 节点：`https://lg.dmit.sh/?server=lax-pro`。

[订购 LAX.AS3.Pro.Pocket](https://www.dmit.io/aff.php?aff=11524&pid=254)

### LAX.AS3.T1.WEE

年付 **$36.90**（折合月均约 $3.08，仅作心算参考，以账单周期为准），1 核 **1GB** 内存、20GB SSD，每月 **1000GB** @ **4Gbps**，超量后限速 **100Mbps**。

这是 T1 里的低价年付位，优势在价格和 4Gbps 端口标称，**不是**回国质量。内存只有 1GB，跑 Docker 多套服务会很紧；更适合海外用户访问的站点、监控探针、备份中转、开发测试或当备用洛杉矶 IP。测速页：`https://lg.dmit.sh/?server=lax-t1`。

[订购 LAX.AS3.T1.WEE](https://www.dmit.io/aff.php?aff=11524&pid=270)

## 怎么在三款里选

**大陆访问占大头、愿意月付试线路**：先 **Pro.TINY**。月付 $11.90 比年付 T1 贵，但买的是 CN2 GIA 所在的 Premium 产品线，和 T1 没有可比性。

**已经确定要 Pro，且需要多核、多盘、多 500GB 高速流量**：**Pro.Pocket**。每月多 $6，换来 2 vCPU 和 4Gbps 端口，比再升一档 STARTER 便宜很多。

**主要用户在美国、欧洲、亚太非大陆，或只要一台便宜洛杉矶机**：**T1.WEE**。年付 $36.90 是这次列出的最低价，但 1GB 内存和「无中国优化」要接受；别用来替代 Pro 做面向国内的正式业务入口。

**不确定路由是否适合自己**：Pro 先月付一台，晚上用自己家宽带或手机卡跑 Looking Glass 和同运营商 traceroute，再决定是否长期持有。T1 便宜但不适合「买来赌回国」。

## 下单前核对

库存随时可能再次售罄，能加入购物车再付款。高速流量用完后 Pro 是 **4Mbps**、T1.WEE 是 **100Mbps**，规划带宽时按超量后的速度算，别按 1Gbps / 4Gbps 峰值当常态。流媒体解锁、邮件声誉、游戏 UDP 等都不应在本文里当承诺，开通后自行测试；站内另有洛杉矶相关 VPS 文章可作备选对比。

按产品线浏览洛杉矶 AS3：

[洛杉矶 Pro（Premium）筛选](https://www.dmit.io/cart.php?aff=11524&region=los-angeles&network=premium&generation=as3)

[洛杉矶 T1 筛选](https://www.dmit.io/cart.php?aff=11524&region=los-angeles&network=tier-1&generation=as3)

## FAQ

### AS3 是不是就等于 CN2 GIA？

不是。AS3 指洛杉矶节点使用的 AMD EPYC 7003 硬件代际；是否走 CN2 GIA 取决于你买的是 **Pro / EB / T1** 哪条网络系列。**LAX.AS3.T1.WEE** 属于 T1，官方说明不含中国优化。

### Pro.TINY 和 T1.WEE 年付差很多，能直接买 T1 代替 Pro 吗？

不能等同替换。T1 面向国际与亚美路由优化，**LAX.AS3.Pro.TINY** 是 Premium Network，商店描述包含 China Telecom CN2 GIA。大陆访客为主的业务应选 Pro；T1 只适合不依赖回国质量的用途。

### 超量后的 4Mbps（Pro）和 100Mbps（T1.WEE）是什么意思？

指每月包含的高速流量用尽后的端口限速。Pro 两款超量后为 **4Mbps**；**LAX.AS3.T1.WEE** 超量后为 **100Mbps**。具体是否「不计量」、双向计费方式以下单页条款为准。

### 测速链接怎么用？

打开对应 Looking Glass（Pro 用 `lax-pro`，T1 用 `lax-t1`），选与自己本地运营商接近的测速文件，最好在晚高峰再测一轮。LG 只能反映机房到你当前网络的大致情况，不能代替业务实测。

### 第一次买 DMIT 建议月付还是年付？

想用 Pro 验证回国：优先 **Pro.TINY 月付**。确定线路和业务都吃得住再考虑长期持有。**T1.WEE** 本身只有年付价位，适合已经接受 T1 定位、愿意一次性付一年的场景。

## 小结

这次补货把洛杉矶 **Pro** 最低月付档和 **T1** 年付小鸡重新摆到货架上：**Pro.TINY $11.90/月**、**Pro.Pocket $17.90/月** 解决「要 CN2 GIA 产品线」的需求；**T1.WEE $36.90/年** 解决「要便宜洛杉矶、用户主要在海外」的需求。先分清 Pro 与 T1，再按内存和流量在 TINY、Pocket、WEE 里对号入座。

> 本文基于 2026-12-15 的官网公开页面整理。价格、库存、套餐和限制条件可能随时变动，请以官网实时页面为准。