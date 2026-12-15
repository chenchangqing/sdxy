# SGJeecgBoot2 本机角色 postgres 不存在

2026-12-15，[启动缺少 json-simple](sgjeecgboot2-json-simple.md) 之后，用调试配置启动 `JeecgSystemApplication`。工作目录是 `/Users/admin/Downloads/SGJeecgBoot2/jeecg-boot`。profile 是 `dev`。同一次把前端也拉起来时，`jeecgboot-vue3` 里没有 `node_modules`。

## 1. 数据源报角色不存在

Druid 建连失败：

```text
create connection SQLException, url: jdbc:postgresql://localhost:5432/<db-name>?currentSchema=<schema-old>&stringtype=unspecified, errorCode 0, state 28000
org.postgresql.util.PSQLException: FATAL: role "postgres" does not exist
```

本机是 Homebrew PostgreSQL 15，监听 `127.0.0.1:5432`。超级用户是当前 macOS 用户，密码为空。这台机器上的角色只有 `admin`。库 `<db-name>` 里已有 schema `<schema-name>`，179 张表。维护库 `postgres` 也在。

查角色、schema、表数量：

```bash
psql -h 127.0.0.1 -p 5432 -d postgres -c '\du' -c '\l'
psql -h 127.0.0.1 -p 5432 -d <db-name> -c '\dn'
psql -h 127.0.0.1 -U admin -d <db-name> -c "SELECT count(*) FROM information_schema.tables WHERE table_schema='<schema-name>';"
```

`application-dev.yml` 的主数据源当时已经是本机账号和导入后的 schema：

```text
jdbc:postgresql://localhost:5432/<db-name>?currentSchema=<schema-name>&stringtype=unspecified
username: admin
password: （空）
```

文件路径：

`jeecg-boot/jeecg-module-system/jeecg-system-start/src/main/resources/application-dev.yml`

上面那条 `<schema-old>` 的报错是更早一次启动留下的。按当前文件再启动时，主库连接已经过去。向量库仍写着 `user: postgres`，后面连 embeddings 还会撞上同一个角色错误。改成同一个本机账号，库名保持 `postgres`（这个库存在）：

```yaml
jeecg:
  ai-rag:
    embed-store:
      host: 127.0.0.1
      port: 5432
      database: postgres
      user: admin
      password:
      table: embeddings
```

`target/classes/application-dev.yml` 要和源文件一致。调试启动若没重新处理资源，就把源文件拷过去：

```bash
cp jeecg-module-system/jeecg-system-start/src/main/resources/application-dev.yml \
  jeecg-module-system/jeecg-system-start/target/classes/application-dev.yml
```

## 2. 接着缺少 CryptoKeyResolver

主库连上之后，启动停在 `RadarAttachmentServiceImpl` 的构造方法。`new RadarClientConfig()` 触发类的静态初始化，第 19 行调用 `SecureValueResolver.instance()`：

```text
java.lang.NoClassDefFoundError: com/<vendor>/amp/config/crypto/CryptoKeyResolver
    at com.<vendor>.its.radar.config.RadarClientConfig.<clinit>(RadarClientConfig.java:19)
    at org.jeecg.modules.sg.radar.service.impl.RadarAttachmentServiceImpl.<init>(RadarAttachmentServiceImpl.java:35)
Caused by: java.lang.ClassNotFoundException: com.<vendor>.amp.config.crypto.CryptoKeyResolver
```

`CryptoKeyResolver` 在本地仓库的这个 jar 里：

```text
~/.m2/repository/com/<vendor>/its/config/secure-config-core/1.6.0/secure-config-core-1.6.0.jar
```

`SecureValueResolver` 在 `com.<vendor>.its.config:secure-config-newcastle:1.6.0`，由 `app-radar` 引入。这个构件是用 `install-file` 装进本地仓库的，POM 只有坐标，没有 `<dependencies>`。Maven 不会顺着空 POM 把 `secure-config-core` 带上。两个 jar 的类不重叠，`newcastle` 里只有 `SecureValueResolver` 和 `PropertyKeyCryptoKeyResolver`。

在 `jeecg-boot/jeecg-boot-module/app-radar/pom.xml` 里，紧挨 `secure-config-newcastle` 补上：

```xml
<dependency>
    <groupId>com.<vendor>.its.config</groupId>
    <artifactId>secure-config-core</artifactId>
    <version>1.6.0</version>
</dependency>
```

依赖从 `app-radar` 传到 `jeecg-module-sg`，再传到 `jeecg-system-start`。调试器的 classpath 由语言服务根据 POM 生成。改完后重新 Debug 启动。若仍报同一个 `ClassNotFoundException`，执行一次 **Java: Clean Java Language Server Workspace** 后再启动。

## 3. 前端 vite 找不到

同一天在 `jeecgboot-vue3` 执行 `pnpm dev`：

```text
sh: vite: command not found
ELIFECYCLE Command failed.
WARN  Local package.json exists, but node_modules missing, did you mean to install?
```

目录里有 `package.json` 和 `pnpm-lock.yaml`，没有 `node_modules`。Node 是 v22.24.0，pnpm 是 9.15.9。在该目录安装锁文件里的依赖：

```bash
cd /Users/admin/Downloads/SGJeecgBoot2/jeecgboot-vue3
pnpm install
pnpm dev
```

`pnpm install` 装了 1540 个包，其中有 `vite 6.4.1`。`.env` 里 `VITE_PORT` 是 80。启动结果：

```text
VITE v6.4.1  ready in 2268 ms
➜  Local:   http://localhost:80/
➜  Network: http://<lan-ip>:80/
```

2026-12-15
