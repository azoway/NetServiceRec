# 国人商家T667都市丽人OLVPS介绍

国人商家 T667（圈内常称都市丽人、OLVPS）提供德国共享 NAT VPS 等低门槛海外机型，下单结算时可尝试输入优惠码 abcdefg。下方附上其德国 NAT 机型（German VPS Nat）的 bench.sh 脚本实测输出，涵盖单核 CPU、内存与磁盘读写均值以及欧美亚多节点下载测速表现，方便选购前对照硬件与国际带宽底子。

所有机型与实时配置入口：[T667 官网](https://t667.com/aff.php?aff=266&&gid=1)（可尝试优惠码：`abcdefg`）

## German VPS Nat 实测结果

```bash
root@de:~# wget -qO- bench.sh | bash
----------------------------------------------------------------------
CPU model            : QEMU Virtual CPU version (cpu64-rhel6)
Number of cores      : 1
CPU frequency        : 3499.996 MHz
Total size of Disk   : 9.7 GB (2.0 GB Used)
Total amount of Mem  : 481 MB (473 MB Used)
Total amount of Swap : 127 MB (2 MB Used)
System uptime        : 38 days, 4 hour 14 min
Load average         : 1.05, 0.43, 0.16
OS                   : Debian GNU/Linux 8
Arch                 : x86_64 (64 Bit)
Kernel               : 4.16.0-041600-generic
----------------------------------------------------------------------
I/O speed(1st run)   : 51 MB/s
I/O speed(2nd run)   : 46 MB/s
I/O speed(3rd run)   : 53 MB/s
Average I/O speed    : 50.0 MB/s
----------------------------------------------------------------------
Node Name                       IPv4 address            Download Speed
CacheFly                        205.234.175.175         18MB/s
Linode, Tokyo, JP               106.187.96.148          3.0MB/s
Linode, Singapore, SG           139.162.23.4            9.17MB/s
Linode, London, UK              176.58.107.39           6.3MB/s
Linode, Frankfurt, DE           139.162.130.8           3.9MB/s
Linode, Fremont, CA             50.116.14.9             8.4MB/s
Softlayer, Dallas, TX           173.192.68.18           7.30MB/s
Softlayer, Seattle, WA          67.228.112.250          7.8MB/s
Softlayer, Frankfurt, DE        159.122.69.4            7.26MB/s
Softlayer, Singapore, SG        119.81.28.170           3.32MB/s
Softlayer, HongKong, CN         119.81.130.170          2.75MB/s
----------------------------------------------------------------------
```

## 相关阅读

- [gost下载安装配置vps进行端口转发中转加速](https://obvps.com/posts/gost下载安装配置vps进行端口转发中转加速/)
- [AkileCloud US VPS Detailed Review: 4837 Optimized Line + Native IP + Streaming …](https://obvps.com/posts/akilecloud-us-vps-review-4837-optimized-line-native-ip-streaming/)
- [AkileCloud 越南胡志明 VNPT NAT VPS 上新：年付 ¥158.88，动态 IPv4 + 独立 IPv6](https://obvps.com/posts/akilecloud-vnpt-nat-starter-vietnam-vps/)
