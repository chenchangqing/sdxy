# SGJeecgBoot2 调试项目不是合法 Java 项目

2026-12-15，后端已经能编译。用调试配置启动 `JeecgSystemApplication` 时，Debugger for Java 弹出：

```text
ConfigError: The project 'jeecg-system-start' is not a valid java project.
Source: Debugger for Java
```

工作区是 `/Users/admin/Downloads/SGJeecgBoot2`。启动入口在 `.vscode/launch.json`，四个配置的 `mainClass` 都是 `org.jeecg.JeecgSystemApplication`，`projectName` 当时写的是 `jeecg-system-start`。本机 Language Support for Java 是 `redhat.java` 1.59.0，语言服务是 jdt.ls 1.64.0。

## 原因

调试器按 `projectName` 到语言服务里找 Eclipse 项目。Maven 模块的 `artifactId` 是 `jeecg-system-start`，语言服务导入后的项目名是 `org.jeecgframework.boot3-jeecg-system-start`。

`java.import.maven.projectNameTemplate` 没设置时，jdt.ls 1.64 用 `[groupId]-[artifactId]` 命名。父 POM 的 `groupId` 是 `org.jeecgframework.boot3`，所以这个模块的名字是两者拼起来。语言服务工作区里的项目描述是：

```text
~/Library/Application Support/Cursor/User/workspaceStorage/<workspace-id>/redhat.java/jdt_ws/.metadata/.plugins/org.eclipse.core.resources/.projects/org.jeecgframework.boot3-jeecg-system-start/.project
```

里面的 `<name>` 就是 `org.jeecgframework.boot3-jeecg-system-start`，并且带有 `org.eclipse.jdt.core.javanature`。项目已经导入，只是和 `launch.json` 里的名字不一致。

## 解决

把 `.vscode/launch.json` 里四处 `projectName` 改成语言服务登记的名字：

```json
"projectName": "org.jeecgframework.boot3-jeecg-system-start"
```

涉及的四个配置：

| 配置名 | `projectName` |
| --- | --- |
| `JeecgSystemApplication` | `org.jeecgframework.boot3-jeecg-system-start` |
| `JeecgSystemApplication (endorclient)` | `org.jeecgframework.boot3-jeecg-system-start` |
| `JeecgSystemApplication (prod, no email)` | `org.jeecgframework.boot3-jeecg-system-start` |
| `JeecgSystemApplication (prod, no email, endorclient)` | `org.jeecgframework.boot3-jeecg-system-start` |

`preLaunchTask` 仍是 `maven: compile jeecg-system-start`。这个任务按 Maven 模块路径编译：

```bash
mvn compile -pl jeecg-module-system/jeecg-system-start -am -DskipTests
```

模块路径用 `artifactId` 所在目录，和调试器要的 Eclipse 项目名是两套名字。

改完后直接再用原来的调试配置启动。项目已经在当前语言服务工作区里，不用执行 Clean Java Language Server Workspace。

以后如果把 `java.import.maven.projectNameTemplate` 设成 `[artifactId]` 并清理语言服务工作区，导入名会回到 `jeecg-system-start`，`projectName` 要跟着改回去。
