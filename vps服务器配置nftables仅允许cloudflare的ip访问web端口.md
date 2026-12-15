# 使用nftables配置VPS仅允许Cloudflare IP访问Web端口的完整指南

网站接入 Cloudflare CDN 后，如果源站 VPS 的 80 和 443 端口仍然对全网放行，扫描器拿到源站真实 IP 就能绕过 CDN 防护直接打向 Web 服务。利用 nftables 加载 Cloudflare 官方 IPv4 地址段，只放行来自 Cloudflare 节点的 Web 流量并保留 SSH 22 端口正常登录，可以从防火墙层拦截绕过 CDN 的直接访问。

## 前提条件

- 运行 Linux 的 VPS 服务器（如 Ubuntu、Debian 等）
- 具备 root 或 sudo 权限，熟悉基本命令行操作
- 域名已接入 Cloudflare CDN 并开启代理（橙色云朵）

## 快速部署方法

### 1. 安装必要组件

先更新软件源并安装 `curl` 与 `nftables`：

```bash
apt update && apt install curl nftables -y
```

### 2. 部署防火墙规则

执行预置脚本自动拉取 Cloudflare IPv4 列表并写入 `nftables` 规则：

```bash
bash <(curl -s https://raw.githubusercontent.com/azoway/across/main/nftables/nft-cloudflare.sh)
```

## 默认规则说明与自定义

脚本执行后默认按以下策略放行和限流：

- 允许任意 IP 访问 SSH 端口（默认 22 端口）
- 仅允许 Cloudflare 的 IPv4 地址段访问 Web 端口（默认 80 和 443 端口）
- 限制 ICMP（ping）请求速率，缓解基础 DoS 洪泛冲击
- 自动拉取并加载最新的 Cloudflare 官方 IPv4 地址列表

如果源站改过 SSH 端口、跑了非标 Web 端口，或者需要额外放行自用监控机器的固定 IP，不要直接跑默认脚本覆盖。可以先查看 [nftables Cloudflare 脚本源码](https://github.com/azoway/across/blob/main/nftables/nft-cloudflare.sh) 下载到本地，核对 [Cloudflare 官方 IP 地址列表](https://www.cloudflare.com/ips/) 后按需修改端口与白名单规则；默认脚本仅包含 IPv4 地址段，源站启用了 IPv6 回源的还需补齐 Cloudflare IPv6 网段规则。

## 故障排查与维护注意事项

规则部署后若网站打不开或连不上机器，先检查 `nftables` 服务运行状态与当前规则集是否正常加载，再确认 VPS 本机能否正常拉取 Cloudflare 的 IP 列表地址。由于 Cloudflare 偶尔会增减边缘节点网段，日常运维中建议定期更新防火墙里的 IP 集合、关注源站 Web 访问日志，并保持系统与软件包更新。

## 相关阅读

- [gost下载安装配置vps进行端口转发中转加速](https://obvps.com/posts/gost下载安装配置vps进行端口转发中转加速/)
- [德国BGP服务器VPS推荐 - 高速稳定德国服务器 | 2025年最新配置指南](https://obvps.com/posts/德国bgp服务器vps推荐/)
- [debian安装配置nftables端口转发](https://obvps.com/posts/debian安装配置nftables端口转发/)
