# SGJeecgBoot2 本地启动

本文说明如何在本机把 **SoftGoods Smart Operation System** 以单体模式跑起来：PostgreSQL + Redis + Spring Boot 后端 + Vue3 前端。

官方 README 里的 Docker 一键启动面向上游 Jeecg 的 **MySQL**。本仓库开发配置已经改成 **PostgreSQL**，上下文路径是 `/sgsas`。本地开发不要执行仓库根目录或 `jeecg-boot/` 下的 `docker-compose.yml`。

本地日常开发使用 `dev` profile。`prod` profile 指向 Apple 内部数据库，不要在本机用它连云库做开发。

## 1. 架构与地址

| 组件 | 作用 | 本地地址 |
| --- | --- | --- |
| PostgreSQL | 业务库，schema `sgsas_1_v2` | `127.0.0.1:5432`，库名 `sgsas_1_dev` |
| Redis | 缓存、会话、分布式锁 | `127.0.0.1:6379` |
| 后端 `JeecgSystemApplication` | Spring Boot 单体 | `http://localhost:8080/sgsas` |
| 前端 `jeecgboot-vue3` | Vite 开发服务器 | `http://localhost:3100` |
| Knife4j | 接口文档 | `http://localhost:8080/sgsas/doc.html` |

前端通过 `jeecgboot-vue3/.env.development` 把 `/sgsas` 代理到 `http://localhost:8080/sgsas`。浏览器只访问前端端口。

登录账号以导入的 `sys_user` 为准。Jeecg 基线数据的默认账号是 `admin` / `123456`。若这份导出库改过密码，用库里的账号。

## 2. 环境要求

在仓库根目录可以先做一次工具检查：

```bash
make check-env
```

| 工具 | 版本 | 说明 |
| --- | --- | --- |
| JDK | 17（也可用 21） | `java.version` 在 `jeecg-boot/pom.xml` |
| Maven | 3.8+ | 需要能访问 `artifacts.apple.com` |
| Node.js | 20.19+ 或 22.12+ | Vite 6 不再支持 Node 18 |
| pnpm | 9+ | 前端锁文件是 `pnpm-lock.yaml` |
| PostgreSQL | 14+（建议 16/17） | 开发库脚本按 PostgreSQL 编写 |
| Redis | 6 或 7 | 启动时必须能连上 |
| psql | 与本机 PostgreSQL 配套 | 用来建库、灌脚本 |

macOS 可用 Homebrew：

```bash
brew install openjdk@17 maven node pnpm postgresql@16 redis
```

2026-12-15 在这台 Mac 上的检查和安装记录见 [SGJeecgBoot2 本机环境](sgjeecgboot2-env.md)。PostgreSQL 15 已在跑、Node 由 nvm 管理、Homebrew 已没有 Redis 6/7，那次没有原样执行上面这一行。

把 JDK 17 配到 `JAVA_HOME` 后再执行 `java -version`、`mvn -v`。Node 可用 nvm，装好后执行 `node -v`，主版本应为 20 或 22。

后端会编译 `SWClientEngine`、`app-radar`。这两个模块依赖 Apple 内部构件（例如 `com.apple.cie.rio.servicetrace:service-trace`）。父 POM 已声明仓库 `https://artifacts.apple.com/libs-release/`。本机 `~/.m2/settings.xml` 需要能下载这些构件；公司网络或 Maven 认证未配好时，`mvn compile` 会在解析依赖阶段失败。这和业务代码无关。

IDE 需要安装 Lombok 插件（IDEA）或使用仓库里已有的 Cursor / VS Code Java 配置。

## 3. 准备 PostgreSQL

`application-dev.yml` 里的连接是：

```text
jdbc:postgresql://localhost:5432/sgsas_1_dev?currentSchema=sgsas_1_v2&stringtype=unspecified
用户名: postgres
密码:   （文件里当前为空，需要改成和本机库一致）
```

文件路径：

`jeecg-boot/jeecg-module-system/jeecg-system-start/src/main/resources/application-dev.yml`

### 3.1 启动数据库

macOS：

```bash
brew services start postgresql@16
```

把 `postgres` 超级用户的密码设成你打算写进配置文件的值。下面示例用 `postgres`：

```bash
psql postgres -c "ALTER ROLE postgres WITH LOGIN SUPERUSER PASSWORD 'postgres';"
```

然后把 `application-dev.yml` 里 `spring.datasource.dynamic.datasource.master.password` 改成同一个值。现在这一项是空的，JDBC 会用空密码去连，和本机常见安装对不上就会启动失败。

