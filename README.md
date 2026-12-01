# Kong Gateway for TOS

Kong Gateway routes HTTP API requests according to a declarative configuration. This package uses the community distribution in DB-less mode.

1. Install the package for your NAS architecture on TOS 7 with Docker Engine. From a network client, open `http://<NAS-IP>:19182/demo` to test the sample route. Use the port selected in the installer if it differs from `19182`.
2. In Container Manager, open a terminal in the gateway container. Update `/config/kong.yml` with your services, routes, and plugins. Kong resolves upstream URLs from the gateway container. Validate with `kong config parse /config/kong.yml`, then restart the gateway to apply the file.
3. The Admin API uses the image's default listener at `127.0.0.1:8001` inside the container. Use the command below from the gateway container to view the loaded routes. For remote administration, configure `KONG_ADMIN_LISTEN` and a separate management port in a Compose project you control, then limit that port to the intended administrators using your network rules. In DB-less mode, keep the definitive configuration in `/config/kong.yml` so the gateway can reload it after a restart.
4. Back up the application data mounted at `/config` and retain it when reinstalling. When reinstalling from 3.9.5.1, also retain the original Docker volume. The initializer copies its `kong.yml` if the destination is absent.

The package publishes the proxy port and keeps anonymous reporting disabled. Management access and network rules are set by the NAS administrator.

```sh
resty -e 'local result = assert(require("resty.http").new():request_uri("http://127.0.0.1:8001/routes")); assert(result.status == 200, result.status); print(result.body)'
```

## TOS 使用说明

在装有 Docker Engine 的 TOS 7 上安装对应架构的包。从局域网设备访问 `http://<NAS-IP>:19182/demo` 验证示例。如果安装时选择了其他端口，请使用实际端口。

通过容器管理器打开网关容器终端，在 `/config/kong.yml` 维护上游服务、路由和插件。运行 `kong config parse /config/kong.yml` 检查配置后重启。

管理 API 沿用镜像的默认监听配置，位于容器内的 `127.0.0.1:8001`。在网关容器中运行上面的命令可查看路由。需要远程管理时，可在自行维护的 Compose 项目中配置 `KONG_ADMIN_LISTEN` 和独立管理端口，再按实际网络规则限制访问来源。DB-less 网关启动时读取 `/config/kong.yml`，需要跨重启保留的变更请保存到该文件。

重装时保留 `/config` 对应的应用数据目录。从 3.9.5.1 重装时还请保留旧 Docker 卷。若应用数据目录没有 `kong.yml`，初始化时会从旧卷复制该文件。

[Upstream / 上游项目](https://github.com/Kong/kong) · [DB-less guide / 无数据库模式](https://developer.konghq.com/gateway/db-less-mode/) · [Admin API / 管理 API](https://developer.konghq.com/admin-api/) · [License / 许可证](https://github.com/Kong/kong/blob/3.9.5/LICENSE)

[Privacy policy / 隐私政策](PRIVACY.md)
