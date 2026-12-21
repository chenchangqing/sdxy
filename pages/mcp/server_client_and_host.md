# Server, client and host（服务端、客户端与宿主）

<img src="images/mcp_03.jpg" width=80%/>

这张图是课程 **Building MCP Servers and Clients with LangChain** 的开篇架构图。它把上一节 [MCP Foundations](mcp_foundations.md) 里经常合在一起说的 **App / MCP Client** 拆成了三个角色：**Host（宿主）**、**MCP client（客户端）**、**MCP server（服务端）**。图中的例子是：宿主 **Deep Agents Code** 里的 MCP client 向名为 **`mydocs`** 的 MCP server 发起 `Tool call`，服务端执行 `search_docs` 或 `read_doc` 后把 `Result` 送回来。

底部字幕 **“我们的工具连接到不同的 MCP 主机上。”** 点出这一节要做的事：先把普通 Python 工具做成 MCP server，再接到不同的 Host 上复用。底部进度条则是整节课的路线：`Python tools` → `MCP server` → `Test the server` → `Clients & hosts` → `Shared server`。

### 完整交互图（Mermaid 还原）

```mermaid
graph LR
    subgraph Host["Host：Deep Agents Code"]
        Client["MCP client<br/>Talks to the server"]
    end

    subgraph Server["MCP server：mydocs"]
        T1["search_docs"]
        T2["read_doc"]
    end

    Client -->|"Tool call"| Server
    Server -->|"Result"| Client
```

### 1. 三个角色分别是谁

MCP 官方架构把这三者分得很清楚：**Host 管会话和多个连接，Client 负责和某一台 Server 说话，Server 只负责提供能力。**

| 角色 | 图中对应 | 职责 |
| :--- | :--- | :--- |
| **Host（宿主）** | 左侧大框，产品名是 **Deep Agents Code** | 用户直接使用的 AI 应用。负责对话、调用大模型、决定要不要用工具，并管理内部的 MCP client。同类产品还有 Cursor、Claude Desktop、Claude Code。 |
| **MCP client（客户端）** | 左侧内框，标注 **Talks to the server** | 住在 Host 里面的协议组件。它和一台 MCP server 维持一条专用连接：发现工具、发送 `Tool call`、接收 `Result`。Host 自己不直接跑 `search_docs`。 |
| **MCP server（服务端）** | 右侧大框，服务名是 **`mydocs`** | 能力提供方。对外声明并执行工具。图里暴露了两个工具：`search_docs`、`read_doc`。 |

和上一节 Protocol Gist 对照：

* 那张时序图里的 **`App`**，在这张图里被拆成了 **Host + MCP client**。
* 那张图里的 **`MCPServer`**，在这张图里就是右侧的 **`mydocs`**。
* 大模型没有单独画出来。Host 内部仍然是：用户提问 → Host 把工具列表交给 LLM → LLM 决定调用哪个工具 → **MCP client** 真正把调用发给 Server。

### 2. 左右两侧怎么配合

#### 左侧：Host 包着 MCP client

左侧大框标题是 **Host**，里面先写产品 **Deep Agents Code**，再嵌一个小框 **MCP client / Talks to the server**。

这个嵌套关系很重要：

1. 用户面对的是 Deep Agents Code 这个编程助手，不是 MCP 协议本身。
2. Deep Agents Code 启动时读取 MCP 配置（例如 `.mcp.json`），为每一个要连接的 server **各创建一个 MCP client**。
3. 图里只画了一台 server，所以只出现一个 client。如果同时还接文件系统 server、GitHub server，Host 里就会有多个 client，每个 client 只跟自己的那台 server 通信。

