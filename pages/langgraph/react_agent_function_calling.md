# ReAct Agent Function Calling

## Set up the environment

![](images/langgraph_10.jpg)

环境搭建分为以下 4 个步骤：

1. **Install uv (**`curl`**)**：使用 `curl` 安装 Python 包与环境管理工具 `uv`。
2. **Dependencies (**`uv add`**)**：通过 `uv add` 安装项目所需的依赖包（如 `langgraph`、`langchain`、`python-dotenv` 等）。
3. **API keys (**`.env`**)**：在 `.env` 文件中配置所需的模型与工具 API Keys（如 `OPENAI_API_KEY`、`TAVILY_API_KEY`、`LANGSMITH_API_KEY` 等）。
4. **First run (**`uv run`**)**：使用 `uv run` 在虚拟环境中启动并运行第一个 LangGraph 脚本。

## Terminal

工作目录：`/Users/admin/Code/langgraph-course2`。下面是环境搭建到第一次跑通的终端记录。第二次 `uv run main.py` 会打印 `.env` 里的 `OPENAI_API_KEY`，文档中已打码。

```text
(base) admin@admins-MacBook-Pro-2 langgraph-course2 % curl -LsSf https://astral.sh/uv/install.sh | sh
downloading uv 0.13.13 aarch64-apple-darwin
installing to /Users/admin/.local/bin
  uv
  uvx
everything's installed!
WARN: The following commands are shadowed by other commands in your PATH: uv uvx
(base) admin@admins-MacBook-Pro-2 langgraph-course2 % uv --version
uv 0.11.16 (Homebrew 2026-05-21 aarch64-apple-darwin)
(base) admin@admins-MacBook-Pro-2 langgraph-course2 % uv init --no-package
Initialized project `langgraph-course2`
(base) admin@admins-MacBook-Pro-2 langgraph-course2 % uv add langchain langchain-openai langchain-tavily langgraph python-dotenv black isort
Using CPython 3.12.7 interpreter at: /opt/anaconda3/bin/python3
Creating virtual environment at: .venv
Resolved 63 packages in 2.35s
Prepared 25 packages in 5.45s
Installed 61 packages in 136ms
 + python-dotenv==1.2.4
 + langchain==1.5.2
 + langchain-openai==1.8.8
 + langchain-tavily==0.2.18
 + langgraph==1.2.25
 + black==26.12.0
 + isort==9.0.2
 ...（共 61 个包）
(base) admin@admins-MacBook-Pro-2 langgraph-course2 % uv run main.py
Hello ReAct LangGraph with Function Calling
(base) admin@admins-MacBook-Pro-2 langgraph-course2 % uv run main.py
Hello ReAct LangGraph with Function Calling
sk-proj-***
```

`curl` 装到的是 `~/.local/bin` 里的 uv 0.13.13，但当前 shell 实际用的是 Homebrew 的 uv 0.11.16（PATH 里同名命令被覆盖）。后续 `uv init` / `uv add` / `uv run` 都走的是 Homebrew 这一份，项目已经用它建好。

## 修改的文件

| 文件 | 做了什么 |
| :--- | :--- |
| `pyproject.toml` | `uv add` 写入依赖：`langchain`、`langchain-openai`、`langchain-community`、`langchain-tavily`、`langgraph`、`pyjwt`、`python-dotenv`、`black`、`isort`。要求 Python `>=3.12`。 |
| `uv.lock` | `uv add` 生成的锁定文件，固定上述依赖的解析结果。 |
| `.venv/` | 虚拟环境，解释器为 Anaconda CPython 3.12.7。`python-dotenv==1.2.4` 装在这里，导入名是 `dotenv`。 |
| `main.py` | 用 `StateGraph` 把推理节点和工具节点连成循环，编译后画出 `flow.png`，并提问东京气温再把结果乘三。 |
| `react.py` | 定义 `triple` 工具，并和 `TavilySearch` 一起绑定到智谱 `ChatZhipuAI`（`glm-4-plus`）。 |
| `nodes.py` | 增加推理节点 `run_agent_reasoning` 和工具节点 `tool_node`。模型与工具从 `react.py` 引入。 |
| `.env` | 放置 `ZHIPU_API_KEY` 等密钥。`ZHIPU_API_KEY` 取自 `documentation-helper/.env`。不提交到 git。 |
| `.vscode/settings.json` | 编辑器与 Code Runner 都使用 `.venv` 的 Python。该目录在 `.gitignore` 里。 |
| `flow.png` | `main.py` 编译图之后写出的流程图。 |

`.vscode/settings.json`：

