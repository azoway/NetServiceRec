# DMIT 洛杉矶 CN2 GIA / 9929 与日本东京 VPS推荐

DMIT 在美西和日本长期运营面向中国大陆优化的 KVM 套餐：洛杉矶分为电信 CN2 GIA 为主的 Pro 系列，以及电联走 AS9929、移动走 CMIN2 的 EB 系列；日本东京 Pro 则主打 CTGNet 与 CN2 GIA 组合。受 IPv4 和硬件成本上涨影响，部分低价款曾下架或取消季付，这次补货的 LAX.AN4.Pro.TINY、LAX.AN4.EB.TINY 和 TYO.AS3.Pro.TINY 属于门槛较低且线路标注清晰的入门档，买前建议用官方 Looking Glass 测晚高峰表现，别只看白天一次 ping。

[DMIT 官网入口](https://www.dmit.io/aff.php?aff=11524)

## DMIT 优化线路差异

电信国际方向里，CN2 GIA（常见 AS4809 路径）晚高峰拥塞控制通常比普通公网直连稳，丢包和抖动更低；联通方向走 AS9929 精品网回程，北方和南方联通家宽命中率高；移动方向常见 CMIN2，不过部分套餐 IPv4 与 IPv6 路由策略不同，像这批洛杉矶机型 IPv6 单独标为 CMIN2，实际跑流量前要看终端走的是哪一栈。东京 AS3 Pro 标注三网 CTGNet + CN2 GIA，属于针对大陆方向优选过出口的日本节点，具体延迟仍取决于你所在省份和本地宽带。

在 IP 资源涨价的大环境下，DMIT 精简了部分在售周期，入门特价款往往只保留年付或月付。刚需美西或日本回国优化线路，趁有货按月付或年付锁一台最稳妥。干等历史低价短期内不现实。

## 三款 TINY 对比表

| 套餐 | 机房 | 线路（按官方文案归纳） | 配置 | 流量 / 带宽 | 价位 |
| --- | --- | --- | --- | --- | --- |
| LAX.AN4.Pro.TINY | 洛杉矶 Pro | 三网 CN2 GIA；IPv6 为 CMIN2 | 1C / 2G / 20G SSD | 1TB / 1Gbps | 88 USD/年 |
| LAX.AN4.EB.TINY | 洛杉矶 EB | 电信、联通 9929；移动 CMIN2；IPv6 为 CMIN2 | 1C / 2G / 20G SSD | 1.5TB / 1Gbps | 88 USD/年 |
| TYO.AS3.Pro.TINY | 东京 Pro | 三网 CTGNet CN2 GIA | 1C / 1G / 20G SSD | 500GB / 1Gbps | 21.9 USD/月 |

同为年付 88 美元，洛杉矶两款的取舍很直接。电信老用户看重三网 CN2 GIA 回程，优先盯 Pro.TINY；联通、移动宽带或者嫌 1TB 不够用，直接选多给 500GB 流量的 EB.TINY，同价位划算不少。东京 Pro.TINY 月付 21.9 美元，物理距离近、延迟下限更低，但硬件只有 1G 内存、500G 流量，跑轻量代理或 SSH 跳板够用，当下载机很快见底。

### LAX.AN4.Pro.TINY

洛杉矶 Pro 机房，IPv4 三网回程走 CN2 GIA，IPv6 走 CMIN2；硬件给到 1 核 2G、20G SSD，月流量 1TB、端口 1Gbps，年付 88 美元。2G 内存放轻量博客、面板或自用代理都有余量，适合把电信晚高峰稳定性放在首位的场景。

Looking Glass：`https://lg.dmit.sh/?server=lax-pro`

[购买 LAX.AN4.Pro.TINY](https://www.dmit.io/aff.php?aff=11524&pid=237)

### LAX.AN4.EB.TINY

洛杉矶 EB 机房，电信与联通走 AS9929、移动走 CMIN2，IPv6 同样走 CMIN2；配置同为 1 核 2G、20G SSD、流量 1Gbps 端口下给到 1.5TB，年付 88 美元。在同价位多拿一半高速流量，适合联通家宽、移动双栈环境或多人合用分摊流量的用户。

Looking Glass：`https://lg.dmit.sh/?server=lax-eb`

[购买 LAX.AN4.EB.TINY](https://www.dmit.io/aff.php?aff=11524&pid=245)

### TYO.AS3.Pro.TINY

日本东京 Pro 机房，三网 CTGNet CN2 GIA 优化；1 核 1G 内存、20G SSD、500GB 月流量、1Gbps 端口，月付 21.9 美元。适合对延迟敏感的低流量业务先月付试水，跑多容器或大体积拉取前要算好 1G 内存和 500GB 流量上限。

Looking Glass：`https://lg.dmit.sh/?server=tyo-pro`

[购买 TYO.AS3.Pro.TINY](https://www.dmit.io/aff.php?aff=11524&pid=138)

## Looking Glass 怎么用才有参考价值

打开对应机房的 Looking Glass 后，挑和自己手机卡或家宽同一运营商的目标 IP 跑路由追踪，并在晚上八九点高峰期测一次测速文件下载。LG 只能反映机房到你当前宽带的回程走向与吞吐，流媒体解锁和游戏 UDP 转发仍需开机部署后实测；付款前顺手核对购物车里的实时库存与计费周期即可。

## 相关阅读

- [DMIT LAX AS3 全系列补货：Pro、Eyeball、Tier 1 洛杉矶 VPS 怎么选](https://obvps.com/posts/dmit-lax-as3-pro-quanxilie-buhuo/)
- [DMIT 洛杉矶 PRO & T1 套餐补货](https://obvps.com/posts/dmit洛杉矶pro-t1套餐补货/)
- [acck.io 美国洛杉矶 VPS 推荐：LAX9929-MINI 月付 19.99 元，1000G 流量入门套餐](https://obvps.com/posts/acck-io美国洛杉矶vps-lax9929-mini推荐/)
- [acck.io 美国洛杉矶 VPS 推荐：LAX PRO-ONE 月付 ¥16.99，三网双程优化 CN2 GIA，下单送 We Emby 会员](https://obvps.com/posts/acck-io美国洛杉矶vps-lax-pro-one三网优化emby联动推荐/)
