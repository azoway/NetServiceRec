# oracle甲骨文免费vps重装系统

甲骨文云（Oracle Cloud）永久免费 VPS 直接在原机跑一键重装脚本一旦网卡配置或引导出错，很容易直接失联变砖。更稳妥的救砖与重装思路是临时新建一台按量付费实例 A 做好干净系统镜像，再把待重装免费实例 B 的引导卷分离挂载到实例 A 上整盘写入，验证启动正常后销毁付费实例 A 及其引导卷即可。

## 1. 新建临时付费实例 A 并完成 DD 重装

为避免混淆操作对象，下文将临时新建的按量付费机器称为**实例 A**，将需要重装系统的永久免费机器称为**实例 B**。在甲骨文云后台与实例 B 同一可用区创建按量付费实例 A 时，可在高级选项粘贴以下 `cloud-init` 启动脚本，直接开启 `root` 密码登录（请将示例密码 `qwerasdfzxcv` 改为你自己的强密码）：

```bash
#!/bin/bash
echo root:qwerasdfzxcv |sudo chpasswd root
sudo sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin yes/g' /etc/ssh/sshd_config;
sudo sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication yes/g' /etc/ssh/sshd_config;
sudo reboot
```

SSH 登录**实例 A** 后，执行萌咔一键 DD 脚本将实例 A 重装为目标纯净系统（脚本参数与用法见站内 [使用萌咔脚本更换VPS系统](https://obvps.com/posts/使用萌咔脚本更换vps系统/)）。若 Debian/Ubuntu 环境执行 DD 脚本报 `interfaces` 网卡配置错误，先在实例 A 上重装 `ifupdown` 再跑脚本：

```bash
sudo apt-get autoremove --purge ifupdown; sudo apt-get install ifupdown
```

## 2. 停止免费实例 B 并把引导卷挂载到实例 A

等实例 A 重装完毕且能用新系统正常 SSH 登录后，打开甲骨文云控制台进入**实例 B** 详情页，点击**停止（Stop）**——切记是停止关机，绝对不要点「终止（Terminate）」，否则免费实例会被彻底销毁且难以重新开出同区域库存。

实例 B 完全停止后，在左下角「引导卷（Boot Volume）」处分离实例 B 的引导卷；随后切到**实例 A** 详情页的「附加的块存储卷」，把刚才分离出来的实例 B 引导卷以读写方式附加到实例 A，并复制控制台弹出的 iSCSI 连接命令到**实例 A 的 SSH 终端**执行。挂载成功后，在实例 A 上运行 `fdisk -l` 核对磁盘列表，确认能同时看到 `/dev/sda` 与 `/dev/sdb` 共 2个 卷。

## 3. 在实例 A 上用 pv 或 dd 克隆引导卷

确认 `/dev/sda` 是实例 A 当前运行的新系统盘、`/dev/sdb` 是刚挂上来的实例 B 引导卷后，在**实例 A** 上任选下面一条命令把整块引导卷镜像写入 `/dev/sdb`：

```bash
pv < /dev/sda > /dev/sdb
```

若系统未安装 `pv`（`apt install -y pv` 可装，带实时速率和进度条，速度更直观），也可直接用系统自带的 `dd` 命令：

```bash
dd if=/dev/sda of=/dev/sdb
```

命令跑完且无报错返回提示符后，执行一次 `sync` 确保缓存落盘。

## 4. 挂回引导卷并启动实例 B 验证

回到甲骨文云控制台，先在实例 A 页面执行 iSCSI 断开命令并分离实例 B 的引导卷，再切回**实例 B** 页面将该引导卷重新挂回为引导卷并开机启动。待状态变为运行中后，用**实例 A 重装时设置的 root 账号与密码**直接 SSH 连接实例 B 的公网 IP，能正常登录即代表重装完成。

## 5. 销毁临时付费实例 A 防止持续计费

确认免费实例 B 网络与 SSH 完全正常后，回到控制台点击**终止（Terminate）**付费实例 A。弹窗确认时**务必勾选「永久删除附加的引导卷」**，否则残留的块存储卷仍会按容量持续扣费。

## 参考资料与相关阅读

外部参考：
- `https://dxz.plus/posts/oracle/`
- `https://www.hostloc.com/thread-725006-1-1.html`

相关阅读：
- [萌咖脚本VPS一键重装系统教程 2025版 (Debian/Ubuntu/CentOS 全系统支持)](https://obvps.com/posts/使用萌咔脚本更换vps系统/)
- [VPS常用一键测试脚本工具汇总集合](https://obvps.com/posts/vps常用一键测试脚本工具汇总集合/)
- [gost下载安装配置vps进行端口转发中转加速](https://obvps.com/posts/gost下载安装配置vps进行端口转发中转加速/)
- [AkileCloud US VPS Detailed Review: 4837 Optimized Line + Native IP + Streaming …](https://obvps.com/posts/akilecloud-us-vps-review-4837-optimized-line-native-ip-streaming/)
