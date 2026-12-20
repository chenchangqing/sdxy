# Deep Agents Code

## Resources

* [Deep Agents Code](https://docs.langchain.com/oss/deepagents/code/overview)
* [Quickstart](https://docs.langchain.com/oss/deepagents/code/quickstart)
* [dcode 产品介绍](https://www.langchain.com/dcode)
* [langchain-ai/deepagents](https://github.com/langchain-ai/deepagents)（Deep Agents Code 的代码在 `libs/code`）
* [MCP tools - Deep Agents Code](https://docs.langchain.com/oss/deepagents/code/mcp-tools)
* [Config file](https://docs.langchain.com/oss/deepagents/code/config-file)
* [Provider credentials](https://docs.langchain.com/oss/deepagents/code/credentials)
* [智谱 OpenAI API 兼容](https://docs.bigmodel.cn/cn/guide/develop/openai/introduction)
* [Tavily](https://tavily.com)

## 它是什么

**Deep Agents Code**（命令名 **`dcode`**）是 LangChain 开源的终端编码 Agent，定位接近 Claude Code，或 Cursor 的终端版。它基于 **Deep Agents SDK** 构建，可以换任意支持 tool calling 的大模型，也可以在会话中切换提供商或模型。

和 Deep Agents SDK 的关系：

* **Deep Agents SDK** 是带文件系统、子 Agent、上下文管理和 skills 的 Agent harness，用 `create_deep_agent` 写自己的 Agent。
* **Deep Agents Code** 是已经做好的终端产品。装好之后直接跑 `dcode`，由它在当前项目里读代码、改文件、执行命令。

官方概述里还点了这些能力：跨会话的持久记忆、可定制的 skills、对代码执行的审批、远程 sandbox、goals / rubrics、子 Agent、上下文压缩、MCP 工具，以及用 LangSmith 追踪。

在 MCP 课里，Deep Agents Code 出现的身份是 **Host**。用户面对的是这个编程助手；它内部的 MCP client 再去连 `mydocs` 这类 MCP server。角色拆分见 [Server, client and host](server_client_and_host.md)。

## 安装并启动

官方安装命令：

```bash
curl -LsSf https://langch.in/dcode | bash
dcode
```

第一条把 `dcode` 装到本机，第二条进入交互会话。官方说明 Deep Agents Code **不正式支持 Windows**；Windows 可以在 WSL 里试。

第一次使用时，在会话里运行 `/auth`，接入模型提供商的 API key。开箱可用的提供商包括 OpenAI、Anthropic 和 Google。完整列表见官方 Providers 页。内置网页搜索用的是 Tavily，同样通过 `/auth` 加 key。

给它一个任务，例如：

```text
Create a Python script that prints "Hello, World!"
```

它会理解请求，改文件前先给出 diff，等你批准。需要时会跑 shell 命令做测试、查文档，或搜索网上的新信息。

## 本次会话：安装命令、隔离环境与全局使用

视频教程里用的是：

```bash
uv tool install --python 3.14 deepagents-code
```

官方文档主推的是：

```bash
curl -LsSf https://langch.in/dcode | bash
```

两条路装出来的是同一个东西：用 uv 建一个隔离环境，装上 PyPI 包 `deepagents-code`，并提供 `dcode` / `deepagents-code` 命令。官方卸载说明也是 `uv tool uninstall deepagents-code`。

官方脚本内部默认执行的就是：

```bash
uv tool install -U --python 3.14 --prerelease if-necessary deepagents-code
```

它还会在缺少 `uv` 时先安装 uv、把工具目录加进 `PATH`、检查 macOS 的 Xcode Command Line Tools、在已安装时检查更新，并默认把 `ripgrep` 装进 dcode 自己的工具环境。视频命令更短，适合本机已经装好 `uv` 的情况。本机安装 uv 的步骤见 [Mac 下安装 uv](../python/install_uv.md)。

当前 `deepagents-code` 0.2.27 要求 Python `>=3.14,<3.15`。官方安装脚本的默认值也是 `DEEPAGENTS_CODE_PYTHON=3.14`。这台 Mac 上的 `python3` 是 3.15.3，所以视频里显式写 `--python 3.14`，是让 uv 用 3.14 来装 dcode。

隔离环境是 uv 给某个命令行工具单独准备的一套 Python 运行空间。`dcode` 装进去之后，它用自己的解释器和依赖，和系统 Python、也和某个项目里的包分开存放。

在这台 Mac 上：

| 内容 | 路径 |
| :--- | :--- |
| 工具环境本身 | `~/.local/share/uv/tools/deepagents-code/` |
| 终端里执行的命令 | `~/.local/bin/dcode`、`~/.local/bin/deepagents-code` |
| uv 管理的 Python | `~/.local/share/uv/python/` |

`~/.local/bin/dcode` 是入口。运行 `dcode` 时，它会去上面那个工具环境里启动 Python 3.14，再加载 `deepagents-code` 及其依赖。

项目环境跟着仓库走，常见名字是 `.venv`。工具环境跟着命令走，放在用户目录下的 `uv/tools`，任何项目目录里都能启动。`uvx` 建的是用完可丢的临时环境；`uv tool install` 建的是长期保留的环境，直到执行 `uv tool uninstall deepagents-code`。卸载会删掉这个工具环境和那两个启动命令；`~/.deepagents` 里的配置、会话、密钥还会留着。

`uv tool install` 装的是给当前用户全局用的命令行工具。这里的“全局”指这台 Mac 上这个用户账号到处都能用。包本身仍放在隔离环境里。

终端能找到 `dcode`，是因为 `~/.local/bin` 已经在 `PATH` 里。这台机器的 `~/.zshrc` 第 13 行已经加载了：

```sh
. "$HOME/.local/bin/env"
```

用视频那条命令安装后，新开一个终端，进入任意项目目录执行 `dcode` 即可。官方 `curl ... | bash` 最后也是把 `dcode` 放到 `~/.local/bin`。

## 在 dcode 里配置 GLM

dcode 开箱可用的提供商是 OpenAI、Anthropic 和 Google。第一次启动时，推荐模型列表里会出现 `GLM 5.3`、`GLM 5.3 Flash` 这类条目，它们属于 Baseten 或 Fireworks，需要另外安装对应 extra，并使用那两家自己的 API key。

本课用的是智谱开放平台账号。智谱提供 OpenAI 兼容接口，所以把 dcode 的 `openai` 提供商指到智谱地址，再写入智谱 API key。密钥从 [智谱 API Keys](https://bigmodel.cn/usercenter/proj-mgmt/apikeys) 页面复制，文档不记录密钥原文。

### 1. 写 `~/.deepagents/config.toml`

```toml
[models]
default = "openai:glm-5.3-flash"
auto_classifier = "openai:glm-5.3-flash"
openai_prompt_cache_key = false

[models.providers.openai]
display_name = "Zhipu GLM"
base_url = "https://open.bigmodel.cn/api/paas/v4/"
models = ["glm-5.3-flash", "glm-5.3", "glm-5.3-flashx", "glm-5.4"]

[models.providers.openai.params]
use_responses_api = false
```

这几项各自管一件事：

| 配置 | 作用 |
| :--- | :--- |
| `base_url` | 把 OpenAI 提供商指到智谱的兼容地址 |
| `use_responses_api = false` | 智谱走 Chat Completions。dcode 的 OpenAI 提供商默认调用 Responses API，不关就会失败 |
| `openai_prompt_cache_key = false` | 阻止 dcode 额外带上 `prompt_cache_key`，避免兼容接口拒收这个字段 |
| `models` | 让这些 GLM 名字出现在 `/model` 选择器里 |
| `default` | 启动后默认使用 `openai:glm-5.3-flash` |
| `auto_classifier` | Auto 审批模式也走同一个 GLM。不写的话，OpenAI 提供商会去调 GPT Luna |

`[models].default` 的优先级高于会话里 `/model` 记下的 `recent`。

### 2. 写入智谱 API key

密钥交给 dcode 的 `openai` 提供商保存，并同时绑上智谱地址：

```bash
echo "$ZAI_API_KEY" | dcode auth set openai --base-url "https://open.bigmodel.cn/api/paas/v4/"
```

`dcode auth set` 从标准输入读 key，避免密钥进入 shell 历史。也可以先 `export ZAI_API_KEY=...`，再执行：

```bash
dcode auth set openai --from-env ZAI_API_KEY --base-url "https://open.bigmodel.cn/api/paas/v4/"
```

交互会话里也可以用 `/auth`，选 `openai`，填入同一把智谱 key，并把 base URL 设成上面的智谱地址。

确认密钥已经存上：

```bash
dcode auth status openai
```

成功时会显示 `openai  stored`。

### 3. 启动并切换模型

配置改完后重新启动 `dcode`。如果当时停在推荐模型界面，先退出再进。启动后当前模型应是 `openai:glm-5.3-flash`。会话里可以再切：

```text
/model openai:glm-5.3
/model openai:glm-5.4
```

无界面快速验证：

```bash
dcode -n "Reply with the single word pong and nothing else." --model openai:glm-5.3-flash --no-mcp --no-tracing --max-turns 1 -q
```

本机这次验证返回了 `pong`。启动时如果提示 Web search disabled，那是还没配 Tavily，和 GLM 调用无关。

## 在 dcode 里配置 Tavily

dcode 的内置网页搜索工具叫 `web_search`，背后用的是 Tavily。不用再装 extra。没有 `TAVILY_API_KEY` 时，启动会提示 Web search disabled，Agent 也就不能上网搜索。

密钥从 [tavily.com](https://tavily.com) 申请，格式以 `tvly-` 开头。官方说明免费档一般够 dcode 用。文档不记录密钥原文。本机这次沿用了之前 LangGraph 课里已经在用的那把 Tavily key。

### 1. 写入 Tavily API key

推荐存进 dcode 自己的密钥库，和 `/auth` 是同一份：

```bash
echo "$TAVILY_API_KEY" | dcode auth set tavily
```

也可以先 `export TAVILY_API_KEY=...`，再执行：

```bash
dcode auth set tavily --from-env TAVILY_API_KEY
```

交互会话里可以运行 `/auth`，选 Tavily，粘贴 key。启动时如果看到 Web search disabled，也可以直接选 Enter API key。

确认：

```bash
dcode auth status tavily
```

成功时会显示 `tavily  stored`。

### 2. 也可以写全局 `.env`

```bash
# ~/.deepagents/.env
TAVILY_API_KEY=tvly-...
```

只想给 dcode 用、不影响别的工具时，写成 `DEEPAGENTS_CODE_TAVILY_API_KEY`。

密钥优先级是：`DEEPAGENTS_CODE_TAVILY_API_KEY`，然后是 `/auth` 存下的 key，最后是普通的 `TAVILY_API_KEY`。

### 3. 重启并确认

`/auth` 存下的 Tavily key 要重新启动 dcode 后，`web_search` 才会挂上。如果走的是 `.env`，已打开的会话里可以先 `/reload`。

启动后不应再出现 Web search disabled。会话里用 `/tools` 应能看到 `web_search`。

无界面快速验证：

```bash
dcode -n "Use the web_search tool to find the official Tavily website. Reply with only that homepage URL." --model openai:glm-5.3-flash --no-mcp --no-tracing --max-turns 4 -q
```

本机这次验证返回了 `https://www.tavily.com`。

## 交互模式里常用的几件事

会话里可以直接打字，和聊天一样。下面这些命令和快捷键来自官方 Quickstart，日常够用：

| 操作 | 作用 |
| :--- | :--- |
| `/auth` | 管理模型提供商、Tavily、LangSmith 等密钥 |
| `/model` | 切换模型，或打开模型选择器 |
| `/mcp` | 查看已连接的 MCP server 和工具 |
| `/tools` | 列出当前 Agent 能用的内置工具和 MCP 工具 |
| `/threads` | 浏览并恢复以前的会话 |
| `/quit` | 退出 |
| `Shift+Tab` | 切换审批模式 |
| `!` | 进入 shell 模式，自己执行命令 |
| `@filename` | 补全文件名，并把文件内容带进提示 |
| `Escape` 或 `Ctrl+C` | 中断当前操作 |

非交互执行用 `-n`，适合脚本或 CI：

```bash
dcode -n "Write a Python script that prints hello world"
```

每次非交互运行都是新会话，对话历史不会带到下一次；记忆、skills 和配置这些文件状态会保留。非交互模式默认不执行 shell。要用命令时，用 `-S` / `--shell-allow-list` 指定允许的命令，例如 `-S "pytest,git,make"`，或 `-S recommended`。`-S all` 会允许任意 shell 命令，且没有人工确认。

## 接到 MCP server

Deep Agents Code 启动时读取 `.mcp.json`，发现各台 server 的工具，再和内置工具一起交给模型。用户级配置对这台机器上的每个项目生效：

```bash
mkdir -p ~/.deepagents
touch ~/.deepagents/.mcp.json
```

项目级配置放在项目根目录的 `.mcp.json`，或 `.deepagents/.mcp.json`。官方推荐同时接上 LangChain 的两台文档服务：

```json
{
  "mcpServers": {
    "docs-langchain": {
      "type": "http",
      "url": "https://docs.langchain.com/mcp"
    },
    "reference-langchain": {
      "type": "http",
      "url": "https://reference.langchain.com/mcp"
    }
  }
}
```

远程服务要写 `type` 和 `url`：`"http"` 是 Streamable HTTP，`"sse"` 是旧的 SSE。stdio 服务写 `command` 和 `args`，由 `dcode` 作为子进程拉起。会话里用 `/mcp` 看连接状态和工具列表。

项目级配置默认是拒绝的。交互模式会先弹出审批，列出每条 stdio 命令和远程 URL；非交互模式会跳过尚未批准的项目级 server，除非加上 `--trust-project-mcp`。

2026-12-20
