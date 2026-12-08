# ReAct Agent 的四代演进

<img src="images/langgraph_12.jpg" width=80%/>

这张图非常清晰地梳理了 **LangChain / LangGraph 生态中“ReAct Agent（推理与行动智能体）”从早期到 `v1.0` 的四个演进阶段（Evolution of ReAct Agents）**。

图中**上排的四个大框**代表不同时期官方主推的 **Agent 实现方式（API / 架构）**，而**下排对应的四个小框**（虚线箭头向上指）则代表支撑该阶段的核心**底层技术底座**。

## 四个演进阶段逐一拆解（从左到右）

### 第一代：`LangChain ReAct Agent`（基于 `ReAct Prompt` 纯文本提示词）
* **底层底座**：`ReAct Prompt`（纯提示词工程 + 正则表达式解析）。
* **原理**：在早期（2022~2023 年初），大模型还没有原生支持“工具调用（Function Calling）”。为了让模型用工具，开发者必须写一段极其严格的 Prompt（比如著名的 `hwchase17/react` 提示词模板），强行要求模型按照固定格式输出纯文本：
  ```text
  Thought: 我需要查一下天气
  Action: search_weather
  Action Input: Beijing
  ```
  然后外层代码用**正则表达式（Regex）**去切分这段字符串，提取出工具名和参数。
* **痛点**：极其脆弱！一旦大模型少写了一个冒号、拼错了格式，正则表达式就会解析报错（`OutputParserException`）。（*这也正是前面 `Agent Loop With Prompt` 章节的内容*）。

### 第二代：`Tool Calling Agent`（基于原生 `Function Calling`）
* **底层底座**：`Function Calling`（大模型原生的函数/工具调用 API）。
* **原理**：后来 OpenAI、Anthropic、智谱等大模型厂商纷纷在模型底层对工具调用做了专门训练，推出了原生的 **Function Calling / Tool Calling** 接口（即通过 `.bind_tools()` 绑定 JSON Schema，模型直接返回结构化的 `tool_calls` 字段，不再靠正则抠字符串）。
* **局限**：虽然解决了工具调用的格式稳定性问题，但在这一阶段，LangChain 依然使用老旧的 **`AgentExecutor`** 来跑循环——它是一个封装死的黑盒 `while` 循环，很难自定义中间状态、很难做复杂分支、也很难做人工介入（Human-in-the-loop）。

### 第三代：`LangGraph ReAct Agent`（基于 `Function Calling` + 状态图）
* **底层底座**：`Function Calling` + **LangGraph 状态机架构**。
* **原理**：为了解决第二代 `AgentExecutor` 黑盒不可控的问题，官方彻底抛弃了 `AgentExecutor`，改用 **LangGraph** 的节点（`agent_reason` 节点 + `act / ToolNode` 节点）和条件边，把 ReAct 循环显式地画成一张**状态图（StateGraph）**（即 `__start__ -> agent_reason <-> act -> __end__`），或者使用 `langgraph.prebuilt.create_react_agent`。
* **优势**：既拥有 `Function Calling` 的高可靠结构化调用，又拥有 LangGraph 赋予的**完全白盒可控性、状态持久化（Persistence）、流式输出（Streaming）和人机协同（Human-in-the-loop）**。

### 第四代（`v1.0`）：`LangChain create_agent()`（底层由 `LangGraph ReAct Agent` 驱动）
* **底层底座**：`LangGraph ReAct Agent`（LangGraph 成为 LangChain v1.0 的底层引擎）。
* **原理**：到了最新的 **LangChain v1.0** 时代，官方把架构彻底统一了：
  * 如果想**开箱即用**快速创建一个标准的 ReAct Agent，直接调用顶层的高级接口 `langchain.agents.create_agent()`——它**表面上是 LangChain 的简洁一行代码，但它的底层引擎其实直接就是第三代的 `LangGraph ReAct Agent`**！
  * 如果需要**深度定制**复杂的循环、多智能体协作或自定义状态流转，就直接下沉一层写原生的 **LangGraph**。

## 一句话总结演进脉络

| 阶段 | 上层形态 | 底层依赖 | 解决了什么核心问题？ |
| :--- | :--- | :--- | :--- |
| **阶段 1** | `LangChain ReAct Agent` | `ReAct Prompt` | 从无到有，用纯文本提示词+正则实现了 Agent 概念，但解析极易报错。 |
| **阶段 2** | `Tool Calling Agent` | `Function Calling` | 用模型原生的 JSON 工具调用取代了脆弱的文本正则解析，但外层循环仍是黑盒。 |
| **阶段 3** | `LangGraph ReAct Agent` | `Function Calling` | 用白盒的“状态机图（Graph）”取代了黑盒循环，实现生产级可控与持久化。 |
| **阶段 4 (v1.0)** | `LangChain create_agent()` | `LangGraph ReAct Agent` | 高层易用性与底层图引擎大一统：一行代码开箱即用，底层全由 LangGraph 驱动。 |

## 工程代码

- git@github.com:chenchangqing/langgraph-course2.git
- ccq/chore/ReAct-Agent-Function-Calling-nov-2026分支

更新日期：12/08/2026
