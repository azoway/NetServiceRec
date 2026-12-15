# vps搭建gogs服务

本文记录在已具备 Docker 与 docker-compose 环境的甲骨文 ARM64 服务器上部署轻量自建 Git 服务 Gogs 的完整步骤：先安装 ARM64 版 Caddy 配置域名反向代理至本机 10880 端口，再拉起 Gogs 容器挂载持久化目录并映射 SSH 端口完成代码仓库克隆。

## 配置 Caddy 反向代理

下载对应 `linux_arm64` 架构的 Caddy 安装包，将 `ex.com` 替换为你提前解析到服务器 IP 的真实域名，反代本机 `127.0.0.1:10880` 端口并重启服务生效：

```bash
wget -O caddy.deb https://github.com/caddyserver/caddy/releases/download/v2.4.6/caddy_2.4.6_linux_arm64.deb
dpkg -i caddy.deb
cat <<EOF >/etc/caddy/Caddyfile
ex.com {
  reverse_proxy 127.0.0.1:10880
}
EOF
systemctl restart caddy
systemctl status caddy
```

## 启动 Gogs 容器

清理同名旧容器后初始化 `/var/gogs` 宿主机数据目录，将容器 Web 端口绑定到本机回环 `127.0.0.1:10880`（若宿主机 SSH 仍占着默认 `22` 端口，记得先改掉宿主机 SSH 端口或调整 `-p 22:22` 的左侧宿主机端口）：

```bash
docker rm -f gogs
rm -rf /var/gogs
mkdir -p /var/gogs
docker run -d --restart always --name=gogs -p 22:22 -p 127.0.0.1:10880:3000 -v /var/gogs:/data gogs/gogs
```

## 生成密钥与克隆仓库

打开浏览器访问域名完成 Gogs 首次安装引导，在个人设置里填入本地生成的 SSH 公钥后，即可直接通过 Git SSH 地址拉取和推送代码：

```bash
ssh-keygen
git clone git@ex.com:username/examples.git
```

## 相关阅读

- [vps使用gist上传代码](https://obvps.com/posts/vps使用gist上传代码/)
- [VPS搭建聚合图床程序收集和推荐](https://obvps.com/posts/vps搭建聚合图床程序收集和推荐/)
- [VPS搭建OneDrive网盘程序推荐](https://obvps.com/posts/vps搭建onedrive网盘程序推荐/)
- [gost下载安装配置vps进行端口转发中转加速](https://obvps.com/posts/gost下载安装配置vps进行端口转发中转加速/)
