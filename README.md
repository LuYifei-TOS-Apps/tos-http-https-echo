# HTTP-HTTPS Echo for TOS

HTTP-HTTPS Echo displays received request details as JSON, including the method, headers, path and body. Install the package for your NAS architecture on TOS 7 with Docker Engine.

From the NAS, send a synthetic test request.

```sh
curl -fsS -H 'Content-Type: application/json' \
  --data-binary '{"message":"local test"}' \
  http://127.0.0.1:19239/echo
```

HTTPS is available at `https://127.0.0.1:19240/` with the upstream development certificate. To trust that certificate for a single local request, find the Echo container name in Docker Manager and replace `ECHO_CONTAINER` below.

```sh
docker cp ECHO_CONTAINER:/app/fullchain.pem ./echo-local-cert.pem
curl -fsS --cacert ./echo-local-cert.pem https://127.0.0.1:19240/echo
```

Both listeners bind to NAS loopback. The package disables request logging by default. Use synthetic credentials and body data, and limit any proxy access to trusted clients.

## TOS 使用说明

在装有 Docker Engine 的 TOS 7 上安装对应架构的包。从 NAS 本机向端口 19239 发送 HTTP 请求，查看请求详情的 JSON 回显。

HTTPS 使用本机回环端口 19240 和上游测试证书。将上方命令的 `ECHO_CONTAINER` 替换成 Docker 管理器显示的容器名，可导出公开证书并验证一次本机请求。安装包默认关闭请求日志。请使用合成数据，并仅向受信任客户端提供代理访问。

[Upstream usage / 上游说明](https://github.com/mendhak/docker-http-https-echo/tree/42) · [Upstream license / 上游许可证](https://github.com/mendhak/docker-http-https-echo/blob/42/LICENSE)

[Privacy policy / 隐私政策](PRIVACY.md)