确认能连上：

```bash
PGPASSWORD=postgres psql -h 127.0.0.1 -p 5432 -U postgres -c '\l'
```

### 3.2 建库和 schema

开发配置固定使用库 `sgsas_1_dev`、schema `sgsas_1_v2`。名字必须和 JDBC URL 里的 `currentSchema` 一致。

```bash
export PGPASSWORD=postgres
psql -h 127.0.0.1 -p 5432 -U postgres -c "CREATE DATABASE sgsas_1_dev;"
psql -h 127.0.0.1 -p 5432 -U postgres -d sgsas_1_dev -c "CREATE SCHEMA IF NOT EXISTS sgsas_1_v2 AUTHORIZATION postgres;"
```

库已存在时，`CREATE DATABASE` 会报错，跳过即可。

## 4. 初始化表结构和数据

脚本分两层：

| 目录 | 内容 |
| --- | --- |
| `jeecg-boot/db/sg/setup/` | 基线。`V1.0.0-01-DDL&DML.sql` 是全库导出，表名写成了 `"sgsas_1_prod"."表名"` |
| `jeecg-boot/db/sg/update/` | 约 200 个增量 DDL/DML，表名不带 schema，依赖 `search_path` |

基线里的 schema 名是 `sgsas_1_prod`。本地必须先替换成 `sgsas_1_v2`，否则表会建到另一个 schema，应用按 `currentSchema=sgsas_1_v2` 连接时看不到表。

`jeecg-boot/db/sg/setup/init_database.sh` 可以做替换，但脚本里的 SQL 路径写死成 `/Users/admin/Code/SG/SGJeecgBoot2/...`，而且后半段会交互式从云库拉系统表。在当前这份检出上，用下面的 `psql` 命令更直接。

在仓库根目录执行。`ON_ERROR_STOP=1` 让第一条失败的 SQL 立刻停住，避免后面脚本建在半成品库上。

```bash
export PGPASSWORD=postgres
export PGHOST=127.0.0.1
export PGPORT=5432
export PGUSER=postgres
export PGDATABASE=sgsas_1_dev

# 基线：把导出脚本里的 schema 改成开发库使用的 sgsas_1_v2
sed 's/sgsas_1_prod/sgsas_1_v2/g' "jeecg-boot/db/sg/setup/V1.0.0-01-DDL&DML.sql" \
  | psql -v ON_ERROR_STOP=1
sed 's/sgsas_1_prod/sgsas_1_v2/g' "jeecg-boot/db/sg/setup/V1.0.0-02-DDL-sys_category-add-column-frequency.sql" \
  | psql -v ON_ERROR_STOP=1

# 增量：按文件名顺序执行。V1.0.1 → V1.0.4，同一天内按序号
for f in $(ls jeecg-boot/db/sg/update/*.sql | sort); do
  echo "== $f"
  psql -v ON_ERROR_STOP=1 -c "SET search_path TO sgsas_1_v2;" -f "$f"
done
```

基线 SQL 大约 5MB，增量有两百多个文件，第一次会跑几分钟。某个增量脚本失败时，看终端里的文件名和 PostgreSQL 报错，修完再从该文件继续，不要整库重来，除非基线本身就没建成功。

灌完后抽查：

```bash
psql -c "SET search_path TO sgsas_1_v2; SELECT count(*) FROM sys_user;"
```

能返回行数即可。

如果手上已有一份灌到最新的 `sgsas_1_v2` 备份，用 `pg_restore` / `psql` 恢复到 `sgsas_1_dev` 即可，不必再跑上面的全量脚本。`jeecg-boot/db/sg/backup.sh` 是交互式备份工具，默认倾向云库，本地初始化不必用它。

## 5. 准备 Redis

`application-dev.yml` 中：

```yaml
spring.data.redis.host: 127.0.0.1
spring.data.redis.port: 6379
spring.data.redis.password: 'YourStrongPassword123!'
```

同一文件里 `jeecg.redisson.password` 目前是空的。Redis 开了密码时，把 Redisson 的密码设成同一个值，否则缓存能连上、分布式锁会认证失败。

```yaml
jeecg:
  redisson:
    address: 127.0.0.1:6379
    password: 'YourStrongPassword123!'
    type: STANDALONE
    enabled: true
```

用 Docker 起一个带密码的 Redis。本机还没装 Docker 时，先看 [Mac 下安装 Docker](../docker/install_docker.md)：

