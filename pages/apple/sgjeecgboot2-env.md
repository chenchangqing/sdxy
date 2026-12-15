# SGJeecgBoot2 本机环境

对照 [SGJeecgBoot2 本地启动](sgjeecgboot2.md) 第 2 节，2026-12-15 在这台 Mac 上检查并安装。机器是 Apple Silicon（arm64），macOS 27.2，Homebrew 7.0.21（`/opt/homebrew`）。

建库、灌 SQL、改 `application-dev.yml`、设 Redis 密码、启动前后端，仍按启动文档第 3 节往后做。本文只覆盖工具是否齐。

## 对照结果

| 工具 | 要求 | 检查前 | 处理后 |
| --- | --- | --- | --- |
| JDK | 17（也可用 21） | 未安装，`JAVA_HOME` 未设置 | OpenJDK 17.0.21.1，`JAVA_HOME` 指向 17 |
| Maven | 3.8+ | 未安装 | 3.10.3，运行在 JDK 17 上 |
| Node.js | 20.19+ 或 22.12+ | nvm 默认 v10.21.0 | nvm 默认 v22.24.0 |
| pnpm | 9+ | 未安装 | 9.15.9（装在 Node 22 下） |
| PostgreSQL | 14+（建议 16/17） | 15.20 已在 `127.0.0.1:5432` | 未改动，继续用 15.20 |
| psql | 与本机 PostgreSQL 配套 | 15.20 | 未改动 |
| Redis | 6 或 7，启动时必须能连上 | 未安装 | 8.12.2，`127.0.0.1:6379` 返回 `PONG` |

自检（新开一个终端，让 `~/.zshrc` 生效后再执行）：

```bash
java -version
mvn -v
node -v
pnpm -v
psql --version
pg_isready -h 127.0.0.1 -p 5432
redis-cli -h 127.0.0.1 -p 6379 PING
```

当时的结果：

```text
openjdk version "17.0.21.1" 2026-11-17
Apache Maven 3.10.3
Java version: 17.0.21.1, vendor: Homebrew
v22.24.0
9.15.9
psql (PostgreSQL) 15.20 (Homebrew)
127.0.0.1:5432 - accepting connections
PONG
```

`mvn -v` 里的 Java version 必须是 17。若变成 27，说明 `JAVA_HOME` 没指到下面这一节的路径。

## 和启动文档里那行 brew 的差别

启动文档写的是：

```bash
brew install openjdk@17 maven node pnpm postgresql@16 redis
```

这台机器上按实际状态装，没有原样执行这一行。

- JDK、Maven 用 Homebrew 安装。
- Node 本机已经由 nvm 管理，默认停在 v10.21.0。再 `brew install node` 会被 nvm 的 PATH 盖住，终端里仍是 10。改为 `nvm install 22`，并把 nvm 的 default 设为 22。
- pnpm 用 `npm install -g pnpm@9` 装进 Node 22 的全局目录，版本 9.15.9。
- PostgreSQL 15.20 已由 `brew services` 跑在 5432，满足 14+。继续用它。再装 `postgresql@16` 会和现有实例抢 5432。
- Redis 见下面专节：Homebrew 已经没有可安装的 6 或 7。

## JDK 17

```bash
brew install openjdk@17
```

`openjdk@17` 是 keg-only，不会自动进 `/opt/homebrew/bin`。Maven 的公式还会顺带装上当前的 OpenJDK 27.0.1.1。27 没有放进 PATH，也没有登记给系统的 `java_home`。

`~/.zshrc` 里把 17 放在 PATH 最前，并固定 `JAVA_HOME`：

```bash
# JDK 17 for SGJeecgBoot2. openjdk@17 is keg-only; Maven also installs a newer openjdk.
export JAVA_HOME="/opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home"
export PATH="$JAVA_HOME/bin:$PATH"
```

macOS 自带的 `/usr/bin/java` 和 `/usr/libexec/java_home` 只认 `JavaVirtualMachines` 目录里的 JDK。在用户目录做了链接，不需要 sudo：

```bash
mkdir -p "$HOME/Library/Java/JavaVirtualMachines"
ln -sfn /opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk \
  "$HOME/Library/Java/JavaVirtualMachines/openjdk-17.jdk"
```

登记之后：

```text
/usr/libexec/java_home
/opt/homebrew/Cellar/openjdk@17/17.0.21.1/libexec/openjdk.jdk/Contents/Home
```

`/usr/bin/java -version` 也是 17.0.21.1。Cursor / VS Code 的 Java 扩展会走 `java_home` 或 `JAVA_HOME`，两边现在都是 17。

