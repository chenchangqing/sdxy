# Introduction to Deep Agents

## Resources

* [Deep Agents overview](https://docs.langchain.com/oss/python/deepagents/overview)
* [Customize Deep Agents](https://docs.langchain.com/oss/python/deepagents/customization)
* [Context engineering](https://docs.langchain.com/oss/python/deepagents/context-engineering)
* [Memory](https://docs.langchain.com/oss/python/deepagents/memory)
* [Subagents](https://docs.langchain.com/oss/python/deepagents/subagents)
* [LangChain Deep Agents Blog](https://www.langchain.com/blog/deep-agents)
* [Subagents 笔记](subagents.md)
* [Deep Agents Skills](skills.md)
* [SkillsMiddleware 源码：before_agent、_list_skills、wrap_model_call](skills_middleware.md)
* [安装 LangSmith](langsmith.md)
* [在 LangSmith 里看 Skills 加载](langsmith_skills.md)

## Deep Agent 架构

<img src="images/deep_agents_02.jpg" width=80%/>

这张图把 **Deep Agent** 画成中心，四周伸出四条能力线。官方把 Deep Agents 定义成一套 **agent harness**：底层仍是工具调用循环，上面再叠规划、虚拟文件系统、子 Agent 和长期记忆，用来做复杂、多步骤的工作。

图的读法是：先看中心的 `Deep Agent`，再沿四条臂看它靠什么干活。紫色是身份和指令，绿色是委派，黄色是拆任务，右侧紫色是文件系统和记忆。

### 四条能力线

| 图中路径 | 解决什么问题 | 官方对应能力 |
| :--- | :--- | :--- |
| `Instructions / Persona` → `System Prompt` | 这个 Agent 是谁、按什么规则做事 | `system_prompt`，启动时写入输入上下文 |
| `Sub Agents` → `Specialized Workers` | 重活交给专门的工人，主对话保持干净 | 内置 `task` 工具和自定义子 Agent |
| `Planning Tool` → `To-Do List / Decomposition` | 把大任务拆成可跟踪的待办 | 可选的 `TodoListMiddleware` / `write_todos` |
| `File System` → `Persistent Memory / Shared State` | 中间结果、长期记忆、主 Agent 和子 Agent 共享状态 | 虚拟文件系统、backends、`AGENTS.md` |

### 1. Instructions / Persona → System Prompt

最上面这条臂从 `Instructions / Persona` 连到 `System Prompt`，再进入中心的 Deep Agent。

`Instructions / Persona` 是人给 Agent 的角色设定：它是研究助手、编码助手，还是某个业务里的协调者。`System Prompt` 是这份设定真正进入模型的地方。`create_deep_agent` 用 `system_prompt=` 传入自定义指令；运行时，这份指令会和内置的文件系统说明、子 Agent 说明拼在一起，成为 Agent 启动时的输入上下文。

官方示例里最简单的写法是：

```python
from deepagents import create_deep_agent

agent = create_deep_agent(
    model="openai:gpt-6.1-sol",
    system_prompt="You are a helpful assistant",
)
```

记忆文件 `AGENTS.md`、skills、工具说明也会进入这份启动上下文。System Prompt 管的是“它是谁、怎么做事”，后面三条臂管的是“它能拆任务、派工人、把状态写到文件里”。

### 2. Sub Agents → Specialized Workers

左边这条臂从中心连到 `Sub Agents`，再连到 `Specialized Workers`。

Deep Agent 自己做高层协调。遇到多步骤、会把上下文撑满的工作，它通过内置的 `task` 工具拉起子 Agent。子 Agent 在隔离的上下文里干活，做完只把一份最终结果交回来。图里的 `Specialized Workers` 就是这些专门工人，例如研究、写代码、处理一般事务。

委派流程、字典配置和上下文隔离见 [Subagents](subagents.md)。

### 3. Planning Tool → To-Do List / Decomposition

下面这条臂从中心连到 `Planning Tool`，再连到 `To-Do List / Decomposition`。

`Decomposition` 是把大任务拆开。`To-Do List` 是拆完之后的结构化清单，条目可以是 `pending`、`in_progress`、`completed`，并保存在 Agent state 里。前端如果要显示进度，读的就是这份状态。

官方从 v0.7 起把任务规划改成可选能力。需要时把 `TodoListMiddleware` 传给 `create_deep_agent`，Agent 才会拿到 `write_todos` 工具：

```python
from deepagents import create_deep_agent
from langchain.agents.middleware import TodoListMiddleware

agent = create_deep_agent(
    model="openai:gpt-6.1-sol",
    middleware=[TodoListMiddleware()],
)
```

这条臂适合长任务、多步骤任务，以及需要在界面上看到进度的场景。简单的单步问答可以不打开规划。

### 4. File System → Persistent Memory / Shared State

右边这条臂从中心连到 `File System`，再连到 `Persistent Memory / Shared State`。

Deep Agents 给 Agent 一套虚拟文件系统。Agent 用 `ls`、`read_file`、`write_file`、`edit_file`、`glob`、`grep` 这些工具读写文件。后端可以是内存 state、本地磁盘、LangGraph store，或按路径路由的组合后端。

文件系统同时承担三件事：

* **工作草稿**：搜索结果、中间笔记、生成的代码先写成文件，避免整段塞进对话。
* **共享状态**：主 Agent 和子 Agent 可以通过同一套文件交换材料。子 Agent 交回的是摘要，细节留在文件里。
* **持久记忆**：跨会话的偏好、约定、项目说明写在 `AGENTS.md` 这类记忆文件里，下次启动再读回来。

图上的 `Persistent Memory / Shared State` 说的就是这层：对话消息会涨、会压缩，文件里的状态可以留下来，也可以被多个工人共用。

### 四条臂怎么一起工作

一次典型的长任务会同时用到四条臂：

1. `System Prompt` 规定角色和交付标准。
2. `Planning Tool` 把目标拆成待办。
3. 主 Agent 按待办调用 `task`，把研究、写代码这类重活交给 `Specialized Workers`。
4. 工人把过程材料写进 `File System`，只把摘要交回主对话；需要跨会话记住的内容再写入持久记忆。

### Mermaid 还原

```mermaid
graph TB
    Persona[Instructions / Persona] --> Prompt[System Prompt]
    Prompt --> Agent((Deep Agent))
    Agent --> Sub[Sub Agents]
    Sub --> Workers[Specialized Workers]
    Agent --> Plan[Planning Tool]
    Plan --> Todos[To-Do List / Decomposition]
    Agent --> FS[File System]
    FS --> Memory[Persistent Memory / Shared State]
```

更新日期：12/24/2026
