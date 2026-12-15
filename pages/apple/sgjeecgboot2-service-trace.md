# SGJeecgBoot2 service-trace 解析失败

2026-12-15，[Lombok 编译失败](sgjeecgboot2-lombok.md) 修好之后，编译 `jeecg-system-start` 停在 `SWClientEngine`。工作目录是 `/Users/admin/Downloads/SGJeecgBoot2/jeecg-boot`。本机解析不了 `artifacts.apple.com`（`nodename nor servname provided, or not known`），阿里云和 Maven Central 也没有这个坐标。

失败的命令：

```bash
cd /Users/admin/Downloads/SGJeecgBoot2/jeecg-boot
mvn compile -pl jeecg-module-system/jeecg-system-start -am -DskipTests
```

报错：

```text
Failed to execute goal on project SWClientEngine: Could not collect dependencies
Failed to read artifact descriptor for com.apple.cie.rio.servicetrace:service-trace:jar:3.6.0
Could not transfer artifact com.apple.cie.rio.servicetrace:service-trace:pom:3.6.0
from/to apple-artifacts (https://artifacts.apple.com/libs-release/):
artifacts.apple.com: nodename nor servname provided, or not known
```

`SWClientEngine/pom.xml` 直接声明了 `com.apple.cie.rio.servicetrace:service-trace:3.6.0`。`ServiceTraceHeaderAugmenter` 用它的 `ServiceTrace`、`ServiceTraceHeaders`、`TraceKey` 给请求写 trace header。依赖留在 POM 里，不改成反射调用。

jar 在另一份检出已经打好的启动包里：

```text
/Users/admin/Codes/SGJeecgBoot2/aws/server-pipeline/jar/jeecg-system-start-3.9.0.jar
BOOT-INF/lib/service-trace-3.6.0.jar
```

同一个包里还有后面 `app-radar` 会用到的 Apple 构件。只装 `service-trace` 时，`SWClientEngine` 能过，构建会停在下一个缺包上。下面一次把这些都装进 `~/.m2`。

## 1. 从启动包取出 jar

```bash
FAT=/Users/admin/Codes/SGJeecgBoot2/aws/server-pipeline/jar/jeecg-system-start-3.9.0.jar
OUT=/tmp/sg-apple-jars
rm -rf "$OUT" && mkdir -p "$OUT/libs" "$OUT/st"

unzip -p "$FAT" BOOT-INF/lib/service-trace-3.6.0.jar > "$OUT/service-trace-3.6.0.jar"
( cd "$OUT/st" && jar xf "$OUT/service-trace-3.6.0.jar" META-INF/maven )

for name in \
  foundationcore-20.0.1.jar \
  RadarWebService-1.6.6.jar \
  secure-config-core-1.6.0.jar \
  secure-config-newcastle-1.6.0.jar \
  servicetalk-client-apache-httpcore-4.4.16-servicetalk-1.16.3.jar
do
  unzip -p "$FAT" "BOOT-INF/lib/$name" > "$OUT/libs/$name"
done
```

`service-trace` 的 jar 里有 POM，只依赖 `slf4j-api`。另外五个 jar 的 POM 会继续要 Apple 内网构件，所以安装时用空 POM，不再展开。

失败解析在 `~/.m2/repository/com/apple/cie/rio/servicetrace/service-trace/3.6.0/` 留下了 `service-trace-3.6.0.pom.lastUpdated`。这次没有删这个目录。`install:install-file` 把 jar 和 pom 写进同一目录之后，Maven 用的是本地文件，编译通过。

## 2. 装进本地仓库

在任意目录执行。`-N` 避免把 `install-file` 套进 reactor。

