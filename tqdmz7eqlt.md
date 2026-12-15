# vps服务器必备命令和软件

新开通的 Linux VPS 日常管理离不开基础终端命令与常用服务端软件。本文整理 Debian 与 Ubuntu 环境下高频使用的 SSH 远程连接、SCP 跨机文件传输、apt-get 软件包安装、关机重启及系统资源排查命令，并附上 Apache、Nginx、MySQL、PostgreSQL 和 Git 的安装指令供随时备查。

## 常用命令

1. **SSH 远程连接**：Linux 和 macOS 终端可直接执行下面的命令登录 VPS；Windows 环境可配合 [Mobaxterm](https://mobaxterm.mobatek.net/) 或 [Putty](https://www.putty.org/) 连接，注意把端口号和 IP 换成服务商发给你的实际信息。

```bash
ssh -p [端口号] [用户名]@[服务器IP地址]
```

2. **SCP 文件传输**：无需额外搭 FTP 服务，直接走 SSH 通道就能在本地电脑和远程 VPS 之间互传配置文件或备份包（注意 SCP 指定端口用的是大写 `-P`）。

```bash
// 本地文件上传到服务器
scp -P [端口号] [本地文件路径] [用户名]@[服务器IP地址]:[服务器目标路径]

// 服务器文件下载到本地
scp -P [端口号] [用户名]@[服务器IP地址]:[服务器文件路径] [本地目标路径]
```

3. **软件包安装**：Debian 与 Ubuntu 系发行版通过 `apt-get` 安装常用组件。

```bash
sudo apt-get install [软件包名称]
```

4. **关闭与重启服务器**：修改内核参数或维护停机时使用，执行前确认关键业务已保存落盘。

```bash
sudo shutdown -h now // 关闭服务器
sudo shutdown -r now // 重启服务器
```

5. **系统资源排查**：刚拿到新机或遇到卡顿时，用下面四条命令快速看清内核版本、内存余量、磁盘占用和实时高负载进程。

```bash
uname -a // 查看操作系统信息
free -m // 查看内存使用情况
df -h // 查看磁盘使用情况
top // 查看进程使用情况
```

## 常用软件

1. **Web 服务器**：跑静态站、PHP 博客或反向代理最常见的是 Apache 和 Nginx，二选一安装即可，避免同时争抢 `80` 端口。

```bash
sudo apt-get install apache2 // 安装Apache
sudo apt-get install nginx // 安装Nginx
```

2. **关系型数据库**：动态网站与后端服务常配 MySQL 或 PostgreSQL，小内存机器装完记得按实际内存调低缓存占用。

```bash
sudo apt-get install mysql-server // 安装MySQL
sudo apt-get install postgresql // 安装PostgreSQL
```

3. **版本控制工具**：从代码托管平台拉取项目源码或维护配置脚本时先装好 Git。

```bash
sudo apt-get install git
```

## 相关阅读

- [VPS常用一键测试脚本工具汇总集合](https://obvps.com/posts/vps常用一键测试脚本工具汇总集合/)
- [萌咖脚本VPS一键重装系统教程](https://obvps.com/posts/使用萌咔脚本更换vps系统/)
- [gost下载安装配置vps进行端口转发中转加速](https://obvps.com/posts/gost下载安装配置vps进行端口转发中转加速/)
- [AkileCloud US VPS Detailed Review: 4837 Optimized Line + Native IP + Streaming …](https://obvps.com/posts/akilecloud-us-vps-review-4837-optimized-line-native-ip-streaming/)
- [AkileCloud 越南胡志明 VNPT NAT VPS 上新：年付 ¥158.88，动态 IPv4 + 独立 IPv6](https://obvps.com/posts/akilecloud-vnpt-nat-starter-vietnam-vps/)
