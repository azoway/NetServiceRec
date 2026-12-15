# Debian使用caddy2搭建Typecho网站

在 Debian 系统上使用 Caddy2 配合 PHP-FPM 与 SQLite3 搭建 Typecho 博客，无需额外部署独立数据库服务。通过替换为带 Cloudflare DNS 模块的 Caddy2 二进制文件并配置专用权限令牌，可直接完成自动 TLS 证书签发与站点部署。

## Typecho 安装与数据备份迁移

- 数据备份和迁移：使用 `tar` 和 `lrzsz` 打包迁移 `/var/www/typecho/usr` 目录下的所有文件。
- 安装运行所需的 PHP 与 SQLite3 组件：

```bash
apt install php-cgi php-fpm php-curl php-gd php-mbstring php-xml php-sqlite3 sqlite3 -y
```

- 下载并解压 Typecho 网站程序文件，配置目录权限：

```bash
    wget -O /tmp/typecho.tar.gz https://github.com/typecho/typecho/releases/download/v1.1-17.10.30-release/1.1.17.10.30.-release.tar.gz
    [[ ! -d "/var/www/typecho" ]] && mkdir -p /var/www/typecho || rm -rf /var/www/typecho/*
    tar zxvf /tmp/typecho.tar.gz -C /var/www/typecho/ && mv /var/www/typecho/build/* /var/www/typecho
    rm -rf /tmp/typecho.tar.gz /var/www/typecho/build
    chmod -Rf 755 /var/www/typecho/* 
    chown www-data:www-data -R /var/www/typecho/* 
```

## 安装 Caddy2 并接入 Cloudflare DNS 与 CDN

先通过软件源安装基础版 Caddy2：

```bash
    apt update && apt install apt-transport-https ca-certificates -y
    rm -rf /etc/apt/sources.list.d/caddy-fury.list
    echo "deb [trusted=yes] https://apt.fury.io/caddy/ /" | tee -a /etc/apt/sources.list.d/caddy-fury.list
    apt update && apt install caddy -y
```

将默认 `/usr/bin/caddy` 替换为包含 `cloudflare.dns` 模块的构建版本：

```bash
    curl "https://caddyserver.com/api/download?os=linux&arch=amd64&p=github.com%2Fcaddy-dns%2Fcloudflare" --output /usr/bin/caddy
    chmod +x /usr/bin/caddy
```

编辑 `/etc/caddy/Caddyfile`（若系统中 `php7.3-fpm` 版本号不同，先用 `ls /run/php/` 查看实际 sock 文件名）：

```bash
    obvps.com

    root * /var/www/typecho
    encode zstd gzip
    file_server

    tls {
    dns cloudflare cloudflare-api-key
    }

    php_fastcgi unix//run/php/php7.3-fpm.sock
```

重启 PHP-FPM 与 Caddy 使配置生效：`systemctl restart php7.3-fpm && systemctl restart caddy`

## 补充说明（TIPS）

- 如需使用 nftables 作为防火墙，只放行 SSH、HTTP、HTTPS 三个端口及其他基础设置：`bash <(curl -s https://raw.githubusercontent.com/azoway/across/main/nftables/nft.sh)`
- `cloudflare-api-key` 并非全局 Global API Key，需单独创建 API Token 并勾选两条权限：`Zone|Zone|Read && Zone|DNS|Edit`

## 相关阅读

- [萌咖脚本VPS一键重装系统教程 2025版 (Debian/Ubuntu/CentOS 全系统支持)](https://obvps.com/posts/使用萌咔脚本更换vps系统/)
- [vps上使用caddy layer4四层流量转发](https://obvps.com/posts/vps上使用caddy-layer4四层流量转发/)
- [debian安装配置nftables端口转发](https://obvps.com/posts/debian安装配置nftables端口转发/)