```bash
docker run -d --name sgsas-redis -p 6379:6379 redis:7 \
  redis-server --requirepass 'YourStrongPassword123!'
```

或本机 Redis，在 `redis.conf` 里设置 `requirepass YourStrongPassword123!` 后启动。

验证：

```bash
redis-cli -h 127.0.0.1 -p 6379 -a 'YourStrongPassword123!' PING
```

应返回 `PONG`。

本机 Redis 如果没有密码，就要同时清空 `spring.data.redis.password` 和 `jeecg.redisson.password`，两边必须一致。

## 6. 上传目录和定时任务

开发配置把上传根目录设成 `/opt/upFiles`：

```bash
sudo mkdir -p /opt/upFiles
sudo chown "$(whoami)" /opt/upFiles
```

不想动 `/opt` 时，把 `jeecg.path.upload` 改成自己有写权限的目录，例如 `/tmp/sgsas-upFiles`，并先建好这个目录。

`spring.quartz.auto-startup` 在 dev 里是 `true`。应用一起来就会按库里的 Quartz 任务去拉 Box、解析报表。本地只想打开页面时，先改成：

```yaml
spring:
  quartz:
    auto-startup: false
```

邮件相关开关在 dev 里已经是 dry-run（`sg.report.email.dry-run: true`，以及 IPQC / ORT / CPK 各自的 dry-run）。即使任务跑起来，SMTP 也不会发到真实收件人。Box、Radar、Interlinked 仍可能访问外网，所以只做界面开发时仍建议关掉 Quartz。

## 7. 启动后端

Maven 根工程在 `jeecg-boot/`，默认 profile 是 `dev`（`jeecg-boot/pom.xml` 里 `activeByDefault`）。启动类：

`jeecg-boot/jeecg-module-system/jeecg-system-start/src/main/java/org/jeecg/JeecgSystemApplication.java`

在 `jeecg-boot` 目录执行：

```bash
cd jeecg-boot
mvn spring-boot:run \
  -pl jeecg-module-system/jeecg-system-start \
  -am \
  -DskipTests \
  -Dspring-boot.run.profiles=dev
```

第一次会下载依赖并编译 `jeecg-system-start` 及其上游模块，包括 `jeecg-module-sg`、`app-radar`、`SWClientEngine`。完成后日志里会出现：

```text
Application Jeecg-Boot is running! Access URLs:
Local:    http://localhost:8080/sgsas
Swagger文档: http://<本机IP>:8080/sgsas/doc.html
```

另开一个终端确认进程在听：

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/sgsas/doc.html
```

返回 `200` 即可。`404` 通常是漏了 `/sgsas`，或进程还没起来。

### 用 Cursor / VS Code 启动

仓库已有配置：

| 文件 | 作用 |
| --- | --- |
| `.vscode/launch.json` | 配置名 `JeecgSystemApplication`，`vmArgs` 指定 `-Dspring.profiles.active=dev` |
| `.vscode/tasks.json` | 启动前先 Maven 编译启动模块 |
| `.vscode/settings.json` | Maven 根目录是 `jeecg-boot`，并使用 `~/.m2/settings.xml` |

步骤：

1. 安装 Extension Pack for Java。
2. `Cmd+Shift+P` → `Java: Clean Java Language Server Workspace`，等 Maven 导入结束。工作区根目录是仓库根，Java 工程根是 `jeecg-boot`，导入错根目录时内部模块会解析失败。
3. `Cmd+Shift+D`，选择 **JeecgSystemApplication**（不要选名称里带 `prod` 的配置）。
4. 等终端里的 preLaunchTask 编译成功后再看应用日志。任务失败时不要 Debug Anyway，否则 classpath 不完整，会出现 `NoClassDefFoundError`。

preLaunchTask 实际执行的是：

```bash
mvn package -pl jeecg-boot-module/jeecg-module-sg-interlinked -am -DskipTests
mvn compile -pl jeecg-module-system/jeecg-system-start -am -DskipTests
```

工作目录是 `jeecg-boot`。终端里 `mvn` 找不到时，把 `.vscode/tasks.json` 的 `mvn` 换成 `which mvn` 的绝对路径。

IDE 报 `com.apple.amp.appimport` 无法解析、命令行 `mvn compile` 却能通过时，按 `docs/vscode-java-debug-maven-import.md` 处理。

## 8. 启动前端

`jeecgboot-vue3/.env` 里 `VITE_PORT = 80`。macOS 上绑定 80 需要 root，而且后端 `jeecg.domainUrl.pc` 写的是 `http://localhost:3100`。本地开发把端口改成 3100，与后端配置对齐：