## Maven

```bash
brew install maven
```

安装结果：Apache Maven 3.10.3，Maven home 为 `/opt/homebrew/Cellar/maven/3.10.3/libexec`。

`~/.m2/settings.xml` 当时不存在。后端编译 `SWClientEngine`、`app-radar` 时要下载 Apple 内部构件（例如 `com.apple.cie.rio.servicetrace:service-trace`），父 POM 的仓库是 `https://artifacts.apple.com/libs-release/`。公司网络或 Maven 认证没配好时，`mvn compile` 会在解析依赖阶段失败。这次只装了 Maven 本身，没有写 `settings.xml`。

## Node.js 与 pnpm

本机 nvm 在 `~/.nvm`，`~/.zshrc` 里已经加载。检查时已安装的版本只有 v10.21.0，并且是 default。

```bash
nvm install 22
nvm alias default 22
npm install -g pnpm@9
```

| 项 | 值 |
| --- | --- |
| Node | v22.24.0，路径 `~/.nvm/versions/node/v22.24.0` |
| npm | 10.9.9（随 Node 22） |
| pnpm | 9.15.9，路径 `~/.nvm/versions/node/v22.24.0/bin/pnpm` |
| 旧 Node | v10.21.0 仍在，`nvm use 10.21.0` 可切回 |

pnpm 装在 Node 22 下面。切回 Node 10 之后 `pnpm` 不在 PATH 里，这是预期的。

这个文档仓库的 GitBook 3.2.3 不能在 Node 17 及以上构建。`./gitbook.sh` 会自己把 `~/.nvm/versions/node/v10.21.0/bin` 放到 PATH 最前，不依赖 nvm 的 default。手动执行 `gitbook serve` 或 `gitbook build` 时，先 `nvm use 10.21.0`。v10.21.0 不要删。

## PostgreSQL

检查时已经是 Homebrew 的 `postgresql@15` 15.20，`brew services` 状态为 started，监听 `127.0.0.1:5432` 和 `[::1]:5432`。`psql` 在 `/opt/homebrew/opt/postgresql@15/bin/psql`，`~/.zshrc` 里已有：

```bash
export PATH="/opt/homebrew/opt/postgresql@15/bin:$PATH"
```

15.20 满足启动文档的 14+。建议版本是 16/17，这台机器上 15 已经在给本仓库的数据库迁移用，本次没有再装一套。

没有改 `postgres` 角色密码，没有建库 `sgsas_1_dev`，没有建 schema `sgsas_1_v2`。这些在启动文档第 3、4 节。

## Redis

要求是 Redis 6 或 7。2026-12-15 的 Homebrew 里：

- 公式 `redis` 的版本是 8.12.2
- `redis@6.2` 已于 2026-04-24 被禁用（upstream 不再支持），`brew install redis@6.2` 直接失败
- 没有 `redis@7`

因此安装并启动的是当前公式：

```bash
brew install redis
brew services start redis
```

| 项 | 值 |
| --- | --- |
| 版本 | Redis server 8.12.2 |
| 服务 | `brew services` 标签 `sh.brew.redis`，登录后自动拉起 |
| 地址 | `127.0.0.1:6379` |
| 密码 | 无。`redis-cli -h 127.0.0.1 -p 6379 PING` 返回 `PONG` |

`application-dev.yml` 里 `spring.data.redis.password` 目前写的是 `YourStrongPassword123!`，`jeecg.redisson.password` 还是空的。和这台无密码的 Redis 对不上，应用启动前按启动文档第 5 节把两边改成一致：要么给 Redis 设 `requirepass` 并写上 Redisson 密码，要么把配置里的两处密码都清空。

## 这次停下的位置

工具已经齐，下面这些还没做，都在 [本地启动](sgjeecgboot2.md) 里：

| 步骤 | 章节 |
| --- | --- |
| 设 `postgres` 密码，改 `application-dev.yml`，建 `sgsas_1_dev` / `sgsas_1_v2` | 第 3 节 |
| 灌基线和 `db/sg/update/` 增量脚本 | 第 4 节 |
| Redis 密码与 Redisson 对齐 | 第 5 节 |
| `/opt/upFiles`、按需要关掉 Quartz | 第 6 节 |
| `mvn spring-boot:run` 启动后端 | 第 7 节 |
| `pnpm install` 与 `pnpm dev` 启动前端 | 第 8 节 |

另外，`~/.m2/settings.xml` 仍未配置。没有它，后端编译到 Apple 内部构件时会在依赖解析阶段失败。
