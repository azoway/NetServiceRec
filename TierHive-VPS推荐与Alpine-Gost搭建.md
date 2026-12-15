# TierHive NAT VPS 推荐：新加坡最便宜的服务器 + Alpine + GOST SOCKS5

TierHive 是一家采用 NAT 架构、按小时计费的海外 VPS 平台，新加坡节点最小规格 128 MB 内存配 1 GB NVMe 硬盘折合月成本仅约 0.1 美元量级。本文记录在该机型上装好 Alpine Linux、挂载 256 MB swap，并用 GOST v3 搭建 SOCKS5 代理与 OpenRC 后台自启的完整步骤，适合想低成本留一个新加坡轻量出口且熟悉面板端口转发的玩家。

## TierHive 平台特点与实测配置

[TierHive](https://tierhive.com/r/3CF119212CF2) 主打 **NAT 架构 + 按小时计费**：实例不带独立公网 IPv4，入站连接统一在控制台配置端口转发，账号侧同时提供 **/24 私网** 与跨机房 mesh 组网，面板里还集成了 HAProxy、SSL、邮件中继、数据库卸载与网络盘等配套功能。

本文测试机选在 **新加坡节点**（底层与 **OVH** 相关，具体以控制台显示为准），开的是最低配 **128 MB 内存 + 1 GB NVMe**，系统选 **Alpine Linux**，手动补上 **256 MB swap** 后跑 **GOST** 的 **SOCKS5** 服务，长期常驻很稳，按小时账单折算下来每月只需 **0.1 美元量级**。

## 注册与机型选择

1. 打开 [TierHive 注册页面](https://tierhive.com/r/3CF119212CF2) 开通账号（小额试用额度或最低充值约 $3 等试用政策以官网为准）。
2. 新建实例时地域选 **Singapore**，系统镜像选 **Alpine**，硬件规格挑 **128M / 1G** 起步档。
3. 记住 NAT 机的网络边界：凡是需要从公网连入的端口，都得先去控制面板添加端口转发规则；如果 SOCKS5 只通过内网 mesh 或 SSH 隧道调用，不暴露公网端口反而更省心。

## Alpine 基础与 256 MB Swap

### 创建固定 256 MB 的 swap 文件

跑「Gost + 小内存 VPS」这套组合时，**128 MB 内存强烈建议先挂 swap**，防止拉包或突发连接直接触发 OOM。下面在 Alpine 上创建固定的 **256 MB** 交换文件并写入开机挂载：

```sh
dd if=/dev/zero of=/swapfile bs=1M count=256 status=progress
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
grep -q '/swapfile' /etc/fstab || echo '/swapfile none swap sw 0 0' >> /etc/fstab
```

如果不想内核太积极地「过早换出」内存页，可以把 `swappiness` 压到 30～60 之间（这里设 40）：

```sh
echo 'vm.swappiness=40' >> /etc/sysctl.conf
sysctl -p
```

跑完验证内存与 swap 是否生效，顺带更新软件源索引：

```sh
free -h
swapon --show
apk update
```

## 安装与配置 GOST v3

### 1. 查看架构并下载二进制

先确认机器 CPU 架构：

```sh
uname -m
# x86_64 → amd64；aarch64 → arm64
```

对照 [go-gost/gost Releases](https://github.com/go-gost/gost/releases) 下载匹配的 **linux_amd64** 或 **linux_arm64** 压缩包。下面以 **v3.2.6** 为例（若官方已发新版，替换 URL 里的版本号即可）：

```sh
cd /usr/local/bin
# x86_64
curl -fL -o gost.tgz 'https://github.com/go-gost/gost/releases/download/v3.2.6/gost_3.2.6_linux_amd64.tar.gz'
# 若 CPU 较新可选用 amd64v3 构建（不存在则退回上一行）
# curl -fL -o gost.tgz 'https://github.com/go-gost/gost/releases/download/v3.2.6/gost_3.2.6_linux_amd64v3.tar.gz'
# aarch64 示例：
# curl -fL -o gost.tgz 'https://github.com/go-gost/gost/releases/download/v3.2.6/gost_3.2.6_linux_arm64.tar.gz'

tar -xzf gost.tgz
chmod +x gost
./gost -V
```

### 2. 编写 YAML 配置文件

GOST v3 推荐直接用 YAML 管理监听与认证。新建配置目录与文件：

```sh
mkdir -p /etc/gost
vi /etc/gost/config.yaml
```

**示例 A：带账号密码认证的 SOCKS5（监听全接口，配合 TierHive 面板转发端口对外提供服务）**

```yaml
services:
  - name: socks5
    addr: ":1080"
    handler:
      type: socks5
      auth:
        auths:
          - username: "你的用户名"
            password: "强密码请自行更换"
    listener:
      type: tcp
```

**示例 B：仅监听本机回环地址（配合 SSH `-D`、VPN 或私网隧道访问，不暴露公网）**

```yaml
services:
  - name: socks5-local
    addr: "127.0.0.1:1080"
    handler:
      type: socks5
    listener:
      type: tcp
```

先在前台跑一次，确认语法和端口没报错再挂后台服务：

```sh
/usr/local/bin/gost -C /etc/gost/config.yaml
```

客户端按监听模式填 `服务器公网IP:面板外部转发端口` 或 `127.0.0.1:1080` 测试连通即可。

### 3. 配置 OpenRC 开机常驻

Alpine 默认采用 OpenRC 管理进程，按「配置完成后交给 init」的惯例新建服务脚本：

```sh
vi /etc/init.d/gost
```

写入以下内容（核对二进制路径与配置文件路径一致）：

```sh
#!/sbin/openrc-run

name="gost"
description="GO Simple Tunnel"
command="/usr/local/bin/gost"
command_args="-C /etc/gost/config.yaml"
command_background="yes"
pidfile="/run/${RC_SVCNAME}.pid"

depend() {
    need net
}
```

赋予执行权限并加入默认运行级别启动：

```sh
chmod +x /etc/init.d/gost
rc-update add gost default
rc-service gost start
rc-service gost status
```

## 安全与计费注意事项

只要把 SOCKS5 端口通过 TierHive 面板映射到公网，就**必须启用强用户名密码认证**，否则很快会被全网扫描器扫出来当肉鸡滥用；仅自用时优先走本机回环加 SSH 隧道，同时遵守服务商 AUP 条款。计费方面，TierHive 虽然按小时扣费，但社区里运营方曾说明过**单次实例最短按 1 小时计费**等规则，频繁销毁重建同样会滚出账单，建议在单台实例里把配置调通后再长期挂机。

- [TierHive 官网注册入口](https://tierhive.com/r/3CF119212CF2)

## 相关阅读

- [AkileCloud SOCKS5代理服务推荐](https://obvps.com/posts/akilecloud-socks5代理服务推荐/)
- [gost下载安装配置vps进行端口转发中转加速](https://obvps.com/posts/gost下载安装配置vps进行端口转发中转加速/)
- [AkileCloud新春促销套餐：日本JPBase与新加坡SGBase流媒体解锁VPS推荐](https://obvps.com/posts/akilecloud新春促销套餐/)
- [2025新加坡流媒体解锁VPS推荐指南 | Singapore VPS Guide 2025](https://obvps.com/posts/新加坡流媒体解锁vps推荐/)
