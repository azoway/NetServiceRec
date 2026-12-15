# debian安装配置nftables端口转发

在 Debian 系统中卸载旧版 iptables 并启用 nftables 后，配合开源 NAT 脚本与纯文本规则文件即可快速部署单端口及连续端口段的四层流量转发，还能通过 crontab 定时任务自动重解析落地域名的动态 IP。

## 卸载 iptables 并启用 nftables

登录需要充当中转机的 Debian 服务器（使用 root 权限），先清理可能冲突的 `iptables` 软件包，再安装并启动 `nftables` 服务：

```bash
apt purge iptables -y
apt install nftables -y; systemctl enable nftables; systemctl restart nftables
```

## 创建转发规则配置文件

新建 `/etc/nft.diy` 规则文件，每行填写一条转发规则，用斜杠分隔三个字段：`本地监听端口/目标远程域名或IP/目标远程端口`，同时支持单端口与端口段映射，按实际中转目标修改后写入：

```bash
cat <<EOF > /etc/nft.diy
20103/bing.com/443
20104-20108/1.1.1.1/443
30000-30108/www.example.com/30000-30108
EOF
```

## 执行脚本加载端口转发

确认 `/etc/nft.diy` 内容无误后，拉取并运行 `nft-nat.sh` 脚本自动生成并下发 NAT 转发链：

```bash
bash <(curl -s https://raw.githubusercontent.com/azoway/across/main/nftables/nft-nat.sh)
```

脚本跑完后可执行 `nft list ruleset` 核对规则表是否已正常加载，并用客户端连接中转机的本地监听端口验证连通。

## 配置定时任务自动更新解析

如果 `/etc/nft.diy` 里填了 DDNS 动态域名，落地机换 IP 后需要重新执行脚本刷新解析结果。可把脚本保存到 `/opt/nft-nat.sh` 并写入 `crontab`，例如每两小时自动重跑一次：

```bash
wget --no-check-certificate -O /opt/nft-nat.sh https://raw.githubusercontent.com/azoway/across/main/nftables/nft-nat.sh
chmod 755 /opt/nft-nat.sh
(crontab -l ; echo "0 */2 * * * /opt/nft-nat.sh") | crontab -
```

## 相关阅读

- [使用nftables配置VPS仅允许Cloudflare IP访问Web端口的完整指南](https://obvps.com/posts/vps服务器配置nftables仅允许cloudflare的ip访问web端口/)
- [Debian使用caddy2搭建Typecho网站](https://obvps.com/posts/debian使用caddy2搭建typecho网站/)
- [gost下载安装配置vps进行端口转发中转加速](https://obvps.com/posts/gost下载安装配置vps进行端口转发中转加速/)
