# 绿云 GreenCloudVPS 13 周年庆：2222 / 1313 套餐与活动规则整理

绿云 GreenCloudVPS 的 13 周年庆活动页已经上线，官方窗口为 2026-10-26 到 2026-10-31（UTC+0），对应北京时间 10 月 26 日到 11 月 1 日上午。商店分类名为 13th Birthday Sale，活动套餐分批放货、售罄后再不定时补库存。

这轮促销主打两组数字系列：2222 年付 $22，以及新增的 1313 三年付 $123。预算紧、只想低成本留一台年付机看 2222；需要 13GB 大内存且接受三年周期再看 1313。日本 SoftBank / IIJ、新加坡和香港远比美加欧抢手，页面常驻 0 Available。活动机一律不支持退款，未付款订单 30 分钟自动取消，建议先注册好账号并提前测完目标机房 IP。

## 绿云周年庆活动入口

- [绿云 13 周年庆活动入口](https://greencloudvps.com/billing/aff.php?aff=5899)
- [绿云机房测试 IP](https://greencloudvps.com/data-centers.php)
- [提前注册入口](https://greencloudvps.com/billing/aff.php?aff=5899&pid=1799)

进官网后在商店分类里点 `13th Birthday Sale`。若默认未跳进周年庆专页，先打开 [绿云官网](https://greencloudvps.com/billing/aff.php?aff=5899) 再切分类。绿云没有单独的裸注册页，通常要任选一款商品进结账页填资料建号（无需实际付款），走上方提前注册入口先把账号备好最省事。

## 官方同步福利

除了闪购特价机，官方周年庆公告还列了几项附加活动：活动期内合格账单实付累计满 $500，可申请返 13% 到账户余额（账户充值与未付账单不计）；标准正价 Windows VPS 新购或续费 12 个月可获赠 6 个月，促销折扣款不参与；单笔实付满 $50 的订单可抽生日转盘，每人上限 5 次，余额抵扣部分通常不算。

只买一台 $22 入门机的话，这些满额返现和转盘基本凑不上，直接算机器本身值不值就行。

## 绿云 2222 套餐：年付 $22

2222 是这轮门槛最低的主力款，典型规格给到 2GB 内存、22GB NVMe、2 核 EPYC、1 IPv4 + IPv6、10Gbps 端口，采用 Linux + VirtFusion 面板，年付 $22。

活动页陆续放过 SG DC1、SG DC2、Canada、Chicago IL2、JP SoftBank、JP IIJ、Hong Kong DC2 等节点。亚洲机房月流量普遍在 750GB 上下，部分北美机房给到 2222GB。不少 2222 款在描述里写明三年付可发工单（ticket）二选一申请「内存+流量翻倍」或「硬盘+流量翻倍」，但并非全部数字机通用，下单前务必看清对应商品页说明。日常挂轻量服务或探针，先入一台 2222 比直接锁三年 1313 稳妥得多。

## 绿云 1313 套餐：三年付 $123

1313 是 13 周年新增的高配数字档，价格是 $123 / 三年付。折合约 $41/年，硬件统一给到 13GB 内存、113GB NVMe 4.0 RAID-10、6 核 fair-share EPYC Milan、10Gbps 端口，多数节点自带 1 次免费 Backup/Snapshot。

| 套餐 | 机房 | 流量 |
|---|---|---|
| 1313 CAN | Toronto, ON | 12TB |
| 1313 DE | Frankfurt, DE | 12TB |
| 1313 IL2 | Chicago, IL DC2 | 12TB |
| 1313 MO | Kansas City, MO | 12TB |
| 1313 NY | Buffalo, NY | 12TB |
| 1313 NYC2 | Staten Island, NY | 12TB |
| 1313 SJC | San Jose, CA | 12TB |
| 1313 TX | Dallas, TX | 12TB |
| 1313 UK | Coventry, UK | 12TB |
| 1313 JP Softbank | Tokyo SoftBank | 3333GB |
| 1313 JP IIJ | Tokyo IIJ | 3333GB |
| 1313 HK DC2 | Hong Kong DC2 | 3333GB |
| 1313 SG DC1 | Singapore DC1 | 3333GB |
| 1313 SG DC2 | Singapore DC2 | 3333GB |

欧美节点月流量统一给到 12TB，日新港节点为 3333GB。13GB 内存配百 G 级 NVMe 跑面板、监控、多站点或开发测试都很宽裕，但三年付不支持退款，买错机房砸手里会很难受。活动期间页面还会轮番补 6666、8888、9999、1010、1111、1212 等老牌数字机以及 Budget / Storage 折扣款。

## 机房怎么选，买前盯什么

跑海外建站或常规备用节点，美加欧挑有货且延迟顺眼的即可；看重亚太直连的话，JP SoftBank、JP IIJ、SG 和 HK 蹲的人最多，软银和 IIJ 往往秒空。

注意这批周年庆数字机大多走普通国际路由，不等同于绿云自家的中国大陆优化线。如果你的核心诉求是大陆晚高峰直连，直接看站内整理的 [绿云 CN Premium Optimized 服务器推荐](https://obvps.com/posts/绿云cn-premium-optimized服务器推荐/) 与 [新加坡 CN Premium Optimized Mini](https://obvps.com/posts/绿云新加坡cn-premium-optimized-mini补货推荐/)。此外绿云对长时间占满 CPU 管得比较严，高负载计算任务慎入；付款前先拿官方 [测试 IP 页](https://greencloudvps.com/data-centers.php) 跑一遍本地晚高峰路由。

想对比绿云同年的常规三年付和大盘鸡定位，也可翻看 [GreenCloudVPS 2026 独立日促销](https://obvps.com/posts/greencloudvps-2026-independence-day-sale/)——独立日主打 7777MB 常规款和 4TB SATA 存储盘，周年庆则集中在数字系列闪购。

## 下单与翻倍申请步骤

1. 打开 [绿云官网](https://greencloudvps.com/billing/aff.php?aff=5899) 登录账号（未注册先走提前注册入口建号）
2. 进入 `13th Birthday Sale` 分类，对照官方测试 IP 测好目标机房
3. 核对套餐型号、机房、月流量、账单周期，确认商品描述是否写明三年付翻倍
4. 接受无退款条款后提交订单，并在 30 分钟内完成支付
5. 若所购三年付套餐支持翻倍，付款开通后按页面提示发 ticket 注明翻倍项

预算有限先蹲 2222，确定刚需大内存和三年长持再上 1313；本地测不通的机房再便宜也别硬抢。

## FAQ

### 绿云 13 周年庆什么时候截止？

官方活动时间为 `2026-10-26` 至 `2026-10-31`（UTC+0），热门型号会提前卖空并分批补货。

### 周年庆能抢到日本 SoftBank 节点吗？

页面上过 `2222 JP Softbank` 与 `1313 JP Softbank`，但多数时段显示无货，只能提前登录账号刷实时补货。

### 绿云 2222 选三年付都能翻倍吗？

不一定。只有商品详情明确写了三年付可发 ticket 申请「内存+流量翻倍」或「硬盘+流量翻倍」的型号才支持，切勿默认全系通用。

### 周年庆数字机适合中国大陆直连吗？

大部分属于普通国际线路，并非 CN Premium Optimized 系列。刚需大陆三网优化建议单看 [绿云 CN Premium Optimized 服务器推荐](https://obvps.com/posts/绿云cn-premium-optimized服务器推荐/)。

### 没注册过绿云账号怎么提前准备？

点 [提前注册入口](https://greencloudvps.com/billing/aff.php?aff=5899&pid=1799) 进结账页填好邮箱和资料即可生成账号，不用支付账单，免得放货时卡在注册验证环节。

> 本文基于 2026-10-26 绿云官方周年庆公告与活动页整理。价格、库存、配置和规则可能随时变动，请以官网实时页面为准。
