# Kong Gateway for TOS

Kong Gateway routes HTTP API requests according to a declarative configuration. This package uses the community distribution in DB-less mode.

1. Install the package for your NAS architecture on TOS 7 with Docker Engine. Test from the NAS by requesting `http://127.0.0.1:19182/demo`.
2. In Docker Manager, open a terminal in the gateway container. Update `/config/kong.yml` with the services, routes, and plugins you need. A service URL is resolved from the gateway container. Validate the file with `kong config parse /config/kong.yml`, then restart the gateway to apply the configuration.
3. To provide access from other devices, use a trusted TLS reverse proxy or configure a deliberate port mapping. Configure authentication and authorization on services that require them before exposing their routes.
4. Back up the application data directory mounted at `/config`. When reinstalling from 3.9.5.1, retain the original Docker volume. The first start copies its `kong.yml` into the application data directory if the destination file is absent.

The package turns off the Kong Admin API and anonymous reports. Management takes place in the local configuration file.

## TOS 使用说明

在装有 Docker Engine 的 TOS 7 上安装对应架构的包。从 NAS 本机访问 `http://127.0.0.1:19182/demo` 验证示例。

通过 Docker 管理器打开网关容器终端，在 `/config/kong.yml` 维护上游服务、路由和插件。运行 `kong config parse /config/kong.yml` 检查配置后重启。先为需要保护的路由设置访问控制，再通过 HTTPS 反向代理向其他设备提供服务。请备份 `/config` 对应的应用数据目录。从 3.9.5.1 重装时请保留旧 Docker 卷。若应用数据目录没有 `kong.yml`，首次启动会从旧卷复制该文件。

[Upstream / 上游项目](https://github.com/Kong/kong) · [DB-less guide / 无数据库模式](https://developer.konghq.com/gateway/db-less-mode/) · [License / 许可证](https://github.com/Kong/kong/blob/3.9.5/LICENSE)

[Privacy policy / 隐私政策](PRIVACY.md)
