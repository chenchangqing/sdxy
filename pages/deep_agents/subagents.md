# Subagents

## Resources

* [Subagents](https://docs.langchain.com/oss/python/deepagents/subagents)
* [Deep Agents overview](https://docs.langchain.com/oss/python/deepagents/overview)
* [Context engineering](https://docs.langchain.com/oss/python/deepagents/context-engineering)
* [Async subagents](https://docs.langchain.com/oss/python/deepagents/async-subagents)
* [Introduction to Deep Agents](introduction.md)

## 主 Agent 通过 task tool 委派

<img src="images/deep_agents_03.jpg" width=70%/>

这张图和官方 [Subagents](https://docs.langchain.com/oss/python/deepagents/subagents) 页上的流程图是同一张结构。主 Agent 自己做协调，重活通过 `task tool` 交给子 Agent；子 Agent 再按任务类型落到 `Research`、`Code`、`General` 三类工人上。每个工人做 `isolated work`，最后汇成 `Final Result`，再交回主 Agent。

### 图中节点

1. **`Main Agent`（主 Agent）**
   用户面对的协调者。它读当前对话，决定下一步是自己回答，还是把一块工作派出去。

2. **`task tool`（任务工具）**
   Deep Agents 内置的委派入口。主 Agent 调用 `task()`，并带上子 Agent 的 `name` 和这次要做的任务说明。同步子 Agent 会阻塞主 Agent，直到工人做完。

3. **`Subagent`（子 Agent）**
   被拉起的临时工人。默认每次调用都会新建一个实例，使用自己的上下文。

4. **`Research` / `Code` / `General`**
   三类专门工人。`Research` 做深入检索和资料整理，`Code` 写代码、调试、执行，`General` 处理一般任务并协助汇总。主 Agent 根据各子 Agent 的 `description` 决定派给谁。

5. **`isolated work`（隔离工作）**
   每个工人在自己的上下文里调工具、读文件、写中间结果。这些工具调用和长输出留在子 Agent 那边。

6. **`Final Result`（最终结果）**
   工人做完后交出一份结果。右侧那条回到 `Main Agent` 的箭头表示：主 Agent 拿到的是这份结果，随后继续自己的对话。

### Mermaid 还原

```mermaid
graph TB
    Main[Main Agent] --> |task tool| Sub[Subagent]
    Sub --> Research[Research]
    Sub --> Code[Code]
    Sub --> General[General]
    Research --> |isolated work| Result[Final Result]
    Code --> |isolated work| Result
    General --> |isolated work| Result
    Result --> Main
```

### 为什么要这样拆

子 Agent 解决的是 **上下文膨胀**。网页搜索、读大文件、查数据库这类工具会很快把主对话塞满中间结果。把这些步骤关进子 Agent 之后，主 Agent 只收到最终结果，看不到那几十次工具调用。

适合交给子 Agent 的情况：

* 多步骤任务，中间过程会弄脏主对话。
* 需要单独指令或单独工具的专门领域。
* 需要换一种模型能力的任务。
* 主 Agent 只负责高层协调。

单步就能做完、或者后续还要依赖中间过程的任务，直接让主 Agent 做更合适。

---

## 用字典声明三类子 Agent

<img src="images/deep_agents_04.jpg" width=90%/>

这张图是课程里的配置示意：用一个 `subagents` 列表声明三个工人，分别对应上一张图里的 `Research`、`Code`、`General`。截图右侧被裁切，三条 `prompt` 字符串在画面里没有写完。下面按图中能看清的字段抄录：

```python
subagents = [
    {
        "name": "research-agent",
        "description": "Conducts deep research on specific topics",
        "prompt": "You are a research specialist. Focus intensively on the given top…",
        "tools": ["internet_search", "read_file", "write_file"]
    },
    {
        "name": "code-agent",
        "description": "Writes, debugs, and executes code",
        "prompt": "You are a coding expert. Write clean, efficient code, debug issue…",
        "tools": ["execute_code", "read_file", "write_file", "list_directory"]
    },
    {
        "name": "general-agent",
        "description": "Handles general tasks and coordinates work",
        "prompt": "You are a versatile assistant. Handle diverse tasks, synthesize i…",
        "tools": ["read_file", "write_file", "send_message"]
    }
]
```

### 三个工人各自干什么

| 图中名字 | `description` | 图中工具 | 对应上一张图 |
| :--- | :--- | :--- | :--- |
| `research-agent` | Conducts deep research on specific topics | `internet_search`、`read_file`、`write_file` | `Research` |
| `code-agent` | Writes, debugs, and executes code | `execute_code`、`read_file`、`write_file`、`list_directory` | `Code` |
| `general-agent` | Handles general tasks and coordinates work | `read_file`、`write_file`、`send_message` | `General` |

`name` 是主 Agent 调用 `task()` 时使用的标识。`description` 要写具体、面向动作，主 Agent 靠它判断该把任务派给谁。`prompt` 是这个工人自己的角色说明。`tools` 只放这个工人需要的工具，研究工人能上网，编码工人能执行代码，一般工人负责读写文件和发消息。

### 对应到当前 SDK

当前官方字典字段和这张教学图有两处差别，写代码时按 SDK 来：

| 图中写法 | 当前 SDK |
| :--- | :--- |
| `"prompt"` | `"system_prompt"`。隔离模式的自定义子 Agent 必须自己写这份指令，它不会从主 Agent 继承 |
| `"tools": ["internet_search", ...]` | `tools` 是可调用对象列表，例如 `[internet_search, ...]`。省略时默认继承主 Agent 的工具；一旦写上，就整表替换 |

把上面三个工人交给 `create_deep_agent` 时，结构是这样：

```python
from deepagents import create_deep_agent

research_subagent = {
    "name": "research-agent",
    "description": "Conducts deep research on specific topics",
    "system_prompt": (
        "You are a research specialist. Focus intensively on the given topic. "
        "Return only the essential summary."
    ),
    "tools": [internet_search],
}

code_subagent = {
    "name": "code-agent",
    "description": "Writes, debugs, and executes code",
    "system_prompt": (
        "You are a coding expert. Write clean, efficient code, debug issues, "
        "and report what you ran and what you found."
    ),
    "tools": [execute_code],
}

general_subagent = {
    "name": "general-agent",
    "description": "Handles general tasks and coordinates work",
    "system_prompt": (
        "You are a versatile assistant. Handle diverse tasks and synthesize "
        "the results into one concise report."
    ),
}

agent = create_deep_agent(
    model="openai:gpt-6.1-sol",
    subagents=[research_subagent, code_subagent, general_subagent],
)
```

上面示例里的 `system_prompt` 按截图能看清的前半句补全，用来说明角色；图中被裁掉的原文以截图为准。`read_file`、`write_file` 这类文件系统工具由 harness 提供，一般不必再写进 `tools`。`execute_code`、`internet_search`、`send_message` 需要你自己定义或接入对应后端后再传入。

Deep Agents 默认还会自动加上一个同步的 `general-purpose` 子 Agent。图里的 `general-agent` 是自定义名字。只有列表里出现名为 `general-purpose` 的子 Agent 时，才会替换掉这个默认工人。

官方研究子 Agent 的最小例子是：

```python
research_subagent = {
    "name": "research-agent",
    "description": "Used to research more in depth questions",
    "system_prompt": "You are a great researcher",
    "tools": [internet_search],
    "model": "openai:gpt-6.1-sol",  # 可选，默认跟主 Agent 用同一个模型
}

agent = create_deep_agent(
    model="openai:gpt-6.1-sol",
    subagents=[research_subagent],
)
```

---

## 上下文隔离：空白上下文，只交回一份摘要

<img src="images/deep_agents_05.jpg" width=90%/>

这张时序图讲的是默认的 **isolated** 模式：子 Agent 每次从空白上下文开始，独立做完，只把一份压缩后的回答交回主 Agent。

### 图中步骤

1. **`Create prompt for subagent`（主 Agent 给子 Agent 写任务说明）**
   主 Agent 不把整段主对话倒给工人。它根据当前目标写一份任务 prompt，通过 `task` 交给子 Agent。

2. **`Starts with blank context`（从空白上下文开始）**
   子 Agent 看不到主对话里已经积累的消息。它从这份任务说明和自己的 `system_prompt` 起步。图上写的 `Fresh context each time` 就是这个意思：每次委派都是一次新的上下文。

3. **`Works independently`（独立工作）**
   子 Agent 在自己的循环里调工具、读文件、写中间结果，直到任务完成。这些中间步骤留在子 Agent 的上下文里。

4. **`Returns single condensed response`（只交回一份压缩回答）**
   子 Agent 是无状态的，交回的是一份最终报告。主 Agent 把这份报告当作 `task` 的工具结果，继续自己的推理。

5. **`Main conversation = limited 200k tokens`（主对话有 token 上限）**
   图里用 200k 标出主对话的上下文预算。这是示意图上的窗口大小，用来说明主对话装不下所有中间过程。真正要守住的是：重活留在子 Agent 里，主对话只收摘要。

### Mermaid 还原

```mermaid
sequenceDiagram
    participant Main as Main Agent
    participant Sub as Subagent

    Main->>Sub: Create prompt for subagent
    Note right of Sub: Starts with blank context
    Note right of Sub: Works independently
    Sub-->>Main: Returns single condensed response
    Note left of Main: Main conversation limited to 200k tokens
    Note right of Sub: Fresh context each time
```

### 和官方说明的对应

官方 [Context engineering](https://docs.langchain.com/oss/python/deepagents/context-engineering) 把这条路径写成五步：

* 主 Agent 用 `task` 工具委派工作。
* 子 Agent 使用自己的新鲜上下文。
* 子 Agent 独立执行直到完成。
* 子 Agent 向主 Agent 返回一份最终报告。
* 主 Agent 的上下文保持干净。

默认 `mode` 是 `"isolated"`，子 Agent 只看到这次委派的任务。如果子 Agent 必须接着主对话往下做，可以把 `mode` 设成 `"fork"`，让它继承父对话。这张图讲的是隔离模式。

为了让交回去的内容足够短，官方建议在子 Agent 的 `system_prompt` 里写明：只返回必要摘要，不要附上原始搜索结果或详细工具输出。

### 主 Agent 和子 Agent 各留什么

| | 主 Agent | 子 Agent |
| :--- | :--- | :--- |
| 上下文从哪来 | 用户对话、系统提示、此前的工具结果 | 每次委派时的任务 prompt，默认空白起步 |
| 中间工具输出 | 只看到子 Agent 交回的最终报告 | 自己的搜索、读文件、执行代码都留在这边 |
| 结束时交什么 | 对用户的最终回答 | 一份压缩后的报告 |
| 下次再被调用 | 继续同一条主对话 | 再开一份新的上下文 |

这就是前面两张图要达到的效果：主 Agent 负责协调和收口，专门工人在隔离环境里把活干完。

更新日期：12/24/2026
