# SGJeecgBoot2 Lombok 编译失败

2026-12-15，上一篇 [构建失败](sgjeecgboot2-maven.md) 里 `mvn package` 已经通过。接着编译 `jeecg-system-start` 时，`jeecg-boot-base-core` 失败。工作目录是 `/Users/admin/Downloads/SGJeecgBoot2/jeecg-boot`。本机是 OpenJDK 17.0.21.1、Maven 3.10.3。Spring Boot 3.5.5 带进来的是 `maven-compiler-plugin` 3.14.0 和 Lombok 1.18.38。

失败的命令：

```bash
cd /Users/admin/Downloads/SGJeecgBoot2/jeecg-boot
mvn compile -pl jeecg-module-system/jeecg-system-start -am -DskipTests
```

`jeecg-boot-base-core` 报大量 `cannot find symbol`。缺的都是 Lombok 生成的成员，源码里没有手写这些方法：

| 位置 | 注解 | 编译器找不到的符号 |
| --- | --- | --- |
| `org.jeecg.common.api.vo.Result` | `@Data` | `setSuccess`、`setCode`、`setMessage`、`setResult`、`isSuccess`、`getResult` |
| `org.jeecg.common.api.dto.LogDTO` | `@Data` | `setLogType`、`setLogContent`、`setMethod`、`getLogType` |
| `org.jeecg.common.system.vo.LoginUser`、`DictModel` | `@Data` | `getUsername`、`getRealname`、`getValue`、`getText` |
| `DictAspect`、`AutoLogAspect` 等 | `@Slf4j` | 字段 `log` |

`Result.java` 上有 `@Data`，字段是 `success`、`message`、`code`、`result`。注解处理没跑时，`r.setSuccess(true)` 就会报找不到符号。

## 解决

父 POM 的编译插件只写了 `source`、`target`、`encoding`，没有指定注解处理器。在 `jeecg-boot/pom.xml` 的 `maven-compiler-plugin` 里强制开启注解处理，并把 Lombok 放到处理器路径上。版本用 Spring Boot 已有的 `${lombok.version}`，这次是 1.18.38。

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <configuration>
        <source>${java.version}</source>
        <target>${java.version}</target>
        <encoding>UTF-8</encoding>
        <proc>full</proc>
        <annotationProcessorPaths>
            <path>
                <groupId>org.projectlombok</groupId>
                <artifactId>lombok</artifactId>
                <version>${lombok.version}</version>
            </path>
        </annotationProcessorPaths>
    </configuration>
</plugin>
```

只改这一处。`jeecg-boot-base-core` 的编译 classpath 上，注解处理器也只有 Lombok，没有 MapStruct 或其他处理器要一起加。

## 验证

```bash
cd /Users/admin/Downloads/SGJeecgBoot2/jeecg-boot
mvn -pl jeecg-boot-base-core clean compile -DskipTests
```

`BUILD SUCCESS`。javac 实际参数里有：

```text
-proc:full -processorpath ~/.m2/repository/org/projectlombok/lombok/1.18.38/lombok-1.18.38.jar
```

`Result.class` 上已经有这些方法：

```text
public boolean isSuccess();
public void setSuccess(boolean);
public void setMessage(java.lang.String);
public void setCode(java.lang.Integer);
public void setResult(T);
```
