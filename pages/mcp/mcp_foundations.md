# MCP Foundations

## Resources

* [What is the Model Context Protocol (MCP)?](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro)
* [modelcontextprotocol/modelcontextprotocol](https://github.com/modelcontextprotocol/modelcontextprotocol)
* [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers)
* [MCP.so - MCP Servers Directory](https://mcp.so)
* [MCP Inspector Documentation](https://modelcontextprotocol.io/docs/tools/inspector)
* [modelcontextprotocol/inspector](https://github.com/modelcontextprotocol/inspector)
* [LangGraph llms.txt Overview](https://langchain-ai.github.io/langgraph/llms-txt-overview)
* [langchain-ai/mcpdoc](https://github.com/langchain-ai/mcpdoc)
* [Use docs programmatically](https://docs.langchain.com/use-these-docs)
* [Chat LangChain](https://chat.langchain.com)
* [LangChain MCP](https://docs.langchain.com/oss/python/langchain/mcp)

## Protocol Gist（协议核心交互流程）

<img src="images/mcp_01.jpg" width=80%/>

这张图展示了 **MCP（Model Context Protocol）最核心的端到端工作原理（Protocol Gist）**：当用户向 AI 应用提问时，应用如何通过标准化的 MCP 协议连接外部工具，并协同大模型完成“发现工具 → 决策调用 → 执行工具 → 返回结果”的完整闭环。

### 完整交互时序图（Mermaid 还原）

```mermaid
sequenceDiagram
    participant User
    participant App
    participant LLM
    participant MCPServer

    App->>MCPServer: Initializes connection
    MCPServer-->>App: Responds with available tools
    User->>App: Sends query
    App->>LLM: Sends query (With MCP Tools)
    LLM-->>App: Responds with Tool Call
    App->>MCPServer: Sends Tool Call
    MCPServer-->>App: Responds with tool response
    App->>LLM: Sends tool response
    LLM-->>App: Responds with Final Answer
    App-->>User: Responds with Final Answer
```

### 1. 四个核心角色

整个链路中共有四个参与方，其中 **`App` 是绝对的调度中枢**（`LLM` 与 `MCPServer` 之间不直接通信）：

* **User（用户）**：向应用发送自然语言需求（Query），并接收最终结果（Final Answer）。
* **App（宿主应用 / MCP Client）**：如 Claude Desktop、Cursor、Antigravity 等 AI 客户端。负责维护与 `MCPServer` 的连接、管理会话上下文，并在 `User`、`LLM` 和 `MCPServer` 之间转发消息。
* **LLM（大语言模型）**：负责理解用户意图，根据可用工具列表判断是否需要调用工具，以及在拿到工具结果后生成最终回复。
* **MCPServer（MCP 服务端）**：外部能力的提供方（例如本地文件系统、数据库、GitHub、搜索引擎等），负责向 `App` 声明可用工具并真正执行具体的工具调用。

### 2. 分阶段流程拆解

#### 阶段一：建立连接与工具发现（准备阶段）
1. **`App` → `MCPServer`：`Initializes connection`**
   `App` 启动或加载配置后，主动与 `MCPServer` 建立连接并完成 MCP 协议握手初始化。
2. **`MCPServer` → `App`：`Responds with available tools`**
   `MCPServer` 返回当前服务端可提供的所有工具清单（包括工具名称、功能描述及参数 JSON Schema）。

#### 阶段二：用户提问与模型决策（推理阶段）
3. **`User` → `App`：`Sends query`**
   用户输入具体的自然语言问题或任务。
4. **`App` → `LLM`：`Sends query (With MCP Tools)`**
   `App` 将用户的 `query` 以及刚刚从 `MCPServer` 获取到的 **MCP Tools 描述信息**一并打包发送给 `LLM`。
5. **`LLM` → `App`：`Responds with Tool Call`**
   `LLM` 推理后认为需要借助外部工具获取信息或执行操作，于是返回一个结构化的 **`Tool Call`**（指明要调用的工具名与入参）。注意：**大模型只负责“生成调用指令”，并不直接执行工具**。

#### 阶段三：执行工具与结果回传（行动阶段）
6. **`App` → `MCPServer`：`Sends Tool Call`**
   `App` 解析大模型返回的 `Tool Call`，通过 MCP 协议将调用请求转发给对应的 `MCPServer`。
7. **`MCPServer` → `App`：`Responds with tool response`**
   `MCPServer` 真正执行该工具逻辑（如查询数据、读取文件、调用第三方 API），并将执行结果 `tool response` 返回给 `App`。
8. **`App` → `LLM`：`Sends tool response`**
   `App` 把工具执行结果作为新的上下文信息补充回传给 `LLM`。

#### 阶段四：综合生成最终回答（输出阶段）
9. **`LLM` → `App`：`Responds with Final Answer`**
   `LLM` 结合原始问题和工具返回的结果，组织生成最终的自然语言答复（`Final Answer`）。*注：在复杂的 Agent 任务中，若一次工具调用不足以解决问题，步骤 5 ~ 8 会循环执行多轮，直到模型认为信息充分。*
10. **`App` → `User`：`Responds with Final Answer`**
    `App` 将最终结果渲染并呈现给用户。

### 3. 核心设计要点

* **完全解耦的枢纽架构**：`LLM` 不需要关心工具部署在哪里、用什么语言实现；`MCPServer` 也不需要绑定特定的大模型或客户端。所有连接管理、安全确认与消息路由都由 `App` 统一承担。
* **先发现、再注入**：`App` 必须先通过初始化阶段拿到 `available tools`，才能在后续推理中把工具能力作为上下文（`With MCP Tools`）提供给 `LLM`。
* **一次实现，多端复用**：只要按 MCP 规范实现一个 `MCPServer`，所有支持 MCP 的宿主 `App` 都可以即插即用地发现并调用它的工具，避免了为每个 AI 应用重复编写适配代码。

## MCP 核心原语：Tools、Resources 与 Prompts

<img src="images/mcp_02.jpg" width=80%/>

这张图从 **协议双端分工** 与 **三大核心原语（Primitives）的控制权归属** 两个维度，高度概括了 MCP 的核心能力模型：Server 负责对外“暴露（Expose）”三类能力，Client 负责按需“消费（Invoke / Query / Interpolate）”这三类能力，而三者分别由 **模型（Model）**、**应用（Application）** 和 **用户（User）** 来主导触发。

```mermaid
graph TB
    Client["MCP Client<br/>1. Invoke Tools<br/>2. Queries for Resources<br/>3. Interpolates Prompts"]
    Server["MCP Server<br/>1. Exposes Tools<br/>2. Exposes Resources<br/>3. Exposes Prompts"]

    Client <--> Server

    Server --> Tools["Tools (Model-Controlled)<br/>Retrieve/Search · Send Message · Update DB"]
    Server --> Resources["Resources (Application-Controlled)<br/>Files · DB Records · API Responses"]
    Server --> Prompts["Prompts (User-Controlled)<br/>Documentation Q&A · Transcript Summary · Output as JSON"]
```

### 1. 协议双端职责（上半部分）

`MCP Client` 与 `MCP Server` 通过双向通信建立连接，围绕同一套三大能力各自承担不同职责：

| 参与方 | 针对 `Tools` | 针对 `Resources` | 针对 `Prompts` |
| :--- | :--- | :--- | :--- |
| **MCP Server（能力提供方）** | `Exposes Tools`<br>声明并执行具体工具函数 | `Exposes Resources`<br>暴露可读取的数据资源 | `Exposes Prompts`<br>提供预定义的提示词模板 |
| **MCP Client（能力消费方）** | `Invoke Tools`<br>代大模型发起工具调用请求 | `Queries for Resources`<br>主动查询并读取数据内容 | `Interpolates Prompts`<br>接收模板并完成参数插值组装 |

---

### 2. 三大核心原语与“控制权”拆解（下半部分）

MCP 之所以把能力细分为 `Tools`、`Resources`、`Prompts` 三类，关键原因在于**它们的控制权（谁来决定何时使用）完全不同**：

#### ① `Tools`（工具）—— *Model-Controlled（由模型控制）*
* **核心定义**：`Functions invoked by the model`（由大模型触发调用的函数）。
* **工作方式**：`MCP Server` 把工具的输入参数（JSON Schema）和功能描述发给 `MCP Client`，再转交给大模型。**什么时候调用、传什么参数，完全由大模型根据对话上下文自主决策**（Client 负责代为执行并可附加人工确认）。
* **典型示例**：
  * `Retrieve / Search`：检索知识库或搜索信息
  * `Send Message`：发送通知、邮件或聊天消息
  * `Update DB`：向数据库写入或修改记录
* **关键特征**：强调**“执行动作（Action）”**，往往伴随状态变更或外部副作用。

#### ② `Resources`（资源）—— *Application-Controlled（由应用控制）*
* **核心定义**：`Data exposed to the application`（暴露给宿主应用的数据）。
* **工作方式**：类似于传统系统里的“只读数据接口（GET）”。`MCP Server` 通过 URI 暴露各类数据，**由宿主应用决定如何获取、展示或注入到模型上下文中**（例如客户端在界面上提供 `@` 文件引用菜单，或自动读取当前上下文附加给模型）。
* **典型示例**：
  * `Files`：本地文件或代码内容
  * `DB Records`：数据库表结构或查询记录
  * `API Responses`：外部接口返回的数据快照
* **关键特征**：强调**“只读上下文（Context）”**，主要为大模型提供背景资料，通常不产生副作用。

#### ③ `Prompts`（提示词模板）—— *User-Controlled（由用户控制）*
* **核心定义**：`Pre-defined templates for AI interactions`（面向 AI 交互的预定义模板）。
* **工作方式**：`MCP Server` 预先定义好高质量的提示词流程与占位参数；`MCP Client` 将其渲染为界面中的 `/` 斜杠指令、快捷按钮或表单，**由用户主动挑选并填入参数**（Client 完成模板插值 `Interpolates Prompts` 后再发给模型）。
* **典型示例**：
  * `Documentation Q&A`：文档问答模板
  * `Transcript Summary`：会议纪要/转录文本总结模板
  * `Output as JSON`：强制按指定 JSON 格式输出模板
* **关键特征**：强调**“标准化工作流入口（Workflow）”**，由用户显式触发，提升交互复用性与输出稳定性。

---

### 3. 一句话对比总结

| 原语类型 | 控制权归属 | 本质定位 | 形象类比 |
| :--- | :--- | :--- | :--- |
| **Tools** | **Model-Controlled**（模型主导） | 可执行的函数 / 动作 | 交给 AI 的“手脚”（可读写、可操作外部系统） |
| **Resources** | **Application-Controlled**（应用主导） | 可读取的数据 / 上下文 | 喂给 AI 的“参考资料”（类似只读文件或 GET 接口） |
| **Prompts** | **User-Controlled**（用户主导） | 可复用的交互模板 | 给用户点的“快捷指令 / `/` 斜杠菜单” |

## MCP Inspector（官方调试与测试工具）

**MCP Inspector**（`@modelcontextprotocol/inspector`）是 MCP 官方推出的开发者调试工具。在开发、接入或排查一个 `MCP Server` 时，你**无需启动完整的 AI 客户端（如 Claude Desktop、Cursor），也不需要消耗大模型 Token**，就能直接独立连接 Server，可视化地检查和调试它暴露的所有能力。

### 1. 三种运行形态

只需本地安装较新版本的 Node.js，即可通过 `npx` 直接运行（无需全局安装）：

1. **Web UI 模式（默认）**：启动本地浏览器可视化调试界面（终端会输出带一次性安全 Token 的本地访问地址，通常为 `http://127.0.0.1:6274`）。
2. **CLI 模式（`--cli`）**：非交互式命令行模式，适合快速冒烟测试或接入自动化 / CI 脚本。
3. **TUI 模式（`--tui`）**：终端交互界面，适合纯命令行或无浏览器环境。

### 2. 常用启动命令

```bash
# 1. 直接打开空白 Web 调试台（可在页面中手动填写连接信息）
npx @modelcontextprotocol/inspector

# 2. 调试本地 Node.js 编写的 MCP Server
npx @modelcontextprotocol/inspector node path/to/server/index.js

# 3. 调试 npm 发布的 MCP Server
npx -y @modelcontextprotocol/inspector npx @modelcontextprotocol/server-filesystem /path/to/directory

# 4. 调试 Python / uvx 发布的 MCP Server
npx @modelcontextprotocol/inspector uvx mcp-server-git --repository /path/to/repo

# 5. CLI 模式：快速列出某个 Server 的 tools 并退出
npx @modelcontextprotocol/inspector --cli node path/to/server/index.js --method tools/list

# 6. TUI 模式：在终端内交互调试
npx @modelcontextprotocol/inspector --tui node path/to/server/index.js
```

### 3. Web UI 核心调试能力

* **Server Connection（连接面板）**：支持配置 `stdio`、SSE / Streamable HTTP 等传输方式，设置启动命令、参数与环境变量，点击 **Connect** 即可建立握手。
* **Tools 调试**：直观查看 Server 暴露的所有工具、描述及参数 JSON Schema，可直接填参执行并查看真实返回结果。
* **Resources 调试**：浏览并读取服务端暴露的资源列表与数据内容，验证 URI 与返回格式是否正确。
* **Prompts 调试**：查看预定义提示词模板，填入参数测试模板插值（Interpolation）后的最终输出。
* **JSON-RPC 消息监控**：实时追踪 Client 与 Server 之间往返的底层 JSON-RPC 请求、响应与通知日志，方便快速定位协议握手、参数校验或超时报错问题。

---

## `llms.txt`（面向大模型的文档索引标准）

**`llms.txt`**（由 Answer.AI 的 Jeremy Howard 在 [llmstxt.org](https://llmstxt.org) 提出）是一项专门为大模型和 AI 编程助手设计的网站文档开放约定：网站在根路径下提供一个结构清晰、纯 Markdown 格式的 **`/llms.txt`** 索引文件（部分站点还会额外提供包含全量正文的 **`/llms-full.txt`**），用来替代杂乱的 HTML 页面供 AI 读取。

### 1. 为什么需要 `llms.txt`？

* **传统网页对 AI 很不友好**：普通文档网页包含大量导航栏、侧边栏、广告、样式脚本与 HTML 标签，不仅浪费大量上下文 Token，还经常因为前端动态渲染导致抓取信息残缺。
* **面向 AI 的“轻量级站点地图”**：`llms.txt` 用极简的 Markdown 标题、摘要和直达 `.md` 正文的链接把整站知识组织起来。AI 只需先读一遍 `llms.txt` 了解全局目录，再按需精准拉取相关章节的纯 Markdown 原文，**无需搭建复杂的向量检索（RAG）或 HTML 清洗管道**。

### 2. 典型文件结构

一份标准的 `llms.txt` 通常遵循如下简洁的 Markdown 结构：

```markdown
# 项目名称

> 一句话概括该项目的核心定位与用途

补充背景说明（可选）。

## Docs

- [快速开始](https://example.com/docs/quickstart.md): 安装与首个示例教程
- [API 参考](https://example.com/docs/api.md): 核心接口与参数说明
```

### 3. `llms.txt` 与 MCP 的典型结合：`mcpdoc`

目前越来越多技术文档原生提供了 `llms.txt`，例如 Resources 中提到的 LangGraph 文档：
* **LangGraph Python**：`https://langchain-ai.github.io/langgraph/llms.txt`
* **LangGraph JS**：`https://langchain-ai.github.io/langgraphjs/llms.txt`

在 MCP 生态中，LangChain 团队开源了 **`mcpdoc`**（`langchain-ai/mcpdoc`），把 `llms.txt` 与 MCP 协议结合起来：

1. **为什么不用 IDE 自带网页抓取？** 许多 AI IDE 自带的联网/查文档机制往往是“黑盒”的，开发者很难控制它读了哪份文档、哪个版本，也不易审计。
2. **`mcpdoc` 的做法**：开发者通过 `mcpdoc` 显式配置一个或多个 `llms.txt` 源，将其封装为一个标准的 MCP Server，并向客户端暴露 `fetch_docs` 等工具。
3. **实际效果**：AI 助手在需要查阅框架用法时，先读取 `llms.txt` 目录，再通过 MCP 工具精准抓取对应页面文档——**来源权威可控、Token 占用更低、且每次文档读取都在 MCP 调用日志中透明可查**。

#### 启动示例（使用 `uvx` 启动 LangGraph 文档 MCP Server）

```bash
uvx --from mcpdoc --with 'mcp<2' mcpdoc \
  --urls "LangGraph:https://langchain-ai.github.io/langgraph/llms.txt" \
  --transport sse \
  --port 8082 \
  --host localhost
```

`--with 'mcp<2'` 用来把 MCP Python SDK 钉在 1.x。不写这一段时，`uv` 会装上 `mcp` 2.x，`mcpdoc` 在导入 `FastMCP` 时直接退出。原因和另外两个启动时的坑见文末「本次问题小结」。

这条命令会占住当前终端。调试它时再开一个终端跑 MCP Inspector，两边的分工见下一节。启动后，也可以在支持 SSE 的客户端里接入 `http://localhost:8082/sse`。日常查文档不必再自建这个进程，LangChain 已经把同一套文档做成托管的 Streamable HTTP 服务，见文末「使用官方 MCP」。

## 两个 Terminal：`mcpdoc` Server 与 MCP Inspector

这次动手要同时开着两个终端。它们是两个独立进程：一个是被查看的 **MCP Server**，一个是拿来连接它的 **调试客户端**。关掉任意一边，另一边都不会顶上。

```mermaid
sequenceDiagram
    participant Browser
    participant Inspector as Inspector :6274
    participant Mcpdoc as mcpdoc :8082

    Browser->>Inspector: 打开调试页面
    Inspector->>Mcpdoc: GET /sse
    Mcpdoc-->>Inspector: event endpoint /messages/?session_id=...
    Inspector->>Mcpdoc: POST /messages（ListTools / CallTool）
    Mcpdoc-->>Inspector: 工具列表或文档内容
```

### 1. Terminal A：`mcpdoc`（MCP Server，端口 8082）

工作目录是 `~/Codes/mcpdoc`。下面这条命令把 LangGraph 与 LangChain 两份 `llms.txt` 包成 SSE 服务，并一直占着终端：

```bash
uvx --from mcpdoc --with 'mcp<2' mcpdoc \
  --urls "LangGraph:https://langchain-ai.github.io/langgraph/llms.txt" "LangChain:https://python.langchain.com/llms.txt" \
  --transport sse \
  --port 8082 \
  --host localhost
```

看到 `Uvicorn running on http://localhost:8082` 就说明 Server 已经在听。这个进程负责：

* 在 `GET /sse` 上维持 SSE 长连接，并下发本次会话的消息地址 `/messages/?session_id=...`
* 在 `POST /messages/` 上接收 Inspector（或其他 MCP Client）的 JSON-RPC 请求，例如 `ListToolsRequest`、`ListResourcesRequest`、`ListPromptsRequest`、`CallToolRequest`
* 真正去拉取 `llms.txt` 和对应文档页。工具被调用时，日志里会出现 `HTTP Request: GET https://langchain-ai.github.io/langgraph/llms.txt`

浏览器不要把 `8082` 当成网页端口。根路径 `/` 没有页面。

### 2. Terminal B：MCP Inspector（调试客户端，端口 6274）

工作目录任意，这次是在笔记仓库 `~/Codes/sdxy` 里启动的。这条命令启动的是客户端，不是文档服务：

```bash
npx @modelcontextprotocol/inspector
```

终端会打印带一次性 Token 的地址，形如 `http://127.0.0.1:6274?MCP_INSPECTOR_API_TOKEN=...`。用终端里给出的完整链接打开。Inspector 还会占用 `6275`，作为 MCP Apps 的沙箱。

在页面里把传输方式设为 SSE，URL 填 `http://localhost:8082/sse`。Inspector 作为 MCP Client 去连 Terminal A，再把工具、资源和协议报文画出来。

### 3. 怎么判断两边已经对上

| 现象 | 出现在哪边 | 含义 |
| :--- | :--- | :--- |
| `Uvicorn running on http://localhost:8082` | Terminal A | Server 在听 8082 |
| `GET /sse` 返回 `200 OK` | Terminal A | 有客户端接上了 SSE |
| `POST /messages/?session_id=...` 返回 `202 Accepted` | Terminal A | 客户端在发 JSON-RPC |
| `Processing request of type ListToolsRequest` | Terminal A | 握手后在拉工具列表 |
| `HTTP Request: GET .../llms.txt` | Terminal A | 工具被调用，正在抓文档 |
| `MCP Inspector Web is up and running at http://127.0.0.1:6274` | Terminal B | 调试页面已就绪 |

`uvx` 不使用当前已经激活的 Python 虚拟环境，`npx` 拉的是 Node 包。两个终端的依赖互不影响：一边钉住 `mcp<2`，不会改变另一边的 Inspector 版本。

## 本次问题小结

按教程把 `mcpdoc` 和 Inspector 跑起来时，连续碰到三处版本和入口不一致。服务最后是通的：Inspector 连上 `/sse` 之后，Terminal A 里出现了 `ListToolsRequest`，以及抓取 `llms.txt` 的 `CallToolRequest`。

### 1. `mcpdoc` 启动即报 `No module named 'mcp.server.fastmcp'`

`uvx --from mcpdoc mcpdoc` 会解析依赖 `mcp[cli]>=1.4.1`。这个约束没有上限，本次装到了 `mcp 2.3.0`。`mcpdoc` 仍在执行 `from mcp.server.fastmcp import FastMCP`，而 MCP Python SDK 2.x 已把 `FastMCP` 改名为 `MCPServer`，旧路径会主动抛出 `ModuleNotFoundError`。

就算先在本地虚拟环境里执行了 `uv pip install .`，后面的 `uvx` 也不会用这个环境，它会另起一份隔离安装。

处理办法是在 `uvx` 里把 SDK 钉在 2 以下：

```bash
uvx --from mcpdoc --with 'mcp<2' mcpdoc \
  --urls "LangGraph:https://langchain-ai.github.io/langgraph/llms.txt" \
  --transport sse \
  --port 8082 \
  --host localhost
```

若改用已经建好的 `(mcpdoc)` 虚拟环境，则先执行 `uv pip install 'mcp<2'`，再直接运行 `mcpdoc`，不要再套一层 `uvx`。

### 2. 浏览器打开 `http://localhost:8082/` 返回 404

Server 起来之后，`/`、`/json/version`、`/favicon.ico` 都会 404。这是浏览器在找网页和图标，不是 MCP 握手失败。SSE 传输没有首页，入口是 `http://localhost:8082/sse`。对这个地址发 `GET` 会返回 `200`，`Content-Type` 为 `text/event-stream`，并推送一行 `event: endpoint`，数据是 `/messages/?session_id=...`。

### 3. Inspector 页面和教程截图不是同一版

教程截图标题是 **MCP Inspector v0.6.0**：左侧是 Transport Type、URL 和 Connect。不带版本号的 `npx @modelcontextprotocol/inspector` 会安装当前最新版，本次是 **2.19.0**。2.x 的首页是服务器列表，第一次启动会在 `~/.mcp-inspector/mcp.json` 里放入三个断开的示例：`filesystem-server-default`、`everything-server-default`、`example-server-default`。它们不是 8082 上的 `mcpdoc`。

要对齐教程界面：

```bash
npx @modelcontextprotocol/inspector@0.6.0
```

继续用 2.19.0 时，在 **Add server** 里按下面填。Command、Arguments、Environment、Working directory 只属于 stdio；传输方式改成 SSE 之后，这些字段会消失，只留下 URL：

| 字段 | 值 |
| :--- | :--- |
| Server ID | `mcpdoc` |
| Transport | `sse (Server-Sent Events)` |
| URL | `http://localhost:8082/sse` |

点 Add 之后，还要在卡片上打开连接开关。传输方式不要选 `stdio (local process)` 或 `streamable-http`：这次的 `mcpdoc` 是用 `--transport sse` 启动的，协议入口就是 `/sse`。

---

## 本次接入本地 MCP 问题小结（Antigravity + `mcpdoc`）

把 `langgraph-docs-mcp` 接入 Antigravity 并尝试让请求走本地终端 `mcpdoc` 进程时，先后踩了四处容易混淆的坑。最终通过 `mcp-proxy` 桥接到本地 `8082` 端口的 SSE 服务，成功在对话中拉取到了 LangGraph 官方文档。

### 1. 关掉终端里的 `uvx ... mcpdoc`，Antigravity 里依然是绿色

* **现象**：在终端里停掉 `uvx --from mcpdoc --with 'mcp<2' mcpdoc ...` 后，Antigravity 的 MCP Servers 面板里 `langgraph-docs-mcp` 依然显示正常连接，甚至还能响应 `list_doc_sources`。
* **原因**：Antigravity 全局配置 `~/.gemini/config/mcp_config.json` 中原本使用的是 `--transport stdio`（`"command": "/Users/admin/.local/bin/uvx"`，`"args"` 中包含 `"--from", "/Users/admin/Codes/mcpdoc"`）。在 `stdio` 模式下，**宿主客户端会在后台自己拉起并托管一个独立的 `mcpdoc` 子进程**，与终端里手动启动的 `--transport sse --port 8082` 进程完全无关。

### 2. 对照教程截图配置本地 `stdio` 后，终端还是看不到请求日志

* **现象**：参考教程里的 `claude_desktop_config.json`（`--from` 指向本地克隆的 `mcpdoc` 仓库目录、`--transport stdio`，并带了 `--port 8081 --host localhost`）配置后，调用 MCP 工具时终端里的 `uv mcpdoc` 进程没有任何 `CallToolRequest` 日志。
* **原因**：
  * 教程所谓“指向本地”，指的是 **`uvx` 从本地仓库目录启动代码**（不走远程 PyPI），而不是“连接终端里跑的服务端口”。无论是 Claude Desktop 还是 Antigravity，只要配的是 `--transport stdio`，就都是客户端自己在后台起子进程。
  * 查看 `mcpdoc/cli.py` 可知，`--host` 和 `--port` 参数明确标注 `only used with --transport sse`，在 `stdio` 模式下会被忽略。终端里之前看到的 `GET /sse`、`POST /messages/` 日志来自连接 SSE 端口的调试客户端（如 MCP Inspector），而不是 `stdio` 进程。

### 3. 如何让 Antigravity 真正连到终端手启的本地 SSE 服务

* **约束**：Antigravity 原生支持 `stdio` 和 Streamable HTTP（`/mcp`），**不直接支持旧版 HTTP+SSE（`/sse`）**；而 `mcpdoc` 仅支持 `stdio` 和 `sse`。
* **解决**：保留终端里的 SSE 进程，在 `~/.gemini/config/mcp_config.json` 中改用本地代理（本次实测验证通过 `mcp-proxy`，也可使用 `mcp-remote`）以 `stdio` 方式桥接到 `http://localhost:8082/sse`：

  ```json
  {
    "mcpServers": {
      "langgraph-docs-mcp": {
        "command": "/Users/admin/.local/bin/uvx",
        "args": [
          "mcp-proxy",
          "--transport",
          "sse",
          "http://localhost:8082/sse"
        ]
      }
    }
  }
  ```

* **生效前提**：修改 `mcp_config.json` 后，必须在界面 **Additional Options (...) > MCP Servers** 中重载/刷新 `langgraph-docs-mcp`，旧的后台连接才会切换过来。

### 4. `list_doc_sources` 正常，但 `fetch_docs` 报 `Error: URL not allowed`

* **现象**：调用 `fetch_docs("https://docs.langchain.com/oss/python/langgraph/add-memory.md")` 返回：
  `Error: URL not allowed. Must start with one of the following domains: https://langchain-ai.github.io/, https://python.langchain.com/`
* **原因**：`llms.txt` 索引托管在 `langchain-ai.github.io` 和 `python.langchain.com`，但正文链接已经迁移到了 `https://docs.langchain.com/`。查看 `mcpdoc/main.py` 的校验逻辑可知，服务端默认只把 `llms.txt` 自身所在域名加入白名单，且使用 `url.startswith(domain)` 做前缀判断（因此额外域名必须带 `https://` 协议头）。
* **解决**：在**实际运行 `mcpdoc` 的终端命令**中加上 `--follow-redirects` 与 `--allowed-domains "https://docs.langchain.com/"`（注意先 `Ctrl+C` 彻底停掉占着 `8082` 端口的旧进程，重启后再在 Antigravity 里刷新一次 MCP）：

  ```bash
  uvx --from /Users/admin/Codes/mcpdoc --with 'mcp<2' mcpdoc \
    --urls "LangGraph:https://langchain-ai.github.io/langgraph/llms.txt" "LangChain:https://python.langchain.com/llms.txt" \
    --follow-redirects \
    --allowed-domains "https://docs.langchain.com/" \
    --transport sse \
    --port 8082 \
    --host localhost
  ```

### 一句话对比：`stdio` 直连 vs `mcp-proxy` 连本地 SSE

| 方案 | 进程归属 | 终端能否看到请求日志 | 适用场景 |
| :--- | :--- | :--- | :--- |
| **`stdio` 直连本地仓库**（`--from ~/Codes/mcpdoc --transport stdio`） | Antigravity 后台托管 | 看不到 | 日常稳定使用，免去每次手启终端服务 |
| **`mcp-proxy` 桥接本地 SSE**（`http://localhost:8082/sse`） | 自己终端手动启停 | 可以实时看到 | 学习协议交互、配合 Inspector 调试或实时观察调用日志 |

---

## 改成 `stdio` 模式

在通过 `mcp-proxy` + SSE 完成链路和日志验证后，本地配置曾切回 `stdio`：**依然通过 `--from /Users/admin/Codes/mcpdoc` 加载本地源码**，子进程交给客户端在后台拉起，不再占用 `8082`。这一节保留当时的两份本地配置，用来对照协议差异。本机现在查 LangChain 文档走的是文末的官方托管服务，不再使用下面这份 `stdio` 配置。

### 1. 修改 `~/.gemini/config/mcp_config.json`

将 `langgraph-docs-mcp` 的配置改回 `stdio` 模式，并保留 `--with mcp<2`、`--follow-redirects` 与 `--allowed-domains` 参数：

```json
{
  "mcpServers": {
    "langgraph-docs-mcp": {
      "command": "/Users/admin/.local/bin/uvx",
      "args": [
        "--from",
        "/Users/admin/Codes/mcpdoc",
        "--with",
        "mcp<2",
        "mcpdoc",
        "--urls",
        "LangGraph:https://langchain-ai.github.io/langgraph/llms.txt",
        "LangChain:https://python.langchain.com/llms.txt",
        "--transport",
        "stdio",
        "--follow-redirects",
        "--allowed-domains",
        "https://docs.langchain.com/"
      ]
    }
  }
}
```

### 2. 切换后的收尾步骤

1. 在 Antigravity 右上角 **Additional Options (...) > MCP Servers** 中刷新 / 重载 `langgraph-docs-mcp`，让客户端重新拉起 `stdio` 子进程。
2. 之前终端里监听 `8082` 端口的 `uv mcpdoc` SSE 进程可以直接 `Ctrl+C` 关掉，后续使用无需再额外开终端运行服务端。

### 3. 两种本地配置对比：`mcp-proxy` 桥接 SSE vs `mcpdoc` 直连 `stdio`

虽然下面两份配置写在 `mcp_config.json` 里的 `"command"` 都是 `/Users/admin/.local/bin/uvx`，但**子进程扮演的角色、通信链路和参数放置位置完全不同**：

#### 配置 A：`mcp-proxy` 桥接本地 SSE（两跳架构）

```json
{
  "mcpServers": {
    "langgraph-docs-mcp": {
      "command": "/Users/admin/.local/bin/uvx",
      "args": [
        "mcp-proxy",
        "--transport",
        "sse",
        "http://localhost:8082/sse"
      ]
    }
  }
}
```

* **通信链路**：`Antigravity <--(stdio)--> mcp-proxy <--(HTTP/SSE)--> 终端手动启动的 mcpdoc (:8082)`。
* **核心角色**：`mcp-proxy` 只是一个**协议转换代理**，用来解决 Antigravity 原生不直接支持旧版 `/sse` 的问题。它本身不包含 `mcpdoc` 业务逻辑，也不需要知道文档源在哪。
* **参数位置**：`--from /Users/admin/Codes/mcpdoc`、`--with mcp<2`、`--urls`、`--follow-redirects`、`--allowed-domains` 全都写在**你自己在终端运行的 `mcpdoc` 启动命令**里，`mcp_config.json` 只写代理目标地址 `http://localhost:8082/sse`。
* **运行特性**：必须先手动在终端启动 `8082` 服务才能连上；终端里可以实时看到 `ListToolsRequest`、`CallToolRequest` 等请求日志，关掉终端服务就立即断开。

#### 配置 B：`mcpdoc` 直连 `stdio`（一跳架构）

```json
{
  "mcpServers": {
    "langgraph-docs-mcp": {
      "command": "/Users/admin/.local/bin/uvx",
      "args": [
        "--from",
        "/Users/admin/Codes/mcpdoc",
        "--with",
        "mcp<2",
        "mcpdoc",
        "--urls",
        "LangGraph:https://langchain-ai.github.io/langgraph/llms.txt",
        "LangChain:https://python.langchain.com/llms.txt",
        "--transport",
        "stdio",
        "--follow-redirects",
        "--allowed-domains",
        "https://docs.langchain.com/"
      ]
    }
  }
}
```

* **通信链路**：`Antigravity <--(stdio)--> mcpdoc (直接加载本地源码 /Users/admin/Codes/mcpdoc)`。
* **核心角色**：没有中间代理，也没有 HTTP/SSE 端口。Antigravity 直接把 **`mcpdoc` 服务端本体**作为自己的子进程拉起来，通过标准输入输出（`stdin`/`stdout`）收发 JSON-RPC。
* **参数位置**：因为由客户端直接启动 `mcpdoc`，所以本地源码路径（`--from`）、依赖版本锁定（`--with mcp<2`）、文档源（`--urls`）、重定向（`--follow-redirects`）以及域名白名单（`--allowed-domains`）**全部直接写在 `mcp_config.json` 的 `args` 中**。
* **运行特性**：同样运行的是本地 `/Users/admin/Codes/mcpdoc` 源码，但进程生命周期完全由 Antigravity 在后台托管；无需额外开终端手启服务，因此终端也看不到服务端日志。

#### 关键差异一览

| 对比维度 | 配置 A：`mcp-proxy` 桥接 SSE | 配置 B：`mcpdoc` 直连 `stdio` |
| :--- | :--- | :--- |
| **实际通信链路** | 客户端 ↔ `mcp-proxy`（`stdio`）↔ `mcpdoc`（`SSE :8082`） | 客户端 ↔ `mcpdoc`（`stdio`） |
| **是否加载本地源码** | 是（由你终端启动 `mcpdoc` 时决定） | 是（通过 `--from /Users/admin/Codes/mcpdoc` 指定） |
| **`mcpdoc` 进程由谁管理** | 开发者在终端手动启停 | Antigravity 在后台自动拉起和托管 |
| **业务参数写在哪里** | 终端启动命令里（`mcp_config.json` 只填 SSE URL） | 直接写在 `mcp_config.json` 的 `args` 里 |
| **是否占用本地端口** | 是（如 `8082`） | 否（纯 `stdin`/`stdout` 管道通信） |
| **能否在终端看请求日志** | 可以实时看到 | 看不到（日志在宿主后台管道内） |
| **适用场景** | 调试协议交互、配合 MCP Inspector、观察实时日志 | 本地开箱即用，免手启终端；日常查文档已改走官方托管服务 |

---

## 使用官方 MCP

前面几节用本地 `mcpdoc` 把 MCP 的握手、SSE、stdio 和 `mcp-proxy` 桥接走通了。日常查阅 LangChain、LangGraph、LangSmith 文档时，改用 LangChain 自己托管的 MCP 服务：客户端直接连公网的 Streamable HTTP 端点，本机不再启动 `mcpdoc`，也不再处理 `mcp` 2.x 把 `FastMCP` 改名、`llms.txt` 域名迁到 `docs.langchain.com` 之后的白名单问题。

说明写在 [Use docs programmatically](https://docs.langchain.com/use-these-docs)。服务公开，不需要 API key。

### 1. 两台互补的服务器

官方建议两台一起接。一台讲概念和教程，一台给类、方法和签名。

| 配置名 | URL | 覆盖范围 |
| :--- | :--- | :--- |
| `docs-langchain` | `https://docs.langchain.com/mcp` | LangChain、LangGraph、LangSmith 的概念、教程和产品文档 |
| `reference-langchain` | `https://reference.langchain.com/mcp` | 各包的 API reference：类、方法、参数和签名 |

对 `https://docs.langchain.com/mcp` 发 `initialize` 得到的服务信息是：协议版本 `2025-03-26`，服务名 **Docs by LangChain**，版本 `1.0.0`。能力里有 tools 和 resources，没有 prompts（`prompts/list` 返回 `Method not found`）。

传输是 **Streamable HTTP**。Cursor 用字段 `url`，Antigravity 用字段 `serverUrl`（`url` 也能识别，官方示例写的是 `serverUrl`）。Antigravity 不接受旧的 HTTP+SSE，所以前面为了连 `http://localhost:8082/sse` 才需要 `mcp-proxy`；官方这个地址本身就是它原生支持的 HTTP。

### 2. 本机已经写入的配置

两台客户端目前都只接了文档服务器，配置名是 `langchain-docs`，还没有加上 `reference-langchain`。

Cursor，`~/.cursor/mcp.json`：

```json
{
  "mcpServers": {
    "langchain-docs": {
      "url": "https://docs.langchain.com/mcp"
    }
  }
}
```

Antigravity，`~/.gemini/config/mcp_config.json`：

```json
{
  "mcpServers": {
    "langchain-docs": {
      "serverUrl": "https://docs.langchain.com/mcp"
    }
  }
}
```

`agy mcp list` 里这条显示为 `http`、`enabled`，地址是 `https://docs.langchain.com/mcp`。Antigravity 若已经开着，要在 **Additional Options (...) > MCP Servers** 里刷新一次，才会丢掉之前的本地 `mcpdoc` 子进程。

按官方示例把两台都接上时，字段保持各自客户端的写法：

```json
{
  "mcpServers": {
    "docs-langchain": {
      "url": "https://docs.langchain.com/mcp"
    },
    "reference-langchain": {
      "url": "https://reference.langchain.com/mcp"
    }
  }
}
```

```json
{
  "mcpServers": {
    "docs-langchain": {
      "serverUrl": "https://docs.langchain.com/mcp"
    },
    "reference-langchain": {
      "serverUrl": "https://reference.langchain.com/mcp"
    }
  }
}
```

上一份是 Cursor，下一份是 Antigravity。

### 3. `docs-langchain` 实际暴露的工具

握手后 `tools/list` 返回三个工具。除 `submit_feedback` 外，服务是只读的，范围限于已发布的 Docs by LangChain 站点。

| 工具 | 参数 | 作用 |
| :--- | :--- | :--- |
| `search_docs_by_lang_chain` | `query` | 按自然语言搜索文档，返回片段、标题和页面链接 |
| `query_docs_filesystem_docs_by_lang_chain` | `command` | 在一份只存在于内存中的文档文件系统上做只读查询 |
| `submit_feedback` | `path`、`feedback` | 把文档错误、过时或缺失报告给文档团队 |

读全文没有单独的 “get page” 工具。搜索结果里的 URL 路径 `/some/page` 对应虚拟文件 `/some/page.mdx`，再用第二个工具执行 `head` 或 `cat`。这个 `command` 不是本机 shell，也不会打到 LangChain 的服务器操作系统上；每次调用工作目录都回到 `/`，单次输出截断在 30KB。先用 `tree / -L 2` 或搜索结果确认路径，再读文件。

另外有一条 resource：`mintlify://skills/langchain`。它是给客户端按任务读取的 Markdown 指引，覆盖 LangChain、LangGraph、Deep Agents 和 LangSmith 的使用场景。

### 4. 和本地 `mcpdoc` 怎么分工

| | 本地 `mcpdoc` | 官方 MCP |
| :--- | :--- | :--- |
| **地址** | `stdio`，或 `http://localhost:8082/sse` | `https://docs.langchain.com/mcp` |
| **谁跑进程** | 本机 `uvx` / 终端里的 Uvicorn | LangChain 托管 |
| **适合做什么** | 看 SSE 报文、用 Inspector 对工具、对照 `stdio` 和代理 | 写代码时查当前文档和 API |
| **文档从哪来** | 自己指定的 `llms.txt`，正文域名要另外加白名单 | 站点当前已发布的页面 |
| **终端日志** | SSE 模式下看得到 `CallToolRequest` | 在客户端自己的 MCP 面板里看 |

本地 `8082` 可以继续留给 Inspector。查文档时以官方服务为准，关掉终端里的 `mcpdoc` 不影响 Cursor 和 Antigravity 里的 `langchain-docs`。

2026-12-17