```json
{
  "python.defaultInterpreterPath": "${workspaceFolder}/.venv/bin/python",
  "python.analysis.extraPaths": [
    "${workspaceFolder}/.venv/lib/python3.12/site-packages"
  ],
  "code-runner.executorMap": {
    "python": "cd \"$workspaceRoot\" && \"$workspaceRoot/.venv/bin/python\" -u"
  }
}
```

## 解决无法解析 dotenv

编辑器报错是 `Import "dotenv" could not be resolved`。这不是 `python-dotenv` 没装上，也不是源码写错。PyPI 包名是 `python-dotenv`，代码里的导入名就是 `dotenv`，`from dotenv import load_dotenv` 是正确写法。

原因：语言服务用的是 Homebrew Python 3.14（`/opt/homebrew/bin/python3`）。这个解释器里没有 `dotenv`。包实际装在项目的 `.venv`（CPython 3.12.7）里。

处理：

1. 把工作区解释器指到 `.venv/bin/python`。
2. 把 `.venv/lib/python3.12/site-packages` 加进分析路径，这样即使解释器选择还没刷新，导入也能解析。

核对结果：

- `.venv/bin/python` 可以 `import dotenv`，`load_dotenv()` 能读到 `.env`。
- 用该解释器跑 Pyright：`0 errors, 0 warnings`。
- `uv run main.py` 退出码为 0，先打印问候语，再打印从 `.env` 读到的 key。
- Homebrew Python 3.14 执行同一句导入仍然是 `ModuleNotFoundError: No module named 'dotenv'`。

如果编辑器里红线还在，重载一次窗口，让它重新读取工作区解释器。

## 解决 `python react.py` 找不到 `langchain_core`

直接用 shell 里的 `python` 跑 `react.py` 会报错：

```text
(base) admin@admins-MacBook-Pro-2 langgraph-course2 % python react.py
Traceback (most recent call last):
  File "/Users/admin/Code/langgraph-course2/react.py", line 2, in <module>
    from langchain_core.tools import tool
ModuleNotFoundError: No module named 'langchain_core'
```

`react.py` 的导入是对的。`langchain_core` 随 `uv add langchain` 装进了项目的 `.venv`，路径是 `.venv/lib/python3.12/site-packages/langchain_core`。当前终端提示符是 `(base)`，`python` 指向 Anaconda 的 `/opt/anaconda3/bin/python`，那个解释器里没有这些包。

用项目环境运行：

```bash
uv run python react.py
```

核对结果：这条命令退出码为 0。脚本会加载 `.env`，创建 `triple` 和 `TavilySearch`，再把它们绑定到智谱 `glm-4-plus`。

## 使用智谱 Zhipu

聊天模型改为智谱，写法与 `documentation-helper/backend/core.py` 相同。密钥变量名用 `ZHIPU_API_KEY`，从 `documentation-helper/.env` 抄到本项目 `.env`。文档不记录密钥原文。

`ChatZhipuAI` 默认读取的环境变量是 `ZHIPUAI_API_KEY`。本项目沿用 `ZHIPU_API_KEY`，所以在构造时把 `api_key` 显式传进去。

`react.py`：

```python
import os

from dotenv import load_dotenv
from langchain_community.chat_models import ChatZhipuAI
from langchain_core.tools import tool
from langchain_tavily import TavilySearch

load_dotenv()

@tool
def triple(num:float) -> float:
    """
    param num: a number to triple
    returns: the triple of the input number
    """
    return float(num) * 3

tools = [TavilySearch(max_results=1), triple]

llm = ChatZhipuAI(
    model="glm-4-plus",
    temperature=0,
    api_key=os.environ["ZHIPU_API_KEY"],
).bind_tools(tools)
```

依赖：

```bash
uv add langchain-community pyjwt
```

`langchain-community` 提供 `ChatZhipuAI`。请求智谱时它用 PyJWT 把 API Key 签成 JWT，所以同时安装 `pyjwt`。装好的版本是 `langchain-community==0.4.2`、`pyjwt==2.15.1`。

核对：用绑定后的模型发送 “Reply with the single word ok”，返回 `AIMessage`，内容是 `ok`。调用过程中 LangSmith 上报返回 `403 Forbidden`，原因是本项目 `.env` 里的 `LANGSMITH_API_KEY` 仍是占位值，不影响智谱这次回复。

## `nodes.py`：推理节点与工具节点

`nodes.py` 原先是空文件。这次补上 ReAct 图里的两个节点：一个负责让模型推理，一个负责执行模型点名的工具。模型和工具都来自 `react.py`，因此这里用的仍是已绑定工具的智谱 `glm-4-plus`。

