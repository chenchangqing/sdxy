# SGJeecgBoot2 启动缺少 json-simple

2026-12-15，[调试项目名](sgjeecgboot2-debug-project.md) 改对之后，用调试配置启动 `JeecgSystemApplication`。进程在准备环境时退出。工作目录是 `/Users/admin/Downloads/SGJeecgBoot2/jeecg-boot`。本机是 OpenJDK 17.0.21.1。

失败堆栈：

```text
java.lang.NoClassDefFoundError: org/json/simple/parser/ParseException
    at mme.foundation.PropertyManagerProps.<clinit>(PropertyManagerProps.java:38)
    at mme.foundation.properties.PropertyStorageManager.<init>(PropertyStorageManager.java:91)
    at mme.foundation.properties.PropertyManager.initialize(PropertyManager.java:283)
    at org.jeecg.modules.config.PropertyManagerInitializer.postProcessEnvironment(PropertyManagerInitializer.java:85)
Caused by: java.lang.ClassNotFoundException: org.json.simple.parser.ParseException
```

`PropertyManagerInitializer` 在 Spring 准备环境时调用 `PropertyManager.initialize`。`PropertyManagerProps` 的静态初始化会 `new SimpleJSONConverter()`。这个类的方法签名引用了 `org.json.simple.parser.ParseException`、`JSONParser`、`JSONArray`、`JSONObject`。类一加载，JVM 就要解析这些类型，classpath 上没有对应的 jar，就变成 `NoClassDefFoundError`。

这些类在 `com.googlecode.json-simple:json-simple:1.1.1` 里。本地仓库已经有这个 jar：

```text
~/.m2/repository/com/googlecode/json-simple/json-simple/1.1.1/json-simple-1.1.1.jar
```

`mme.foundation` 来自 `com.apple.cie.newcastle:foundationcore:20.0.1`，由 `app-radar` 引入。这个构件是用 `install-file` 装进本地仓库的，POM 只有坐标，没有 `<dependencies>`：

```text
~/.m2/repository/com/apple/cie/newcastle/foundationcore/20.0.1/foundationcore-20.0.1.pom
```

```xml
<description>POM was created from install:install-file</description>
```

Maven 不会顺着空 POM 去拉 `json-simple`，所以启动 classpath 里没有它。扫过 `foundationcore` 的常量池，除 JDK 和 `mme` 之外，第三方类只有 `org.slf4j`（工程里已经有）和 `org.json.simple`。

## 解决

在 `jeecg-boot/jeecg-boot-module/app-radar/pom.xml` 里，紧挨 `foundationcore` 补上这个依赖。`json-simple` 1.1.1 把自己的 JUnit 写成了 compile，这里排除掉，避免把 `junit:4.10` 带进运行时。

```xml
<dependency>
    <groupId>com.googlecode.json-simple</groupId>
    <artifactId>json-simple</artifactId>
    <version>1.1.1</version>
    <exclusions>
        <exclusion>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

只改这一处。依赖从 `app-radar` 传到 `jeecg-module-sg`，再传到 `jeecg-system-start`。

## 验证

在 `jeecg-boot` 目录执行：

```bash
mvn -pl jeecg-module-system/jeecg-system-start -am dependency:tree \
  -Dincludes=com.googlecode.json-simple:json-simple -DskipTests
```

`jeecg-system-start` 的树上是：

```text
org.jeecgframework.boot3:jeecg-system-start:jar:3.9.0
\- org.jeecgframework.boot3:jeecg-module-sg:jar:3.9.0:compile
   \- com.apple.its:app-radar:jar:2.0.3-SNAPSHOT:compile
      \- com.googlecode.json-simple:json-simple:jar:1.1.1:compile
```

再用原来的调试配置启动。日志里不再出现 `ParseException`，进程走到数据源初始化。调试器的 classpath 由语言服务根据 POM 生成。若仍报同一个 `ClassNotFoundException`，执行一次 **Java: Clean Java Language Server Workspace** 后再启动。
