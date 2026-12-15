# 萌咖脚本VPS一键重装系统教程 2025版 (Debian/Ubuntu/CentOS 全系统支持)

当 VPS 控制面板没有提供所需的 Linux 发行版镜像，或者想绕开商家预装组件直接换成纯净版 Debian、Ubuntu、CentOS 时，可以在 SSH 中运行 MoeClub（萌咖）InstallNET.sh 网络重装脚本。脚本支持 32/64 位系统选择、自定义 root 密码、切换阿里云/腾讯云/网易 163 等国内外镜像源，也能在无 DHCP 环境下手动指定静态 IP、网关与子网掩码。

## 适用环境与准备事项

该脚本兼容 KVM、XEN、VMware 等主流虚拟化架构及大多数常见 VPS 商家，支持 DHCP 自动配网与静态 IP 写入；部分 OpenVZ 架构因共享母机内核不支持网络重装。

由于一键 DD/网络重装会格式化整个系统盘，执行命令前务必先备份机器上的业务数据与关键配置文件，并提前记录好当前网卡的 IP 地址、默认网关与子网掩码，以防无 DHCP 的母机重装后失联。

## 重装命令

注意将下方示例命令中的 `'MyPassword123..'` 替换为你自己的强密码后再执行。

### 1. 海外服务器通用版本

海外机房默认直接拉取官方源重装 Debian 12 64 位系统：

```bash
bash <(curl -s https://raw.githubusercontent.com/MoeClub/Note/refs/heads/master/InstallNET.sh) -d 12 -v 64 -p 'MyPassword123..' -a
```

### 2. 国内服务器推荐版本

国内云服务器直连海外默认源速度较慢，建议通过 `--mirror` 参数指定就近国内镜像源。

#### 2.1 阿里云源（推荐国内阿里云服务器使用）

```bash
bash <(curl -s https://raw.githubusercontent.com/MoeClub/Note/refs/heads/master/InstallNET.sh) -d 12 -v 64 -p 'MyPassword123..' -a --mirror 'http://mirrors.aliyun.com/debian/'
```

#### 2.2 腾讯云源（推荐国内腾讯云服务器使用）

```bash
bash <(curl -s https://raw.githubusercontent.com/MoeClub/Note/refs/heads/master/InstallNET.sh) -d 12 -v 64 -p 'MyPassword123..' -a --mirror 'http://mirrors.cloud.tencent.com/debian/'
```

#### 2.3 网易 163 源（推荐国内其他服务器使用）

```bash
bash <(curl -s https://raw.githubusercontent.com/MoeClub/Note/refs/heads/master/InstallNET.sh) -d 12 -v 64 -p 'MyPassword123..' -a --mirror 'http://mirrors.163.com/debian/'
```

### 3. 高级配置（自定义网络设置）

母机未开启 DHCP 或采用静态路由分配时，需手动追加 IP、网关与子网掩码参数：

```bash
bash <(curl -s https://raw.githubusercontent.com/MoeClub/Note/refs/heads/master/InstallNET.sh) -d 12 -v 64 -p 'MyPassword123..' -a --mirror 'http://mirrors.163.com/debian/' --ip-addr 192.168.1.34 --ip-gate 192.168.1.1 --ip-mask 255.255.255.0
```

## 参数详解

| 参数 | 说明 | 示例 |
|------|------|------|
| `-d` | 指定系统版本 | `-d 12` 安装 Debian 12 |
| `-u` | 指定 Ubuntu 版本 | `-u 20.04` 安装 Ubuntu 20.04 |
| `-c` | 指定 CentOS 版本 | `-c 7` 安装 CentOS 7 |
| `-v` | 系统位数 | `-v 64` 使用 64 位系统 |
| `-p` | root 密码 | `-p 'MyPassword123..'` |
| `-a` | 自动安装模式 | `-a` |
| `--mirror` | 指定镜像源 | `--mirror 'http://mirrors.aliyun.com/debian/'` |
| `--ip-addr` | 指定 IP 地址 | `--ip-addr 192.168.1.34` |
| `--ip-gate` | 指定默认网关 | `--ip-gate 192.168.1.1` |
| `--ip-mask` | 指定子网掩码 | `--ip-mask 255.255.255.0` |

## 常见问题解决

### 1. 网络配置 interfaces 报错

运行脚本前如果系统报 `interfaces` 相关依赖错误，先重装 `ifupdown` 组件再执行脚本：

```bash
sudo apt-get update
sudo apt-get autoremove --purge ifupdown
sudo apt-get install ifupdown
```

### 2. 脚本拉取或证书校验失败

部分精简镜像缺少 CA 证书或 `curl` 管道执行失败时，改用 `wget` 跳过证书校验下载到本地再运行：

```bash
wget --no-check-certificate -qO InstallNET.sh 'https://raw.githubusercontent.com/MoeClub/Note/refs/heads/master/InstallNET.sh' && bash InstallNET.sh -d 12 -v 64 -p 'MyPassword123..' -a
```

## 安装后安全加固建议

脚本回车后机器会自动重启进入自动安装流程，通常等待数分钟至十余分钟即可用新密码重新连上 SSH。首次登录后，若安装时用了临时简单密码，应立即改为至少 12 位、同时包含大小写字母、数字与特殊符号的强密码，随后更新系统软件包、配置防火墙放行策略并停用无用常驻服务。

## 相关阅读

- [解决KVM构架的NAT型VPS在Debian系统下IPV6连接问题](https://obvps.com/posts/解决kvm构架的nat型vps在debian系统下ipv6连接问题/)
- [oracle甲骨文免费vps重装系统](https://obvps.com/posts/oracle甲骨文免费vps重装系统/)
- [VPS常用一键测试脚本工具汇总集合](https://obvps.com/posts/vps常用一键测试脚本工具汇总集合/)
