# Deploying Our MCP Server to the Cloud whth FastMCP Gateway

## Resources

* [Fork the LangChain Docs MCP Server sample](https://github.com/emarco177/langchain-docs-mcp-server)
* [FastMCP Gateway dashboard](https://horizon.prefect.io/)
* [FastMCP Gateway deployment](https://gofastmcp.com/docs/deployment/fastmcp-gateway)
* [Connect GitHub to FastMCP Gateway](https://horizon.prefect.io/)
* [Authentication inf FastMCP Gateway](https://docs.horizon.prefect.io/platform/authentication)
* [Connect Deep Agents Code](https://github.com/emarco177/langchain-docs-mcp-server#connect-deep-agents-code)
* [MCP tools - Deep Agents Code](https://docs.langchain.com/oss/deepagents/code/mcp-tools)
* [OAuth login](https://docs.langchain.com/oss/deepagents/code/mcp-tools#oauth-login)
* [Google Cloud](docs.cloud.google.com/run/docs/host-mcp-servers)
* [Cloud Flare](developers.cloudflare.com/agents/model-context-protocol/protocol/transport)
* [Building MCP Servers and Clients with LangChain](building_mcp_servers_and_clients_with_langchain.md)
* [Deep Agents Code](deep_agents_code.md)

## 部署步骤

这一节把课程示例仓库 [langchain-docs-mcp-server](https://github.com/emarco177/langchain-docs-mcp-server) 部署到 [FastMCP Gateway](https://horizon.prefect.io/)。Gateway 从 GitHub 拉代码、装依赖、把 FastMCP server 跑起来，并给出一个以 `/mcp` 结尾的公网地址。本地写过的 `search_docs` / `read_doc` 见 [Building MCP Servers and Clients with LangChain](building_mcp_servers_and_clients_with_langchain.md)。

### 1. Fork 示例仓库

打开 [emarco177/langchain-docs-mcp-server](https://github.com/emarco177/langchain-docs-mcp-server)，点 **Fork**，把仓库复制到自己的 GitHub 账号下。后面 Gateway 部署的是这份 fork，不是原仓库。

示例仓库根目录已经有部署需要的文件：

| 文件 | 作用 |
| :--- | :--- |
| `docs.py` | 定义 FastMCP 实例 `server`，并注册 `search_docs`、`read_doc` |
| `pyproject.toml` | 声明 FastMCP、HTTPX 等依赖 |
| `uv.lock` | 锁住已解析的包版本 |

这个 server 不需要 API key，也不需要环境变量。启动时会下载 LangChain 文档导出并建内存索引，所以部署环境需要能访问外网。

### 2. 登录 FastMCP Gateway

打开 [https://horizon.prefect.io/](https://horizon.prefect.io/)，用 GitHub 账号登录。

### 3. 添加 Hosted server

登录后按这个路径进入托管部署：

**MCP Servers → Add server → Hosted**

Hosted 表示 Gateway 自己托管这个 server：从 GitHub 构建、部署，并分配 `https://<server-name>.fastmcp.app/mcp` 这样的地址。

### 4. 授权 GitHub，并选中 fork

第一次部署时，Gateway 会要求连接 GitHub。按提示审查 GitHub App 权限，并把访问范围授权给刚才 fork 的仓库。之后再部署同一账号下的仓库，这一步通常不用重做。

授权完成后，选择 fork 出来的 `langchain-docs-mcp-server`，分支用 `main`。

### 5. 填写部署信息

选好仓库后进入 **Deploy Your Server** 页。顶部步骤是 Connect → Select → Deploy。当前是第三步，仓库和分支显示在表单上方。

<img src="images/mcp_05.png" width=80%/>

图中这次填写的是：

| 字段 | 这次填写 | 说明 |
| :--- | :--- | :--- |
| Server name | `ccs-docs-demo` | 必须全局唯一。名字决定访问地址，图中预览为 `https://ccs-docs-demo.fastmcp.app/mcp` |
| Description | 可空 | 简述这个 server 做什么 |
| Entrypoint | `docs.py:server` | `docs.py` 是入口文件，`server` 是文件里的 FastMCP 实例 |
| Requirements | `uv.lock` | 依赖锁文件。旁边还要保留 `pyproject.toml` |
| Environment Variables | 空 | 这个示例不需要密钥或环境变量 |

确认无误后点 **Deploy Server**。

### 6. 等待部署完成

Gateway 会克隆仓库、安装依赖并启动 server。完成后复制以 `/mcp` 结尾的完整地址，例如 `https://ccs-docs-demo.fastmcp.app/mcp`。后续客户端连的就是这个 URL。

## dcode 授权访问

部署完成后，Hosted server 默认打开 FastMCP Gateway Authentication。客户端要先完成 Gateway 的 OAuth 登录，请求才会被转到 `search_docs`、`read_doc`。这一节把上一节拿到的公网地址写进项目 `.mcp.json`，用 `dcode mcp login` 完成授权，再让 Deep Agents Code 作为 Host 去调远程的 `mydocs`。本地 stdio 那次 Host 运行见 [Deep Agents Code](deep_agents_code.md)。官方说明见 [OAuth login](https://docs.langchain.com/oss/deepagents/code/mcp-tools#oauth-login)，Gateway 侧说明见 [Authentication](https://docs.horizon.prefect.io/platform/authentication)。

工作目录仍是 `/Users/admin/Codes/langchain`，分支仍是 `project/mcp-hands-on`。本机这次部署名是 `ccs-docs-demo`，地址是 `https://ccs-docs-demo.fastmcp.app/mcp`。

| 文件 | 改动 |
| :--- | :--- |
| `.mcp.json` | 从本地 stdio 改成远程 HTTP，并加上 `"auth": "oauth"`。该文件已被 `.gitignore` 忽略 |
| `.mcp.json.http.example` | 课程示例：把 URL 里的 `xxxx` 换成自己的部署名 |

### 1. 未带 token 时，Gateway 直接返回 401

Hosted server 默认要求调用方证明身份。对这次的地址发一条不带 `Authorization` 的 `initialize`：

```bash
curl -sS -D - -X POST 'https://ccs-docs-demo.fastmcp.app/mcp' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"probe","version":"0"}}}'
```

这次得到的是：

```text
HTTP/2 401
www-authenticate: Bearer realm="FastMCP", resource_metadata="https://ccs-docs-demo.fastmcp.app/.well-known/oauth-protected-resource"
{"error":"invalid_request","error_description":"Bearer token required"}
```

Gateway 在请求到达 server 代码之前就拦下了。`www-authenticate` 指向 OAuth 保护资源元数据，客户端按这个地址发现授权服务器。这次部署的授权服务器元数据在 `https://ccs-docs-demo.fastmcp.app/.well-known/oauth-authorization-server`，里面有 `authorization_endpoint`、`token_endpoint`、`registration_endpoint`，并支持 `authorization_code`、`refresh_token` 和 PKCE `S256`。

### 2. 把 `.mcp.json` 改成远程 HTTP，并打开 OAuth

课程示例仓库的 [Connect Deep Agents Code](https://github.com/emarco177/langchain-docs-mcp-server#connect-deep-agents-code) 要求把部署地址写进本地 `.mcp.json`。当前项目里实际给 dcode 读的是：

```json
{
    "mcpServers": {
        "mydocs": {
            "type": "http",
            "url": "https://ccs-docs-demo.fastmcp.app/mcp",
            "auth":"oauth"
        }
    }
}
```

课程提供的 `.mcp.json.http.example` 是同一份结构，只是 URL 写成 `https://xxxx.fastmcp.app/mcp`，换成自己的部署名即可。

这几项各自管一件事：

| 字段 | 这次填写 | 说明 |
| :--- | :--- | :--- |
| `mydocs` | server 名 | dcode 会把工具登记成 `mydocs_search_docs`、`mydocs_read_doc` |
| `type` | `http` | Streamable HTTP。远程服务按 URL 去连 |
| `url` | `https://ccs-docs-demo.fastmcp.app/mcp` | 上一节复制下来的完整地址 |
| `auth` | `oauth` | 让 dcode 走 `dcode mcp login`，由它自己拿 Bearer token |

`"auth": "oauth"` 写在 `http` / `sse` 条目上，由 dcode 自己完成登录并带上 Bearer token。远程进程已经跑在 Gateway 上，dcode 按 URL 去连。

`dcode mcp config` 在这个项目目录里会显示：用户级 `~/.deepagents/.mcp.json` 缺失，项目子目录 `.deepagents/.mcp.json` 缺失，项目根目录 `.mcp.json` 已找到。

### 3. 运行 `dcode mcp login mydocs --mcp-config .mcp.json`

在项目目录执行：

```bash
dcode mcp login mydocs --mcp-config .mcp.json
```

`mydocs` 必须和 `.mcp.json` 里的键一致。`--mcp-config .mcp.json` 只读这一份文件，并把它当作已经明确信任的配置。显式传入路径后，登录流程直接使用这份文件。

FastMCP Gateway 属于规范实现的远程 MCP。这次登录会做这些事：

1. 向 Gateway 做 Dynamic Client Registration。本机记下的客户端名是 `deepagents-code`，类型是 native public client。
2. 在本机随机端口拉起 loopback 回调，这次登记的 redirect URI 是 `http://localhost:59723/callback`。
3. 打开浏览器，走 Authorization Code + PKCE。课程要求批准前核对 client、callback 和权限。
4. 浏览器回到本机 callback 后，dcode 用授权码换 token，并写盘。

成功时终端会打印：

```text
Logged in to MCP server 'mydocs'.
```

本机这次 token 文件写在 `2026-12-21 23:27:12`。文档不记录 access token、refresh token 和账号信息。

### 4. Token 写在用户目录，权限收紧

登录成功后，凭证落在：

```text
~/.deepagents/.state/mcp-tokens/<server>-<sha256-16(url)>.json
```

`<sha256-16(url)>` 是 server URL 的 SHA-256 前 16 个十六进制字符。这次 URL 对应的文件是：

```text
~/.deepagents/.state/mcp-tokens/mydocs-64777fe29635a893.json
```

目录权限是 `0700`，文件权限是 `0600`。文件里有动态注册得到的 client 信息、access token 和 refresh token。之后 dcode 会自动刷新；刷新失败时，server 状态会变成 `unauthenticated`，再跑一次 `dcode mcp login mydocs` 即可。

再列一次还需要登录的 server：

```bash
dcode mcp login --mcp-config .mcp.json
```

本机这次返回：

```text
No MCP servers need login.
```

这条列表列出配置了 `auth: oauth`、并且还没有存 token 的 server。token 是否过期，要等实际连接时由刷新结果决定。

### 5. 启动 dcode，欢迎栏显示 2 个 MCP 工具

登录完成后，在同一个项目目录启动：

```bash
dcode
```

本机是 `deepagents-code 0.2.27`。欢迎栏这次是：

```text
│  › dcode  v0.2.27                                                                                                                         │
│                                                                                                                                           │
│  mcp:       2 tools                                                                                                                       │
```

状态栏对应得上：

```text
manual  ~/Codes/langchain ↗ project/mcp-hands-on                                                                        openai:glm-5.3-flash
```

`mcp: 2 tools` 说明远程 `mydocs` 已经连上，两个工具都交给了模型。本地缓存也记下了同样的两个工具：`search_docs`、`read_doc`。会话里可以用 `/mcp` 看连接状态，用 `/tools` 看工具列表。

### 6. 按指定工具顺序提问，远程 server 返回了那句 import

课程原题还是那句 import。这次会话里实际送进去的是：

```text
Which import lets create_agent use MCP tools with LangChain`s built-in Python integration? Link the guide. Use only mydocs_search_docs with python/langchain/mcp/index, then mydocs_read_doc on its result. Give just the import and source URL.
```

会话名后来变成 `LangChain create_agent MCP tools import`。模型按题目要求只走了两个 MCP 工具：

1. 调用 `mydocs_search_docs`，查询词是 `python/langchain/mcp/index`，返回 `["https://docs.langchain.com/oss/python/langchain/mcp/index"]`。
2. 调用 `mydocs_read_doc`，打开这一页。页面开头是 `Connect LangChain agents to MCP servers with MCPAdapter.`
3. 给出导入语句和来源地址。

终端里留下的回答是：

```text
`from langchain.mcp import MCPAdapter`

Source: https://docs.langchain.com/oss/python/langchain/mcp/index
```

导入语句和前面各章找到的答案一致。这次查询词是 URL 路径片段，`search_docs` 能直接命中 overview；随后 `read_doc` 读到了页面正文。说明远程 Gateway 上的 `mydocs` 已经能被 dcode 正常调用。

### 7. 这一步完成了什么

上一节只部署出了公网地址。这一节把 dcode 接到这台受保护的远程 server 上：

1. 未带 token 访问 `https://ccs-docs-demo.fastmcp.app/mcp` 会得到 `401` 和 `Bearer token required`。
2. 项目 `.mcp.json` 改成 `type: http`、部署 URL，以及 `"auth": "oauth"`。
3. `dcode mcp login mydocs --mcp-config .mcp.json` 完成浏览器授权，token 写到 `~/.deepagents/.state/mcp-tokens/`。
4. 再启动 `dcode` 后，欢迎栏显示 `mcp: 2 tools`。
5. 模型先 `mydocs_search_docs`，再 `mydocs_read_doc`，答案是 `from langchain.mcp import MCPAdapter`，来源是 Python MCP overview。

远程 `mydocs` 已经能被 dcode 作为 Host 调用。

2026-12-21
