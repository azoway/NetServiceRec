# vps使用gist上传代码

在 Debian VPS 终端中安装 gist 命令行工具并写入 GitHub Personal Access Token 后，无需初始化完整 Git 仓库就能通过 gist-paste 命令直接把服务器上的脚本或日志上传到 GitHub Gist，支持设为私有片段、指定文件名与语法高亮后缀、更新已有 Gist 以及输出直链 Raw 地址。

## Debian 安装与 Token 配置

1. 打开 [GitHub Personal Access Tokens 页面](https://github.com/settings/tokens/new) 生成新的 `MY_TOKEN`，权限范围勾选 `gist`。
2. 在 Debian 服务器上通过软件源安装 `gist` 包：

```bash
apt install gist -y
```

3. 收紧文件权限并将申请到的 Token 写入当前用户的 `~/.gist` 凭证文件（将 `MY_TOKEN` 替换为真实字符串）：

```bash
umask 0077 && echo MY_TOKEN > ~/.gist
```

## gist-paste 命令参数说明

Debian 软件源安装的二进制命令名为 `gist-paste`（避免与其他软件包同名冲突），完整参数用法如下：

```bash
Usage: gist-paste [-o|-c|-e] [-p] [-s] [-R] [-d DESC] [-u URL]
                          [--skip-empty] [-P] [-f NAME|-t EXT]* FILE*
       gist-paste --login
       gist-paste [-l|-r]

        --login                      Authenticate gist on this computer.
    -f, --filename [NAME.EXTENSION]  Sets the filename and syntax type.
    -t, --type [EXTENSION]           Sets the file extension and syntax type.
    -p, --private                    Makes your gist private.
        --no-private
    -d, --description DESCRIPTION    Adds a description to your gist.
    -s, --shorten                    Shorten the gist URL using git.io.
    -u, --update [ URL | ID ]        Update an existing gist.
    -c, --copy                       Copy the resulting URL to the clipboard
    -e, --embed                      Copy the embed code for the gist to the clipboard
    -o, --open                       Open the resulting URL in a browser
        --no-open
        --skip-empty                 Skip gisting empty files
    -P, --paste                      Paste from the clipboard to gist
    -R, --raw                        Display raw URL of the new gist
    -l, --list [USER]                List all gists for user
    -r, --read ID [FILENAME]         Read a gist and print out the contents
        --delete [ URL | ID ]        Delete a gist
    -h, --help                       Show this message.
    -v, --version                    Print the version.
```

## 相关阅读

- [vps搭建gogs服务](https://obvps.com/posts/vps搭建gogs服务/)
- [vps服务器必备命令和软件](https://obvps.com/posts/tqdmz7eqlt/)
- [gost下载安装配置vps进行端口转发中转加速](https://obvps.com/posts/gost下载安装配置vps进行端口转发中转加速/)
- [AkileCloud US VPS Detailed Review: 4837 Optimized Line + Native IP + Streaming …](https://obvps.com/posts/akilecloud-us-vps-review-4837-optimized-line-native-ip-streaming/)
- [AkileCloud 越南胡志明 VNPT NAT VPS 上新：年付 ¥158.88，动态 IPv4 + 独立 IPv6](https://obvps.com/posts/akilecloud-vnpt-nat-starter-vietnam-vps/)
