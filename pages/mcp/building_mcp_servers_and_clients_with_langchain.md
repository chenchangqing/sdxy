# Building MCP Servers and Clients with LangChain

## Resources

* [Gitee 仓库 `learnany/langchain`](https://gitee.com/learnany/langchain.git)
* [Gitee 分支 `project/mcp-hands-on`](https://gitee.com/learnany/langchain/tree/project/mcp-hands-on)
* [Hands-on MCP with LangChain](https://github.com/emarco177/langchain-course/blob/project/mcp-hands-on/hands_on/README.md#L7-L13)
* [LangChain documentaion export(llm-full.txt)](https://docs.langchain.com/llms-full.txt)
* [Start code (docs.py) on Github](https://github.com/emarco177/langchain-course/blob/project/mcp-hands-on/lesson02_starter/docs.py)
* [Python functions solution (docs.py) on Github](https://github.com/emarco177/langchain-course/blob/project/mcp-hands-on/lesson02_solution/docs.py)
* [Fast MCP guide to tool decorators](https://gofastmcp.com/docs/servers/tools)
* [Complete hands-on docs.py on Github](https://github.com/emarco177/langchain-course/blob/project/mcp-hands-on/hands_on/docs.py)
* [FastMCP CLI](https://gofastmcp.com/docs/cli/overview)
* [FastMCP guide to the Python client and conections](https://gofastmcp.com/docs/clients/client)
* [FastMCP guide to listing and calling tools](https://gofastmcp.com/docs/clients/tools)
* [Python client solution (03_client.py) on Github](https://github.com/emarco177/langchain-course/blob/project/mcp-hands-on/hands_on/03_client.py)
* [Agent solution (04_agent.py) on Github](https://github.com/emarco177/langchain-course/blob/project/mcp-hands-on/hands_on/04_agent.py)
* [Two-server agent (05_agent_multi_client.py) on Github](https://github.com/emarco177/langchain-course/blob/project/mcp-hands-on/hands_on/05_agent_multi_client.py)
* [Second server (links.py) on Github](https://github.com/emarco177/langchain-course/blob/project/mcp-hands-on/hands_on/links.py)
* [Mixed transports (06_mixed.py) on Github](https://github.com/emarco177/langchain-course/blob/project/mcp-hands-on/hands_on/06_mixed.py)
* [FastMCP ClientGroup](https://gofastmcp.com/clients/client-groups)
* [FastMCP HTTP deployment](https://gofastmcp.com/docs/deployment/http)
* [Independent connections with ClientGroup](https://docs.langchain.com/oss/python/langchain/mcp/connections#independent-connections-with-clientgroup)
* [Use MCP tools in an agent](https://docs.langchain.com/oss/python/langchain/mcp/tools#use-mcp-tools-in-an-agent)
* [智谱 OpenAI API 兼容](https://docs.bigmodel.cn/cn/guide/develop/openai/introduction)
* [Deep Agents Code](deep_agents_code.md)
* [MCP Inspector](mcp_inspector.md)

## 本次会话：写出 `search_docs` 和 `read_doc`

工作目录是 `/Users/admin/Codes/langchain`，分支是 `project/mcp-hands-on`。这一步对应课程路线里的 **Python tools**：先把文档检索做成当前进程里的普通函数。后面再把同一对函数注册成 MCP server。角色拆分见 [Server, client and host](server_client_and_host.md)。

这次改了四份文件：

| 文件 | 改动 |
| :--- | :--- |
| `pyproject.toml` / `uv.lock` | 项目改成 `mcp-lessons`，依赖换成这节课要用的包 |
| `.gitignore` | 忽略本地缓存 `llms-full.txt`、`.mcp.json`、`page.txt` |
| `docs.py` | 保留加载器，新增 `search_docs`、`read_doc` |

### 1. 项目依赖改成 MCP 课需要的包

切到新分支后，原来的 `pyproject.toml` 还是 `langchain-demo`，依赖是 `langchain`、`langchain-ollama`、`langchain-openai`。这节课要下载文档、后面还要用 FastMCP 和 LangChain 的 MCP 集成，所以改成：

```toml
[project]
name = "mcp-lessons"
version = "0.1.0"
description = "Connect MCP tools to LangChain agents and LangGraph graphs"
readme = "README.md"
requires-python = ">=3.11"
dependencies = [
    "fastmcp>=4.2.0",
    "httpx>=0.28.0",
    "langchain[mcp]>=1.5.0",
    "langchain-openai>=1.0.0",
    "langgraph>=1.2.0",
    "langsmith>=0.14.17",
    "python-dotenv>=1.0.0",
]
```

`httpx` 给 `docs.py` 下载 `llms-full.txt`。`langchain[mcp]` 会带上 FastMCP，后面 `from langchain.mcp import MCPAdapter` 走的就是这个 extra。`black`、`isort` 挪到 `dev` 依赖组。Intel Mac 另外加了一条 `cryptography` 约束，方便装到预编译 wheel。

切出分支后先执行了 `uv sync --locked`。当时 `pyproject.toml` 已是 `requires-python = ">=3.12"`，`uv.lock` 仍写着 `>=3.11`，uv 直接退出：

```text
admin@Admins-MacBook-Pro langchain % uv sync --locked
Using CPython 3.12.16
Creating virtual environment at: .venv
Resolved 56 packages in 1.38s
error: The lockfile at `uv.lock` needs to be updated, but `--locked` was provided.
  cause: Python requirement changed from `>=3.11` to `>=3.12`

hint: To update the lockfile, run `uv lock`.
```

`--locked` 的意思是：按现有锁文件安装；锁文件过期就失败，不自动改。依赖改成上面这套 MCP 课配置、并更新 `uv.lock` 之后，再次 `uv sync --locked` 成功，装上了 `fastmcp`、`httpx`、`langchain==1.5.2`、`mcp==2.3.0` 等 96 个包。本机解释器是 CPython 3.12.16，`.python-version` 也是 `3.12`。

`.gitignore` 末尾补了：

```gitignore
# mcp

.mcp.json
llms-full.txt
page.txt
```

`llms-full.txt` 是第一次运行时下载的文档导出，大约 19.6 MB，不进仓库。要刷新缓存时，停掉进程，删掉这个文件，再跑一次即可。

### 2. `docs.py`：先加载，再搜索，再按 URL 阅读

起始代码只负责把 LangChain 的 Markdown 导出收成字典。导出里每一页都是这种格式：

```text
# Model Context Protocol (MCP)
Source: https://docs.langchain.com/oss/python/langchain/mcp/index

Connect LangChain agents to MCP servers with MCPAdapter.
```

`load_docs()` 用正则按 `\n# 标题\nSource: ` 切开，字典的键是 `Source:` 后面的 URL，值是该页正文。本地已有 `llms-full.txt` 就直接读缓存；没有才用 `httpx.get` 下载，成功后再写入缓存。这次导出一共切出 **1909** 页。

模块底部执行 `docs = load_docs()`，所以 `import docs` 时文档就已经在内存里。

在加载器下面补了两个函数，和课程 solution 一致：

```python
def search_docs(query: str) -> list[str]:
    """Find URLs by keyword or path, such as 'python/langchain/mcp'."""
    return [url for url in docs if query.lower() in url.lower()]


def read_doc(url: str) -> str:
    """Read a page using an exact URL returned by search_docs."""
    return docs.get(url, "Page not found.")
```

两个函数分工不同：

* `search_docs(query)` 只看 URL，做忽略大小写的子串匹配，返回地址列表。查询词写成 `python/langchain/mcp` 这种路径片段，结果会比较集中。空字符串会匹配全部地址。
* `read_doc(url)` 用调用方给出的**完整 URL** 去字典里取正文。它读的是已经缓存的 Markdown，不会按这个 URL 再去网上抓页面。地址对不上时返回 `"Page not found."`。

先搜再读，是为了让后面的 Agent 先拿到短列表，再按需打开某一页，避免一次把整库文档塞进上下文。

直接跑脚本时，进程只做加载，没有打印：

```text
(langchain-demo) admin@Admins-MacBook-Pro langchain % /Users/admin/Codes/langchain/.venv/bin/python /Users/admin/Codes/langchain/docs.py
```

第一次运行会下载并生成旁边的 `llms-full.txt`。函数要在解释器里调用，才能看到返回值。

### 3. 终端里先搜 MCP 路径，再打开 overview

按课程 README，在项目目录打开解释器，导入这两个函数：

```text
(langchain-demo) admin@Admins-MacBook-Pro langchain % uv run python
Python 3.12.16 (main, Dec 11 2026, 14:30:24) [Clang 23.1.3 ] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>> from docs import search_docs, read_doc
>>> for url in search_docs("python/langchain/mcp"):
...     print(url)
...
https://docs.langchain.com/oss/python/langchain/mcp/auth
https://docs.langchain.com/oss/python/langchain/mcp/connections
https://docs.langchain.com/oss/python/langchain/mcp/index
https://docs.langchain.com/oss/python/langchain/mcp/tools
```

`search_docs("python/langchain/mcp")` 命中 4 个地址，正好是 Python 版 MCP 文档的四页：认证、连接、总览、工具。搜索只返回 URL，正文还在 `docs` 字典里。

接着用总览页的完整地址调用 `read_doc`，再扫一遍正文里带 `import MCPAdapter` 的行：

```text
>>> guide = read_doc("https://docs.langchain.com/oss/python/langchain/mcp/index")
>>> for line in guide.splitlines():
...     if "import MCPAdapter" in line:
...             print(line)
...
from langchain.mcp import MCPAdapter
> from langchain.mcp import MCPAdapter
from langchain.mcp import MCPAdapter
```

三行都来自同一页，对应文档里三处示例：

1. Quickstart 代码块里的 `from langchain.mcp import MCPAdapter`
2. 折叠卡片里的同一句，导出成 Markdown 后行首带着 `>`
3. Transports 一节再次导入 `MCPAdapter`

课程要找的答案就是这句导入：让 `create_agent` 使用 LangChain 内置 Python MCP 集成的，是 `langchain.mcp` 里的 `MCPAdapter`。官方说明见 [Model Context Protocol (MCP)](https://docs.langchain.com/oss/python/langchain/mcp/index)。`langchain.mcp` 需要 `langchain[mcp]`，当前仍是 beta。

这次验证走的是普通 Python 调用：`from docs import search_docs, read_doc`。函数已经能搜、能读。下一步才是在同一个 `docs.py` 里加上 FastMCP，把这两个函数注册成名为 `mydocs` 的 MCP server。

2026-12-21

## 本次会话：把同一对函数注册成 `mydocs`

工作目录仍是 `/Users/admin/Codes/langchain`，分支仍是 `project/mcp-hands-on`。这一步对应课程路线里的 **MCP server**：上一章的 `search_docs`、`read_doc` 还是当前进程里的普通函数；现在用 FastMCP 把它们登记成名为 `mydocs` 的服务，对外声明工具名、描述和参数。角色拆分见 [Server, client and host](server_client_and_host.md)。课程步骤见 [Hands-on MCP with LangChain](https://github.com/emarco177/langchain-course/blob/project/mcp-hands-on/hands_on/README.md) 的 **03 · Make the same file an MCP server**。

这次只改了 `docs.py`。加载器、`search_docs`、`read_doc` 的实现都还在。

| 文件 | 改动 |
| :--- | :--- |
| `docs.py` | 导入 `FastMCP`，创建 `mydocs`，注册两个工具，用 stdio 启动 |

### 1. 两种注册写法，当前启用的是 `server.tool`

文件顶部加上：

```python
from fastmcp import FastMCP
```

`docs.py` 里留了两套写法。`# MCP tool 1` 是装饰器写法，整段注释掉了：先创建 `server`，再用 `@server.tool` 包住两个函数。装饰器会立刻把函数登记到 server 上，FastMCP 入门示例常用这种形式。官方说明见 [Tools](https://gofastmcp.com/docs/servers/tools)。

当前真正生效的是 `# MCP tool 2`，和课程 `hands_on/docs.py` 一致：函数本身保持普通 Python，写完后再把函数对象交给 server。

```python
def search_docs(query: str) -> list[str]:
    """Find URLs by keyword or path, such as 'python/langchain/mcp'."""
    return [url for url in docs if query.lower() in url.lower()]

def read_doc(url: str) -> str:
    """Read a page using an exact URL returned by search_docs."""
    return docs.get(url, "Page not found.")

server = FastMCP("mydocs")
server.tool(search_docs)
server.tool(read_doc)

if __name__ == "__main__":
    server.run(transport="stdio", show_banner=True)
```

课程原文写成 `FastMCP(name="mydocs")` 和 `server.tool(name_or_fn=search_docs)`。这里的位置参数是同一件事：服务名是 `mydocs`，登记的是函数本身。

`server.tool(search_docs)` 把函数对象交给 FastMCP，等客户端来调时再执行。登记时它会读这些信息：

* 工具名默认用函数名：`search_docs`、`read_doc`
* 工具描述用函数的 docstring
* 输入字段和类型来自参数注解：`query: str`、`url: str`

`load_docs` 继续留在模块内部。客户端能看到的只有这两个工具。`if __name__ == "__main__"` 保证：直接运行 `docs.py` 时才启动服务；被 `import docs` 或被 `fastmcp list` 加载时，只完成注册。

`transport="stdio"` 表示服务从标准输入读 JSON-RPC，向标准输出写响应。Host 或 CLI 会把这个文件当子进程拉起来。日志和 banner 走标准错误，避免混进协议流。

### 2. 用 `fastmcp list` 核对工具名和输入字段

课程要求用这条命令检查输入字段：

```text
(langchain-demo) admin@Admins-MacBook-Pro langchain % uv run fastmcp list docs.py --input-schema
[12/21/26 10:50:59] INFO     Starting MCP server 'mydocs' with transport 'stdio'                                             transport.py:241
Tools (2)

  search_docs(query: str) -> dict
    Find URLs by keyword or path, such as 'python/langchain/mcp'.
    Input: {"type": "object", "additionalProperties": false, "properties": {"query": {"type": "string"}}, "required": ["query"]}

  read_doc(url: str) -> dict
    Read a page using an exact URL returned by search_docs.
    Input: {"type": "object", "additionalProperties": false, "properties": {"url": {"type": "string"}}, "required": ["url"]}
```

`fastmcp list` 自己当了一次 MCP client：加载 `docs.py`，找到名为 `server` 的 FastMCP 实例，用 stdio 拉起服务，列出工具后退出。所以这条命令会马上回到提示符。日志里的 `mydocs` 来自 `FastMCP("mydocs")`。

输出里有三处和源码对得上：

* **Tools (2)**：只暴露了 `search_docs` 和 `read_doc`。
* 描述就是两个函数的 docstring。
* `--input-schema` 打出的 JSON Schema 要求必填字符串：`search_docs` 要 `query`，`read_doc` 要 `url`。`additionalProperties: false` 表示多传字段会被拒绝。

签名写成 `-> dict`，是因为 FastMCP 给带返回注解的工具生成了结构化输出。MCP 的 `structuredContent` 要求根节点是对象；`list[str]` 和 `str` 会被包进 `{"result": ...}`，列表命令因此把返回类型显示成 `dict`。Python 函数内部仍然返回地址列表或页面正文。

### 3. 直接运行 `uv run docs.py` 会停在 stdio 等待

核对完工具后，在同一个终端执行：

```text
(langchain-demo) admin@Admins-MacBook-Pro langchain % uv run docs.py
[12/21/26 10:52:39] INFO     Starting MCP server 'mydocs' with transport 'stdio'                                             transport.py:241
```

日志出现后，提示符没有回来。当时 `server.run` 写的是 `show_banner=False`，所以终端里只有这一行 INFO。进程已经起来了，正在等 stdin 上的 MCP 请求。人手在终端里直接跑它时，没有 client 往 stdin 写 JSON-RPC，看起来就像卡住。

这和上一章直接跑 `docs.py` 不同。那时文件末尾没有 `server.run`，进程加载完文档就结束。现在 stdio 服务会一直挂着，直到客户端断开，或者用 `Ctrl+C` 停掉。

第一次停下时按了 `Ctrl+C`，traceback 停在：

```text
  File "/Users/admin/Codes/langchain/docs.py", line 66, in <module>
    server.run(transport="stdio", show_banner=False)
...
KeyboardInterrupt
```

`KeyboardInterrupt` 表示服务是被手动中断的。stdio 服务本来就要由 client 拉起、由 client 结束；课程也写了用 `Ctrl+C` 停止。

### 4. 打开 banner 后，能直接看到服务名 `mydocs`

随后把启动改成 `show_banner=True`，再跑一次：

```text
(langchain-demo) admin@Admins-MacBook-Pro langchain % uv run docs.py

                              ╭──────────────────────────────────────────────────────────────────────────────╮
                              │                         ▄▀▀ ▄▀█ █▀▀ ▀█▀ █▀▄▀█ █▀▀ █▀█                        │
                              │                         █▀  █▀█ ▄▄█  █  █ ▀ █ █▄▄ █▀▀                        │
                              │                                FastMCP 4.2.0                                 │
                              │                            https://gofastmcp.com                             │
                              │                  🖥  Server:      mydocs, 4.2.0                               │
                              │                  🚀 Deploy free: https://horizon.prefect.io                  │
                              ╰──────────────────────────────────────────────────────────────────────────────╯
                              ╭──────────────────────────────────────────────────────────────────────────────╮
                              │                         🎉 Update available: 4.2.10                          │
                              │                      Run: pip install --upgrade fastmcp                      │
                              ╰──────────────────────────────────────────────────────────────────────────────╯

[12/21/26 10:55:40] INFO     Starting MCP server 'mydocs' with transport 'stdio'                                             transport.py:241
```

课程让你在 banner 里找 `mydocs`。这一行 `Server: mydocs, 4.2.0` 就是服务名。当前环境装的是 FastMCP 4.2.0，banner 另外提示可升到 4.2.10。banner 写到 stderr，stdout 仍留给 MCP 消息。

`fastmcp list` 那次没有打出这块 banner，是因为 CLI 启动服务时会关掉它。后面用 Inspector 时，FastMCP 也会加上 `--no-banner`。直接 `uv run docs.py` 且 `show_banner=True` 时，才能在终端里看到这块启动画面。

### 5. 这一步完成了什么

上一章的两个函数已经能在解释器里搜文档、读页面。这一章把同一对函数登记到 `mydocs` 上，并用两条终端命令确认了结果：

1. `uv run fastmcp list docs.py --input-schema`：client 能发现两个工具，输入字段分别是 `query` 和 `url`。
2. `uv run docs.py`：stdio 服务启动后等待客户端；打开 banner 后能看到服务名 `mydocs`。

函数实现没有改。变的是调用入口：以前是 `from docs import search_docs, read_doc`，现在是 MCP 工具。下一步按课程 **04 · Invoke both tools in Inspector**，用 `uv run fastmcp dev inspector docs.py` 真正调用 `search_docs` 和 `read_doc`。

2026-12-21

## 本次会话：用 Python client 按固定顺序调用工具

工作目录仍是 `/Users/admin/Codes/langchain`，分支仍是 `project/mcp-hands-on`。这一步对应课程 **06 · Make the choice in Python**。前面几步分别用解释器、Inspector 和 dcode 调过 `mydocs`；现在自己写一个 FastMCP client，不用模型，按固定顺序先列出工具、再搜索、再由人手选一页来读。Host 那次运行见 [Deep Agents Code](deep_agents_code.md)。

这次新增 `03_client.py`。`docs.py` 没有改。

| 文件 | 改动 |
| :--- | :--- |
| `03_client.py` | 新建 FastMCP client：列出工具，搜索 MCP 路径，再按人手粘贴的 URL 读页面 |

### 1. `Client(SERVER_FILE)` 会把 `docs.py` 当 stdio 子进程拉起

课程脚本和当前文件是同一套逻辑：

```python
"""Use the tools in a fixed order and choose a guide by hand."""

import asyncio
from pathlib import Path

from fastmcp import Client

SERVER_FILE = Path(__file__).with_name("docs.py")


async def main():
    async with Client(SERVER_FILE) as client:
        tools = await client.list_tools()
        for tool in tools:
            print(tool.name)

        search_result = await client.call_tool(
            "search_docs", {"query": "python/langchain/mcp"}
        )
        for url in search_result.data:
            print(url)

        guide_url = input("Paste a URL from the results: ").strip()
        page = await client.call_tool("read_doc", {"url": guide_url})
        print(page.data)


if __name__ == "__main__":
    asyncio.run(main())
```

`SERVER_FILE` 指向旁边的 `docs.py`。FastMCP client 看到本地 Python 文件后，会推断成 stdio：启动这个脚本，通过标准输入输出通信。官方说明见 [The FastMCP Client](https://gofastmcp.com/docs/clients/client)。

调用顺序是写死的，没有大模型参与：

1. `list_tools()` 列出 server 暴露的工具名
2. `call_tool("search_docs", {"query": "python/langchain/mcp"})` 搜索
3. `input(...)` 等人从结果里贴一个完整 URL
4. `call_tool("read_doc", {"url": guide_url})` 读取该页

`async with Client(...)` 负责连接和收尾。离开这个块后，子进程里的 `docs.py` 也会结束。整个脚本不需要模型 key。

### 2. `.data` 拿到的是解开包装后的 Python 值

上一节 Inspector 里，结构化输出是 `{"result": ...}`。FastMCP server 会把 `list`、`str` 这类非对象返回值包进 `result`；FastMCP client 读 `.data` 时会再解开，所以：

* `search_result.data` 是 URL 列表，可以直接 `for url in search_result.data`
* `page.data` 是页面 Markdown 字符串，可以直接 `print(page.data)`

如果改去看原始 MCP 内容，才会重新碰到包装后的结构。课程脚本走的是 `.data`。说明见 [Calling Tools](https://gofastmcp.com/docs/clients/tools)。

### 3. 终端先打出 banner，再列出工具和 4 个地址

在项目目录执行：

```text
(langchain-demo) admin@Admins-MacBook-Pro langchain % uv run 03_client.py
```

随后出现和直接运行 `docs.py` 时一样的 FastMCP banner，以及：

```text
[12/21/26 13:12:36] INFO     Starting MCP server 'mydocs' with transport 'stdio'                                             transport.py:241
search_docs
read_doc
https://docs.langchain.com/oss/python/langchain/mcp/auth
https://docs.langchain.com/oss/python/langchain/mcp/connections
https://docs.langchain.com/oss/python/langchain/mcp/index
https://docs.langchain.com/oss/python/langchain/mcp/tools
Paste a URL from the results:
```

这几行分别对应脚本里的三步：

* banner 和 `Starting MCP server 'mydocs'`：client 已经把 `docs.py` 拉起来了。`docs.py` 里仍是 `show_banner=True`，所以这次看得到启动画面。Inspector 当时加了 `--no-banner`，画面被关掉。
* `search_docs`、`read_doc`：`list_tools()` 的结果。这里打印的是 MCP 工具原名，没有 dcode 那种 `mydocs_` 前缀。
* 4 个 URL：`search_docs` 对 `python/langchain/mcp` 的命中，和第一章在解释器里、第四章在 Inspector 里看到的相同。
* `Paste a URL from the results:`：脚本停在 `input()`，等你从上面的列表里贴一个完整地址。

这时进程在等 stdin，和直接跑 `docs.py` 时“看起来卡住”不是同一件事：client 已经连上了，只是在等你选页。

### 4. 贴上 `/index` 地址后，读到 overview，并能扫到那句 import

课程要求贴列表里的完整 URL。这次贴进去的是 overview 地址：

```text
Paste a URL from the results: https://docs.langchain.com/oss/python/langchain/mcp/index
Connect LangChain agents to MCP servers with MCPAdapter.
```

client 接着调用 `read_doc`，终端打印该页缓存的 Markdown，开头是：

```text
Connect LangChain agents to MCP servers with MCPAdapter.
```

后面仍是安装、Quickstart、Transports 这些段落。课程还给出一种复查办法：用 `tee` 把输出存下来，再 grep 那句导入。`.gitignore` 已经忽略 `page.txt`。

```bash
uv run python -u 03_client.py | tee page.txt
grep 'from langchain.mcp import' page.txt
```

对这次读到的 overview 执行 grep，结果仍是三行：

```text
from langchain.mcp import MCPAdapter
> from langchain.mcp import MCPAdapter
from langchain.mcp import MCPAdapter
```

`-u` 关掉 Python 的输出缓冲，管道另一头才能及时看到列表和提示。`read_doc` 读的仍是本地 `llms-full.txt`，不会按这个 URL 再去网上抓页面。地址必须是搜索结果里的完整 URL；少一段路径，工具会返回 `Page not found.`。

### 5. 这一步完成了什么

同一对工具现在有了第四种调用方式：自己写的 Python client。

1. 新增 `03_client.py`，用 `Client(Path("docs.py"))` 通过 stdio 连接 `mydocs`。
2. 运行后列出 `search_docs`、`read_doc`，并打印 4 个 MCP 文档地址。
3. 人手贴上 `/index` 后，读到 overview，grep 仍能找到 `from langchain.mcp import MCPAdapter`。
4. 这一步没有模型，也没有 dcode。选哪一页由人决定，顺序由脚本决定。

`docs.py` 不用改。下一步按课程 **07A · Let the model choose**，把 `adapter.list_tools()` 返回的工具交给 agent，让模型自己决定先搜还是先读。

2026-12-21

## 本次会话：让模型自己选工具，并把 OpenAI 换成 GLM

工作目录仍是 `/Users/admin/Codes/langchain`，分支仍是 `project/mcp-hands-on`。这一步对应课程 **07A · Let the model choose**。上一章的 `03_client.py` 由脚本按固定顺序调用工具，选哪一页由人决定。现在把 `adapter.list_tools()` 返回的工具交给 `create_agent`，让模型自己决定先搜还是先读。官方说明见 [Use MCP tools in an agent](https://docs.langchain.com/oss/python/langchain/mcp/tools#use-mcp-tools-in-an-agent)。课程录像用的是 `openai:gpt-6.3-astra`；本机连不上 OpenAI，模型改成已经能用的智谱 GLM。dcode 那次 Host 运行见 [Deep Agents Code](deep_agents_code.md)。

这次新增 `04_agent.py`，并在本地准备 `.env`。`docs.py`、`03_client.py` 没有改。

| 文件 | 改动 |
| :--- | :--- |
| `04_agent.py` | 用 `MCPAdapter` 发现工具，交给 agent；注释 OpenAI，改走智谱 GLM |
| `.env` | 写入 `ZHIPUAI_API_KEY`。该文件已被 `.gitignore` 忽略，文档不记录密钥原文 |

### 1. `MCPAdapter` 把 `docs.py` 拉起来，再把 MCP 工具转成 LangChain 工具

课程脚本的骨架还在，当前文件是：

```python
"""Lecture 07. Run from hands_on with uv run 04_agent.py."""

import asyncio
import os
from pathlib import Path

from dotenv import load_dotenv
from langchain.agents import create_agent
from langchain.chat_models import init_chat_model
from langchain.mcp import MCPAdapter

SERVER_FILE = Path(__file__).with_name(name="docs.py")


async def ask_docs(server_address):
    load_dotenv()
    async with MCPAdapter(target=server_address) as adapter:
        print("MCP client:", type(adapter.client).__name__)
        tools = await adapter.list_tools()
        for tool in tools:
            print("Available:", tool.name, "-", tool.description)
            print("LangChain tool:", type(tool).__name__, "Inputs:", tool.args)

        if not tools:
            raise RuntimeError("Check the available tool names.")

        # model = init_chat_model(
        #     model="openai:gpt-6.3-astra",
        #     reasoning_effort="medium",
        # )
        model = init_chat_model(
            model="glm-4.7-flash",
            model_provider="openai",
            base_url="https://open.bigmodel.cn/api/paas/v4/",
            api_key=os.environ["ZHIPUAI_API_KEY"],
            use_responses_api=False,
        )
        agent = create_agent(
            model=model,
            tools=tools,
            system_prompt="Check the official documentation before answering.",
        )
        result = await agent.ainvoke(
            input={
                "messages": [
                    {
                        "role": "user",
                        "content": (
                            "Which import lets create_agent use MCP tools with "
                            "LangChain's built-in Python integration? Link the guide."
                        ),
                    }
                ]
            }
        )

    for message in result["messages"]:
        if message.type == "ai":
            for call in message.tool_calls:
                print("Requested:", call["name"], call["args"])
        elif message.type == "tool":
            print("Returned:", message.name, message.status)
    print(result["messages"][-1].text)


if __name__ == "__main__":
    asyncio.run(main=ask_docs(server_address=SERVER_FILE))
```

和上一章相比，有三处入口变了：

* `03_client.py` 用的是 `from fastmcp import Client`。这里改成 `from langchain.mcp import MCPAdapter`。导入这个 beta 命名空间时，进程会打出一次 `LangChainBetaWarning`。
* `SERVER_FILE` 仍指向旁边的 `docs.py`。`MCPAdapter` 底下还是 FastMCP client：看到本地脚本路径后，用 stdio 把 `mydocs` 拉起来。
* `adapter.list_tools()` 返回的已经是 LangChain 工具，可以直接交给 `create_agent`。模型选工具、LangChain 去调 MCP、结果再回到模型。官方 quickstart 也是这个顺序：先 `list_tools()`，再 `create_agent`。

`async with MCPAdapter(...)` 必须包住 `agent.ainvoke`。工具对象握着这条 client 连接；adapter 一退出，后面就不能再调 `search_docs`、`read_doc`。打印 `Requested` / `Returned` 放在 `async with` 外面，因为那时消息列表已经齐了，只是回看这次跑过哪些调用。

课程原题没变：

> Which import lets create_agent use MCP tools with LangChain's built-in Python integration? Link the guide.

系统提示是 `Check the official documentation before answering.`，要求先查文档再回答。

### 2. 注释 OpenAI，改用智谱的 OpenAI 兼容接口

课程示例写的是：

```python
model = init_chat_model(
    model="openai:gpt-6.3-astra",
    reasoning_effort="medium",
)
```

这会去调 OpenAI。本机前面已经确认过，直连 `api.openai.com` 会在连接阶段失败。课程 README 也写了：用你能访问的模型，必要时改 reasoning 选项。所以把 GPT 那段留在注释里，改成智谱。

智谱提供 OpenAI 兼容接口，地址是 `https://open.bigmodel.cn/api/paas/v4/`。`init_chat_model` 继续用 `model_provider="openai"`，但要另外写上：

| 参数 | 作用 |
| :--- | :--- |
| `base_url` | 把请求从 OpenAI 指到智谱 |
| `api_key` | 读 `.env` 里的 `ZHIPUAI_API_KEY`。`ChatOpenAI` 默认找的是 `OPENAI_API_KEY` |
| `use_responses_api=False` | 智谱走 Chat Completions。不关的话，部分 OpenAI 路径会去打 Responses API |

dcode 里配 GLM 时也是同一套地址，并且关掉了 Responses API。密钥从 [智谱 API Keys](https://bigmodel.cn/usercenter/proj-mgmt/apikeys) 来，这里只写环境变量名。

课程原来的 `reasoning_effort="medium"` 不能原样留给 GLM 5.3。第一次按 `glm-5.3-flash`、`reasoning_effort="medium"` 跑时，工具已经列出来了，模型请求被智谱拒绝：

```text
openai.BadRequestError: Error code: 400 - 该模型始终思考，不支持关闭思考；请使用 low、high 或 max。
```

改成 `high` 后再跑，接口已经接受参数，但账号返回：

```text
openai.RateLimitError: Error code: 429 - 余额不足或无可用资源包,请充值。
```

随后对几个 GLM 名字做了一次短请求。`glm-5.3-flash`、`glm-5.3-flashx`、`glm-5.3`、`glm-5.4` 都是 429。还能用的是 `glm-4-flash`、`glm-4.5-flash`、`glm-4.7-flash`。`glm-4-flash` 能跑完，但只搜了一次带空格的句子，没有打开页面，最后让人去看 `langchain.readthedocs.io`。当前文件因此改成 `glm-4.7-flash`，也不再传 `reasoning_effort`。

### 3. 跑起来后，先看到 Available，再看到模型自己的 Requested

在项目目录执行：

```text
(langchain-demo) admin@Admins-MacBook-Pro langchain % uv run 04_agent.py
```

开头仍是 FastMCP banner，以及：

```text
/Users/admin/Codes/langchain/04_agent.py:10: LangChainBetaWarning: `langchain.mcp` is in beta. It is actively being worked on, so the API may change.
  from langchain.mcp import MCPAdapter
...
[12/21/26 13:36:26] INFO     Starting MCP server 'mydocs' with  transport.py:241
                             transport 'stdio'
MCP client: Client
Available: search_docs - Find URLs by keyword or path, such as 'python/langchain/mcp'.
LangChain tool: StructuredTool Inputs: {'query': {'type': 'string'}}
Available: read_doc - Read a page using an exact URL returned by search_docs.
LangChain tool: StructuredTool Inputs: {'url': {'type': 'string'}}
```

这几行分别对应脚本前半段：

* `LangChainBetaWarning`：导入 `langchain.mcp` 时就会出现，课程录像里也有。
* banner 和 `Starting MCP server 'mydocs'`：adapter 已经把 `docs.py` 拉起来了。
* `MCP client: Client`：`adapter.client` 仍是 FastMCP 的 `Client`。
* `Available`：MCP 工具原名、描述。这里没有 dcode 那种 `mydocs_` 前缀。
* `LangChain tool: StructuredTool`：`list_tools()` 已经把 MCP 工具转成 LangChain 的 `StructuredTool`，输入字段仍是 `query` 和 `url`。

课程让你对比三列：**Available** 是发现到的工具，**Requested** 是模型选了什么、传了什么参数，**Returned** 是调用结果和状态。

### 4. 带空格的查询对不上 URL，模型后来改搜 `MCP` 才读到页面

`search_docs` 只做 URL 子串匹配。查询词写成 `python/langchain/mcp` 时，会稳定打出 4 个 Python MCP 地址。模型这次没有先用这个路径，而是把问题拆成英文句子去搜。例如：

```text
Requested: search_docs {'query': 'MCP tools LangChain Python import create_agent'}
Requested: search_docs {'query': 'create_agent MCP tools LangChain import'}
Returned: search_docs success
Returned: search_docs success
```

`Returned: ... success` 只说明 MCP 调用本身成功了。带空格的句子对不上任何 URL，工具返回的是空列表。后面它又试了 `langchain mcp`、`mcp langchain python`、`langchain mcp tools` 等，中间连续多次 `search_docs`，一直没有调用 `read_doc`。

直到查询收成单个词 `MCP`：

```text
Requested: search_docs {'query': 'MCP'}
Returned: search_docs success
Requested: read_doc {'url': 'https://docs.langchain.com/oss/python/langchain/mcp/index'}
Returned: read_doc success
Requested: read_doc {'url': 'https://docs.langchain.com/oss/python/langchain/mcp/tools'}
Returned: read_doc success
```

`search_docs("MCP")` 会命中 51 个地址，里面包含 Python MCP 的 overview 和 tools 页。模型从这份较长的列表里挑了两个完整 URL，再交给 `read_doc`。这和前几章人手搜索 `python/langchain/mcp` 不同：路径查询更短、更准；模型这次是先空搜多次，再用较宽的词找到页面。

终端里这两次 `read_doc` 是先后打印出来的。课程录像在 LangSmith 里把同一步拍了下来：模型在同一个回合里同时请求了这两页。

### 5. LangSmith 里能看到：同一个回合同时调用了两个 `read_doc`

下面这张图是课程录像里的 LangSmith Waterfall，幻灯片进度是 **2 / 3**。本机这次 `.env` 只写了 `ZHIPUAI_API_KEY`，没有打开 `LANGSMITH_TRACING`，所以图中的 run 来自课程录像，模型节点仍显示 `ChatOpenAI`。本机 GLM 走的是智谱的 OpenAI 兼容接口，LangChain 侧同样会记成 `ChatOpenAI`；差别在请求地址和模型名。

<img src="images/mcp_04.jpg" width=100%/>

左侧是整次 agent 运行。根节点 `LangGraph` 用了 **12.22s**。时间轴大约从 0s 走到 12s，顺序是：

| 顺序 | 节点 | 耗时 | 这一步做了什么 |
| :--- | :--- | :--- | :--- |
| 1 | `model` → `ChatOpenAI` | 4.64s / 4.63s | 第一次推理。模型还没有文档地址，于是发起 `search_docs`。 |
| 2 | `tools` → `search_docs` | 0.06s | 按模型给出的查询搜 URL。本地子串匹配，所以很快。 |
| 3 | `model` → `ChatOpenAI` | 3.22s | 第二次推理。搜索结果已经回到上下文，模型决定打开页面。图中当前选中的就是这一次。 |
| 4 | `tools` → `read_doc` | 0.02s / 0.01s | 读取 overview：`https://docs.langchain.com/oss/python/langchain/mcp/index` |
| 5 | `tools` → `read_doc` | 0.02s / 0.01s | 读取 tools 页：`https://docs.langchain.com/oss/python/langchain/mcp/tools` |
| 6 | `model` → `ChatOpenAI` | 4.02s | 第三次推理。两页正文都回来了，模型写出最终回答，不再调用工具。 |

右侧标题是 `ChatOpenAI`，当前打开的是 **Output**。输出类型是 `AI`，下面并排两条工具调用：

```text
read_doc
url  https://docs.langchain.com/oss/python/langchain/mcp/index

read_doc
url  https://docs.langchain.com/oss/python/langchain/mcp/tools
```

这两条都挂在同一次 `AI` 输出下面。意思是：第二次模型调用结束时，一条消息里带了两个 `tool_calls`，LangChain 接着把两个 `read_doc` 都执行了。底部字幕写的就是这件事：**“LLM在同一个回合中 同时调用了这两个工具。”**

这和上一章 `03_client.py` 不同。人手脚本一次只读你贴进去的那一个 URL。agent 可以在同一回合里对 overview 和 tools 各发一次 `read_doc`，再根据两页内容作答。课程要找的导入在 overview 页；tools 页讲的是怎样把 MCP 工具交给 agent。

本机终端里这两页的 URL 与图中右侧完全一致，但打印顺序是：

```text
Requested: read_doc {'url': 'https://docs.langchain.com/oss/python/langchain/mcp/index'}
Returned: read_doc success
Requested: read_doc {'url': 'https://docs.langchain.com/oss/python/langchain/mcp/tools'}
Returned: read_doc success
```

脚本先打印一条 `AI` 消息里的全部 `tool_calls`，再打印随后的 tool 结果。如果两次 `read_doc` 出自同一回合，会先连续出现两行 `Requested`，再出现两行 `Returned`。这次是 `Requested`、`Returned` 交替出现，说明 `glm-4.7-flash` 先读了 overview，拿到结果后再读 tools 页。课程录像里的 GPT 则在同一个回合把两页一起要了过来。

录像里这次 run 比较干净：一次搜索，然后同一回合读两页，再生成答案。本机在读这两页之前，先做了许多次带空格的空搜索，所以终端日志更长。模型换一次，中间的 `search_docs` 次数、以及两页是一起读还是分开读，都可能变。要核对的仍是有没有真正 `read_doc`，以及引用的是不是官方 MCP 指南。

最后打印的回答是：

````text
**From `langchain.mcp`**

You import **`MCPAdapter`** (and `create_agent`) from the `langchain.mcp` namespace, which bridges MCP servers to LangChain tools:

```python
from langchain.mcp import MCPAdapter
from langchain.agents import create_agent
```

**Guide**

- [MCP integration index](https://docs.langchain.com/oss/python/langchain/mcp/index) – covers installation, quickstart, and how `MCPAdapter` works with `create_agent`.
````

课程要找的导入仍是 `from langchain.mcp import MCPAdapter`。它引用的指南是刚才 `read_doc` 打开的 `/oss/python/langchain/mcp/index`。`create_agent` 实际来自 `langchain.agents`，回答里把它和 `MCPAdapter` 写在同一个 `langchain.mcp` 说明下，核对时以 overview 页里的那句 `MCPAdapter` 导入为准。

整次成功运行大约 39 秒。中间那些空搜索都算进了这次 agent 循环。模型换一次，**Requested** 的顺序和次数都可能不同。

### 6. 这一步完成了什么

同一对工具现在交给了模型，由 agent 自己决定调用顺序。

1. 新增 `04_agent.py`，用 `MCPAdapter(Path("docs.py"))` 发现 `search_docs`、`read_doc`，再交给 `create_agent`。
2. 课程里的 OpenAI 配置留在注释中。当前模型是智谱 `glm-4.7-flash`，请求发到 `https://open.bigmodel.cn/api/paas/v4/`。
3. `uv run 04_agent.py` 先打印 Available，再打印模型的 Requested / Returned。最终读到 MCP overview 和 tools 页，答案指向 `from langchain.mcp import MCPAdapter`，并附上官方指南。
4. 课程 LangSmith 截图 `mcp_04.jpg` 显示：录像里第二次模型回合在同一条 `AI` 输出里同时请求了这两个 `read_doc`。本机 GLM 读到了同样的两页，但是分成了两个回合。
5. `docs.py` 不用改。下一步按课程 **07B · Give one agent tools from two servers**，让同一个 agent 同时拿到两个 server 的工具。

2026-12-21

## 本次会话：让同一个 agent 同时拿到两个 server 的工具

工作目录仍是 `/Users/admin/Codes/langchain`，分支仍是 `project/mcp-hands-on`。这一步对应课程 **07B · Give one agent tools from two servers**。上一章的 `04_agent.py` 只连 `docs.py` 这一个 server，模型看到的工具名还是 `search_docs`、`read_doc`。现在再加一个本地 server `links.py`，用 FastMCP 的 `ClientGroup` 把两条 stdio 连接收成一组，交给同一个 `MCPAdapter`。课程步骤见 [Hands-on MCP with LangChain](https://github.com/emarco177/langchain-course/blob/project/mcp-hands-on/hands_on/README.md) 的 **07B**。官方说明见 [Independent connections with ClientGroup](https://docs.langchain.com/oss/python/langchain/mcp/connections#independent-connections-with-clientgroup)。

这次新增两个文件。`docs.py`、`03_client.py`、`04_agent.py` 没有改。模型仍是上一章已经能用的智谱 `glm-4.7-flash`。

| 文件 | 改动 |
| :--- | :--- |
| `links.py` | 新建第二个 MCP server，服务名 `links`，只暴露 `host` |
| `05_agent_multi_client.py` | 用 `ClientGroup` 同时拉起 `docs.py` 和 `links.py`，把三个带前缀的工具交给同一个 agent |

### 1. `links.py`：从 URL 里取出主机名，不去抓页面

课程的第二个 server 很短，当前文件与 `hands_on/links.py` 一致：

```python
"""A second local MCP server. Extract a hostname without fetching the page."""

from urllib.parse import urlsplit

from fastmcp import FastMCP

server = FastMCP(name="links")


@server.tool()
def host(url: str) -> str:
    """Return the hostname of an absolute documentation URL."""
    hostname = urlsplit(url=url).hostname
    if not hostname:
        raise ValueError("Pass an absolute URL with a hostname.")
    return hostname


if __name__ == "__main__":
    server.run(transport="stdio")
```

和 `docs.py` 相比，这个文件没有文档加载器，也没有搜索。它只做一件本地字符串解析：`urlsplit(url).hostname` 取出绝对地址里的主机名。对 overview 地址，结果是 `docs.langchain.com`。地址里没有主机名时，函数抛出 `ValueError`。

这里用的是装饰器写法 `@server.tool()`。`docs.py` 里当前启用的是 `server.tool(search_docs)` 那种后登记写法，两套写法登记出来的都是 MCP 工具。服务名来自 `FastMCP(name="links")`。直接运行时走 stdio；`show_banner` 没写，FastMCP 默认会打 banner。

`host` 读的是调用方传来的 URL 字符串，不会按这个地址去网上抓页面，也不会打开 `llms-full.txt`。所以后面的 agent 只要先从 `mydocs` 拿到地址，就可以把同一串 URL 交给 `links`，不必再 `read_doc`。

### 2. `ClientGroup` 给每个 server 一条自己的连接，工具名带上字典的键

当前 `05_agent_multi_client.py`：

```python
"""Give one LangChain agent tools from two local MCP servers."""

import asyncio
import os
from pathlib import Path

from dotenv import load_dotenv
from fastmcp import Client
from fastmcp.client.group import ClientGroup
from langchain.agents import create_agent
from langchain.chat_models import init_chat_model
from langchain.mcp import MCPAdapter

DOCS_SERVER_FILE = Path(__file__).with_name(name="docs.py")
LINKS_SERVER_FILE = Path(__file__).with_name(name="links.py")


async def main():
    load_dotenv()
    group = ClientGroup(
        clients={
            "guide": Client(transport=DOCS_SERVER_FILE),
            "links": Client(transport=LINKS_SERVER_FILE),
        }
    )

    async with MCPAdapter(target=group) as adapter:
        tools = await adapter.list_tools()
        print("Available tools:", [tool.name for tool in tools])

        # model = init_chat_model(
        #     model="openai:gpt-6.3-astra",
        #     reasoning_effort="medium",
        # )
        model = init_chat_model(
            model="glm-4.7-flash",
            model_provider="openai",
            base_url="https://open.bigmodel.cn/api/paas/v4/",
            api_key=os.environ["ZHIPUAI_API_KEY"],
            use_responses_api=False,
        )
        agent = create_agent(
            model=model,
            tools=tools,
            system_prompt="Check the official documentation before answering.",
        )
        agent = create_agent(model=model, tools=tools)
        result = await agent.ainvoke(
            input={
                "messages": [
                    {
                        "role": "user",
                        "content": (
                            "Use guide_search_docs to find the Python MCP overview "
                            "with the query 'python/langchain/mcp/index'. "
                            "Pass the URL it returns to links_host. "
                            "Give me the URL and the hostname."
                        ),
                    }
                ]
            }
        )

    print(result["messages"][-1].text)


if __name__ == "__main__":
    asyncio.run(main=main())
```

和上一章 `04_agent.py` 相比，连接方式变了：

* 上一章是 `MCPAdapter(target=Path("docs.py"))`，adapter 底下只有一个 FastMCP `Client`。
* 这里先建两个 `Client`。`guide` 指向 `docs.py`，`links` 指向 `links.py`。本地 Python 文件仍被推断成 stdio，各自拉起一个子进程。
* `ClientGroup` 收的是一份名字到 client 的字典。每个 client 保留自己的传输和会话，组本身只负责把工具目录合在一起，并把调用送回登记这个工具的那个 client。官方说明见 [Client groups](https://gofastmcp.com/clients/client-groups)。
* `MCPAdapter` 接受这个 group 作为 `target`。`adapter.list_tools()` 一次返回三个 LangChain 工具，再交给同一个 `create_agent`。

列出工具时，公开名字是 `{字典键}_{原工具名}`：

| ClientGroup 的键 | 拉起的文件 | FastMCP 服务名 | 公开工具名 |
| :--- | :--- | :--- | :--- |
| `guide` | `docs.py` | `mydocs` | `guide_search_docs`、`guide_read_doc` |
| `links` | `links.py` | `links` | `links_host` |

banner 上的服务名仍来自各自文件里的 `FastMCP(...)`：`mydocs` 和 `links`。模型看到的名字用的是字典的键。dcode 那次 `.mcp.json` 的键是 `mydocs`，所以工具前面是 `mydocs_`。这里文档 server 的键写成了 `guide`，所以同一对函数变成 `guide_search_docs`、`guide_read_doc`。两个 server 如果都暴露同名工具，前缀也能把它们分开。

课程脚本只调用一次 `create_agent(model=model, tools=tools)`，没有系统提示。当前文件里这句写了两次：第一次带着 `system_prompt="Check the official documentation before answering."`，第二次没有系统提示，并覆盖了第一次。实际跑起来的 agent 与课程脚本一致。OpenAI 那段仍留在注释里，模型配置与 `04_agent.py` 相同：智谱 `glm-4.7-flash`，`base_url` 指向 `https://open.bigmodel.cn/api/paas/v4/`，`use_responses_api=False`，密钥读 `.env` 里的 `ZHIPUAI_API_KEY`。

用户问题也换了。上一章让模型自己决定怎么查那句 import。这一章把工具名和参数写进问题里：

> Use guide_search_docs to find the Python MCP overview with the query 'python/langchain/mcp/index'. Pass the URL it returns to links_host. Give me the URL and the hostname.

`search_docs` 仍是 URL 子串匹配。查询词 `python/langchain/mcp/index` 比上一章用过的 `python/langchain/mcp` 更长，本地核对时只命中 overview 这一条：

```text
https://docs.langchain.com/oss/python/langchain/mcp/index
```

`async with MCPAdapter(...)` 仍然包住 `agent.ainvoke`。两个子进程都由这个 adapter 拉起，离开这个块后一起结束。

### 3. 终端里先出现两块 banner，再打印三个工具名

在项目目录执行：

```text
(langchain-demo) admin@Admins-MacBook-Pro langchain % uv run 05_agent_multi_client.py
```

开头仍有一次 beta 警告，因为导入了 `langchain.mcp`：

```text
/Users/admin/Codes/langchain/05_agent_multi_client.py:12: LangChainBetaWarning: `langchain.mcp` is in beta. It is actively being worked on, so the API may change.
  from langchain.mcp import MCPAdapter
```

随后是两块 FastMCP banner，时间戳都是 `14:19:54`。第一块是：

```text
[12/21/26 14:19:54] INFO     Starting MCP server 'links' with transport 'stdio'
```

banner 里的服务名是 `Server: links, 4.2.0`。紧接着第二块：

```text
[12/21/26 14:19:54] INFO     Starting MCP server 'mydocs' with transport 'stdio'
```

服务名是 `Server: mydocs, 4.2.0`。两块画面说明 `ClientGroup` 已经把 `links.py` 和 `docs.py` 都拉起来了。`links.py` 没有写 `show_banner=False`，`docs.py` 仍是 `show_banner=True`，所以两个进程都会把启动画面写到 stderr。

工具目录打出来是：

```text
Available tools: ['guide_search_docs', 'guide_read_doc', 'links_host']
```

三个名字对得上上一节的表：`mydocs` 的两个工具带 `guide_` 前缀，`links` 的 `host` 变成 `links_host`。上一章的 `04_agent.py` 会逐条打印描述和输入字段；这个脚本只打印名字列表。

### 4. 最终回答同时给出 overview 地址和主机名

脚本没有像 `04_agent.py` 那样回放 `Requested` / `Returned`。模型调用结束后，只打印最后一条消息：

```text
**URL:** https://docs.langchain.com/oss/python/langchain/mcp/index
**Hostname:** docs.langchain.com
```

这两行对应问题里要的两样东西。地址是 `guide_search_docs` 对 `python/langchain/mcp/index` 的命中。主机名是把这条完整 URL 交给 `links_host` 之后，`urlsplit` 取出来的结果。课程 README 给的对照表也是这一对：

| 交给 `host` 的地址 | 返回的主机名 |
| :--- | :--- |
| `https://docs.langchain.com/oss/python/langchain/mcp/index` | `docs.langchain.com` |

`host` 只解析字符串，所以回答主机名不需要打开页面正文。`guide_read_doc` 仍在工具列表里，这次的问题没有要求读页。课程录像里的那次 run 是三次模型调用、两次工具调用；本机这次 `.env` 仍只有 `ZHIPUAI_API_KEY`，没有打开 `LANGSMITH_TRACING`，终端里也没有逐条工具日志，所以不能从这次输出数出模型回合。能核对的是进程退出码为 0，以及答案里的 URL 和主机名与上表一致。

### 5. 这一步完成了什么

同一个 agent 现在同时握着两个本地 MCP server 的工具。

1. 新增 `links.py`，服务名 `links`，工具 `host` 用 `urlsplit` 从绝对 URL 取出主机名。
2. 新增 `05_agent_multi_client.py`。`ClientGroup` 里 `guide` 拉起 `docs.py`，`links` 拉起 `links.py`，再交给 `MCPAdapter`。
3. `uv run 05_agent_multi_client.py` 打出两块 banner，服务名分别是 `links` 和 `mydocs`。工具列表是 `guide_search_docs`、`guide_read_doc`、`links_host`。
4. 最终回答给出 overview 地址 `https://docs.langchain.com/oss/python/langchain/mcp/index`，以及主机名 `docs.langchain.com`。
5. `docs.py` 不用改。下一步按课程 **08 · Mix HTTP and stdio**，让 `guide` 改连已经跑起来的 HTTP 文档服务，`links` 继续走 stdio。

2026-12-21

## 本次会话：docs 改走 HTTP，links 继续走 stdio

工作目录仍是 `/Users/admin/Codes/langchain`，分支仍是 [`project/mcp-hands-on`](https://gitee.com/learnany/langchain/tree/project/mcp-hands-on)。这一步对应课程 **08 · Mix HTTP and stdio**。上一章的 `05_agent_multi_client.py` 里，`guide` 和 `links` 都是本地 Python 文件，脚本自己用 stdio 拉起两个子进程。这一章把 `guide` 改成已经在听的地址 `http://127.0.0.1:8000/mcp`。`links` 仍指向 `links.py`。课程步骤见 [Hands-on MCP with LangChain](https://github.com/emarco177/langchain-course/blob/project/mcp-hands-on/hands_on/README.md) 的 **08**。

这次只新增 `06_mixed.py`。`docs.py`、`links.py`、`05_agent_multi_client.py` 没有改。模型仍是智谱 `glm-4.7-flash`。

| 文件 | 改动 |
| :--- | :--- |
| `06_mixed.py` | 新建。`guide` 连接 Streamable HTTP，`links` 仍用 stdio 拉起 `links.py` |

### 1. 先单独把 `docs.py` 用 HTTP 跑在 8000

`06_mixed.py` 里的 `guide` 只连地址，不会去启动 `docs.py`。所以要先开一个终端，把文档服务留在前台：

```text
(langchain-demo) admin@Admins-MacBook-Pro langchain % uv run fastmcp run docs.py --transport http --host 127.0.0.1 --port 8000
```

`fastmcp run docs.py` 会导入文件里名为 `server` 的对象。`docs.py` 底部的 `if __name__ == "__main__"` 仍是 `server.run(transport="stdio")`，直接 `uv run docs.py` 还是 stdio，不会监听 8000。这条 CLI 用 `--transport http` 盖过入口，按 HTTP 启动同一个 `server`。

`14:38:28` 的日志：

```text
[12/21/26 14:38:28] INFO     Starting MCP server 'mydocs' with transport 'http' on http://127.0.0.1:8000/mcp
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
```

banner 上的服务名仍是 `Server: mydocs, 4.2.0`。FastMCP 的 HTTP 默认路径是 `/mcp`，和脚本里的 `DOCS_URL` 一致。这个进程要一直留着。`.mcp.json` 里的 `uv run docs.py` 是给编辑器的 stdio 配置，和这个 8000 端口无关。

启动后访问日志先有两条 GET，都是 404：

```text
INFO:     127.0.0.1:64425 - "GET / HTTP/1.1" 404 Not Found
INFO:     127.0.0.1:64426 - "GET /json/version HTTP/1.1" 404 Not Found
```

脚本用的是 `POST /mcp`。后面连上客户端时，同一份日志里出现了多条 `POST /mcp`，状态都是 200。

### 2. `06_mixed.py`：`guide` 改成 URL，`links` 仍是文件

当前 `06_mixed.py`：

```python
"""Use Streamable HTTP for docs and stdio for links."""

import asyncio
import os
from pathlib import Path

from dotenv import load_dotenv
from fastmcp import Client
from fastmcp.client.group import ClientGroup
from langchain.agents import create_agent
from langchain.chat_models import init_chat_model
from langchain.mcp import MCPAdapter

DOCS_URL = "http://127.0.0.1:8000/mcp"
LINKS_SERVER_FILE = Path(__file__).with_name(name="links.py")


async def main():
    load_dotenv()
    group = ClientGroup(
        clients={
            "guide": Client(transport=DOCS_URL),
            "links": Client(transport=LINKS_SERVER_FILE),
        }
    )

    async with MCPAdapter(target=group) as adapter:
        tools = await adapter.list_tools()
        print("Available tools:", [tool.name for tool in tools])

        # model = init_chat_model(
        #     model="openai:gpt-6.3-astra",
        #     reasoning_effort="medium",
        # )
        model = init_chat_model(
            model="glm-4.7-flash",
            model_provider="openai",
            base_url="https://open.bigmodel.cn/api/paas/v4/",
            api_key=os.environ["ZHIPUAI_API_KEY"],
            use_responses_api=False,
        )
        agent = create_agent(
            model=model,
            tools=tools,
            system_prompt="Check the official documentation before answering.",
        )
        result = await agent.ainvoke(
            input={
                "messages": [
                    {
                        "role": "user",
                        "content": (
                            "Use guide_search_docs to find the Python MCP overview "
                            "with the query 'python/langchain/mcp/index'. "
                            "Pass the URL it returns to links_host. "
                            "Give me the URL and the hostname."
                        ),
                    }
                ]
            }
        )

    for message in result["messages"]:
        for call in getattr(message, "tool_calls", []):
            print("CALL", call["name"], call["args"])
        if message.type == "tool":
            print("RESULT", message.name, message.content)

    print(result["messages"][-1].text)


if __name__ == "__main__":
    asyncio.run(main=main())
```

和上一章相比，变的是 `guide` 这一条连接：

| ClientGroup 的键 | 上一章 `05_agent_multi_client.py` | 这一章 `06_mixed.py` |
| :--- | :--- | :--- |
| `guide` | `Client(transport=Path("docs.py"))`，stdio 子进程 | `Client(transport="http://127.0.0.1:8000/mcp")`，连已经在跑的 HTTP |
| `links` | `Client(transport=Path("links.py"))`，stdio 子进程 | 相同，仍由脚本拉起 `links.py` |

`Client` 看到 `http://` 开头的地址，就按 Streamable HTTP 去连。看到本地 `.py` 文件，仍按 stdio 拉子进程。`ClientGroup` 不关心每条连接用什么传输，只把工具目录合在一起，再把调用送回登记这个工具的那个 client。`MCPAdapter(target=group)` 和上一章一样。

公开名字仍由字典的键决定，所以工具名和上一章相同：

| ClientGroup 的键 | 背后的 server | 公开工具名 |
| :--- | :--- | :--- |
| `guide` | 8000 上的 `mydocs` | `guide_search_docs`、`guide_read_doc` |
| `links` | 脚本拉起的 `links.py` | `links_host` |

课程脚本用 `init_chat_model(model="openai:gpt-6.3-astra", reasoning_effort="medium")`，并且 `create_agent(model=model, tools=tools)` 不带系统提示。当前文件把 OpenAI 留在注释里，模型配置与 `04_agent.py`、`05_agent_multi_client.py` 相同。`create_agent` 只写了一次，带上 `system_prompt="Check the official documentation before answering."`。上一章那次把带系统提示的 agent 又覆盖掉了；这一章这句会真正传给模型。

用户问题和上一章相同。脚本在 `ainvoke` 之后多了一段回放：有 `tool_calls` 就打印 `CALL`，`type == "tool"` 就打印 `RESULT`，最后再打印模型的最终文本。这段和课程 `06_mixed.py` 一致。

`async with MCPAdapter(...)` 结束时，关掉的是客户端连接和脚本自己拉起的 `links` 子进程。终端 1 里的 HTTP 服务还在，下一次运行可以继续连同一个地址。

### 3. 终端里只剩 `links` 的 banner，三个工具名还在

HTTP 服务留在第一个终端之后，在第二个终端执行：

```text
(langchain-demo) admin@Admins-MacBook-Pro langchain % uv run 06_mixed.py
```

开头仍是 beta 警告：

```text
/Users/admin/Codes/langchain/06_mixed.py:12: LangChainBetaWarning: `langchain.mcp` is in beta. It is actively being worked on, so the API may change.
  from langchain.mcp import MCPAdapter
```

上一章这里会连着打出 `links` 和 `mydocs` 两块 banner。这一次第二个终端里只有一块，时间戳是 `14:40:11`：

```text
[12/21/26 14:40:11] INFO     Starting MCP server 'links' with transport 'stdio'
```

banner 上是 `Server: links, 4.2.0`。`mydocs` 的 banner 留在第一个终端，因为那个进程在 `14:38:28` 就已经用 HTTP 启动了。

工具目录打出来是：

```text
Available tools: ['guide_search_docs', 'guide_read_doc', 'links_host']
```

三个名字和上一章相同。`guide_` 那两个来自 8000 上的 `mydocs`，`links_host` 来自刚拉起的 stdio 子进程。第一个终端里对应出现了 `POST /mcp` 且返回 200，说明 `guide` 已经连上这个 HTTP 服务并完成了列工具。

### 4. 模型请求被 429 挡住，还没走到工具调用

工具列表打印之后，`agent.ainvoke` 向智谱发请求，两次运行都停在这里。第二次的异常是：

```text
openai.RateLimitError: Error code: 429 - 该模型当前访问量过大，请您稍后再试
...
langchain_openai.chat_models.base.OpenAIRateLimitError: Error code: 429 - 该模型当前访问量过大，请您稍后再试
During task with name 'model' and id '05996926-0d26-3962-0bdd-82f0a8bb1423'
```

进程退出码是 1。`CALL`、`RESULT` 和最后一条回答都没有打出来，因为那段循环写在 `ainvoke` 成功返回之后。模型还没发出 `guide_search_docs`，所以这次也不能从终端核对 overview 地址和 `docs.langchain.com`。上一章同配置的 `05_agent_multi_client.py` 已经跑通，对照表仍是：

| 交给 `links_host` 的地址 | 返回的主机名 |
| :--- | :--- |
| `https://docs.langchain.com/oss/python/langchain/mcp/index` | `docs.langchain.com` |

限流出在模型接口，两条 MCP 连接本身已经接上。第一个终端的 HTTP 进程还在听 `http://127.0.0.1:8000/mcp`。

### 5. 这一步完成了什么

同一个 `ClientGroup` 现在同时拿着一条 HTTP 连接和一条 stdio 连接。

1. 新增 `06_mixed.py`。`guide` 连接 `http://127.0.0.1:8000/mcp`，`links` 仍用 stdio 拉起 `links.py`。
2. 文档服务要先另开终端：`uv run fastmcp run docs.py --transport http --host 127.0.0.1 --port 8000`。直接 `uv run docs.py` 仍是 stdio。
3. `14:38:28` 第一个终端打出 `mydocs` 的 HTTP banner，Uvicorn 听在 `127.0.0.1:8000`。
4. `uv run 06_mixed.py` 只再打出 `links` 的 stdio banner。工具列表仍是 `guide_search_docs`、`guide_read_doc`、`links_host`。第一个终端对应有 `POST /mcp` 返回 200。
5. 连续两次调用 `glm-4.7-flash` 都返回 429，`该模型当前访问量过大，请您稍后再试`。工具调用和最终的 URL、主机名这次没有打出来。
6. `docs.py` 和 `links.py` 不用改。HTTP 进程留着，下一步按课程 **08** 后半，用 `07_shared_clients.py` 让两个客户端同时搜这一个已经跑起来的文档服务。

## 工程代码

- https://gitee.com/learnany/langchain.git
- https://gitee.com/learnany/langchain/tree/project/mcp-hands-on
- project/mcp-hands-on分支

2026-12-21
