# 免费的DNS流媒体解锁服务

AKDNS 是 Akile 提供的免费 DNS 流媒体解锁服务，但手动固定填写单个解锁 DNS 节点时，一旦节点维护或波动就会导致解析中断。通过下方脚本配合 crontab 定时任务每 5 分钟自动拉取最新 AKDNS 列表做并行测速，可自动挑出响应最快的 3 个 DNS 写入系统配置；若所有解锁节点均超时，则自动回退至 DEFAULT_DNS 8.8.8.8 和 1.1.1.1 保障基础联网不断。

## 自动测速并应用最优 AKDNS

脚本运行流程：`拉取最新 AKDNS 列表 → 并行测速 → 选出最快 3 个 DNS → 自动写入生效`，全部超时自动回退 `DEFAULT_DNS(8.8.8.8,1.1.1.1)`。

### 使用方式

1. 先 [注册 akile 账号](https://akile.ai/register?aff_code=a1e2817f-c626-4f0b-b7ba-afce0951a583)。
2. 打开 [AKDNS 控制面板](https://dns.akile.ai/)，添加你自己的 VPS 公网 IP 白名单，并勾选需要解锁的流媒体区域与平台。
3. SSH 登录该台 VPS，执行以下命令下载脚本并写入每 5 分钟巡检一次的定时任务：

```bash
wget --no-check-certificate -O /etc/akdns-auto.sh https://raw.githubusercontent.com/azoway/across/master/akdns/akdns-auto.sh
chmod 755 /etc/akdns-auto.sh
(crontab -l ; echo "*/5 * * * * /etc/akdns-auto.sh") | crontab -
bash /etc/akdns-auto.sh
```

## Auto Speedtest & Apply Best Free Streaming-Unlock DNS

This script automatically fetches the latest Free-Streaming-Unlock AKDNS list, runs parallel DNS speed tests, selects the fastest 3 DNS servers, and applies them automatically. If all DNS servers time out, it falls back to `DEFAULT_DNS(8.8.8.8,1.1.1.1)`.

### Usage

1. [Register an akile account](https://akile.ai/register?aff_code=a1e2817f-c626-4f0b-b7ba-afce0951a583).
2. Add your VPS IP address to the free streaming-unlock DNS panel in the [Control Panel](https://dns.akile.ai/).
3. Run the following commands on your VPS:

```bash
wget --no-check-certificate -O /etc/akdns-auto.sh https://raw.githubusercontent.com/azoway/across/master/akdns/akdns-auto.sh
chmod 755 /etc/akdns-auto.sh
(crontab -l ; echo "*/5 * * * * /etc/akdns-auto.sh") | crontab -
bash /etc/akdns-auto.sh
```

## 相关阅读

- [流媒体解锁服务之Emby体验推荐 - UHD Service超高清影音媒体库](https://obvps.com/posts/流媒体解锁服务之emby体验推荐/)
- [AKDNS - 免费全球流媒体解锁DNS服务](https://obvps.com/posts/akdns免费的流媒体解锁服务/)
- [如何测试VPS是否能完美解锁Netflix流媒体服务](https://obvps.com/posts/如何测试vps是否能完美解锁netflix流媒体服务/)