```text
# jeecgboot-vue3/.env
VITE_PORT = 3100
```

`.env.development` 里下面三项保持不动，它们已经指向本仓库的上下文路径：

```text
VITE_PROXY = [["/sgsas","http://localhost:8080/sgsas"],["/upload","http://localhost:3300/upload"]]
VITE_GLOB_DOMAIN_URL=http://localhost:8080/sgsas
VITE_GLOB_API_URL=/sgsas
```

安装并启动：

```bash
cd jeecgboot-vue3
pnpm install
pnpm dev
```

终端会打印 `Start Port: 3100`。浏览器打开：

```text
http://localhost:3100
```

`VITE_USE_MOCK = true` 只拦截前缀 `/jeecgboot/mock` 的演示接口。登录和业务请求走 `/sgsas`，会进后端，不会进这份 mock。

前端开发服务器改过 `.env` 后需要重启 `pnpm dev`。

## 9. 确认整条链路

按这个顺序看，能判断是库、后端还是前端的问题。

1. PostgreSQL：`psql` 能查 `sgsas_1_v2.sys_user`。
2. Redis：`PING` 返回 `PONG`。
3. 后端：`http://localhost:8080/sgsas/doc.html` 能打开 Knife4j。
4. 前端：`http://localhost:3100` 出现登录页。
5. 使用 `admin` / `123456`（或库里的实际账号）登录，能进入首页并看到菜单。

登录成功但菜单为空，多半是增量菜单脚本没跑完，或当前用户没有角色权限。退出后重新登录，让菜单缓存刷新。

## 10. 启动失败时对照

| 现象 | 处理 |
| --- | --- |
| `Connection to localhost:5432 refused` | PostgreSQL 没启动，或端口不是 5432 |
| `password authentication failed for user "postgres"` | `application-dev.yml` 的密码和数据库角色密码不一致 |
| `relation "sys_user" does not exist` | 表建在了别的 schema。确认 JDBC 的 `currentSchema=sgsas_1_v2`，并且基线 SQL 已把 `sgsas_1_prod` 替换成 `sgsas_1_v2` |
| Redis `NOAUTH` / `WRONGPASS` | `spring.data.redis.password` 与 `jeecg.redisson.password` 必须和 Redis 的 `requirepass` 相同 |
| Maven 找不到 `service-trace` 或 `com.apple` 构件 | 检查网络和 `~/.m2/settings.xml` 能否访问 `artifacts.apple.com` |
| 端口 8080 被占用 | 改 `server.port`，同时改 `.env.development` 里 `VITE_PROXY` 和 `VITE_GLOB_DOMAIN_URL` 的端口 |
| `pnpm dev` 报 `EACCES` 或端口 80 不可用 | 把 `.env` 的 `VITE_PORT` 改为 `3100` |
| 页面能开，接口 404 | 请求路径缺 `/sgsas`。本地直连后端也要带这个前缀 |
| IDE 启动 `NoClassDefFoundError`（`app-radar` / `ClientEngine`） | preLaunchTask 必须成功；然后执行 Java: Clean Java Language Server Workspace。详见 `docs/vscode-java-debug-noclassdeffound-fix.md` |
| 启动后立刻开始下载报表、访问 Box | 把 `spring.quartz.auto-startup` 设为 `false` 后重启 |

改 YAML 后必须重启后端。改 `.env` / `.env.development` 后必须重启 `pnpm dev`。

## 11. 和本仓库其他启动方式的区别

| 方式 | 何时使用 |
| --- | --- |
| 本文的 dev 单体 | 本机改前后端 |
| `.vscode/launch.json` 里名称带 `prod` 的配置 | 连内部库调试。会改 Quartz 实例名，避免和集群互相覆盖任务。不要当作新同事的第一套环境 |
| `make deploy` / `aws/` | 部署到 AWS，不是本地启动 |
| 根目录 `docker-compose.yml`、`start-docker-compose.sh` | 上游 Jeecg 的 MySQL + Redis 镜像。本仓库 dev 配置不会连那个 MySQL |
| `jeecg-server-cloud` | 微服务（Nacos、Gateway）。本地开发不需要 |

新增表之后，把对应 SQL 放到 `jeecg-boot/db/sg/update/`，在目标库执行，再重启后端。菜单类 DML 执行后，重新登录以刷新菜单缓存。脚本命名见 `.cursor/rules/sg-crud-module-scaffold.mdc`。
