# Build a Reflexion Agent in LangGraph

## Resources
- [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/pdf/2303.11366)
- [LangChain Reflection Agent Blog](https://www.langchain.com/blog/reflection-agents)
- [Agents (LangGraph API reference)](https://reference.langchain.com/python/langgraph/agents)
- [Workflows and agents](https://docs.langchain.com/oss/python/langgraph/workflows-agents)

## Reflexion Actor（带工具执行与外部检验的反思模式）

![](images/langgraph_16.jpg)

这张图展示了比 Basic Reflection 更进一步的 **Reflexion Actor（反思智能体）** 架构。它与基础反思模式最大的区别在于：**引入了外部工具执行（`Execute Tools`，如搜索引擎），并让模型在生成回答的同时完成“自我批评（Critique）”与“提出搜索词（Search）”**，从而用真实的外部知识和数据来验证、修正并补充引用来源（`Citations`），而不是仅凭大模型自身的内部记忆空想改稿。

### 核心组件

* **`Responder`（初始响应器 🧠）**：接收用户请求，不仅生成初稿（`Response`），还在同一次结构化输出中进行自我审视（`Critique`：指出初稿缺失了哪些信息或可能过时的地方），并主动生成用于查证的搜索查询（`Search`）。
* **`Execute Tools`（工具执行节点 🛠️）**：提取上一步（`Initial response` 或 `Revised Response`）生成的 `Search` 查询词，调用外部工具（如 Tavily 网页搜索 API），获取真实、最新的客观信息。
* **`Revisor`（修订器 🧠）**：结合之前的草稿、自我批评以及工具刚刚查回来的真实外部资料，重写出一版更完善的回答（`Revised Response`），并在其中强制附上**引用来源（`Citations`）**，同时继续输出新一轮的 `Critique` 和 `Search` 以备下一次迭代。

### 完整工作流拆解（Steps 1 ~ 4 & End）

1. **`1. User Request`（用户请求）**：用户向系统提出一个问题或写作任务。
2. **`2. Responder -> Initial response -> Execute Tools`（生成结构化初稿并触发搜索）**：
   * `Responder` 节点输出结构化的 `Initial response`，包含三个核心字段：
     * **Response（初稿回答）**：基于模型现有知识给出的初步答案。
     * **Critique（自我批评）**：反思初稿中哪些论点缺乏数据支撑、哪些部分过于笼统或存在事实风险。
     * **Search（搜索查询）**：为了填补上述缺陷，模型主动列出需要去搜索引擎核实的关键词列表。
   * 随后，这些搜索词被直接传递给 `Execute Tools` 节点。
3. **`3. Execute Tools -> Revisor`（执行工具并送交修订）**：`Execute Tools` 运行搜索工具，将拿到的外部检索结果连同之前的上下文一起传给下方的 `Revisor` 节点。
4. **`4. Revisor -> Revised Response -> Execute Tools`（修订回答、补充引用并继续求证）**：
   * `Revisor` 节点根据检索结果修正初稿，输出结构化的 `Revised Response`：
     * **Response（修订后回答）**：融入了最新外部事实的改写版本。
     * **Critique（新一轮批评）**：评估当前修订版是否还有遗漏。
     * **Search（新一轮搜索词）**：如果仍有疑问，提出新的搜索查询。
     * **Citations（引用文献/链接）**：明确标注回答中引用的外部数据来源（这是相比 `Initial response` 新增的关键字段，用于防止幻觉并保证可溯源）。
   * 若未达到最大迭代次数，新的搜索词会再次送入 `Execute Tools`。
* **`Repeat N times`（循环迭代 N 次）**：步骤 `Execute Tools -> 3 -> Revisor -> 4 -> Execute Tools` 构成闭环，在后台重复迭代 N 次，不断通过“自我反思 → 外部查证 → 补充引用”打磨答案。
* **`End. Respond to user`（最终响应）**：达到预设循环次数后，由 `Revisor` 将带有完整事实依据和引用来源（`Citations`）的最终回答交付给用户。

### Basic Reflection vs. Reflexion Actor 核心对比

| 维度 | Basic Reflection（基础反思） | Reflexion Actor（本图架构） |
| :--- | :--- | :--- |
| **谁来挑刺（Critique）** | 独立的 `Reflect` 节点（另一个角色） | **内置于 `Responder` / `Revisor` 的结构化输出中**（写稿的同时自我反思） |
| **是否有外部工具** | ❌ 无（纯靠 LLM 脑内知识互搏） | ✅ 有（通过 `Execute Tools` 调用搜索等工具） |
| **信息依据与防幻觉** | 容易对自身知识盲区产生“自信的幻觉” | 主动生成 `Search` 查证事实，并强制输出 `Citations`（引用来源） |
| **循环闭环路径** | `Generate ↔ Reflect` | `Revisor → Revised Response → Execute Tools → Revisor` |

## Setup

下面是本课分支上的环境初始化。`Responder` / `Revisor` 的代码还没写，`main.py` 仍是 `uv init` 生成的入口。

### 切出分支

工作目录是 `/Users/admin/Code/langgraph-course2`。从 `main`（与 `origin/main` 一致，提交 `68773ff`）切出本课分支并推到远程：

```text
(base) admin@admins-MacBook-Pro-2 langgraph-course2 % git checkout main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
(base) admin@admins-MacBook-Pro-2 langgraph-course2 % git checkout -b ccq/project/reflexion-agent
Switched to a new branch 'ccq/project/reflexion-agent'
(base) admin@admins-MacBook-Pro-2 langgraph-course2 % git push -u origin ccq/project/r
error: src refspec ccq/project/r does not match any
error: failed to push some refs to 'github.com:chenchangqing/langgraph-course2.git'
zsh: command not found: eflexion-agent
(base) admin@admins-MacBook-Pro-2 langgraph-course2 % git push -u origin ccq/project/reflexion-agent
Total 0 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
remote:
remote: Create a pull request for 'ccq/project/reflexion-agent' on GitHub by visiting:
remote:      https://github.com/chenchangqing/langgraph-course2/pull/new/ccq/project/reflexion-agent
remote:
To github.com:chenchangqing/langgraph-course2.git
 * [new branch]      ccq/project/reflexion-agent -> ccq/project/reflexion-agent
branch 'ccq/project/reflexion-agent' set up to track 'origin/ccq/project/reflexion-agent'.
```

第一次 `git push` 在换行处被拆开，远程收到的引用是 `ccq/project/r`。用完整分支名再推一次之后，本地 `ccq/project/reflexion-agent` 跟踪 `origin/ccq/project/reflexion-agent`。

上一课的 Reflection 代码在 `ccq/chore/reflection-agent-nov-2026`，不在这个分支的提交历史上。`.venv` 被 git 忽略，切分支时留在磁盘上，后面的 `uv add` 是在这份已有环境里升级包。

### Terminal

```text
(base) admin@admins-MacBook-Pro-2 langgraph-course2 % uv --version
uv 0.13.13 (f213d1e48 2026-12-04 aarch64-apple-darwin)
(base) admin@admins-MacBook-Pro-2 langgraph-course2 % uv init --no-package
Initialized project `langgraph-course2`
(base) admin@admins-MacBook-Pro-2 langgraph-course2 % uv add python-dotenv black isort langchain langchain-openai langgraph
Resolved 54 packages in 6.60s
Prepared 10 packages in 3.96s
Uninstalled 9 packages in 330ms
Installed 10 packages in 46ms
 - idna==3.21
 + idna==3.22
 - langchain==1.5.3
 + langchain==1.6.0
 - langchain-core==1.9.3
 + langchain-core==1.9.4
 - langchain-openai==1.8.8
 + langchain-openai==1.8.9
 - langgraph==1.3.1
 + langgraph==1.3.3
 - langgraph-sdk==0.4.15
 + langgraph-sdk==0.4.17
 - langsmith==0.16.10
 + langsmith==0.16.12
 + meteorjson==3.13.0
 - openai==3.66.0
 + openai==3.68.0
 - regex==2026.12.6
 + regex==2026.12.10
```

这次 shell 里的 `uv` 是 0.13.13（2026-12-04）。上一课记录里，同名命令还是 Homebrew 的 uv 0.11.16。

`uv init --no-package` 在当前目录生成项目文件，不把本目录做成可安装的包。`uv add` 没有新建虚拟环境，只升级已有 `.venv`。相对上一课留下的环境，`langchain` 从 1.5.3 到 1.6.0，`langchain-openai` 从 1.8.8 到 1.8.9，`langgraph` 从 1.3.1 到 1.3.3，并新装了 `meteorjson==3.13.0`。

### 修改的文件

这些文件目前都还没提交。`uv init` 之后工作区里未跟踪的是 `.python-version`、`main.py`、`pyproject.toml`、`uv.lock`。`.env` 和 `.venv/` 在 `.gitignore` 里。

| 文件 | 做了什么 |
| :--- | :--- |
| `pyproject.toml` | `uv init --no-package` 建立项目，`uv add` 写入依赖。要求 Python `>=3.12`。 |
| `uv.lock` | 锁定解析结果。 |
| `.python-version` | 指定 `3.12`。 |
| `main.py` | `uv init` 生成的入口，打印 `Hello from langgraph-course2!`。 |
| `.venv/` | 沿用上一课的虚拟环境，并升级上表里的包。 |
| `.env` | 配置本课的 LangSmith 项目名，以及 `ZHIPU_API_KEY`、`TAVILY_API_KEY`、`LANGSMITH_API_KEY`。密钥不写入文档。 |

`pyproject.toml` 里的依赖：

```toml
dependencies = [
    "black>=26.12.0",
    "isort>=9.0.2",
    "langchain>=1.6.0",
    "langchain-openai>=1.8.9",
    "langgraph>=1.3.3",
    "python-dotenv>=1.2.4",
]
```

和上一课相比，这一课的依赖清单里有 `langchain-openai`，没有 `langchain-community`、`pyjwt`、`grandalf`。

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
LANGSMITH_PROJECT=reflecxion-agent
```

`LANGSMITH_PROJECT` 的值是 `reflecxion-agent`。分支名是 `ccq/project/reflexion-agent`。

## How is AnswerQuestion a tool?（把结构化回答做成一次工具调用）

![](images/langgraph_17.jpg)

这张图回答的是：`Responder` 那一次结构化输出（初稿、自我批评、搜索词）是怎么从模型里拿出来的。`AnswerQuestion` 是 `schemas.py` 里的 Pydantic 模型，没有函数体。`bind_tools` 把它变成模型看得见的工具定义，`tool_choice="AnswerQuestion"` 强制模型只能发起这一次调用。模型的整条回复就是这一次工具调用，`PydanticToolsParser` 再把参数校验回一个对象。图底部的红字是结论：**Nothing is executed; the call itself is the answer.** 调用参数本身就是答案。

上一课的 ReAct 图里，工具调用后面还有一个真正执行函数的节点（例如搜索）。这一张图停在解析：`AnswerQuestion` 不跑任何代码，三个字段就是上面架构图里的 `Response`、`Critique`、`Search`。

### 从左到右，再折返回来

1. **`schemas.py`**：左边的类是给模型填的表格，不是可调用的函数。三个字段对应三种信息：
   * `answer: str`：约 250 词的初稿。
   * `reflection: Reflection`：嵌套模型，里面是 `missing`（缺了什么）和 `superfluous`（哪些是多余的）。这就是自我批评。
   * `search_queries: List[str]`：1 到 3 条搜索词，留给后面的 `Execute Tools`。这一步只把词写出来。
2. **the tool definition the model gets**：`bind_tools(tools=[AnswerQuestion])` 读取类名和字段类型，生成模型上下文里的工具说明书。类名变成 `name: "AnswerQuestion"`，`str` 变成 `string`，嵌套的 `Reflection` 变成 `object`，`List[str]` 变成 `array`。字段上的 `description` 会跟着进这份说明书，用来告诉模型每个字段该写什么。
3. **`tool_choice="AnswerQuestion"`**：调用时把工具名锁死。模型不能改用别的工具，也不能只回一段自由文本。
4. **LLM 的整条回复：one tool call**：下来的是一条 `AIMessage`，内容是一次 `AnswerQuestion` 调用。图里的例子把参数填成了 SOC 的初稿、`{missing, superfluous}` 和 3 条搜索词。这三个参数就是本次回答。
5. **`PydanticToolsParser` → object**：解析器按工具名找到 `AnswerQuestion`，用调用参数构造实例。`tool_choice` 锁死了一次调用，所以列表里只有这一个对象。图上把这一步画成单个 `object`。

课件方框里的 `reflection` 是带 `missing` 和 `superfluous` 的嵌套对象，`tool_choice` 写成 `"AnswerQuestion"`。下一节是现在实际运行的 `schemas.py`、`chains.py`，以及同一次调用在 LangSmith 里的追踪。

## `schemas.py` 与 `chains.py`

`AnswerQuestion` 仍是一张没有函数体的表。智谱把嵌套的 `reflection` 对象写成没有引号的一段话，`PydanticToolsParser` 会在 `json.loads` 处报 `JSONDecodeError`。字段改成普通字符串之后，同一次调用可以解析完成。

```python
class AnswerQuestion(BaseModel):
    """Answer the question."""

    answer: str = Field(description="~250 word detailed answer to the question.")
    reflection: str = Field(
        description="Critique of what is missing and what is superfluous."
    )
    search_queries: List[str] = Field(
        description="1-3 search queries for researching improvements to address the critique of your current answer."
    )
```

三个字段还是初稿、自我批评、搜索词。`reflection` 现在是一整段批评，`missing` 和 `superfluous` 写在同一段文字里。`description` 会进工具说明书，告诉模型每个字段写什么。

`chains.py` 里 OpenAI 的两行保留为注释。实际使用的模型是智谱 `glm-4-plus`，密钥读 `.env` 的 `ZHIPU_API_KEY`。`ChatZhipuAI.bind_tools` 只接受 `tool_choice="auto"`，所以这里没有把工具名锁成 `"AnswerQuestion"`。工具列表里只有这一个，模型这次仍然调用了它。

```python
# from langchain_openai import ChatOpenAI
# llm = ChatOpenAI(model="gpt-6.2-sol")
llm = ChatZhipuAI(
    model="glm-4-plus",
    api_key=os.environ["ZHIPU_API_KEY"],
)
parser_pydantic = PydanticToolsParser(tools=[AnswerQuestion])
```

`actor_prompt_template` 有三条消息。第一条系统提示里的 `{time}` 在构造时用 `partial` 填成当前时间，`{first_instruction}` 留给后面的模板。中间的 `MessagesPlaceholder(variable_name="messages")` 用来插入用户问题。最后一条系统提示要求按工具要求的格式作答。

```python
first_responder_prompt_template = actor_prompt_template.partial(
    first_instruction="Provide a detailed ~250 word answer."
)

first_responder = first_responder_prompt_template | llm.bind_tools(
    tools=[AnswerQuestion], tool_choice="auto"
)
```

`first_responder` 停在 `bind_tools`，返回值仍是带工具调用的 `AIMessage`。`__main__` 里的链在它后面又接了 `parser_pydantic`，这次 LangSmith 追踪的是这一条：

```python
chain = (
    first_responder_prompt_template
    | llm.bind_tools(tools=[AnswerQuestion], tool_choice="auto")
    | parser_pydantic
)
human_message = HumanMessage(
    content="Write about AI-Powered SOC / autonomous soc  problem domain,"
    " list startups that do that and raised capital."
)
res = chain.invoke(input={"messages": [human_message]})
```

`.env` 里 `LANGSMITH_TRACING=true`，项目名是 `reflecxion-agent`。下面这张是 14:30 这次运行的 Waterfall。原图约 101KB，压成 900×698 的 JPEG 后约 46KB。

<img src="images/langgraph_18.jpg" width="90%"/>

左侧整条 `RunnableSequence` 用了 6.89 秒，里面三步和代码里的三个 `|` 对齐：

| 追踪里的记录 | 耗时 | 对应代码 |
| :--- | :--- | :--- |
| `ChatPromptTemplate` | 0.00s | `first_responder_prompt_template`。把 `{time}`、`{first_instruction}` 和 `messages` 填进三条消息。 |
| `ChatZhipuAI`（`glm-4-plus`，1.012K tokens） | 6.80s | `llm.bind_tools(tools=[AnswerQuestion], tool_choice="auto")`。模型耗时几乎就是整条链的耗时。 |
| `PydanticToolsParser` | 0.00s | `parser_pydantic`。按 `AnswerQuestion` 把工具参数校验成对象。 |

右侧选中的是中间那次 `ChatZhipuAI`。Input 是填好的三条消息：

1. **System**：`You are expert researcher. Current time: 2026-12-13T14:30:09.735709`，接着是第 1 步 `Provide a detailed ~250 word answer.` 界面里截成了 `Provide a detaile...`。
2. **User**：`Write about AI-Powered SOC / autonomous soc problem domain, list startups that do that and raised capital.` 这就是 `__main__` 里的 `HumanMessage`。
3. **System**：`Answer the user's question above using the required format.`

Output 是一条 AI 消息，内容是一次 `AnswerQuestion` 工具调用，调用本身就是回答：

* **answer**：AI-Powered SOC 的初稿，界面里截成 `The AI-Powered SOC (Security Operations Center) and autonomous SOC proble...`。
* **reflection**：一段自我批评，开头是 `My answer provides a good overview of the AI-Powered SOC domain and lists ...`。这里是字符串，对应 `schemas.py` 里改过的字段。
* **search_queries**：4 条搜索词。字段说明写的是 1–3 条，这次模型给了 4 条：
  1. `AI SOC startups 2023 2024 funding rounds recent`
  2. `autonomous SOC cybersecurity startups seed series A funding`
  3. `AI powered security operations center startup funding landscape report`
  4. `emerging AI SOC companies 2024 cyber security funding`

`PydanticToolsParser` 用时 0.00 秒，它只做本地校验，不再请求模型。终端打印出来的就是这个 `AnswerQuestion` 实例。

## `ReviseAnswer` 与 `revisor`

架构图里的 `Revisor` 这次落到了代码上。修订稿沿用初稿的三字段，并多出引用来源。`ReviseAnswer` 继承 `AnswerQuestion`，所以工具说明书里仍有 `answer`、`reflection`、`search_queries`，新增的 `references` 对应图里的 `Citations`。

```python
class ReviseAnswer(AnswerQuestion):
    """Revise your original answer to your question."""

    references: List[str] = Field(
        description="Citations motivating your updated answer."
    )
```

`revisor` 和 `first_responder` 共用 `actor_prompt_template`，只换掉 `{first_instruction}`。修订说明要求模型按上一轮批评补上重要事实、删掉多余内容，并把正文控制在 250 词以内。引用必须写成文内编号，答案底部再列 `References`，这一节不计入字数：

```text
- [1] https://example.com
- [2] https://example.com
```

```python
revise_instructions = """Revise your previous answer using the new information.
    - You should use the previous critique to add important information to your answer.
        - You MUST include numerical citations in your revised answer to ensure it can be verified.
        - Add a "References" section to the bottom of your answer (which does not count towards the word limit). In form of:
            - [1] https://example.com
            - [2] https://example.com
    - You should use the previous critique to remove superfluous information from your answer and make SURE it is not more than 250 words.
"""

# OpenAI used tool_choice="ReviseAnswer". ChatZhipuAI only accepts "auto".
revisor = actor_prompt_template.partial(
    first_instruction=revise_instructions
) | llm.bind_tools(tools=[ReviseAnswer], tool_choice="auto")
```

`revisor` 写在模块顶层，导入 `chains.py` 时就会执行 `bind_tools`。课件里的 `tool_choice="ReviseAnswer"` 会立刻抛出 `ValueError: ChatZhipuAI currently only supports auto tool choice`。这里改成和 `first_responder` 一样的 `"auto"`。工具列表里只有 `ReviseAnswer`，模型仍会走这个工具。改完后 `import chains` 可以通过。搜索结果也还没有接进来，`revise_instructions` 里的 “new information” 目前只是提示词。

## `tool_executor.py`：Execute Tools

这一节是架构图里的 `Execute Tools`。模型发出的 `AnswerQuestion` / `ReviseAnswer` 调用本身仍是回答；真正被执行的只有其中的 `search_queries`。`ToolNode` 按工具名分发，所以这里用同一个函数登记了两个名字。

```python
tavily_tool = TavilySearch(max_results=5)


def run_queries(search_queries: list[str], **kwargs):
    """Run the generated queries."""
    return tavily_tool.batch([{"query": query} for query in search_queries])


execute_tools = ToolNode(
    [
        StructuredTool.from_function(run_queries, name=AnswerQuestion.__name__),
        StructuredTool.from_function(run_queries, name=ReviseAnswer.__name__),
    ]
)
```

`load_dotenv()` 让 `TavilySearch` 读到 `.env` 里的 `TAVILY_API_KEY`。`max_results=5` 表示每条查询最多带回 5 条结果。`run_queries` 把 `search_queries` 收成 `[{"query": ...}, ...]`，交给 `tavily_tool.batch` 一次发出。

模型那边绑定的工具说明书来自 `schemas.py`，字段是 `answer`、`reflection`、`search_queries`，修订时还有 `references`。`execute_tools` 里的工具是另一份：`StructuredTool.from_function` 按 `run_queries` 的签名生成参数，只有 `search_queries`。`name=AnswerQuestion.__name__` 和 `name=ReviseAnswer.__name__` 把工具名改成和模型调用一样，这样 `ToolNode` 才能对上号。函数体还是 `run_queries`。

`**kwargs` 用来接住调用里多出来的 `answer`、`reflection`、`references`。这些字段留在参数里，搜索只用 `search_queries`。两份登记共用这一个函数，初稿和修订稿都能走到同一次 Tavily 搜索。

`execute_tools` 的输入是带 `messages` 的状态，最后一条应是含 `tool_calls` 的 `AIMessage`。它按名字找到工具，执行后把搜索结果包成 `ToolMessage` 追加回去。`main.py` 里它接在 `draft` 和 `revise` 之间，下一节按一次完整运行写出列表怎么变长。

### 搜索结果怎么进 `ToolMessage`

一次工具调用只产生一条 `ToolMessage`。`max_results=5` 是每条查询最多 5 条网页，不是 5 条消息。`run_queries` 对 `search_queries` 里的每个词各搜一次，`tavily_tool.batch` 返回一个列表。`ToolNode` 把整个列表收进这一条消息的 `content`，存成 JSON 字符串。`name` 是这次调用的工具名，`tool_call_id` 对上模型那次 `AnswerQuestion` 或 `ReviseAnswer` 的 `id`。

假设只有一条查询 `"AI SOC startups"`，大致是：

```python
ToolMessage(
    name="AnswerQuestion",
    tool_call_id="call_1",
    content="""[
      {
        "query": "AI SOC startups",
        "follow_up_questions": null,
        "answer": null,
        "images": [],
        "results": [
          {
            "title": "……页面标题……",
            "url": "https://example.com/article",
            "content": "……这段网页摘要……",
            "score": 0.81,
            "raw_content": null
          }
        ],
        "response_time": 1.2
      }
    ]"""
)
```

`results` 里最多 5 个对象，每个有标题、链接、摘要和相关度。上面 LangSmith 那次初稿给了 4 条 `search_queries`，对应的 `content` 里就是 4 个这样的对象，每个对象自己再带最多 5 条网页。

## `main.py`：消息列表怎么变长

`draft`、`execute_tools`、`revise` 每次都只往 `messages` 末尾追加，不覆盖前面的消息。`MessagesState` 的 `messages` 用 `add_messages` 合并，节点返回 `{"messages": [新消息]}` 就是追加一条。

图的边是 `START → draft → execute_tools → revise`。`event_loop` 数 `ToolMessage` 的条数。`MAX_ITERATIONS = 2`，条数大于 2 才到 `END`，否则回到 `execute_tools`。

```python
def event_loop(state: MessagesState) -> Literal["execute_tools", END]:
    count_tool_visits = sum(
        isinstance(item, ToolMessage) for item in state["messages"]
    )
    num_iterations = count_tool_visits
    if num_iterations > MAX_ITERATIONS:
        return END
    return "execute_tools"
```

从一条用户问题开始：

```python
[
    HumanMessage("Write about AI-Powered SOC ..."),
]
```

**1. `draft`** 调用 `first_responder`，追加一条 `AnswerQuestion` 调用：

```python
[
    HumanMessage("Write about AI-Powered SOC ..."),
    AIMessage(tool_calls=[{
        "id": "call_1",
        "name": "AnswerQuestion",
        "args": {
            "answer": "初稿……",
            "reflection": "缺了近期融资数字……",
            "search_queries": ["AI SOC startups 2024 funding"],
        },
    }]),
]
```

**2. `execute_tools`** 看最后这条调用，按 `call_1` 追加一条 `ToolMessage`。一次调用只加一条，每条查询最多 5 条网页都在它的 `content` 里：

```python
[
    HumanMessage("..."),
    AIMessage(tool_calls=[call_1: AnswerQuestion]),
    ToolMessage(
        name="AnswerQuestion",
        tool_call_id="call_1",
        content='[{"query": "AI SOC startups 2024 funding", "results": [最多 5 条网页]}]',
    ),
]
```

**3. `revise`** 把整段历史交给 `revisor`，再追加一条 `ReviseAnswer` 调用：

```python
[
    HumanMessage("..."),
    AIMessage(tool_calls=[call_1: AnswerQuestion]),
    ToolMessage(tool_call_id="call_1"),
    AIMessage(tool_calls=[{
        "id": "call_2",
        "name": "ReviseAnswer",
        "args": {
            "answer": "修订稿，文内有 [1]……",
            "reflection": "还缺……",
            "search_queries": ["autonomous SOC seed funding"],
            "references": ["https://example.com"],
        },
    }]),
]
```

**4. `event_loop`** 这时只有 1 条 `ToolMessage`，`1 > 2` 不成立，回到 `execute_tools`。后面每转一圈都是再加一条搜索的 `ToolMessage`，再加一条修订的 `AIMessage`。

| 圈数结束时 | `ToolMessage` 条数 | 下一步 |
| :--- | :--- | :--- |
| 第 1 次 `revise` 之后 | 1 | 继续 `execute_tools` |
| 第 2 次 `revise` 之后 | 2 | 继续，因为 `2 > 2` 不成立 |
| 第 3 次 `revise` 之后 | 3 | `END` |

结束时列表里是 8 条：1 条用户消息、1 条初稿 `AIMessage`、3 条搜索 `ToolMessage`、3 条修订 `AIMessage`。`res["messages"][-1]` 是最后那条修订调用，程序打印的是它的 `args["answer"]`。

## `main.py`：把初稿、搜索和修订收成一张图

`main.py` 不写提示词，也不调用 Tavily。它把 `chains.py` 里的 `first_responder`、`revisor` 和 `tool_executor.py` 里的 `execute_tools` 收成一张 `StateGraph`。状态类型是 `MessagesState`，只有一个字段 `messages`，合并方式是 `add_messages`。上一节已经按一次运行写出了这个列表怎么从 1 条长到 8 条。

两个写作节点形状相同：把当前 `messages` 交给对应的链，再把链返回的那一条消息追加回去。

```python
def draft_node(state: MessagesState):
    """Draft the initial response."""
    response = first_responder.invoke({"messages": state["messages"]})
    return {"messages": [response]}


def revise_node(state: MessagesState):
    """Revise the answer based on tool results."""
    response = revisor.invoke({"messages": state["messages"]})
    return {"messages": [response]}
```

`draft_node` 走 `first_responder`，产出 `AnswerQuestion`。`revise_node` 走 `revisor`，产出 `ReviseAnswer`。两条链都停在 `bind_tools`，所以 `response` 是带 `tool_calls` 的 `AIMessage`，还不是解析后的 Pydantic 对象。

`event_loop` 不改状态，只决定 `revise` 之后去哪。它数列表里 `ToolMessage` 的条数，也就是已经搜索过几次。`MAX_ITERATIONS = 2`，判断用的是大于：

```python
if num_iterations > MAX_ITERATIONS:
    return END
return "execute_tools"
```

第 1 次和第 2 次修订之后分别有 1 条、2 条 `ToolMessage`，都回到 `execute_tools`。第 3 次修订之后有 3 条，才返回 `END`。

图本身四条边：

```python
builder = StateGraph(MessagesState)
builder.add_node("draft", draft_node)
builder.add_node("execute_tools", execute_tools)
builder.add_node("revise", revise_node)
builder.add_edge(START, "draft")
builder.add_edge("draft", "execute_tools")
builder.add_edge("execute_tools", "revise")
builder.add_conditional_edges("revise", event_loop, ["execute_tools", END])
graph = builder.compile()
```

`execute_tools` 直接登记的是 `ToolNode`，不用再包一层函数。`add_conditional_edges` 的第三个参数是 `event_loop` 允许返回的两个目的地。`compile()` 之后 `draw_mermaid()` 先把这张图打印成 Mermaid，然后才开始调用模型。

入口传进去的是一条用户消息。字典形式的 `role` / `content` 会被收成 `HumanMessage`：

```python
res = graph.invoke(
    {
        "messages": [
            {
                "role": "user",
                "content": "Write about AI-Powered SOC / autonomous soc problem domain, list startups that do that and raised capital.",
            }
        ]
    }
)
```

跑完后 `res["messages"]` 就是上一节那 8 条。最后一条是第 3 次修订的 `AIMessage`。程序确认它带有 `tool_calls` 之后，打印第一次调用参数里的 `answer`，再把整份 `res` 打出来：

```python
last_message = res["messages"][-1]
if isinstance(last_message, AIMessage) and last_message.tool_calls:
    print(last_message.tool_calls[0]["args"]["answer"])
print(res)
```

## 20:04 这次 LangSmith 追踪

`.env` 里 `LANGSMITH_TRACING=true`，项目名是 `reflecxion-agent`。下面这张是 20:04 跑 `main.py` 的 Waterfall。原图约 445KB，压成 900×771 的 JPEG 后约 57KB。

<img src="images/langgraph_19.jpg" width="90%"/>

整条 `LangGraph` 用了 50.37 秒。左侧选中的是 `draft`。它下面三步和 `first_responder` 对齐：`ChatPromptTemplate` 0.00 秒，`ChatZhipuAI`（`glm-4-plus`）8.77 秒、906 tokens。右侧 Input 是入口那条用户问题。Output 是一次 `AnswerQuestion` 调用：

* **answer**：`The AI-Powered SOC (Security Operations Center) or autonomous SOC problem ...`
* **reflection**：`My answer provides a good overview of the AI-Powered SOC problem domain ...`
* **search_queries** 有 4 条：
  1. `AI-powered SOC startups 2024 funding rounds`
  2. `autonomous security operations center market leaders revenue`
  3. `AI security platform funding valuation 2024`
  4. `MLOps for security operations startups`

上一节按「每次修订都带合法 `tool_calls`」来数，会是 3 次 `execute_tools` 和 3 次 `revise`。这张图不是那条路径。`draft` 之后实际是 5 次 `execute_tools` 和 5 次 `revise`：

| 节点 | 耗时 | 这次做了什么 |
| :--- | :--- | :--- |
| `execute_tools` | 5.01s | 按初稿的 4 条查询搜索，追加第 1 条 `ToolMessage`。其中一条查询在批量结果里是连接错误，整次调用仍然算一条消息。 |
| `revise` | 5.93s | 参数是合法 JSON，`tool_calls` 里有一次 `ReviseAnswer`。 |
| `execute_tools` | 1.56s | 再搜索一次，追加第 2 条 `ToolMessage`。此时 `2 > 2` 不成立，循环继续。 |
| `revise` | 4.75s | 智谱发起了 `ReviseAnswer`，但 `arguments` 停在半截，只有没闭合的 `answer`。`json.loads` 失败，这条消息的 `tool_calls` 是空的，原文进了 `invalid_tool_calls`。 |
| `execute_tools` | 0.00s | 上一条没有可执行的调用，不追加 `ToolMessage`。计数仍是 2。 |
| `revise` | 7.50s | `references` 写成了 `[1] https://...`，不是字符串数组，整段参数再次无法解析。`tool_calls` 仍是空的。 |
| `execute_tools` | 0.00s | 同样无调用可执行。 |
| `revise` | 6.89s | 这次参数合法，又有一次 `ReviseAnswer`。 |
| `execute_tools` | 2.31s | 追加第 3 条 `ToolMessage`。 |
| `revise` | 7.48s | `references` 再次不是合法 JSON。随后 `3 > 2`，`event_loop` 返回 `END`。 |

`event_loop` 数的是 `ToolMessage`，不是 `revise` 进了几次。参数解析失败时，`AIMessage.tool_calls` 为空，`ToolNode` 只看这个列表，所以那两次 `execute_tools` 是 0.00 秒。计数停在 2，循环就多转了两圈。最后一条也是空的 `tool_calls`，文件末尾那个 `if` 没有打印 `answer`，终端只打出了整份 `res`。

## 工程代码

- git@github.com:chenchangqing/langgraph-course2.git
- https://github.com/chenchangqing/langgraph-course2/tree/ccq/project/reflexion-agent
- ccq/project/reflexion-agent分支

更新日期：12/13/2026
