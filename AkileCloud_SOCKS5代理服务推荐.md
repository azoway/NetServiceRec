# AkileCloud SOCKS5代理服务推荐

AkileCloud 面向旗下常规 VPS 用户免费提供多地区 SOCKS5 代理节点，覆盖香港、日本、韩国、台湾、新加坡、美国、英国、德国 8 个地区的随机 IPv6 出口，以及日本 SoftBank、日本 KDDI 和台湾 HINET 特定运营商线路。适合需要给现有 AkileCloud 机器补充特定地区出口或运营商路由的用户；动态 IP 及 NAT 机型无法接入。

#AkileCloud #SOCKS5 #代理服务

## 适用范围与使用限制

这组 SOCKS5 节点不是对外公开的公共代理，接入前必须看清三条硬限制：

- 仅支持 AKILECLOUD 旗下常规独立 IP VPS 调用，动态 IP 机型与 NAT 机型均不包含在支持范围内。
- 标注为 RANDOMIPV6 的 8 个地区节点仅支持访问目标为 IPv6 的网站，不支持纯 IPv4 站点连接。
- 日本 SoftBank、日本 KDDI 与台湾 HINET 三个特定运营商节点端口号互不相同（分别为 58888、59999 和 588），填配置时注意核对端口。

## SOCKS5 节点列表

### IPv6 随机 IP 服务（RANDOMIPV6）

> 注意：RANDOMIPV6 仅支持访问 IPv6 网站，不支持 IPv4 网站。

#### 香港节点
```text
socks://akilecloud:akilecloud@45.8.186.151:58888
```

#### 日本节点
```text
socks://akilecloud:akilecloud@203.10.99.23:58888
```

#### 韩国节点
```text
socks://akilecloud:akilecloud@141.11.131.253:58888
```

#### 台湾节点
```text
socks://akilecloud:akilecloud@45.207.158.22:58888
```

#### 新加坡节点
```text
socks://akilecloud:akilecloud@104.192.92.63:58888
```

#### 美国节点
```text
socks://akilecloud:akilecloud@154.83.90.2:58888
```

#### 英国节点
```text
socks://akilecloud:akilecloud@212.135.39.2:58888
```

#### 德国节点
```text
socks://akilecloud:akilecloud@45.196.222.2:58888
```

### 特定运营商线路服务

#### 日本 SoftBank 线路
```text
socks://akilecloud:akilecloud@141.11.131.205:58888
```

#### 日本 KDDI 线路
```text
socks://akilecloud:akilecloud@141.11.131.205:59999
```

#### 台湾 HINET 线路
```text
socks://akilecloud:akilecloud@45.207.158.220:588
```

## 客户端配置方法

在支持上游链式代理的工具（如 Clash、V2Ray、Shadowsocks 等）部署在 AkileCloud VPS 上时，将出站协议设为 SOCKS5 并填入对应节点参数即可：

1. 在代理程序的出站（Outbound）配置中选择 SOCKS5 协议类型。
2. 填入所选节点的服务器地址与端口（例如香港节点为 `45.8.186.151`、端口 `58888`）。
3. 用户名与密码统一填写 `akilecloud`。
4. 保存配置重载服务，按目标站点是双栈还是纯 IPv6 验证连通性，并定期检查上游节点在线状态。

## 官方购买入口

尚未持有符合条件的 AkileCloud 独立 IP 机器，可前往官方页面注册选购：

[访问 AkileCloud 官网与商店](https://akile.ai/register?aff_code=a1e2817f-c626-4f0b-b7ba-afce0951a583)

## 相关阅读

- [TierHive NAT VPS 推荐：新加坡最便宜的服务器 + Alpine + GOST SOCKS5](https://obvps.com/posts/tierhive-vps推荐与alpine-gost搭建/)
- [Akile CDN 服务推荐：AKCDN 流量转发套餐怎么选](https://obvps.com/posts/cdn中转服务推荐akile/)
- [AkileCloud新春促销套餐：日本JPBase与新加坡SGBase流媒体解锁VPS推荐](https://obvps.com/posts/akilecloud新春促销套餐/)
