# 安装 LangSmith

## Resources

* [Trace with LangSmith](https://docs.langchain.com/oss/deepagents/code/quickstart#trace-with-langsmith)
* [Provider credentials](https://docs.langchain.com/oss/deepagents/code/credentials)
* [Create an account and API key](https://docs.langchain.com/langsmith/create-account-api-key)
* [Trace Deep Agents](https://docs.langchain.com/langsmith/trace-deep-agents)
* [LangSmith](https://smith.langchain.com/)
* [Deep Agents Code](../mcp/deep_agents_code.md)
* [Intergrating LangSmith](../langchain/intergrating_langsmith.md)
* [Deep Agents Skills](skills.md)
* [在 LangSmith 里看 Skills 加载](langsmith_skills.md)

## LangSmith 在这里做什么

LangSmith 用来看 Agent 的执行过程：模型调用、工具调用、子 Agent 委派，以及每一步的输入输出。Deep Agents Code（`dcode`）打开追踪后，欢迎页会多一行 `tracing:`，会话里可以用 `/trace` 打开当前线程。

本机这次配的是 **Deep Agents Code 自己的追踪**。`dcode` 的隔离环境里已经带了上报用的 Python 包，终端确认：

```text
deepagents-code 0.2.30
deepagents (SDK) 0.7.56
```

```text
langsmith 0.18.3
```

系统 `PATH` 里没有单独的 `langsmith` 命令。这次要做的是：准备 LangSmith API key，把它交给 `dcode`，再指定追踪项目名。账号和 key 的申请步骤见 [Intergrating LangSmith](../langchain/intergrating_langsmith.md)。文档不记录密钥原文。

## 本次终端状态

配置完成后，在 `/Users/admin/Codes/sdxy` 重新启动 `dcode`。欢迎页是：

```text
› dcode  v0.2.30

tracing:   'my-deep-agents-execution'
```

底部状态栏仍是 `openai:glm-5.3-flash`，工作目录是 `~/Codes/sdxy`，分支 `develop`。`tracing:` 这一行出现，说明这次启动已经打开 LangSmith 追踪，目标项目是 `my-deep-agents-execution`。

启动前，这个终端最后一条命令是：

```bash
cat ~/.deepagents/.env
```

输出：

```text
DEEPAGENTS_CODE_LANGSMITH_PROJECT=my-deep-agents-execution
```

这份全局 `.env` 只写了项目名。API key 存在 `dcode` 自己的密钥库里。

## 1. 把 LangSmith key 交给 dcode

官方推荐在会话里运行：

```text
/auth
```

列表里 LangSmith 的显示名是 **LangSmith (tracing)**。选中后粘贴 key。`/auth` 的高级面板（`F2`）可以改区域和 Project name；Project name 留空时，默认项目是 `deepagents-code`。

同一份密钥也可以从 shell 写入。`dcode auth set` 从标准输入读 key，避免密钥进入 shell 历史：

```bash
echo "$LANGSMITH_API_KEY" | dcode auth set langsmith --project my-deep-agents-execution
```

也可以先 `export LANGSMITH_API_KEY=...`，再执行：

```bash
dcode auth set langsmith --from-env LANGSMITH_API_KEY --project my-deep-agents-execution
```

本次密钥在 13:13 写入密钥库。随后在终端确认：

```bash
dcode auth list
```

```text
anthropic     missing
azure_openai  missing
google_genai  missing
langsmith     stored
openai        stored
openai_codex  missing
tavily        stored
```

```bash
dcode auth status langsmith
```

```text
langsmith  stored
```

```bash
dcode auth path
```

```text
/Users/admin/.deepagents/.state/auth.json
```

`stored` 表示 key 来自 `/auth` / `dcode auth` 这份密钥库。官方说明：存下 LangSmith key 之后，**下一次启动**就会打开追踪，并且跨会话保留。

密钥也可以写进 `~/.deepagents/.env`：

```bash
LANGSMITH_TRACING=true
LANGSMITH_API_KEY=lsv2_...
DEEPAGENTS_CODE_LANGSMITH_PROJECT="<coding-agent-tracer-session-name>"
```

只给 `dcode` 用时，可以写成 `DEEPAGENTS_CODE_LANGSMITH_API_KEY`。解析顺序是：`DEEPAGENTS_CODE_` 前缀的环境变量，然后是密钥库里存下的 key，最后是普通的 `LANGSMITH_API_KEY`。

## 2. 指定追踪项目

默认项目名是 `deepagents-code`。本次把 Deep Agents Code 自己的追踪写到 `my-deep-agents-execution`，写在全局配置里：

```bash
# ~/.deepagents/.env
DEEPAGENTS_CODE_LANGSMITH_PROJECT=my-deep-agents-execution
```

这份文件在 13:14 更新。`DEEPAGENTS_CODE_LANGSMITH_PROJECT` 只管 `dcode` 自己的模型调用、工具调用和编排。仓库 `.env` 里的 `LANGSMITH_PROJECT` 留给 `dcode` 在 shell 里跑起来的测试、脚本或本地 Agent。

只想覆盖某一个工作目录时，把同一变量写进该目录的 `.env`。

## 3. 用终端核对追踪是否打开

另开一个终端，在同一台机器上执行：

```bash
dcode config get tracing
```

本次输出开头是：

```text
LangSmith agent tracing: ON
Disable for a session: dcode --no-tracing
Or set DEEPAGENTS_CODE_LANGSMITH_TRACING=false
```

项目名这一项：

```bash
dcode config get tracing.langsmith_project --verbose
```

```text
tracing.langsmith_project = my-deep-agents-execution  (env 
(DEEPAGENTS_CODE_LANGSMITH_PROJECT, /Users/admin/.deepagents/.env))
  LangSmith project name for deepagents agent traces.
  set via env DEEPAGENTS_CODE_LANGSMITH_PROJECT  |  default deepagents-code
```

凭证这一项：

```bash
dcode config get credentials
```

和这次相关的三行是：

```text
credentials.langsmith                configured                   stored
credentials.openai                   configured                   stored
credentials.tavily                   configured                   stored
```

`dcode config` 只报告 key 是否已配置，不会打印密钥原文。

完整的 `dcode config` 里，Tracing 一段是：

```text
Tracing
  tracing.langsmith_project  my-deep-agents-execution  env
                                                     (DEEPAGENTS_CODE_LANGSMITH_PROJECT,
                                                     /Users/admin/.deepagents/.env)
  tracing.langsmith_redact   True                      default
  tracing.git_attribution    True                      default
```

`langsmith_redact` 默认打开，上报前会去掉检测到的密钥。`git_attribution` 默认打开，会给追踪加上仓库和分支。

## 4. 在会话里打开追踪

欢迎页出现 `tracing:   'my-deep-agents-execution'` 之后，跑一轮对话，再到 [LangSmith](https://smith.langchain.com/) 里打开同名项目。支持点击的终端里，可以直接点欢迎页上的项目名。

会话里也可以：

```text
/trace
```

它会打印当前线程的 LangSmith 地址，并尝试在浏览器里打开。

单次关闭追踪：

```bash
dcode --no-tracing
```

以后启动都关掉时，在 shell 或 `~/.deepagents/.env` 里设：

```bash
DEEPAGENTS_CODE_LANGSMITH_TRACING=false
```

显式写成 `false` 时，它会盖过 `LANGSMITH_TRACING=true`。关掉的是 LangSmith 上报；本地会话历史和模型请求还在。

更新日期：12/24/2026