```python
from dotenv import load_dotenv
from langgraph.graph import MessagesState
from langgraph.prebuilt import ToolNode

from react import llm, tools

load_dotenv()

SYSYEM_MESSAGE="""
You are a helpful assistant that can use tools to answer questions.
"""

def run_agent_reasoning(state: MessagesState) -> MessagesState:
    """
    Run the agent reasoning node.
    """
    response = llm.invoke([{"role": "system", "content": SYSYEM_MESSAGE}, *state["messages"]])
    return {"messages": [response]}

tool_node = ToolNode(tools)
```

两个节点各自做什么：

- `run_agent_reasoning`：LangGraph 节点函数。入参是 `MessagesState`，也就是图状态里的 `messages`。它把系统提示和已有消息一起交给 `llm.invoke`。模型可以只回复文字，也可以返回工具调用。返回值是 `{"messages": [response]}`，LangGraph 会把这条新消息追加到状态里。
- `tool_node`：`ToolNode(tools)`，预置节点。当上一步的模型消息里带有工具调用时，它按名称执行 `tools` 里的 `TavilySearch` 或 `triple`，再把工具结果写回 `messages`。

图的连线不在这个文件里，而在 `main.py`。

## `main.py`：编译 ReAct 图并运行

`main.py` 不再只打印问候语。它把 `nodes.py` 里的两个节点收成一张图，编译后先画出 `flow.png`，再向智谱提问。

```python
from dotenv import load_dotenv

from langchain_core.messages import HumanMessage
from langgraph.graph import MessagesState, StateGraph,END

from nodes import run_agent_reasoning, tool_node

load_dotenv()

AGENT_REASON="agent_reason"
ACT= "act"
LAST = -1


def should_continue(state: MessagesState) -> str:
    if not state["messages"][LAST].tool_calls:
        return END
    return ACT

flow = StateGraph(MessagesState)

flow.add_node(AGENT_REASON, run_agent_reasoning)
flow.set_entry_point(AGENT_REASON)
flow.add_node(ACT, tool_node)

flow.add_conditional_edges(AGENT_REASON, should_continue, {
    END:END,
    ACT:ACT})

flow.add_edge(ACT, AGENT_REASON)

app = flow.compile()
app.get_graph().draw_mermaid_png(output_file_path="flow.png")

if __name__ == "__main__":
    print("Hello ReAct LangGraph with Function Calling")
    res = app.invoke({"messages": [HumanMessage(content="What is the temperature in Tokyo? List it and then triple it")]})
    print(res["messages"][LAST].content)
```

## `main.py` 第 20–30 行如何画出 `flow.png`

`flow.png` 不是手画的。`app.compile()` 之后，`draw_mermaid_png` 把上面这张 `StateGraph` 画出来。图里的方框和箭头，与第 20–30 行一一对应：

![](images/flow.png)

```python
flow = StateGraph(MessagesState)

flow.add_node(AGENT_REASON, run_agent_reasoning)
flow.set_entry_point(AGENT_REASON)
flow.add_node(ACT, tool_node)

flow.add_conditional_edges(AGENT_REASON, should_continue, {
    END:END,
    ACT:ACT})

flow.add_edge(ACT, AGENT_REASON)
```

`AGENT_REASON` 的值是 `"agent_reason"`，`ACT` 的值是 `"act"`。`END` 是 LangGraph 的结束标记，画出来是 `__end__`。`__start__` 也是框架自己加的入口，代码里没有这个字符串。

| 图上的元素 | 哪一行画出来的 |
| :--- | :--- |
| 空图，状态里只有一份 `messages` | `StateGraph(MessagesState)`。此时还没有方框。 |
| 方框 `agent_reason` | `add_node(AGENT_REASON, run_agent_reasoning)`。框里执行的是推理函数。 |
| `__start__` → `agent_reason` 的实线 | `set_entry_point(AGENT_REASON)`。图一启动就进入推理节点。 |
| 方框 `act`，框内 `__tools__ = tavily_search, triple` | `add_node(ACT, tool_node)`。`tool_node` 是 `ToolNode(tools)`，所以图把两个工具的名字写在框里。`TavilySearch` 的工具名是 `tavily_search`，本地函数名是 `triple`。 |
| `agent_reason` 分出的两条边：虚线到 `__end__`，以及向下到 `act` | `add_conditional_edges(...)`。运行时调用 `should_continue`：最后一条消息没有 `tool_calls` 就返回 `END`，图走向 `__end__`；有工具调用就返回 `ACT`，图走向 `act`。这两条边不是固定的，所以到 `__end__` 的那条画成虚线。 |
| `act` → `agent_reason` 的实线 | `add_edge(ACT, AGENT_REASON)`。工具执行完没有分支，一定回到推理节点，让模型看工具结果再决定下一步。 |