Deep Agents Code 作为 Host 时，stdio 类型的 server 会作为子进程被拉起，通过标准输入输出通信；HTTP 类型的 server 则按 URL 去连。配置写在项目或用户级的 `.mcp.json` 里。官方说明见 [MCP tools - Deep Agents Code](https://docs.langchain.com/oss/deepagents/code/mcp-tools)。

#### 中间：一次工具调用的往返

中间只有两根箭头，对应协议里最常见的一次 `tools/call`：

1. **`Tool call`（左 → 右）**  
   Host 里的大模型决定要查文档后，MCP client 把结构化调用发给 `mydocs`，例如调用 `search_docs` 并带上查询词。
2. **`Result`（右 → 左）**  
   `mydocs` 真正执行搜索或读文档，把结果返回给 MCP client。Host 再把这段结果交回给大模型，由模型组织最终回答。

图上没有画出握手和 `tools/list`。实际使用前，client 会先连上 server、拿到工具清单，Host 才能把 `search_docs`、`read_doc` 提供给模型。完整时序仍以上一节的 Protocol Gist 为准。

#### 右侧：`mydocs` 暴露两个文档工具

右侧大框标题是 **MCP server**，服务名是 **`mydocs`**，下面两个按钮是：

* **`search_docs`**：按关键词或问题检索文档，通常先返回较短的命中片段。
* **`read_doc`**：按检索结果再读取某一篇文档的全文。

拆成两个工具，是为了让模型先搜、再按需打开，避免一次把整库文档塞进上下文。课程前面做 Documentation Assistant 时，检索和阅读也是分开的；这里只是把同样的能力改成 MCP 工具，交给任意 Host 调用。

`mydocs` 是课程里的示例服务名。上一节用过的预置文档服务是 LangChain 的 **`mcpdoc`**，日常查官方文档则走托管地址 `https://docs.langchain.com/mcp`。三者都是 MCP server，差别在于文档从哪来、进程由谁跑。

### 3. 为什么要把 Host 和 Client 分开

上一节 Foundations 里，App 同时承担了“跟用户聊天”和“跟 MCP server 通信”。这张图把后一件事单独标成 **MCP client**，是为了后面写代码时对得上：

* **写 Host / Agent 时**：你在 Deep Agents Code、Cursor，或自己的 LangChain agent 里配置要连哪些 server。LangChain 侧可以用 `MCPAdapter` 发现工具，再交给 `create_agent`。
* **写 Client 时**：你实现或调用的是“连上某一台 server、list tools、call tool”这一层。课程后半段会自己写 client，并用它去测刚做好的 server。
* **写 Server 时**：你只关心把 `search_docs`、`read_doc` 按 MCP 规范暴露出去。Server 不需要知道对面是 Deep Agents Code 还是 Cursor。

这也解释了字幕那句话：工具一旦做成 MCP server，就可以接到**不同的 MCP 主机**上。`mydocs` 不用为 Deep Agents Code、Cursor、Claude 各写一套适配；每个 Host 自带 MCP client，按同一套协议来调。

官方定义可以对照 [Architecture overview](https://modelcontextprotocol.io/docs/learn/architecture)：

* **MCP Host**：协调并管理一个或多个 MCP client 的 AI 应用。
* **MCP Client**：维持与一台 MCP server 的连接，替 Host 取得上下文。
* **MCP Server**：向 MCP client 提供上下文的程序，可以跑在本机，也可以跑在远程。

### 4. 底部进度条：这一节会按什么顺序做

幻灯片底部是一条从左到右的课程路线，当前停在概念讲解，后面五步才是动手：

| 步骤 | 图中文字 | 这一步在做什么 |
| :--- | :--- | :--- |
| 1 | **Python tools**<br>`search_docs` | 先写出普通 Python 函数，例如搜索文档。这时它还只是本进程里的工具，别的 AI 应用调不到。 |
| 2 | **MCP server**<br>`FastMCP` | 用 FastMCP 把这些函数注册成 MCP server，对外声明工具名、描述和参数。课程环境里常见写法是 `from mcp.server.fastmcp import FastMCP`，需要把 MCP Python SDK 留在 1.x；2.x 已把 `FastMCP` 改名为 `MCPServer`。 |
| 3 | **Test the server** | 不启动完整的 Deep Agents Code，先用 [MCP Inspector](mcp_inspector.md) 或自己写的 client 列出工具、手动调用，确认 server 能返回结果。 |
| 4 | **Clients & hosts**<br>`stdio` | 写 MCP client，再把 server 接到 Host 上。`stdio` 表示 Host 把 server 当成本机子进程拉起，通过标准输入输出收发 JSON-RPC。适合单机、单用户。 |
| 5 | **Shared server**<br>`Streamable HTTP` | 把同一台 server 改成 Streamable HTTP，作为一个独立服务监听 URL。多个 client、多个 Host 可以同时连上来，这就是“共享服务器”。 |

`stdio` 和 `Streamable HTTP` 是 MCP 目前的两种标准传输：

* **stdio**：client 启动 server 子进程；server 从 `stdin` 读请求，向 `stdout` 写响应。日志应打到 `stderr`，避免污染协议流。
* **Streamable HTTP**：server 独立运行，client 用 HTTP 访问类似 `http://localhost:8000/mcp` 的端点。适合远程部署和多客户端共享。

上一节接 `mcpdoc` 时已经碰到过这两种形态：本地 `--transport stdio` 由 Host 在后台拉起进程；`--transport sse` 或官方的 `https://docs.langchain.com/mcp` 则是先把 server 跑起来，再让 Host 去连。这一节会从自己写的 `search_docs` 出发，把这条路再走一遍。

### 5. 和 Foundations 两张图怎么串起来

1. **Protocol Gist（`mcp_01.jpg`）**：讲一次完整问答里，User、App、LLM、MCPServer 如何轮流传递消息。
2. **Tools / Resources / Prompts（`mcp_02.jpg`）**：讲 server 能暴露哪三类能力，以及分别由谁触发。
3. **这一张（`mcp_03.jpg`）**：讲写代码时要把系统拆成 Host、Client、Server，并用 `mydocs` 的 `search_docs` / `read_doc` 当贯穿全节的例子。

看这张图时抓住三句话即可：

* **Host 是用户打开的那个 AI 应用**，图中是 Deep Agents Code。
* **MCP client 住在 Host 里**，专门负责跟 server 说话。
* **MCP server 只提供工具**，图中是 `mydocs`；同一套工具可以接到不同的 Host 上。

2026-12-19
