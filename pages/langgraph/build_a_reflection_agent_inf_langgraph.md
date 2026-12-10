# Build a Reflection Agent in LangGraph

## Resources
- [LangChain Reflection Agent Blog](https://www.langchain.com/blog/reflection-agents)
- [Mermaid Live Editor](https://mermaid.live)
- [uv Documentation](https://docs.astral.sh/uv/)
- [python-dotenv (PyPI)](https://pypi.org/project/python-dotenv/)

## Basic Reflection（基础反思/自省模式）

![](images/langgraph_02.jpg)

这张图展示了 AI Agent 设计模式中最核心、最经典的机制之一：**Basic Reflection（基础反思/自省模式）**。它的核心思想是：**不让大模型把第一次生成的初稿直接发给用户，而是引入一个“审稿人（Reflect）”角色，在后台经过“生成初稿 → 审稿挑刺 → 根据意见重写”的循环打磨（Repeat N times）后，再将最终结果交付给用户。**

### 核心组件（两个大脑 🧠）

* **`Generate`（生成器 / 撰稿人）**：负责执行任务。根据用户的初始请求生成回答，或在后续循环中结合审稿意见对回答进行修订。
* **`Reflect`（反思器 / 审稿人 / Critic）**：负责质量把关。代入“严格导师”或“质检员”的视角，专门审视生成器的产出，找出漏洞并给出改进方向。（注：底层通常可以使用同一个 LLM，仅通过不同的 System Prompt 赋予不同角色）。

### 完整工作流拆解（Steps 1 ~ 5 & End）

1. **`1. User Request`（用户请求）**：用户向 Agent 发起提问或任务指令（例如编写代码、撰写报告等）。
2. **`2. Generate -> Initial response`（生成初稿）**：`Generate` 节点接收用户请求，输出第一版草稿（`Initial response`）。此时草稿**不会**直接返回给用户。
3. **`3. Initial response -> Reflect`（提交审阅）**：初稿被传递给下方的 `Reflect` 节点进行评估。
4. **`4. Reflect -> Reflections`（输出反思与审稿意见）**：`Reflect` 节点对初稿进行结构化剖析，生成反思报告（`Reflections`），主要包含：
   * **Critique（批评/缺陷）**：指出逻辑漏洞、事实错误或未满足用户要求的地方。
   * **Merits（优点）**：肯定写得好的部分，避免在修改中被误删。
   * **Recs（Recommendations，修改建议）**：给出具体、可执行的改进指导。
5. **`5. Reflections -> Generate`（回炉重写）**：反思意见连同历史上下文一起传回给 `Generate` 节点，指导其生成修正后的新版本。
* **`Repeat N times`（循环迭代 N 次）**：步骤 `2 -> 3 -> 4 -> 5` 构成一个闭环（Cycle），在后台重复执行 N 次（或直到满足特定停止条件）。
* **`End. Respond to user`（最终响应）**：循环结束后，由 `Generate` 节点将打磨完善后的最终答案呈现给用户。

## 环境初始化

这一章后面的记录是新分支上的环境初始化和第一次运行。图本身还没有写。

## 切出分支

工作目录仍是 `/Users/admin/Code/langgraph-course2`。从课程仓库当前内容切出本课分支：

```text
git checkout -b ccq/chore/reflection-agent-nov-2026
Switched to a new branch 'ccq/chore/reflection-agent-nov-2026'
```

上一课的 ReAct 代码不在这个分支的提交历史上。`.venv` 被 git 忽略，切分支时留在磁盘上，后面的 `uv add` 是在这份已有环境里升级包。

## Terminal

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
(base) admin@admins-MacBook-Pro-2 langgraph-course2 % uv add python-dotenv black isort langchain langchain-community pyjwt langgraph
Resolved 65 packages in 2.34s
Prepared 5 packages in 3.54s
Uninstalled 5 packages in 117ms
Installed 5 packages in 10ms
 - langchain==1.5.2
 + langchain==1.5.3
 - langchain-core==1.9.2
 + langchain-core==1.9.3
 - langgraph==1.2.25
 + langgraph==1.3.1
 - langgraph-sdk==0.4.14
 + langgraph-sdk==0.4.15
 - platformdirs==4.14.9
 + platformdirs==4.14.10
```

`curl` 装到 `~/.local/bin` 的是 uv 0.13.13，PATH 里同名命令仍是 Homebrew 的 uv 0.11.16。`uv init` 和 `uv add` 走的是 Homebrew 这一份。

`uv add` 没有新建虚拟环境，只把已有 `.venv` 里的 5 个包升了版本。相对上一课，`langchain` 从 1.5.2 到 1.5.3，`langgraph` 从 1.2.25 到 1.3.1。

第一次运行用的是激活后的虚拟环境解释器，退出码为 0：

```text
(base) admin@admins-MacBook-Pro-2 langgraph-course2 % source /Users/admin/Code/langgraph-course2/.venv/bin/activate
(langgraph-course2) (base) admin@admins-MacBook-Pro-2 langgraph-course2 % /Users/admin/Code/langgraph-course2/.venv/bin/python /Users/admin/Code/langgraph-course2/main.py
Hello from langgraph-course2!
```

## 修改的文件

这些文件目前都还没提交。`.env` 和 `.vscode/` 在 `.gitignore` 里。

| 文件 | 做了什么 |
| :--- | :--- |
| `pyproject.toml` | `uv init --no-package` 建立项目，`uv add` 写入依赖。要求 Python `>=3.12`。 |
| `uv.lock` | 锁定解析结果。 |
| `.python-version` | 指定 `3.12`。 |
| `main.py` | 把 `generate` 和 `reflect` 连成可循环的 `StateGraph`，并打印 Mermaid 与 ASCII 图。 |
| `.venv/` | 沿用上一课的虚拟环境，并升级上表里的 5 个包。 |
| `.env` | 配置本课的 LangSmith 项目名 `reflection-agent`，以及 `ZHIPU_API_KEY`、`TAVILY_API_KEY`、`LANGSMITH_API_KEY`。密钥不写入文档。 |
| `.vscode/settings.json` | 编辑器和 Code Runner 都使用 `.venv` 的 Python。 |
| `chains.py` | 用同一个智谱模型接出 `generate_chain` 和 `reflect_chain`。 |

`pyproject.toml` 里的依赖：

```toml
dependencies = [
    "black>=26.12.0",
    "grandalf>=0.8",
    "isort>=9.0.2",
    "langchain>=1.5.3",
    "langchain-community>=0.4.2",
    "langgraph>=1.3.1",
    "pyjwt>=2.15.1",
    "python-dotenv>=1.2.4",
]
```

和上一课相比，这一课的依赖清单里没有 `langchain-openai` 和 `langchain-tavily`。智谱调用仍然靠 `langchain-community` 和 `pyjwt`。

`main.py`：

```python
def main():
    print("Hello from langgraph-course2!")


if __name__ == "__main__":
    main()
```

`.env` 里和追踪相关的非密钥项：

```text
LANGSMITH_TRACING=true
LANGSMITH_ENDPOINT=https://api.smith.langchain.com
LANGSMITH_PROJECT=reflection-agent
```

`.vscode/settings.json` 与上一课相同，避免右上角 Code Runner 再用系统里的 `python`：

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

## ChatPromptTemplate（聊天提示词模板）

![](images/langgraph_13.jpg)

聊天模型（Chat Models）的输入是一组**聊天消息列表（List of chat messages）**。每条消息不仅包含文本内容（`content`），还绑定了一个对应的**角色（`role`）**，例如在 OpenAI Chat Completions API 中常见的 `system`（系统设定）、`human` / `user`（人类用户）和 `ai` / `assistant`（AI 助手）。

在构建 Reflection Agent 的 `Generate`（生成）和 `Reflect`（反思）节点时，通常会使用 `ChatPromptTemplate.from_messages` 来组装多轮对话模板：

```python
from langchain_core.prompts import ChatPromptTemplate

chat_template = ChatPromptTemplate.from_messages(
    [
        ("system", "You are a helpful AI bot. Your name is {name}."),
        ("human", "Hello, how are you doing?"),
        ("ai", "I'm doing well, thanks!"),
        ("human", "{user_input}"),
    ]
)

messages = chat_template.format_messages(name="Bob", user_input="What is your name?")
```

### 核心要点
* **角色元组定义**：列表中的每一项是一个 `(role, content)` 二元组，支持 `"system"`、`"human"`、`"ai"` 以及占位符 `MessagesPlaceholder`（用于在 LangGraph 状态流转中动态注入历史对话列表 `messages`）。
* **变量插值**：模板字符串中使用 `{变量名}`（如 `{name}`、`{user_input}`）声明占位变量，调用 `.format_messages(...)` 或在 LCEL 链中调用 `.invoke({...})` 时即可渲染为标准的 `BaseMessage` 对象列表（`SystemMessage`、`HumanMessage`、`AIMessage`）。

## MessagesPlaceholder（消息列表占位符）

![](images/langgraph_14.jpg)

LangChain 提供了 `MessagesPlaceholder`，允许你在格式化提示词时**完全控制要渲染和插入哪些消息**。当你不确定消息模板应该使用什么角色（Role），或者希望在提示词的特定位置**动态插入一整个历史消息列表（List of messages）**时，这个组件非常实用。

示例代码如下：

```python
from langchain_core.prompts import (
    ChatPromptTemplate,
    HumanMessagePromptTemplate,
    MessagesPlaceholder,
)

human_prompt = "Summarize our conversation so far in {word_count} words."
human_message_template = HumanMessagePromptTemplate.from_template(human_prompt)

chat_prompt = ChatPromptTemplate.from_messages(
    [MessagesPlaceholder(variable_name="conversation"), human_message_template]
)
```

### 在 Reflection Agent 中的核心作用
* **动态注入多轮上下文**：在 LangGraph 的 `Generate` 和 `Reflect` 循环中，状态图里的 `messages`（包含最初的用户请求、历次生成的初稿、以及历次审稿意见）会随着循环不断增长。
* **解耦 System Prompt 与历史状态**：通过 `[("system", "..."), MessagesPlaceholder(variable_name="messages")]` 的结构，两个节点可以在顶部固定各自的 System Prompt（“你是作者” vs “你是审稿人”），同时在下方通过 `MessagesPlaceholder` 无缝拼接完整的对话与修改历史。

## `chains.py`：用智谱实现生成链和反思链

`Generate` 和 `Reflect` 共用一个模型，靠不同的系统提示词分成两个角色。模型从 `ChatOpenAI` 换成智谱 `ChatZhipuAI`，模型名是 `glm-4-plus`。`ChatZhipuAI` 默认读 `ZHIPUAI_API_KEY`，本项目 `.env` 里的变量名是 `ZHIPU_API_KEY`，所以构造时把 `api_key` 传进去。

```python
import os

from dotenv import load_dotenv
from langchain_community.chat_models import ChatZhipuAI
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder

load_dotenv()

reflection_prompt = ChatPromptTemplate.from_messages(
    [
        (
            "system",
            "You are a viral twitter influencer grading a tweet. Generate critique and recommendations for the user's tweet."
            "Always provide detailed recommendations, including requests for length, virality, style, etc.",
        ),
        MessagesPlaceholder(variable_name="messages"),
    ]
)

generation_prompt = ChatPromptTemplate.from_messages(
    [
        (
            "system",
            "You are a twitter techie influencer assistant tasked with writing excellent twitter posts."
            " Generate the best twitter post possible for the user's request."
            " If the user provides critique, respond with a revised version of your previous attempts.",
        ),
        MessagesPlaceholder(variable_name="messages"),
    ]
)


llm = ChatZhipuAI(
    model="glm-4-plus",
    api_key=os.environ["ZHIPU_API_KEY"],
)
generate_chain = generation_prompt | llm
reflect_chain = reflection_prompt | llm
```

两条链各自做什么：

- `generation_prompt` 对应图里的 `Generate`。系统提示要求它写推文；如果历史消息里已经有审稿意见，就按意见改上一版，而不是另起一篇。
- `reflection_prompt` 对应图里的 `Reflect`。系统提示要求它以病毒式传播的推特账号口吻给推文打分，并具体说明长度、传播性和文风该怎么改。
- `MessagesPlaceholder(variable_name="messages")` 把调用时传入的整段历史插到系统提示后面。用户请求、初稿和审稿意见都走这个位置，两个角色看到的是同一份对话。
- `|` 是 LCEL。`generate_chain = generation_prompt | llm` 表示先把 `messages` 填进模板，再交给智谱。`reflect_chain` 用同一个 `llm`，只是提示词不同。

调用时传入 `{"messages": [...]}`。核对时先让 `generate_chain` 写一条关于 LangGraph reflection agents 的推文，再把这条初稿放进历史，交给 `reflect_chain`。生成链返回了初稿，反思链返回了批评、优点和改写建议。请求签名时 PyJWT 仍会打印 `InsecureKeyLengthWarning`，调用本身成功。

### 对话上下文是怎么传下去的

智谱不会记住上一轮。`chains.py` 每次调用都把到目前为止的全部消息重新发一遍。`MessagesPlaceholder(variable_name="messages")` 是模板里留出的插口：系统提示固定在最上面，调用时传入的 `messages` 整段插在它后面。

`generate_chain = generation_prompt | llm` 的顺序是：先用传入的列表把这个插口填上，再把填好的整份对话交给 `glm-4-plus`。两条链没有共享内存。审稿链能看见初稿，只是因为调用方把初稿放进了同一次请求的列表。

以「写一条关于 LangGraph 的推文」为例，列表由调用方保存，一轮比一轮长。

**第 1 次，写初稿。** 列表里只有用户请求：

```python
history = [HumanMessage("Write a tweet about LangGraph reflection agents.")]
draft = generate_chain.invoke({"messages": history})
```

模型实际看到：

1. `system`：你是写推文的助手。如果后面有审稿意见，就改上一版。
2. `human`：Write a tweet about LangGraph reflection agents.

返回的 `draft` 是一条 `AIMessage`。链不会自动留下它，调用方要自己追加：`history = [用户请求, draft]`。

**第 2 次，审稿。** 换 `reflect_chain`，传入已经变长的同一份列表：

```python
critique = reflect_chain.invoke({"messages": history})
```

审稿模型看到：

1. `system`：你是挑刺的审稿人。
2. `human`：用户的原始要求。
3. `ai`：刚才那条初稿。

审稿结果同样由调用方追加：`history = [用户请求, draft, critique]`。

**第 3 次，按意见改稿。** 再调回 `generate_chain`：

```python
revised = generate_chain.invoke({"messages": history})
```

生成模型看到：

1. `system`：你是写推文的助手。如果有审稿意见，就改上一版。
2. `human`：原始要求。
3. `ai`：自己的初稿。
4. `ai`：审稿意见。

系统提示里的 “If the user provides critique, respond with a revised version” 只说明看见批评后该怎么做。批评的正文是从 `messages` 这个插口塞进去的。

`{name}` 这种占位符只能把一段字符串填进某一条消息。`MessagesPlaceholder` 替换的是若干条完整消息，每条仍带着自己的角色，所以初稿还是 `ai`，用户要求还是 `human`。循环继续时列表只增不减：`[请求, 初稿, 审稿, 改稿, 再审稿, ...]`。每一轮都把这份完整列表重新提交。这就是 Reflection 里「历史上下文传回 Generate」的实现方式。

## `main.py`：把两条链收成一张图

`main.py` 不再只打印问候。它用 `StateGraph` 把 `chains.py` 里的 `generate_chain` 和 `reflect_chain` 连成「写稿 → 审稿 → 再写稿」的循环。脚本会先打印图，再在 `__main__` 里调用 `graph.invoke`。

```python
class MessageGraph(TypedDict):
    messages: Annotated[list[BaseMessage], add_messages]

REFLECT = "reflect"
GENERATE = "generate"

def generation_node(state: MessageGraph):
    return {"messages": [generate_chain.invoke({"messages": state["messages"]})]}

def reflection_node(state: MessageGraph):
    res = reflect_chain.invoke({"messages": state["messages"]})
    return {"messages": [HumanMessage(content=res.content)]}

builder = StateGraph(state_schema=MessageGraph)
builder.add_node(GENERATE, generation_node)
builder.add_node(REFLECT, reflection_node)
builder.set_entry_point(GENERATE)

def should_continue(state: MessageGraph):
    if len(state["messages"]) > 6:
        return END
    return REFLECT

builder.add_conditional_edges(
    GENERATE,
    should_continue,
    {END: END, REFLECT: REFLECT},
)
builder.add_edge(REFLECT, GENERATE)

graph = builder.compile()
```

各部分在做什么：

- `MessageGraph` 是整张图的状态，里面只有一份 `messages`。`Annotated[..., add_messages]` 表示节点返回的新消息会追加到这份列表后面，而不是把旧列表换掉。这就是上一节里「调用方自己保存 history」的图版本。
- `generation_node` 把当前全部消息交给 `generate_chain`。模型返回的是 `AIMessage`，作为初稿或改稿写回状态。
- `reflection_node` 把同一份消息交给 `reflect_chain`。审稿结果被包成 `HumanMessage` 再写回。生成链的系统提示是按「用户提出了批评」来改稿的，所以审稿意见要用用户角色送回去，而不是再放一条 `AIMessage`。
- 入口是 `generate`。`__start__` 先写第一稿。
- `should_continue` 在每次写稿之后看列表长度。超过 6 条就到 `__end__`，否则到 `reflect`。用户的原始请求也算在这 6 条里。
- `reflect` 没有分支，`add_edge(REFLECT, GENERATE)` 让审稿结束之后一定回到写稿。
- 第三个参数 `{END: END, REFLECT: REFLECT}` 是画图用的出口表。没有它，控制台的 ASCII 图里不会出现 `reflect`。下一节记录这件事。

图跑起来的顺序是：`generate` →（消息还不够 6 条）→ `reflect` → `generate` → … →（消息超过 6 条）→ `__end__`。`__main__` 把一条待改的推文放进 `messages`，交给 `graph.invoke`。LangSmith 里的这次运行记在下一节。

## 从安装 `grandalf` 到控制台不显示 `reflect`

### `print_ascii()` 缺少 `grandalf`

第一次运行 `main.py` 时，Mermaid 源码已经打印出来，接着 `print_ascii()` 报错：

```text
File ".../main.py", line 48, in <module>
    graph.get_graph().print_ascii()
ImportError: Install grandalf to draw graphs: `pip install grandalf`.
```

ASCII 布局由 `grandalf` 计算。项目里没有这个包。用 uv 装上：

```bash
uv add grandalf
```

装好的版本是 `grandalf==0.8`，同时带上 `pyparsing==3.3.3`。再跑一次，脚本退出码为 0，并打印了 ASCII 图。

### 图里有 `reflect`，ASCII 却不画它

装完之后控制台是：

```text
graph TD;
        __start__(<p>__start__</p>)
        generate(generate)
        reflect(reflect)
        __end__(<p>__end__</p>)
        __start__ --> generate;
        generate --> __end__;

+-----------+
| __start__ |
+-----------+
      *
+----------+
| generate |
+----------+
      *
 +---------+
 | __end__ |
 +---------+
```

Mermaid 源码里有 `reflect(reflect)` 这一行，节点已经注册。它没有任何箭头，所以 ASCII 排版时把这个孤立节点丢掉了，屏幕上只剩 `__start__` → `generate` → `__end__`。

当时的条件边是：

```python
builder.add_conditional_edges(GENERATE, should_continue)
```

LangGraph 1.3 画图不是把 `add_edge` 原样抄下来，而是静态模拟一遍执行。`should_continue` 没有返回值类型标注，调用时也没有传 `path_map`，`BranchSpec.ends` 是空的。画图程序读不到「下一步可能是 `reflect` 或 `__end__`」，模拟停在 `generate`，再把这个看起来没有后继的节点自动连到 `__end__`。`reflect` 没被这次模拟触发，`reflect` → `generate` 也就不会出现。真正 `invoke` 时仍然会走进 `reflect`，缺的只是画图用的静态信息。

补上出口表：

```python
builder.add_conditional_edges(
    GENERATE,
    should_continue,
    {END: END, REFLECT: REFLECT},
)
```

再跑之后，Mermaid 里的边是 `__start__` → `generate`，`generate` 用虚线连到 `__end__` 和 `reflect`，`reflect` 用实线回到 `generate`。ASCII 图同时画出 `__end__` 和 `reflect`。

## 教程里为什么有 `should_continue` 方框

教程视频里的 Mermaid 多出一个方框：

```text
generate --> should_continue;
should_continue -- reflect --> reflect;
should_continue -- __end__ --> __end__;
should_continue -- generate --> generate;
```

本项目用的是 LangGraph 1.3.1，同样的条件边不会画成节点。两条虚线 `generate -.-> reflect` 和 `generate -.-> __end__` 就是教程里那个方框。

教程工程用 Poetry 和当时的 LangGraph。那个版本的 `draw_mermaid()` 把路由函数的名字画成中间框，再从框上连出可能的去向。代码仍是 `add_conditional_edges(GENERATE, should_continue)`。运行时还是 `generate` 执行完立刻调用这个函数，不会先走进一个叫 `should_continue` 的节点。

教程那张图还有一条 `should_continue --> generate`。函数只返回 `END` 或 `"reflect"`，不会返回 `"generate"`。旧画图器在没有 `path_map`、也没有返回值类型标注时，会假设它可以去图上任意节点，所以把这条并不存在的边也画上了。

## 入口代码和这次 LangSmith 追踪

`.env` 里 `LANGSMITH_TRACING=true`，项目名是 `reflection-agent`。`__main__` 把一条待改的推文作为唯一的 `HumanMessage` 放进状态，然后调用图：

```python
if __name__ == "__main__":
    print("Hello LangGraph")
    inputs = {
        "messages": [
            HumanMessage(
                content="""Make this tweet better:"
                                    @LangChainAI
            — newly Tool Calling feature is seriously underrated.
            ...
                                  """
            )
        ]
    }
    response = graph.invoke(inputs)
    print(response)
```

`graph.invoke` 从 `__start__` 进入 `generate`。每写一稿，`add_messages` 就追加一条 `AIMessage`；每审一次，`reflection_node` 把审稿正文包成 `HumanMessage` 再追加。`should_continue` 只看列表长度：不超过 6 就去 `reflect`，超过 6 就结束。

这次跑完，`response["messages"]` 里有 8 条：最初的用户请求、4 条模型改稿、3 条审稿意见。最后一次 `generate` 之后长度是 8，大于 6，图结束。终端先打印图和 `Hello LangGraph`，再打印这 8 条消息。签名时仍有 PyJWT 的 `InsecureKeyLengthWarning`。

下面这张是同一次运行在 LangSmith Waterfall 里的后半段，原图约 131KB，压成 900×739 的 JPEG 后约 51KB。

<img src="images/langgraph_15.jpg" width="90%"/>

截图里能对上代码的是这一圈：

| 追踪里的记录 | 耗时 | 对应代码 |
| :--- | :--- | :--- |
| `generate` → `RunnableSequence` → `ChatPromptTemplate` + `ChatZhipuAI`（879 tokens） | 1.17s | `generation_node` 调用 `generate_chain`。模板先填 `messages`，再请求 `glm-4-plus`。 |
| `should_continue` | 0.00s | 本地函数。当时列表还没超过 6 条，返回 `reflect`。 |
| `reflect` → `RunnableSequence` → `ChatZhipuAI`（约 1.149K tokens） | 3.00s | `reflection_node` 调用 `reflect_chain`。模型给出批评，并附上一版 “Improved version”。 |
| `generate` → `ChatZhipuAI`（1.234K tokens） | 1.34s | 审稿意见已经作为 `HumanMessage` 写回状态，生成链按意见再改一稿。 |
| `should_continue` | 0.00s | 列表长度已超过 6，返回 `END`。 |

右侧选中的是最后一次 `generate` 里的 `ChatZhipuAI`。`seq:step:2` 是这条 `RunnableSequence` 的第二步：第一步 `ChatPromptTemplate` 几乎不耗时，第二步才是模型调用。Input 的角色是 User，内容是上一轮 `reflect` 写的 “Improved version”。这是因为 `reflection_node` 把审稿结果包成了 `HumanMessage`，不是因为用户又发了一条推文。Output 就是终端里最后那条 `AIMessage`，模型基本上采用了这版改稿。

## 工程代码

- git@github.com:chenchangqing/langgraph-course2.git
- ccq/chore/reflection-agent-nov-2026分支

更新日期：12/10/2026
