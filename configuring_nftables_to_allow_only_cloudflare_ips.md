# Complete Guide: Configuring nftables to Allow Only Cloudflare IPs for Web Access

Restricting ports 80 and 443 to official Cloudflare IPv4 ranges stops scanners and attackers from bypassing your CDN proxy to hit the origin VPS IP directly. On Debian and Ubuntu servers, an automated nftables ruleset keeps SSH open on port 22, rate-limits ICMP ping traffic against DoS abuse, and drops direct non-Cloudflare requests to your web server.

## Prerequisites

- A Linux VPS running Debian, Ubuntu, or another distribution with nftables support
- Root or sudo shell privileges (keep an active SSH session open while testing firewall changes)
- Your domain already proxied (orange-clouded) through Cloudflare CDN

## Quick Deployment

### 1. Install Required Packages

Run the following command on your origin VPS to install `curl` and `nftables`:

```bash
apt update && apt install curl nftables -y
```

### 2. Apply the Cloudflare Whitelist Ruleset

Execute the deployment script to fetch Cloudflare's current IPv4 list and load the pre-configured nftables rules:

```bash
bash <(curl -s https://raw.githubusercontent.com/azoway/across/main/nftables/nft-cloudflare.sh)
```

## What the Default Ruleset Configures

Running `nft-cloudflare.sh` sets up four core behaviors on the host firewall:

- Permits inbound SSH connections (port 22) from any source IP so you do not lock yourself out of remote administration.
- Restricts inbound HTTP and HTTPS traffic (ports 80 and 443) strictly to Cloudflare's published IPv4 CIDR blocks.
- Applies ICMP (ping) rate limiting to mitigate basic ping flood and DoS probes.
- Pulls Cloudflare's live IPv4 list at execution time rather than relying on hardcoded static ranges.

## Customizing Rules and Adding IPv6

Before applying the script on servers with custom SSH ports, internal monitoring agents, or dual-stack listeners, review and edit the [nftables cloudflare script](https://github.com/azoway/across/blob/main/nftables/nft-cloudflare.sh) first:

1. Download the script locally instead of piping it straight to bash if you run SSH on a non-standard port—update port 22 to match your `sshd_config` before loading the ruleset.
2. Add extra trusted management or uptime-monitor IPs to the whitelist set if external probes connect directly to the origin rather than through Cloudflare.
3. Note that the default script covers Cloudflare IPv4 ranges only; dual-stack origins serving AAAA records or IPv6 listeners should incorporate Cloudflare's IPv6 ranges from https://www.cloudflare.com/ips/ as well.

## Verification and Troubleshooting

After executing the script, verify that the service is active and the whitelist set loaded properly:

```bash
systemctl status nftables
nft list ruleset
```

If legitimate visitors receive 522 Connection Timed Out errors through Cloudflare or your origin becomes unreachable on web ports, check three common causes:

1. Confirm `nftables` is enabled and no conflicting legacy `iptables` / `ufw` rules are overriding packet filtering.
2. Ensure your server can reach `cloudflare.com` outbound over HTTPS when fetching the IP range list—an empty IP set will block all port 80/443 traffic.
3. Re-run or schedule periodic updates of the ruleset whenever Cloudflare announces changes to its edge IP blocks, and keep a backup copy of `/etc/nftables.conf` before editing custom chains.

## Related Reading

- [debian安装配置nftables端口转发](https://obvps.com/posts/debian安装配置nftables端口转发/)
- [使用nftables配置VPS仅允许Cloudflare IP访问Web端口的完整指南](https://obvps.com/posts/vps服务器配置nftables仅允许cloudflare的ip访问web端口/)