合在一起就是图上的循环：`__start__` 进入 `agent_reason`；需要工具就到 `act`，再回到 `agent_reason`；模型不再发起工具调用就进入 `__end__`。东京气温那次提问会沿这个环走两圈工具调用：先 `tavily_search`，再 `triple`，然后才结束。

这次的问题是 “What is the temperature in Tokyo? List it and then triple it”。模型会先搜索东京气温，再调用 `triple` 把数字乘三。

用项目虚拟环境运行，退出码为 0：

```text
Hello ReAct LangGraph with Function Calling
Based on the search results, the current temperature in Tokyo is **17°C**.

When I triple this temperature, I get **51°C**.
```

`.env` 里 `LANGSMITH_TRACING=true`，项目名是 `react-function-calling`，所以同一次运行出现在 LangSmith 的 Waterfall 里。下面这张图已从约 107KB 压到约 38KB。

![](images/langgraph_11.jpg)

左侧是整次图运行，根节点 `LangGraph` 用了 **8.64s**，下面有 **13** 条记录。顺序就是 `flow.png` 里的循环，只是每次真正走到了哪条边被记了下来：

| 顺序 | 图上的节点 | 耗时 | 这一步做了什么 |
| :--- | :--- | :--- | :--- |
| 1 | `agent_reason` → `ChatZhipuAI`（`glm-4-plus`） | 4.01s，约 1.78K tokens | 第一次推理。模型还没有气温数字，于是发起 `tavily_search`。 |
| 2 | `should_continue` | 0.00s | 最后一条消息带有工具调用，返回 `act`。 |
| 3 | `act` → `tavily_search` | 2.11s，其中搜索 2.10s | 调用 Tavily，查东京当前气温。 |
| 4 | `agent_reason` → `ChatZhipuAI` | 0.86s，约 2.347K tokens | 第二次推理。上下文里已经有搜索结果，token 变多。模型改去调用 `triple`。 |
| 5 | `should_continue` | 0.00s | 仍有工具调用，再次进入 `act`。 |
| 6 | `act` → `triple` | 0.00s | 本地函数把 17 乘 3，没有网络请求。 |
| 7 | `agent_reason` → `ChatZhipuAI` | 1.55s，约 2.377K tokens | 第三次推理。模型不再调用工具，写出最终回答。 |
| 8 | `should_continue` | 0.00s | 最后一条消息没有 `tool_calls`，返回 `END`，图结束。 |

右侧选中的是最后一次 `ChatZhipuAI`。Output 就是终端打印的那句：东京 **17°C**，乘三后是 **51°C**。Attributes 里 `_type` 为 `zhipuai-chat`，`zhipuai_api_base` 指向智谱的 chat completions 地址；`LANGSMITH_PROJECT` 是 `react-function-calling`。三次模型调用的耗时加搜索，与根节点的 8.64s 对得上。`should_continue` 和 `triple` 都是本地 Python，所以显示 0.00s。

运行时 PyJWT 会打印 `InsecureKeyLengthWarning`：智谱 API Key 后半段作为 HMAC 密钥只有 16 字节，短于 SHA256 建议的 32 字节。这是签名时的提示，请求仍然成功。编译图时还在项目目录写出了 `flow.png`。

## 右上角运行找不到 `langchain_core`

点编辑器右上角运行时，Code Runner 的输出是：

```text
[Running] python -u "/Users/admin/Code/langgraph-course2/main.py"
Traceback (most recent call last):
  File "/Users/admin/Code/langgraph-course2/main.py", line 3, in <module>
    from langchain_core.messages import HumanMessage
ModuleNotFoundError: No module named 'langchain_core'
```

`python.defaultInterpreterPath` 只影响编辑器的语言服务和调试。Code Runner 仍执行 PATH 上的 `python`，那个解释器里没有项目依赖。

在 `.vscode/settings.json` 里为 Code Runner 指定虚拟环境解释器：

```json
"code-runner.executorMap": {
  "python": "cd \"$workspaceRoot\" && \"$workspaceRoot/.venv/bin/python\" -u"
}
```

`$workspaceRoot` 由 Code Runner 替换成工作区目录。这样右上角运行等价于用 `.venv/bin/python` 执行当前文件，工作目录也在项目根，`load_dotenv()` 能读到 `.env`。用该解释器导入 `langchain_core`、`langgraph` 和 `nodes` 已通过。若输出里仍是 `python -u`，重载窗口后再点运行。

## 工程代码

- git@github.com:chenchangqing/langgraph-course2.git
- ccq/chore/ReAct-Agent-Function-Calling-nov-2026分支

更新日期：12/08/2026
