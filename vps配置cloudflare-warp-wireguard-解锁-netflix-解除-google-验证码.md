# vps配置cloudflare warp wireguard 解锁 netflix 解除 google 验证码

部分海外 VPS 的原生 IP 被 Netflix 识别为代理，或者访问 Google 搜索时频繁触发人机验证码。通过在 VPS 上安装 WireGuard 接入 Cloudflare WARP 获取 IPv6 出口，再配合 Xray 路由规则将 Netflix 与 Google 域名流量定向走 IPv6 出口，可以在保留原有 IPv4 连接不变的前提下解决解锁与验证码问题。

## 1. Cloudflare WARP 注册（可跳过）

- 访问 [warp.plus/EmoCb](https://warp.plus/EmoCb) 可下载客户端注册安装，获取 `LICENSE_KEY` 供后续在 VPS 上绑定使用。
- 如果还需要刷取 WARP+ 流量，可参考 [mixool WireGuard 脚本](https://github.com/mixool/across/tree/master/wireguard)；不过单纯用来解锁 Netflix 和解除 Google 验证码时，免费版无限流量的实际效果与 WARP+ 一致，直接跳过注册步骤用免费账户即可。

## 2. 使用 wgcf 生成 WireGuard 配置

通过开源工具 [ViRb3/wgcf](https://github.com/ViRb3/wgcf) 注册免费账户并生成标准 WireGuard 配置文件：

```bash
wget -O /usr/bin/wgcf https://github.com/ViRb3/wgcf/releases/download/v2.2.2/wgcf_2.2.2_linux_amd64
chmod +x /usr/bin/wgcf
wgcf register
wgcf generate
```

生成的 `wgcf-profile.conf` 默认包含 IPv4 和 IPv6 两条全局路由规则。只接管 IPv6 时删掉 `AllowedIPs = 0.0.0.0/0`，只接管 IPv4 时删掉 `AllowedIPs = ::/0`；流媒体解锁与避开 Google 验证码一般走 IPv6 分流最稳妥，直接删掉 `AllowedIPs = 0.0.0.0/0` 这一行避免接管 SSH 的 IPv4 默认路由：

```bash
sed -i "s/AllowedIPs = 0.0.0.0\/0//" wgcf-profile.conf
```

## 3. 安装并启动 WireGuard

如果机器系统内核较旧，可以先用脚本更换支持 WireGuard 的 cloud 内核并开启 BBR：

```bash
bash <(curl -s https://raw.githubusercontent.com/azoway/across/main/kvmbbr/bbr.sh) cloud
```

内核支持后直接通过 `apt` 安装 WireGuard 与 `resolvconf`：

```bash
apt update
apt install wireguard resolvconf -y
```

将上一步处理好的配置文件写入 `/etc/wireguard/wgcf.conf`：

```bash
cat wgcf-profile.conf >/etc/wireguard/wgcf.conf
```

常用启停与状态检查命令：

- 启动接口：`wg-quick up wgcf`
- 关闭接口：`wg-quick down wgcf`
- 查看握手与流量状态：`wg`

## 4. 配置 Xray 路由分流规则

编辑 `/usr/local/etc/xray/config.json`，在 `outbounds` 中新增一条强制走 IPv6 的 `directv6` 出口，并在 `routing` 里把 `geosite:netflix` 和 `geosite:google` 指向 `directv6`，保存后重启 Xray 服务即可生效：

```json
"outbounds": 
	[
		{"protocol": "freedom","tag": "direct","settings": {}},
		{"protocol": "freedom","tag": "directv6","settings": {"domainStrategy": "UseIPv6"}}
	],

	"routing": 
	{
		"rules": 
		[
			{"type": "field","outboundTag": "directv6","domain": ["geosite:netflix","geosite:google"]}
		]
	}
```

## 相关阅读

- [如何测试VPS是否能完美解锁Netflix流媒体服务](https://obvps.com/posts/如何测试vps是否能完美解锁netflix流媒体服务/)
- [2024最新香港VPS推荐 - 最佳流媒体解锁服务器(Netflix/Disney+/ChatGPT)](https://obvps.com/posts/香港流媒体解锁vps推荐/)
- [2025年最新日本流媒体解锁VPS推荐 - 看Netflix/Disney+/ChatGPT首选](https://obvps.com/posts/日本流媒体解锁vps推荐/)
