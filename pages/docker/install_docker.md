# Mac 下安装 Docker

* 26.12.29 created

这台 Mac 是 Apple Silicon。下面写两条安装路：官方 Docker Desktop，以及只装命令行、用 Colima 提供引擎。装好后都用终端确认能跑容器。

## Resources

* [Install Docker Desktop on Mac](https://docs.docker.com/desktop/setup/install/mac-install/)
* [Quick install Docker Desktop](https://docs.docker.com/get-docker/desktop/)
* [Docker Desktop release notes](https://docs.docker.com/desktop/release-notes/)
* [Mac 权限说明](https://docs.docker.com/desktop/setup/install/mac-permission-requirements/)
* [Docker Desktop 设置](https://docs.docker.com/desktop/settings-and-maintenance/settings/)
* [Homebrew docker-desktop](https://formulae.brew.sh/cask/docker-desktop)
* [Homebrew docker](https://formulae.brew.sh/formula/docker)
* [Docker Desktop 订阅协议](https://www.docker.com/legal/docker-subscription-service-agreement/)
* [Colima 安装](https://colima.run/docs/installation/)
* [Colima 命令](https://colima.run/docs/commands/)
* [Colima FAQ](https://colima.run/docs/faq/)

## 当前 Mac 的情况

2026-12-29 检查时：

| 项 | 结果 |
| :--- | :--- |
| 机器 | Apple M3 Pro，`arm64` |
| 系统 | macOS 27.3 |
| 内存 | 18 GB，满足官方至少 4 GB |
| Rosetta 2 | 已安装。官方说现在不是硬性要求，跑部分 `linux/amd64` 工具时仍可能用到 |
| Homebrew | 7.0.22，在 `/opt/homebrew` |
| Docker | 未安装。`docker`、`Docker.app`、Colima、OrbStack 都不在 |
| 代理 | Clash 在 `127.0.0.1:7890`，系统 HTTP / HTTPS / SOCKS 代理已打开 |

自检：

```bash
uname -m
sw_vers
which docker
ls /Applications/Docker.app
```

`uname -m` 应是 `arm64`。下载安装包时选 **Mac with Apple silicon**。

个人使用、教育、非商业开源，以及员工少于 250 人且年收入低于 1000 万美元的小公司，Docker Desktop 可以免费使用。更大的企业或政府机构需要付费订阅。协议原文见上面的 Resources。

## 装什么

Mac 上要跑容器，需要两样东西：

| 东西 | 作用 |
| :--- | :--- |
| 引擎 | Linux 虚拟机里的 Docker Engine。Desktop 和 Colima 都能提供 |
| `docker` 命令 | 跟引擎说话。引擎启动后，终端才能真正创建容器 |

Homebrew 里还有一个公式叫 `docker`。它只装命令行客户端，本机没有引擎时，`docker ps` 连不上守护进程。要图形界面和菜单栏图标，装 Desktop，对应 Homebrew 的 cask 名是 `docker-desktop`。只要终端，走后面的「只装命令行」：`docker` 客户端加上 Colima 引擎。

## 用官网安装包

官方当前版本是 **4.103.0**（2026-12-15，build `249122`），要求 macOS 14 及以上。Apple 芯片安装包：

[https://desktop.docker.com/mac/main/arm64/249122/Docker.dmg](https://desktop.docker.com/mac/main/arm64/249122/Docker.dmg)

版本号会变。以后安装时，以 [Mac 安装页](https://docs.docker.com/desktop/setup/install/mac-install/) 或 [release notes](https://docs.docker.com/desktop/release-notes/) 上的 Apple 芯片下载按钮为准。

在终端下载：

```bash
cd ~/Downloads
curl -L -o Docker.dmg https://desktop.docker.com/mac/main/arm64/249122/Docker.dmg
```

这个包大约 550 MB。如果停在连接或下载很慢，先确认 Clash 开着，再带上本机代理重试：

```bash
export https_proxy=http://127.0.0.1:7890 http_proxy=http://127.0.0.1:7890 all_proxy=socks5://127.0.0.1:7890
curl -L -o Docker.dmg https://desktop.docker.com/mac/main/arm64/249122/Docker.dmg
```

核对校验和。4.103.0 的 Apple 芯片 DMG 官方 SHA-256 是：

```text
2e2c002a2d9c0a673145115f3cdbe07fc2ab2e9166be269eb414f359f9d07f7e
```

```bash
shasum -a 256 ~/Downloads/Docker.dmg
```

然后安装：

1. 双击 `Docker.dmg`，把 Docker 图标拖进 Applications。默认位置是 `/Applications/Docker.app`。
2. 打开 `/Applications/Docker.app`。
3. 出现订阅协议时选 Accept。接受之后 Desktop 才会启动。
4. 等菜单栏鲸鱼图标停住。第一次启动可能要一两分钟。

当前版本默认不需要管理员密码。CLI 装在 `$HOME/.docker/bin`，并自动加进 `PATH`。默认也不会创建 `/var/run/docker.sock`。以后要改这两项，到 Docker Desktop 的 **Settings > Advanced**。

也可以全程用命令行装。先挂载 DMG，再跑安装器：

```bash
sudo hdiutil attach ~/Downloads/Docker.dmg
sudo /Volumes/Docker/Docker.app/Contents/MacOS/install
sudo hdiutil detach /Volumes/Docker
```

安装器第一次做系统安全检查时，可能会跑好几分钟。装完后仍要打开 Docker.app，接受协议并等引擎起来。

## 用 Homebrew

本机已经有 Homebrew，也可以：

```bash
brew install --cask docker-desktop
```

`docker-desktop` 是现在的 cask 名。旧名字 `docker` 还能当别名用，但必须带 `--cask`：

```bash
brew install --cask docker
```

`brew install docker` 装的是公式 `docker` 29.10.2，里面只有客户端。

Homebrew 装完后同样要打开应用：

```bash
open -a Docker
```

这台 Mac 的 `/usr/local/bin` 属于 `root`，当前用户写不进去。Homebrew 的 cask 会把 `docker` 链到 `/usr/local/bin/docker`，这一步可能会要密码。官网安装包默认走 `$HOME/.docker/bin`，不经过这里。

## 只装命令行

只装命令行时，Homebrew 装的是客户端和引擎两套东西。`docker` 负责发命令，Colima 负责在本机起一台 Linux 虚拟机，并在里面跑 Docker 引擎。Colima 是 MIT 许可，没有 Docker Desktop 那份订阅协议。

当前 Homebrew 版本：

| 公式 | 版本 | 作用 |
| :--- | :--- | :--- |
| `docker` | 29.10.2 | Docker CLI |
| `docker-compose` | 5.8.1 | `docker compose` 插件 |
| `docker-buildx` | 0.39.1 | `docker buildx` 插件 |
| `colima` | 0.10.3 | Linux 虚拟机和 Docker 引擎 |
| `lima` | 2.3.2 | Colima 依赖的虚拟机工具，安装 Colima 时会一起装上 |

先只装客户端，确认命令在：

```bash
brew install docker
which docker
docker --version
```

`which docker` 应指向 `/opt/homebrew/bin/docker`。这时还没有引擎，`docker ps` 会报连不上守护进程。要真正跑容器，继续装引擎和插件：

```bash
brew install colima docker-compose docker-buildx
```

Homebrew 把 Compose 和 Buildx 放到 `/opt/homebrew/lib/docker/cli-plugins`。Docker CLI 默认不搜这个目录，所以还要把插件链到用户目录。这是 [Colima 安装文档](https://colima.run/docs/installation/) 里的写法：

```bash
mkdir -p ~/.docker/cli-plugins
ln -sfn "$(brew --prefix)/opt/docker-compose/bin/docker-compose" ~/.docker/cli-plugins/docker-compose
ln -sfn "$(brew --prefix)/opt/docker-buildx/bin/docker-buildx" ~/.docker/cli-plugins/docker-buildx
```

Homebrew 公式自己的提示是另一写法：在 `~/.docker/config.json` 里加上

```json
{
  "cliPluginsExtraDirs": [
    "/opt/homebrew/lib/docker/cli-plugins"
  ]
}
```

两种写法选一种即可。链好或写好配置后，新开一个终端，确认插件：

```bash
docker compose version
docker buildx version
```

然后启动引擎。第一次 `colima start` 会下载虚拟机磁盘镜像，比后面几次慢：

```bash
colima start
```

默认给虚拟机 2 个 CPU、2 GiB 内存、100 GiB 磁盘。这台机器有 18 GB 内存，可以按需要加大：

```bash
colima start --cpus 4 --memory 8
```

Colima 会记住这次的资源设置。以后直接 `colima start` 即可。要改资源，先 `colima stop`，再带新参数启动，或用 `colima start --edit` 改 `~/.colima/default/colima.yaml`。

如果下载镜像停住，先确认 Clash 开着，再带上本机代理重试：

```bash
export https_proxy=http://127.0.0.1:7890 http_proxy=http://127.0.0.1:7890 all_proxy=socks5://127.0.0.1:7890
colima start
```

启动后检查：

```bash
colima status
docker context ls
docker version
docker run --rm hello-world
```

`colima start` 默认会新建并启用名为 `colima` 的 Docker context。`docker version` 应同时打出 Client 和 Server。Colima 0.4.0 及以后，引擎套接字在：

```text
/Users/admin/.colima/default/docker.sock
```

少数工具仍去连 `/var/run/docker.sock`。这时可以给当前 shell 指定：

```bash
export DOCKER_HOST="unix://$HOME/.colima/default/docker.sock"
```

登录后自动拉起引擎：

```bash
brew services start colima
```

只在需要时手动开关：

```bash
colima start
colima stop
```

`colima stop` 会关掉虚拟机，容器和镜像还留在磁盘上。要删掉这台虚拟机和里面的数据，用 `colima delete`。

Homebrew 的 `docker` 公式没有 `docker-credential-osxkeychain`。拉公开镜像不受影响。`docker login` 若报找不到 credential helper，打开 `~/.docker/config.json`，去掉 `"credsStore": "osxkeychain"` 这一项。

这台机器目前既没有 Docker Desktop，也没有 Colima。两条路选一条装即可。以后两套都在时，用 context 切换：

```bash
docker context use colima
docker context use desktop-linux
```

## Docker Desktop 第一次打开之后

新开一个终端，确认命令和引擎：

```bash
which docker
docker version
docker compose version
docker context ls
```

官网安装包的默认结果：

- `which docker` 指向 `/Users/admin/.docker/bin/docker`
- `docker version` 同时打出 Client 和 Server。只有 Client、没有 Server，说明 Desktop 还没起来
- 当前 context 一般是 `desktop-linux`

如果提示 `command not found: docker`，先看 CLI 实际在哪：

```bash
ls "$HOME/.docker/bin/docker"
ls /usr/local/bin/docker
ls /Applications/Docker.app/Contents/Resources/bin/docker
```

用户目录安装时，把下面这行加进 `~/.zshrc`，再新开终端：

```bash
export PATH="$HOME/.docker/bin:$PATH"
```

Homebrew 安装时，`which docker` 通常是 `/usr/local/bin/docker`。

引擎起来后再跑官方测试容器：

```bash
docker run hello-world
```

第一次会从 Docker Hub 拉 `hello-world` 镜像。成功时终端会打印一段说明，大意是 Docker 已经能正常工作。

看正在跑的容器：

```bash
docker ps
```

`hello-world` 跑完就退出，所以这里通常是空表。要看它，用 `docker ps -a`。

## 拉镜像失败

`docker run hello-world` 如果卡在拉取，多半是访问 Docker Hub 失败。这台机器的系统代理已经指向 `127.0.0.1:7890`。Docker Desktop 默认代理模式是跟随系统，先保持 Clash 开启再拉一次。Colima 第一次启动下载虚拟机镜像时，也同样先开 Clash。

仍失败时，打开 **Settings > Resources > Proxies**，确认 Desktop 用的是系统代理，或手动填：

```text
http://127.0.0.1:7890
```

终端里临时给当前 shell 加代理，作用于这一次命令行下载。Desktop 引擎自己的出站网络仍看 Desktop 的代理设置：

```bash
export https_proxy=http://127.0.0.1:7890 http_proxy=http://127.0.0.1:7890 all_proxy=socks5://127.0.0.1:7890
```

## 常用命令

```bash
docker version
docker ps
docker ps -a
docker images
docker pull redis:7
docker stop <容器名或ID>
docker rm <容器名或ID>
docker compose version
colima status
colima stop
```

本仓库 [SGJeecgBoot2 本地启动](../apple/sgjeecgboot2.md) 里，改用容器 Redis 时可以这样起一个带密码的实例：

```bash
docker run -d --name sgsas-redis -p 6379:6379 redis:7 \
  redis-server --requirepass 'YourStrongPassword123!'
```

这台机器在 [SGJeecgBoot2 本机环境](../apple/sgjeecgboot2-env.md) 里已经用 Homebrew 装过 Redis 8，并在 `127.0.0.1:6379` 返回 `PONG`。日常开发继续用本机 Redis 即可。改走容器时，先把 Docker Desktop 或 Colima 装好并启动。

## 这次停下的位置

笔记写到安装步骤和验收命令。2026-12-29 检查时，这台 Mac 还没有安装 Docker Desktop，也没有安装 Colima，更没有执行 `docker run hello-world`。按上面任一方式装好并启动后，用 `docker version` 和 `docker run hello-world` 验收即可。
