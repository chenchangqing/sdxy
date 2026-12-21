# MCP Inspector（官方调试与测试工具）

## Resources

* [MCP Inspector Documentation](https://modelcontextprotocol.io/docs/tools/inspector)
* [modelcontextprotocol/inspector](https://github.com/modelcontextprotocol/inspector)
* [MCP Foundations](mcp_foundations.md)
* [Hands-on MCP with LangChain](https://github.com/emarco177/langchain-course/blob/project/mcp-hands-on/hands_on/README.md)
* [Building MCP Servers and Clients with LangChain](building_mcp_servers_and_clients_with_langchain.md)
* [FastMCP: Running Servers](https://gofastmcp.com/docs/cli/running)

**MCP Inspector**（`@modelcontextprotocol/inspector`）是 MCP 官方推出的开发者调试工具。在开发、接入或排查一个 `MCP Server` 时，你**无需启动完整的 AI 客户端（如 Claude Desktop、Cursor），也不需要消耗大模型 Token**，就能直接独立连接 Server，可视化地检查和调试它暴露的所有能力。协议角色和三大原语见 [MCP Foundations](mcp_foundations.md)。

## 1. 三种运行形态

只需本地安装较新版本的 Node.js，即可通过 `npx` 直接运行（无需全局安装）：

1. **Web UI 模式（默认）**：启动本地浏览器可视化调试界面（终端会输出带一次性安全 Token 的本地访问地址，通常为 `http://127.0.0.1:6274`）。
2. **CLI 模式（`--cli`）**：非交互式命令行模式，适合快速冒烟测试或接入自动化 / CI 脚本。
3. **TUI 模式（`--tui`）**：终端交互界面，适合纯命令行或无浏览器环境。

## 2. 常用启动命令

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

## 3. Web UI 核心调试能力

* **Server Connection（连接面板）**：支持配置 `stdio`、SSE / Streamable HTTP 等传输方式，设置启动命令、参数与环境变量，点击 **Connect** 即可建立握手。
* **Tools 调试**：直观查看 Server 暴露的所有工具、描述及参数 JSON Schema，可直接填参执行并查看真实返回结果。
* **Resources 调试**：浏览并读取服务端暴露的资源列表与数据内容，验证 URI 与返回格式是否正确。
* **Prompts 调试**：查看预定义提示词模板，填入参数测试模板插值（Interpolation）后的最终输出。
* **JSON-RPC 消息监控**：实时追踪 Client 与 Server 之间往返的底层 JSON-RPC 请求、响应与通知日志，方便快速定位协议握手、参数校验或超时报错问题。

---

## 两个 Terminal：`mcpdoc` Server 与 MCP Inspector

这次动手要同时开着两个终端。它们是两个独立进程：一个是被查看的 **MCP Server**，一个是拿来连接它的 **调试客户端**。关掉任意一边，另一边都不会顶上。`mcpdoc` 的启动命令和 `llms.txt` 背景见 [MCP Foundations](mcp_foundations.md)。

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

## Inspector 页面和教程截图不是同一版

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

`mcpdoc` 启动时报 `FastMCP` 找不到、以及浏览器打开 `http://localhost:8082/` 返回 404，见 [MCP Foundations](mcp_foundations.md) 的「本次问题小结」。

2026-12-21

## 本次会话：用 Inspector 调用 `mydocs`

工作目录是 `/Users/admin/Codes/langchain`，分支是 `project/mcp-hands-on`。这一步对应课程 **04 · Invoke both tools in Inspector**，也对应路线里的 **Test the server**：不启动 Deep Agents Code，先用 Inspector 列出工具并手动调用。`mydocs` 的注册过程见 [Building MCP Servers and Clients with LangChain](building_mcp_servers_and_clients_with_langchain.md)。

这次没有改代码。`docs.py` 仍用 stdio 暴露 `search_docs` 和 `read_doc`：

```python
server = FastMCP("mydocs")
server.tool(search_docs)
server.tool(read_doc)

if __name__ == "__main__":
    server.run(transport="stdio", show_banner=True)
```

和上一节连 `mcpdoc` 不同：那时要开两个终端，一个跑 SSE 服务，一个跑 Inspector。这次只跑一条命令。Inspector 自己当 MCP client，再把 `docs.py` 当 stdio 子进程拉起来。

```mermaid
sequenceDiagram
    participant Browser
    participant Inspector as Inspector :6274
    participant FastMCP as fastmcp run docs.py
    participant Server as mydocs

    Browser->>Inspector: 打开调试页面并 Connect
    Inspector->>FastMCP: stdio 启动 docs.py
    FastMCP->>Server: 导入 server，登记两个工具
    Inspector->>Server: tools/list
    Server-->>Inspector: search_docs, read_doc
    Inspector->>Server: tools/call search_docs / read_doc
    Server-->>Inspector: URL 列表或页面 Markdown
```

### 1. 终端启动 Inspector，并顺带装上 2.20.0

在已激活的项目环境里执行课程命令：

```text
(langchain-demo) admin@Admins-MacBook-Pro langchain % uv run fastmcp dev inspector docs.py
Need to install the following packages:
@modelcontextprotocol/inspector@2.20.0
Ok to proceed? (y) y

Starting MCP inspector...

MCP Inspector Web is up and running at:
   http://127.0.0.1:6274?MCP_INSPECTOR_API_TOKEN=...

   Sandbox (MCP Apps): http://127.0.0.1:6275/sandbox

   Webhook receiver (Events): http://127.0.0.1:6274/webhooks/events

   Auth token: ...

   Secrets: OS keychain

Opening browser...
```

第一次跑时，本机还没有这份 Inspector，于是通过 npx 安装 `@modelcontextprotocol/inspector@2.20.0`。上一节笔记里的 Inspector 是 **2.19.0**，这次升到了 **2.20.0**。页面右下角也写着 `v2.20.0`。

终端打印的是带一次性 Token 的本地地址。课程要求私下打开这条链接。笔记里把 Token 写成 `...`，不要把完整地址贴到公开地方。`6274` 是调试页，`6275` 是 MCP Apps 沙箱。这条命令会一直占着终端，测完用 `Ctrl+C` 停掉。

进程关系是：

```text
uv run fastmcp dev inspector docs.py
  └─ npm exec @modelcontextprotocol/inspector fastmcp run docs.py --no-banner --transport stdio --reload
       └─ fastmcp run docs.py --no-banner --reload
```

Inspector 启动服务时加了 `--no-banner`，所以这次终端里看不到上一节那块 FastMCP banner。`docs.py` 里的 `show_banner=True` 只在直接 `uv run docs.py` 时生效。

### 2. Servers 页：先核对启动命令，再 Connect

打开链接后，首页是服务器列表。这次只有一张卡片：

| 字段 | 页面上看到的值 |
| :--- | :--- |
| Server ID | `fastmcp` |
| 状态 | 一开始是 `Disconnected` |
| Transport | `Standard I/O` |
| 启动命令 | `fastmcp run docs.py --no-banner --reload` |

卡片上的名字是 `fastmcp`，来自 Inspector 用来拉起服务的那条 `fastmcp run` 命令。真正的 MCP 服务名要等握手之后才会出现。

上一节 2.x 首页还会列出 `filesystem-server-default` 这类示例，以及后来加上的 `mcpdoc`。这次是 FastMCP 带着指定服务启动的，列表里只有当前这台 stdio server。

课程要求 Connect，并核对 Servers 页上的启动命令。打开连接开关后，卡片变成 `Connected`，旁边出现 `MCP 2025-11-25`。顶部导航也出现服务名 **mydocs**，以及 Servers / Tools / Prompts / Resources。

点 **Connection Info** 可以看到握手结果：

| 字段 | 值 |
| :--- | :--- |
| Name | `mydocs` |
| Version | `4.2.0` |
| Protocol | `2025-11-25` |
| Session | `N/A (stdio)` |
| Tools | 2 |
| Resources | 0 |
| Prompts | 0 |

`mydocs` 来自 `FastMCP("mydocs")`。`4.2.0` 是当前环境里的 FastMCP 版本。stdio 没有 HTTP session，所以 Session 写成 `N/A (stdio)`。这台服务只注册了两个工具，没有资源和提示词。

### 3. Tools 页列出两个工具，Protocol 里能看到 `tools/list`

切到 **Tools**，标题是 **Tools (2)**。列表里是：

* **Search Docs** / `search_docs`，描述是 `Find URLs by keyword or path, such as 'python/langchain/mcp'.`
* **Read Doc** / `read_doc`，描述是 `Read a page using an exact URL returned by search_docs.`

显示名是 FastMCP 从函数名生成的标题，真正调用时用的仍是 `search_docs`、`read_doc`。

右侧监测栏切到 **Protocol** 后，能看到连接后的请求顺序。时间是 UTC，所以页面上是 `03:53:54`，本地是上午 11:53。

| 时间 | 方向 | 方法 | 结果 |
| :--- | :--- | :--- | :--- |
| 03:53:54 | CLIENT → SERVER | `tools/list` | OK，12ms |
| 03:53:54 | CLIENT → SERVER | `prompts/list` | OK |
| 03:53:54 | CLIENT → SERVER | `resources/list` | OK |
| 03:53:54 | CLIENT → SERVER | `resources/templates/list` | OK |
| 03:54:28 | CLIENT → SERVER | `tools/call` `search_docs` | OK，15ms |
| 03:54:55 | CLIENT → SERVER | `tools/call` `read_doc` | OK，13ms |

课程说的「Inspect `tools/list`」就是这一条。Inspector 连上之后会自己拉工具、提示词和资源列表；后两样是空的，和 Connection Info 里的 0 对得上。

### 4. 调用 `search_docs`，拿到 4 个 MCP 文档地址

选中 `search_docs`，`query` 填 `python/langchain/mcp`，点 **Execute Tool**。结果大约 22ms，History 里是 Run #1，状态 OK。

Results 里的正文是 JSON 数组：

```json
[
  "https://docs.langchain.com/oss/python/langchain/mcp/auth",
  "https://docs.langchain.com/oss/python/langchain/mcp/connections",
  "https://docs.langchain.com/oss/python/langchain/mcp/index",
  "https://docs.langchain.com/oss/python/langchain/mcp/tools"
]
```

Structured Output 则包了一层：

```json
{
  "result": [
    "https://docs.langchain.com/oss/python/langchain/mcp/auth",
    "https://docs.langchain.com/oss/python/langchain/mcp/connections",
    "https://docs.langchain.com/oss/python/langchain/mcp/index",
    "https://docs.langchain.com/oss/python/langchain/mcp/tools"
  ]
}
```

这 4 个地址和上一章在解释器里 `search_docs("python/langchain/mcp")` 的结果相同。差别只是入口：那时是 Python 函数返回 `list[str]`，现在是 MCP 工具。FastMCP 把列表放进 `{"result": ...}`，因为结构化输出的根节点要是对象。上一节 `fastmcp list` 把返回类型显示成 `-> dict`，也是这个原因。

Protocol 里对应的 `tools/call` 参数是：

```json
{
  "name": "search_docs",
  "arguments": {
    "query": "python/langchain/mcp"
  }
}
```

### 5. 用 `/index` 地址调用 `read_doc`

课程要求复制以 `/index` 结尾的地址，不要带引号。这次填的是：

```text
https://docs.langchain.com/oss/python/langchain/mcp/index
```

`read_doc` 大约 15ms 返回。Results 是该页缓存的 Markdown，开头是：

```text
Connect LangChain agents to MCP servers with MCPAdapter.
```

Structured Output 同样包在 `result` 里。Protocol 展开后能看到 FastMCP 的包装标记：

```json
{
  "jsonrpc": "2.0",
  "id": 6,
  "result": {
    "_meta": {
      "fastmcp": {
        "wrap_result": true
      }
    },
    "content": [
      {
        "text": "Connect LangChain agents to MCP servers with MCPAdapter.\n\n..."
      }
    ]
  }
}
```

`content[0].text` 给人看，结构化结果给客户端解析。`wrap_result: true` 表示这次返回值被包进了 `result`。

在返回的 Markdown 里又能扫到上一章那三行导入：

```text
from langchain.mcp import MCPAdapter
> from langchain.mcp import MCPAdapter
from langchain.mcp import MCPAdapter
```

`read_doc` 读的仍是本地 `llms-full.txt` 缓存，不会按这个 URL 再去网上抓页面。Inspector 这次验证的是：同一对工具经过 MCP 协议之后，搜索和阅读的结果没有变。

### 6. 这一步完成了什么

上一章用 `fastmcp list` 确认了工具名和输入字段，但还没有真正调用。这一章用 Inspector 走完了课程第 4 步：

1. `uv run fastmcp dev inspector docs.py` 启动 2.20.0 调试页，并由它用 stdio 拉起 `docs.py`。
2. Servers 页的启动命令是 `fastmcp run docs.py --no-banner --reload`；Connect 之后服务名是 `mydocs`。
3. `tools/list` 看到两个工具；`search_docs` 返回 4 个 MCP 文档地址；`read_doc` 打开 overview，正文里仍有 `from langchain.mcp import MCPAdapter`。
4. Protocol 里能分别找到这两次 `tools/call`。

`docs.py` 不用改。下一步按课程 **05 · Connect Deep Agents Code**，把启动命令写成 `uv run docs.py`，让 Host 自己拉起这台 stdio server。

2026-12-21
