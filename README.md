> [!WARNING]  
> *searxng-docker* repository is superseded.
> 
> For [**NEW installations**](https://docs.searxng.org/admin/installation-docker.html#compose-instancing)
>
> For [**EXISTING installations**](https://docs.searxng.org/admin/installation-docker.html#migrate-from-searxng-docker)

Continue to [*searxng-docker*](https://github.com/searxng/searxng-docker/tree/0c7875a42942e916ab39b171d69cab7d170ddb60) (deprecated)

# searxng-docker

Create a new SearXNG instance in five minutes using Docker

## What is included?

| Name                                          | Description                                                    | Docker image                                                                 | Dockerfile                                                                                                                                                                                    |
|-----------------------------------------------|----------------------------------------------------------------|------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Caddy](https://github.com/caddyserver/caddy) | Reverse proxy (create a LetsEncrypt certificate automatically) | [docker.io/library/caddy:2-alpine](https://hub.docker.com/_/caddy)           | [Dockerfile](https://github.com/caddyserver/caddy-docker/blob/master/Dockerfile.tmpl)                                                                                                         |
| [SearXNG](https://github.com/searxng/searxng) | SearXNG by itself                                              | [docker.io/searxng/searxng:latest](https://hub.docker.com/r/searxng/searxng) | [builder.dockerfile](https://github.com/searxng/searxng/blob/master/container/builder.dockerfile) [dist.dockerfile](https://github.com/searxng/searxng/blob/master/container/dist.dockerfile) |
| [Valkey](https://github.com/valkey-io/valkey) | In-memory database                                             | [docker.io/valkey/valkey:8-alpine](https://hub.docker.com/r/valkey/valkey)   | [Dockerfile](https://github.com/valkey-io/valkey-container/blob/mainline/Dockerfile.template)                                                                                                 |

## How to use it

There are two ways to host SearXNG. The first one doesn't require any prior knowledge about self-hosting and thus is
recommended for beginners. It includes caddy as a reverse proxy and automatically deals with the TLS certificates for
you. The second one is recommended for more advanced users that already have their own reverse proxy (e.g. Nginx,
HAProxy, ...) and probably some other services running on their machine. The first few steps are the same for both
installation methods however.

1. [Install docker](https://docs.docker.com/install/)
2. Get searxng-docker

```shell
cd /usr/local
git clone https://github.com/searxng/searxng-docker.git
cd searxng-docker
```

3. Edit the [.env](https://github.com/searxng/searxng-docker/blob/master/.env) file to set the hostname and an email
4. Generate the secret key `sed -i "s|ultrasecretkey|$(openssl rand -hex 32)|g" searxng/settings.yml`  
   On a Mac: `sed -i '' "s|ultrasecretkey|$(openssl rand -hex 32)|g" searxng/settings.yml`
5. Edit [searxng/settings.yml](https://github.com/searxng/searxng-docker/blob/master/searxng/settings.yml) according to
   your needs

> [!NOTE]
> Windows users can use the following powershell script to generate the secret key:
> ```powershell
> $randomBytes = New-Object byte[] 32
> (New-Object Security.Cryptography.RNGCryptoServiceProvider).GetBytes($randomBytes)
> $secretKey = -join ($randomBytes | ForEach-Object { "{0:x2}" -f $_ })
> (Get-Content searxng/settings.yml) -replace 'ultrasecretkey', $secretKey | Set-Content searxng/settings.yml
> ```

### Method 1: With Caddy included (recommended for beginners)

6. Run SearXNG in the background: `docker compose up -d`

### Method 2: Bring your own reverse proxy (experienced users)

6. Remove the caddy related parts in `docker-compose.yaml` such as the caddy service and its volumes.
7. Point your reverse proxy to the port set for the `searxng` service in `docker-compose.yml` (8080 by default).
8. Generate and configure the required TLS certificates with the reverse proxy of your choice.
9. Run SearXNG in the background: `docker compose up -d`

> [!NOTE]
> You can change the port `searxng` listens on inside the docker container (e.g. if you want to operate in `host`
> network mode) with the `BIND_ADDRESS` environment variable (defaults to `[::]:8080`). The environment variable can be
> set directly inside `docker-compose.yaml`.

## Troubleshooting - How to access the logs

To access the logs from all the containers use: `docker compose logs -f`.

To access the logs of one specific container:

- Caddy: `docker compose logs -f caddy`
- SearXNG: `docker compose logs -f searxng`
- Valkey: `docker compose logs -f redis`

### Start SearXNG with systemd

You can skip this step if you don't use systemd.

1. Copy the service template file:
   ```sh
   cp searxng-docker.service.template searxng-docker.service
   ```

2. Edit the content of ```WorkingDirectory``` in the ```searxng-docker.service``` file (only if the installation path is
   different from ```/usr/local/searxng-docker```)

3. Enable the service:
   ```sh
   systemctl enable $(pwd)/searxng-docker.service
   ```

4. Start the service:
   ```sh
   systemctl start searxng-docker.service
   ```

**Note:** Ensure the service file path matches your installation directory before enabling it.

## Multi Architecture Docker images

Supported architecture:

- amd64
- arm64
- arm/v7

## How to update ?

To update the SearXNG stack:

```sh
git pull
docker compose pull
docker compose up -d
```

Or the old way (with the old docker-compose version):

```sh
git pull
docker-compose pull
docker-compose up -d
```

## 🚀 本地 Podman 部署指南 (macOS)

本分支（`feature/podman`）针对在 macOS 上使用 Podman 本地部署做了调整：Caddy 监听 `8081`，SearXNG 仅绑定 `127.0.0.1:8080`，并启用了 JSON 输出。

### 前置条件

```bash
brew install podman podman-compose
podman machine init     # 仅首次需要
podman machine start
```

> [!NOTE]
> `podman compose` 只是 compose 提供者的包装，必须安装 `podman-compose`（或 `docker-compose`），否则会报 `looking up compose provider failed`。

由于 macOS 上的 `podman machine` 虚拟环境默认仅挂载家目录 (`/Users/*`)，如果您将项目放置在外接磁盘（如 `/Volumes/LaCie/...`），在执行卷挂载时会报 `no such file or directory` 错误。

### 部署步骤（推荐）

1. 将工程克隆或复制到您的家目录中，例如 `~/deployments/searxng-docker`
2. 生成密钥（仅当 `searxng/settings.yml` 中仍是 `ultrasecretkey` 时需要）：
   `sed -i '' "s|ultrasecretkey|$(openssl rand -hex 32)|g" searxng/settings.yml`
3. 在该目录下执行服务启动命令：

```bash
# 后台启动服务
podman compose up -d

# 查看服务状态
podman compose ps

# 查看日志 (如查看 searxng)
podman compose logs -f searxng
```

### ⚙️ 配置说明

| 文件 | 说明 |
|------|------|
| `.env` | 主机名 `SEARXNG_HOSTNAME` 和 Let's Encrypt 邮箱 `LETSENCRYPT_EMAIL`（本地默认 `http://localhost:8081` + 内部证书） |
| `searxng/settings.yml` | SearXNG 配置：`secret_key`、`limiter`、`search.formats` 等 |
| `Caddyfile` | 反向代理、安全响应头与日志脱敏 |

**启用 JSON API**：SearXNG 默认只允许 `html` 格式，请求 `format=json` 会返回 `403`。`settings.yml` 中已配置：

```yaml
search:
  formats:
    - html
    - json
```

> [!WARNING]
> - `formats` 会整体覆盖默认值，必须保留 `html`，否则网页界面不可用。
> - `limiter: false` 且开放 JSON 时，任何能访问实例的人都可无限制调用 API。公网部署请启用 limiter。
> - Caddy 的 `8081` 默认绑定所有网卡，仅本机使用时可改为 `127.0.0.1:8081:8081`。
> - `settings.yml` 含 `secret_key`，对外公开仓库前请替换并避免提交真实密钥。

### 🌐 服务访问与 API 调用

服务启动后，推荐通过 Caddy 反向代理访问，它处理了正确的请求头和后续扩展配置：

- **搜索主页 (推荐)**：[http://localhost:8081](http://localhost:8081)
- **直接访问后端**：[http://127.0.0.1:8080](http://127.0.0.1:8080)

**API / OpenClaw 调用格式：**
```text
# 基础地址
http://localhost:8081

# JSON 格式 API 请求
http://localhost:8081/search?q=<query>&format=json

# 直接跳出网页搜索
http://localhost:8081/search?q=<query>
```

### 🛑 常用服务管理命令

```bash
# 暂停容器 (保留容器和数据)
podman compose stop

# 重新启动服务
podman compose restart

# 停止并删除容器 (保留数据卷)
podman compose down

# 完全停止并清理所有挂载的数据卷
podman compose down -v

# 不使用时关闭虚拟机以释放内存
podman machine stop
```

### 🩺 常见问题

- **`Cannot connect to Podman`**：虚拟机未启动，执行 `podman machine start`。
- **`format=json` 返回 403**：确认 `settings.yml` 的 `search.formats` 包含 `json`，修改后执行 `podman compose restart searxng`。
- **首次启动很慢**：需要拉取 searxng、caddy、valkey 镜像，请耐心等待。
- **验证服务**：`curl -s -o /dev/null -w "%{http_code}\n" "http://127.0.0.1:8080/search?q=test&format=json"` 应返回 `200`。
