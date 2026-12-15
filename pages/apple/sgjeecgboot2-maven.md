# SGJeecgBoot2 构建失败

2026-12-15，在 `/Users/admin/Downloads/SGJeecgBoot2` 启动前编译后端。工作目录是 `jeecg-boot`。本机解析不了 `artifacts.apple.com`（`nodename nor servname provided, or not known`），`~/.m2/settings.xml` 不存在。对照用的另一份检出是 `/Users/admin/Codes/SGJeecgBoot2`，里面已经有打好的 `sg-interlinked-lib`。

失败的命令：

```bash
cd /Users/admin/Downloads/SGJeecgBoot2/jeecg-boot
mvn package -pl jeecg-boot-module/jeecg-module-sg-interlinked -am -DskipTests \
  && mvn compile -pl jeecg-module-system/jeecg-system-start -am -DskipTests
```

先修 POM，再把 Apple 内部 jar 装进本地仓库。`mvn package` 已通过。工程源码只改了下面三处 POM，没有改版本范围 `[1.0,)`。

## 1. 修三处 POM

Maven 在读 POM 时就停了，还没开始下依赖。`mvn validate` 通过之后，这三条不再出现。

| 文件 | 改法 |
| --- | --- |
| `jeecg-boot/jeecg-boot-module/jeecg-module-sg/pom.xml` | `<parent>` 增加 `<relativePath>../../pom.xml</relativePath>`。原来没写，Maven 默认去上一层 `jeecg-boot-module/pom.xml`，那个 artifact 是 `jeecg-boot-module`，不是 `jeecg-boot-parent` |
| `jeecg-boot/pom.xml` | `dependencyManagement` 里 `org.hibernate:hibernate-core:5.6.7.Final` 写了两次（约第 268 行和第 488 行）。删后面那一次 |
| `jeecg-boot/jeecg-module-system/jeecg-system-biz/pom.xml` | `jeecg-boot-module-airag` 写了两次。删后面那一次。前两处修好后才会报出来 |

`~/Codes/SGJeecgBoot2` 的对应 POM 是同样的写法，不能从那边把这三处原样拷过来。

## 2. 把 Apple 内部 jar 装进本地仓库

POM 修好后，下一条错误是：

```text
No versions available for com.apple.swe:interlinked:jar:[1.0,) within specified range
```

`jeecg-module-sg-interlinked/pom.xml` 把 `com.apple.swe:interlinked` 写成范围 `[1.0,)`。Maven 要先读到仓库的 `maven-metadata.xml` 才能选版本。阿里云和 Central 没有这个坐标，Apple 仓库又解析不了域名。

jar 不在工程目录里找。Codes 那份检出里已经有 `26.12.9`，满足 `[1.0,)`：

```text
/Users/admin/Codes/SGJeecgBoot2/jeecg-boot/jeecg-boot-module/jeecg-module-sg/target/sg-interlinked-lib/interlinked-26.12.9.jar
```

同一目录还有 `interlinked` 自带 POM 声明、而本机仓库里没有的三个包：`gcpappleconnect-java-0.6.2.jar`、`RadarWebService-1.6.0.jar`、`endor-sdk-core-1.36.1.jar`。

在 `jeecg-boot` 目录执行。`-N` 避免把 `install-file` 套进整个 reactor。前三个用空 POM，这样不会再顺着它们去要 `a3tokenclient`、`DSClient`、`i3rpc`。`interlinked` 最后用 jar 内部的 POM 安装，公共依赖才会从阿里云下来。

```bash
LIB=/Users/admin/Codes/SGJeecgBoot2/jeecg-boot/jeecg-boot-module/jeecg-module-sg/target/sg-interlinked-lib
POM=/tmp/interlinked-26.12.9.pom
unzip -p "$LIB/interlinked-26.12.9.jar" META-INF/maven/com.apple.swe/interlinked/pom.xml > "$POM"

mvn -N install:install-file \
  -Dfile="$LIB/gcpappleconnect-java-0.6.2.jar" \
  -DgroupId=com.apple.ist.cloudtech -DartifactId=gcpappleconnect-java -Dversion=0.6.2 \
  -Dpackaging=jar -DgeneratePom=true

mvn -N install:install-file \
  -Dfile="$LIB/RadarWebService-1.6.0.jar" \
  -DgroupId=com.apple.jett -DartifactId=RadarWebService -Dversion=1.6.0 \
  -Dpackaging=jar -DgeneratePom=true

mvn -N install:install-file \
  -Dfile="$LIB/endor-sdk-core-1.36.1.jar" \
  -DgroupId=com.apple.aml.endor -DartifactId=endor-sdk-core -Dversion=1.36.1 \
  -Dpackaging=jar -DgeneratePom=true

mvn -N install:install-file \
  -Dfile="$LIB/interlinked-26.12.9.jar" \
  -DpomFile="$POM"
```

装完后的位置：

| 坐标 | 本地路径 |
| --- | --- |
| `com.apple.swe:interlinked:26.12.9` | `~/.m2/repository/com/apple/swe/interlinked/26.12.9/` |
| `com.apple.aml.endor:endor-sdk-core:1.36.1` | `~/.m2/repository/com/apple/aml/endor/endor-sdk-core/1.36.1/` |
| `com.apple.ist.cloudtech:gcpappleconnect-java:0.6.2` | `~/.m2/repository/com/apple/ist/cloudtech/gcpappleconnect-java/0.6.2/` |
| `com.apple.jett:RadarWebService:1.6.0` | `~/.m2/repository/com/apple/jett/RadarWebService/1.6.0/` |

只对 `interlinked` 使用 `-DgeneratePom=true`、不装另外三个包时，范围版本能解析，但编译停在：

```text
cannot access com.apple.interlinked.endor.client.EndorApiClient
class file for com.apple.interlinked.endor.client.EndorApiClient not found
```

这个类在 `endor-sdk-core-1.36.1.jar` 里。未先装那三个包就改用 jar 内 POM，Maven 会继续访问 `artifacts.apple.com`，还是失败。

## 3. 再打包

```bash
cd /Users/admin/Downloads/SGJeecgBoot2/jeecg-boot
mvn package -pl jeecg-boot-module/jeecg-module-sg-interlinked -am -DskipTests
```

`BUILD SUCCESS`。依赖被复制到：

```text
jeecg-boot/jeecg-boot-module/jeecg-module-sg/target/sg-interlinked-lib/
```

这次是 115 个 jar。Codes 里那份是 133 个。少掉的是 `endor-sdk-core` 再往下的 Apple 传递包（例如 `DSClient`、`i3rpc`），因为那三个包装的是空 POM，没有继续展开。编译 `jeecg-module-sg-interlinked` 已经通过。运行时如果还缺这些类，再从 Codes 的 `sg-interlinked-lib` 按同样方式补进 `~/.m2`。