```bash
mvn -N install:install-file \
  -Dfile=/tmp/sg-apple-jars/service-trace-3.6.0.jar \
  -DpomFile=/tmp/sg-apple-jars/st/META-INF/maven/com.apple.cie.rio.servicetrace/service-trace/pom.xml \
  -DgroupId=com.apple.cie.rio.servicetrace \
  -DartifactId=service-trace \
  -Dversion=3.6.0 \
  -Dpackaging=jar

LIBS=/tmp/sg-apple-jars/libs
mvn -N install:install-file \
  -Dfile="$LIBS/foundationcore-20.0.1.jar" \
  -DgroupId=com.apple.cie.newcastle -DartifactId=foundationcore -Dversion=20.0.1 \
  -Dpackaging=jar -DgeneratePom=true

mvn -N install:install-file \
  -Dfile="$LIBS/RadarWebService-1.6.6.jar" \
  -DgroupId=com.apple.jett -DartifactId=RadarWebService -Dversion=1.6.6 \
  -Dpackaging=jar -DgeneratePom=true

mvn -N install:install-file \
  -Dfile="$LIBS/secure-config-core-1.6.0.jar" \
  -DgroupId=com.apple.its.config -DartifactId=secure-config-core -Dversion=1.6.0 \
  -Dpackaging=jar -DgeneratePom=true

mvn -N install:install-file \
  -Dfile="$LIBS/secure-config-newcastle-1.6.0.jar" \
  -DgroupId=com.apple.its.config -DartifactId=secure-config-newcastle -Dversion=1.6.0 \
  -Dpackaging=jar -DgeneratePom=true

mvn -N install:install-file \
  -Dfile="$LIBS/servicetalk-client-apache-httpcore-4.4.16-servicetalk-1.16.3.jar" \
  -DgroupId=io.servicetalk.apple.client.adapters \
  -DartifactId=servicetalk-client-apache-httpcore \
  -Dversion=4.4.16-servicetalk-1.16.3 \
  -Dpackaging=jar -DgeneratePom=true
```

装完后的位置：

| 坐标 | 本地路径 |
| --- | --- |
| `com.apple.cie.rio.servicetrace:service-trace:3.6.0` | `~/.m2/repository/com/apple/cie/rio/servicetrace/service-trace/3.6.0/` |
| `com.apple.cie.newcastle:foundationcore:20.0.1` | `~/.m2/repository/com/apple/cie/newcastle/foundationcore/20.0.1/` |
| `com.apple.jett:RadarWebService:1.6.6` | `~/.m2/repository/com/apple/jett/RadarWebService/1.6.6/` |
| `com.apple.its.config:secure-config-core:1.6.0` | `~/.m2/repository/com/apple/its/config/secure-config-core/1.6.0/` |
| `com.apple.its.config:secure-config-newcastle:1.6.0` | `~/.m2/repository/com/apple/its/config/secure-config-newcastle/1.6.0/` |
| `io.servicetalk.apple.client.adapters:servicetalk-client-apache-httpcore:4.4.16-servicetalk-1.16.3` | `~/.m2/repository/io/servicetalk/apple/client/adapters/servicetalk-client-apache-httpcore/4.4.16-servicetalk-1.16.3/` |

`_remote.repositories` 里对应行是 `jar>=`、`pom>=`，表示本地安装，不是从仓库下载的。

## 3. 给 app-radar 补上被空 POM 丢掉的依赖

空 POM 不会带上这些 jar 原来的传递依赖。`app-radar` 源码直接用了 Guava 和 `commons-lang3`，编译 classpath 上因此没有它们。在 `jeecg-boot/jeecg-boot-module/app-radar/pom.xml` 里补上：

```xml
<dependency>
    <groupId>com.google.guava</groupId>
    <artifactId>guava</artifactId>
    <version>32.1.3-jre</version>
</dependency>
<dependency>
    <groupId>org.apache.commons</groupId>
    <artifactId>commons-lang3</artifactId>
</dependency>
```

Guava 版本与启动包里的 `BOOT-INF/lib/guava-32.1.3-jre.jar` 一致。`commons-lang3` 不写版本，用 Spring Boot 父 POM 里已有的版本。工程源码只改这一处。

## 4. 再编译

先单独确认 `SWClientEngine` 和 `app-radar`，再跑当初失败的那两条命令。工作目录都是 `jeecg-boot`。

```bash
cd /Users/admin/Downloads/SGJeecgBoot2/jeecg-boot
mvn compile -pl jeecg-boot-module/SWClientEngine -am -DskipTests
mvn compile -pl jeecg-boot-module/app-radar -am -DskipTests
mvn package -pl jeecg-boot-module/jeecg-module-sg-interlinked -am -DskipTests
mvn compile -pl jeecg-module-system/jeecg-system-start -am -DskipTests
```

四条都是 `BUILD SUCCESS`。最后一条的 reactor 里 `SWClientEngine`、`app-radar`、`jeecg-module-sg`、`jeecg-system-start` 都成功。`artifacts.apple.com` 仍然解析不了，构建日志里还会有一条仓库警告，不影响编译。
