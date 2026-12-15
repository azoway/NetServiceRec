# Evoxt 优化线路测试：Premium Net 与 Premium Net+ 怎么选

面向中国大陆访问的 Evoxt 亚太优化 VPS 集中在 Evoxt 控制台的 Premium Network 分组下，提供香港、日本大阪和马来西亚吉隆坡三个机房，起步档 VM-0.5 月付 $3.49。移动宽带优先看走 CMI 回程的香港，电信家宽重点对比吉隆坡与香港，想用日本软银回程则选大阪；BGP 路由会随上游动态调整，建议先月付开一台按自家宽带晚高峰实测去留。

[Evoxt 控制台入口](https://console.evoxt.com/aff.php?aff=5915)

## 控制台里 Premium Network 在说什么

在部署页选机器时，Premium Network 与普通机房分开陈列，界面说明标注为 *Premium network routes, in Premium Net and Premium Net+ tiers*。三个亚太优化节点的对应层级如下：

| 区域 | 控制台标签 | 说明 |
| --- | --- | --- |
| Malaysia | **Premium Net+** | 与 Hong Kong 同属 Net+ |
| Hong Kong | **Premium Net+** | 与 Malaysia 同属 Net+ |
| Osaka, JP | **Premium Net** | 独立归在 Net 档 |

下单先认准 **Premium Net** 与 **Premium Net+** 分组，再点对应国旗。日本优化节点仅限 **Osaka（大阪）**；列表其他分组里的 Tokyo 属于 Standard 非优化产品线，别和大阪买混。

此外，**DDoS Protected** 分组（*Servers with DDoS protection included.*）在马来西亚路径下带有一个标着 **New** 的防护选项，注明 **IPv4 Only** 与 **Powered by Cloudflare Magic Transit**。勾选后是否额外加价，结账前看右侧 **Billing & Payment** 汇总金额即可确认。

## 三条优化线路各自怎么走

Evoxt 把大陆方向的亚太优化落地拆在香港、大阪、吉隆坡三城。哪怕同样挂着 Net+ 标签，不同机房对接的上游和三网回程走向也截然不同，开通后最好拿自家宽带跑一轮路由追踪验真。

### Hong Kong（Premium Net+）

香港节点三网回程普遍走 **CMI（中国移动国际）**。移动家宽和手机热点连过去最顺，延迟低、路径直。但电信与联通宽带偶发会先绕道日本再回香港，晚高峰不同运营商之间的丢包与延迟落差比移动明显得多。别看它和马来西亚同属 Premium Net+，两城的回程逻辑完全两样；电信与联通用户冲着香港落地去买时，开机第一件事就是跑 trace 看有没有绕日。

### Osaka, JP（Premium Net）

日本方向的优化路由只给到了大阪，回程主要走日本**软银（SoftBank）**。相比香港在电信和联通方向可能绕日的情况，大阪软银在三网之间的整体延迟分布通常更均衡，晚高峰快不快仍取决于所在省份的国际出口拥塞程度。业务需要日本原生地理位置，或是想拿软银线路跟 Net+ 双城做横向实测时，选这档最对路。

### Malaysia（Premium Net+，Premium 优化）

吉隆坡 **Premium Net+** 节点对大陆电信家宽相当友好，手里是电信宽带的用户经常把它和香港放进同一轮月付对比。联通和移动宽带表现因地而异，同样建议实测回程跳数，别单凭 Net+ 名字就默认三网通吃。业务辐射东南亚，或是刚好需要 **Cloudflare Magic Transit** 高防且能接受 **IPv4 Only** 纯 IPv4 部署环境，马来西亚节点比另外两城多出一个现成选项。

### 三节点速查对照

| 你的宽带与场景 | 优先测试节点 |
| --- | --- |
| 移动宽带为主、需要香港低延迟落地 | Hong Kong（Premium Net+） |
| 电信家宽、想在 Net+ 里挑最稳回程 | Malaysia（Premium Net+）与 Hong Kong 并行月付对比 |
| 需要日本大阪节点、偏好软银回程 | Osaka（Premium Net） |
| 访客都在欧美、只求大流量便宜机器 | 选 Standard 普通机房，绕开上述三节点 |

## 部署页套餐规格（马来西亚示例路径）

以下是控制台部署页同屏展示的入门规格（状态均为 **In Stock**，示例系统 **Ubuntu 24.04 x64**，按 **Monthly** 月付计费，支持 **Bitcoin** 等付款方式）；切换 Region 或防护选项后，右侧 **Total** 总价如有变动以结账栏为准。

| 套餐 | vCPU | 内存 | 硬盘 | 月付 |
| --- | --- | --- | --- | --- |
| VM-0.5 | 1 | 512 MB | 5 GB | $3.49 / month |
| VM-0.75 | 1 | 1 GB | 10 GB | $4.99 / month |
| VM-1 | 1 | 2 GB | 20 GB | $5.99 / month |

5 GB 硬盘装完 Ubuntu 24.04 系统后剩余空间很小，VM-0.5 只适合开几天做三城回程并行测试或跑极简二进制代理；长期建站、装面板或跑容器至少从 VM-1（2GB）起步。

## 开通后怎么测才准

测试核心是控制变量：全部选月付最低档，在同一条家宽和同一个晚高峰时段下横向跑数据。

1. **控制台对齐配置**  
   打开 [Evoxt 控制台](https://console.evoxt.com/aff.php?aff=5915) 固定 VM 规格，只在 Premium Network 下切换机房，看清 Region、**Premium Net(+)** 标签、DDoS（是否勾选 **IPv4 Only**）和账单总价后再付款。

2. **三网回程追踪**  
   拿到机器 IPv4 后，用 `mtr`、`nexttrace` 或一键回程脚本，分别在本地电信、联通、移动网络下各跑一次。香港重点盯电信联通绕不绕日本，大阪确认三网是否走软银 AS，马来西亚重点看电信去回程跳数与延迟。可用脚本整理在 [VPS常用一键测试脚本工具汇总集合](https://obvps.com/posts/vps常用一键测试脚本工具汇总集合/)。

3. **闲时与晚高峰各跑一轮**  
   白天不堵车时哪条线都好看，晚上八点到十一点复测同一组命令，丢包率和单线程拉取速度才能决定月底留哪台。

4. **业务需求单独验真**  
   流媒体解锁、邮件端口限制、ICMP 禁 ping 策略和回程快慢互不相干，得逐项单测。解锁排查可参考站内 [如何测试VPS是否能完美解锁Netflix流媒体服务](https://obvps.com/posts/如何测试vps是否能完美解锁netflix流媒体服务/)、[香港流媒体解锁VPS推荐](https://obvps.com/posts/香港流媒体解锁vps推荐/) 与 [日本流媒体解锁VPS推荐](https://obvps.com/posts/日本流媒体解锁vps推荐/)。

## 购买建议与入口

主要服务大陆访客时，移动宽带先开香港 Net+，电信宽带优先试吉隆坡 Net+，要日本软银再加大阪 Net；业务面向欧美且吃大流量的场景，直接选普通 Standard 机房更划算，没必要为亚太优化路由多掏钱。

[Evoxt 控制台 / 立即订购](https://console.evoxt.com/aff.php?aff=5915)

下单路径：**Deploy → Premium Network（Malaysia / Hong Kong / Osaka）→ 选 VM-0.5 或 VM-1 → 核对 Region 与 Total → 月付开通实测**。

## 常见问题

**Premium Net 和 Premium Net+ 到底差在哪？**  
控制台里 Malaysia 和 Hong Kong 归为 **Premium Net+**，Osaka 归为 **Premium Net**。两者都提供大陆方向优化路由，区别主要落在机房位置与上游运营商（CMI、电信友好路由或日本软银），选型看本地宽带实测结果，不必迷信加号。

**移动宽带优先买香港还是大阪？**  
优先试香港。香港回程走 CMI，移动直连延迟普遍比去日本大阪跑软银更低；不放心可以花几美元各开一个月晚高峰同测。

**电信宽带为什么要把马来西亚和香港放一起试？**  
吉隆坡 Premium Net+ 对电信家宽回程更友好，而香港虽然物理距离近，电信有时会绕日本。两台都开 VM-0.5 月付跑一晚 `nexttrace`，去留一目了然。

**日本优化线路能不能选东京？**  
不能。Premium Network 分组下日本只有 **Osaka, JP**，其他分组里的 Tokyo 走普通国际路由。

**马来西亚 DDoS 里的 IPv4 Only 是什么意思？**  
指 DDoS Protected 下带 **New** 标记的马来西亚高防机型基于 **Cloudflare Magic Transit** 提供防护，仅分配 IPv4 地址、不含 IPv6。

> 本文基于 2026-12-14 的 Evoxt 控制台部署页（`console.evoxt.com/deploy.php`）公开选项整理。价格、库存、套餐和限制条件可能随时变动，请以官网实时页面为准。
