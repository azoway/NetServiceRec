# VPS常用一键测试脚本工具汇总集合

新入手的 Linux VPS 正式跑业务前，通常要先摸清 CPU 与内存基准性能、磁盘 IO 读写速率、国内三网带宽表现及回程路由走向。本文汇总 Bench.sh、UnixBench、SuperBench.sh、ZBench、mPing.sh 等常用一键测试脚本，并整理在线 Ping、Traceroute 路由跟踪工具与早期内核加速脚本命令供装机备查。

## 综合性能与带宽测试脚本

### Bench.sh

秋水逸冰维护的经典脚本，一键输出 Linux 系统基础硬件参数、全球多节点网络带宽及硬盘顺序读写速率：

```bash
wget -qO- bench.sh | bash
```

### UnixBench

同样由秋水逸冰整理的 UnixBench 一键编译测试脚本。UnixBench 是类 Unix 系统（Unix、BSD、Linux）常用的开源基准跑分工具，覆盖系统调用、磁盘读写、进程调度、2D/3D 图形、管道、运算与 C 库等综合性能测试（跑完全程耗时较长）：

```bash
wget --no-check-certificate https://github.com/teddysun/across/raw/master/unixbench.sh
chmod +x unixbench.sh
./unixbench.sh
```

### SuperBench.sh

集中检测服务器硬件规格、CPU 跑分、磁盘 IO 速度以及国内三网节点上下行速率：

```bash
wget -qO- git.io/superbench.sh | bash
```

### ZBench

一键汇总硬件与国内外测速表现，跑完后会在 `/root/` 目录下生成一份可视化 `report.html` 报告文件：

```bash
wget https://raw.githubusercontent.com/FunctionClub/ZBench/master/ZBench-CN.sh && chmod +x ZBench-CN.sh && bash ZBench-CN.sh
```

## 回程路由与在线 Ping 检测

### mPing.sh

在 VPS 本机主动向国内多地节点发起回程 Ping 检测：

```bash
wget https://raw.githubusercontent.com/helloxz/mping/master/mping.sh && chmod +x mping.sh && bash mping.sh
```

### PING 速度测试

1. 站长工具多地 Ping：`http://ping.chinaz.com/`
2. Webkaka 在线 Ping：`http://www.webkaka.com/Ping.aspx`

多节点 Ping 能直观看出国内外各地到服务器的延迟与丢包率；例如挑选美国美西 VPS 时，全国平均延迟压在 200ms 以内且晚高峰不丢包通常就算合格。

### 路由节点跟踪

1. Webkaka 路由跟踪：`http://www.webkaka.com/Tracert.aspx`
2. IPIP 在线 Traceroute：`https://www.ipip.net/traceroute.php`

买海外机器不能只看机房所在的物理城市，同一地区走普通国际直连、绕路还是精品优化线体验天差地别，跑一遍 Traceroute 看清去回程跳点最稳妥。

## 早期单边加速脚本存档

> 注：现代 Debian / Ubuntu 内核已原生内置标准 BBR，下列锐速与早期魔改 BBR 脚本仅面向旧版特定内核环境归档留存。

### 锐速破解全功能版（91yun）

安装命令：

```bash
wget -N --no-check-certificate https://github.com/91yun/serverspeeder/raw/master/serverspeeder.sh && bash serverspeeder.sh
```

卸载命令：

```bash
chattr -i /serverspeeder/etc/apx* && /serverspeeder/bin/serverSpeeder.sh uninstall -f
```

### 锐速 serverSpeeder 一键包（0oVicero0）

安装命令：

```bash
wget --no-check-certificate -qO /tmp/appex.sh "https://raw.githubusercontent.com/0oVicero0/serverSpeeder_Install/master/appex.sh" && bash /tmp/appex.sh 'install'
```

卸载命令：

```bash
wget --no-check-certificate -qO /tmp/appex.sh "https://raw.githubusercontent.com/0oVicero0/serverSpeeder_Install/master/appex.sh" && bash /tmp/appex.sh 'uninstall'
```

### 魔改 BBR

KVM 架构（CentOS 旧内核脚本）：

```bash
wget https://raw.githubusercontent.com/tcp-nanqinlang/general/master/General/CentOS/bash/tcp_nanqinlang-1.3.2.sh && chmod +x ./tcp_nanqinlang-1.3.2.sh && bash ./tcp_nanqinlang-1.3.2.sh
```

OpenVZ 架构（rinetd 态发包加速）：

```bash
curl https://raw.githubusercontent.com/mixool/script/master/rinetd.sh | bash
```

## 低价测试节点参考

想找便宜月付小鸡练手测线路的话，可以看看 OB 常备的 Virmach 多机房特价节点与官方测速页：

- [Virmach最新优惠 VPS 1美元起售](https://billing.virmach.com/aff.php?aff=2385&gid=18)
- [Test IP & Looking Glass Locations](https://billing.virmach.com/aff.php?aff=2385&http://lg.virmach.com/)

## 相关阅读

- [萌咖脚本VPS一键重装系统教程 2025版 (Debian/Ubuntu/CentOS 全系统支持)](https://obvps.com/posts/使用萌咔脚本更换vps系统/)
- [如何测试VPS是否能完美解锁Netflix流媒体服务](https://obvps.com/posts/如何测试vps是否能完美解锁netflix流媒体服务/)
- [gost下载安装配置vps进行端口转发中转加速](https://obvps.com/posts/gost下载安装配置vps进行端口转发中转加速/)
