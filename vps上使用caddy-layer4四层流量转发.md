# vps上使用caddy layer4四层流量转发

在 Debian 64 位 VPS 上配置 Caddy layer4 四层流量转发，可以通过 TLS SNI 识别在同一监听端口下分流多个域名流量，适合 NAT 机器可用端口较少、商家限制安装常规代理程序、转发至开启 Cloudflare CDN 的域名防止被他人盗用，以及配合搭建 naiveproxy 等场景。

## 适用场景

- 服务器分配的可用端口较少时，通过 SNI 复用单个端口节约配额。
- 商家限制直接运行常见代理软件时，以 Web 服务器形态运行 Caddy 更加稳妥。
- 支持转发到开启 Cloudflare 的 CDN 域名，相比裸 `iptables` 端口转发不容易被扫描盗用。
- 可配合扩展模块搭建 `naiveproxy`。

## 安装 Caddy 并替换 layer4 插件版本

以下流程在 Debian 64 位环境测试。先通过 GitHub API 拉取官方最新 `linux_amd64.deb` 包完成基础服务与 systemd 单元安装：

```bash
trap 'rm -f "$TMPFILE"' EXIT; TMPFILE=$(mktemp) || exit 1
caddyURL="$(wget -qO-  https://api.github.com/repos/caddyserver/caddy/releases | grep -E "browser_download_url.*linux_amd64\.deb" | cut -f4 -d\" | head -n1)"
wget -O $TMPFILE $caddyURL && dpkg -i $TMPFILE
```

官方默认二进制不含 `layer4` 模块，装好基础包后前往 [lxhao61/integrated-examples Releases](https://github.com/lxhao61/integrated-examples/releases) 下载集成 `layer4` 插件的编译版二进制替换系统内的 `caddy` 可执行文件。

## 修改 /etc/caddy/Caddyfile.json 配置

将 `/etc/caddy/Caddyfile.json` 调整为四层转发配置，把示例中的监听端口 `:20143` 以及 `example1.com`、`example2.com` 替换成你自己的实际域名与目标端口：

```json
{
	"admin": {"disabled": true},
	"apps": {
		"layer4": {
			"servers": {
				"example0": {
					"listen": [":20143"],
					"routes": [
						{
							"match": [{"tls": {"sni": ["example1.com"]}}],
							"handle": [
								{
									"handler": "proxy",
									"upstreams": [{"dial": ["example1.com:443"]}]
								}
							]
						},
						{
							"match": [{"tls": {"sni": ["example2.com"]}}],
							"handle": [
								{
									"handler": "proxy",
									"upstreams": [{"dial": ["example2.com:443"]}]
								}
							]
						}
					]
				}
			}
		}
	}
}
```

## 启动服务与参考资料

设置开机自启并重启 Caddy，等待 3 秒后检查运行状态确认监听无报错：

```bash
systemctl enable caddy && systemctl restart caddy && sleep 3 && systemctl status caddy
```

配置模板参考：[azoway/across Caddy 目录](https://github.com/azoway/across/tree/main/caddy)

## 相关阅读

- [Debian使用caddy2搭建Typecho网站](https://obvps.com/posts/debian使用caddy2搭建typecho网站/)
- [gost下载安装配置vps进行端口转发中转加速](https://obvps.com/posts/gost下载安装配置vps进行端口转发中转加速/)
- [Debian安装配置nftables端口转发](https://obvps.com/posts/debian安装配置nftables端口转发/)
- [AkileCloud US VPS Detailed Review: 4837 Optimized Line + Native IP + Streaming …](https://obvps.com/posts/akilecloud-us-vps-review-4837-optimized-line-native-ip-streaming/)
