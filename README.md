# Web Monitor「大观」公开发布

此仓库只用于发布公开的 Master 一键安装入口和部署包，不包含业务源码、环境变量、数据库内容或任何密钥。

每个正式 Release 包含：

- `install-master.sh`：固定的一键安装入口；
- `web-monitor-master-bundle.tar.gz`：完整 Master 部署资源；
- `web-monitor-master-bundle.tar.gz.sha256`：部署包校验值。

正式版本发布后，在 Ubuntu 服务器运行：

```sh
curl -fsSL https://github.com/Poyhub/web-monitor-releases/releases/latest/download/install-master.sh | bash
```

脚本会询问公网域名/IP 与 Master 私网 IP，自动安装 Docker CE、Docker Compose v2、下载并校验部署包，然后启动服务。运行镜像在部署包中固定为不可变 digest，不使用 `latest` 镜像。

如需非交互安装：

```sh
curl -fsSL https://github.com/Poyhub/web-monitor-releases/releases/latest/download/install-master.sh | bash -s -- --public-host monitor.example.com --private-ip 10.0.0.10
```

仅支持 Ubuntu。请通过安全组、防火墙或反向代理管理 Worker 到 Master 的网络访问。
