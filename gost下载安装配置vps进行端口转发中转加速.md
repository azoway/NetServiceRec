# gost下载安装配置vps进行端口转发中转加速

GOST 从 2.1 版本开始支持端口转发，可在 Linux 中转 VPS 上把指定监听端口的流量直接转发到远端落地服务器。本文整理手动拉取最新版二进制文件、测试 TCP 转发、编写 systemd 服务开机自启以及一键脚本部署的完整命令。

## 手动下载安装与配置自启

1. 获取最新版本 `gost` 下载地址：

```bash
URL="$(wget -qO- https://api.github.com/repos/ginuerzh/gost/releases/latest | grep -E "browser_download_url.*gost-linux-amd64" | cut -f4 -d\")"
```

2. 删除旧版二进制文件：

```bash
rm -rf /usr/bin/gost
```

3. 下载最新版本解压到 `/usr/bin/gost` 并赋予执行权限：

```bash
wget -O - $URL | gzip -d > /usr/bin/gost && chmod +x /usr/bin/gost
```

4. 前台试运行端口转发（例如将中转机的 `12345` 端口 TCP 流量转发到落地 VPS `1.1.1.1` 的 `54321` 端口）：

```bash
/usr/bin/gost -L=tcp://:12345/1.1.1.1:54321
```

5. 创建 `/etc/systemd/system/gost.service` 守护进程文件：

```bash
cat <<EOF > /etc/systemd/system/gost.service
[Unit]
Description=gost
[Service]
ExecStart=/usr/bin/gost -L=tcp://:12345/1.1.1.1:54321
Restart=always
User=root
[Install]
WantedBy=multi-user.target
EOF
```

6. 启用 `gost.service` 开机自启并查看运行状态：

```bash
systemctl enable gost.service && systemctl daemon-reload && systemctl restart gost.service && systemctl status gost
```

## 一键脚本快速部署

不想分步手动配置时，可以直接在中转机执行一键脚本完成安装与转发规则写入，前面的手动步骤均可跳过：

```bash
bash <(curl -s https://raw.githubusercontent.com/azoway/across/main/gost/gost.sh) -L=tcp://:12345/1.1.1.1:54321
```

## 相关阅读

- [TierHive NAT VPS 推荐：新加坡最便宜的服务器 + Alpine + GOST SOCKS5](https://obvps.com/posts/tierhive-vps推荐与alpine-gost搭建/)
- [德国BGP服务器VPS推荐 - 高速稳定德国服务器 | 2025年最新配置指南](https://obvps.com/posts/德国bgp服务器vps推荐/)
- [使用nftables配置VPS仅允许Cloudflare IP访问Web端口的完整指南](https://obvps.com/posts/vps服务器配置nftables仅允许cloudflare的ip访问web端口/)
