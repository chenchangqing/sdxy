# 图片解释

## AI 系统自主性演进的 6 个阶段（Code → Agent）

<img src="images/langgraph_01.jpg" width=80%/>

这张图非常经典（常见于 LangChain / AI Agent 架构演进的演讲中），它展示了**软件系统从“纯传统代码”演进到“完全自主的 AI Agent（智能体）”的 6 个阶段（自主性光谱 / Cognitive Architecture Spectrum）**。

核心逻辑是看**系统的控制权**是如何一步步从**人类编写的确定性代码（👩‍💻 `code`）**交接给**大语言模型（🗣️ `LLMs`）**的。

### 理解表头的三个维度（从左到右控制权递增）

1. **Decide Output of Step（决定单步的输出内容）**
   * 这一步具体输出什么结果，是由代码硬编码算出来的，还是由 LLM 生成的？
2. **Decide Which Steps to Take（决定下一步走哪条路）**
   * 条件分支（if/else）和执行路径的选择，是由代码写死的，还是由 LLM 动态判断的？
3. **Determine What Sequences of Steps are Available（决定有哪些步骤序列可用）**
   * 整个工作流（图结构/状态空间）是人类预先定义好边界的，还是由 LLM 自己在运行时自由规划、组合甚至发明新步骤的？

### 6 个演进阶段逐层拆解

| 阶段 | 名称 | 决定单步输出 | 决定走哪一步 | 决定可用步骤序列 | 通俗解释与典型场景 |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **1** | **Code（传统代码）** | 👩‍💻 代码 | 👩‍💻 代码 | 👩‍💻 代码 | **完全确定性的传统程序**。输入、处理逻辑、分支跳转、流程边界全部由程序员写死，没有任何 AI 参与。 |
| **2** | **LLM Call（单次模型调用）** | 🗣️ LLM<br>*(仅单步)* | 👩‍💻 代码 | 👩‍💻 代码 | **把 LLM 当作一个函数来用**。代码收集好上下文，调一次大模型生成文本或提取 JSON，后续怎么处理完全由代码决定。<br>*例子：点击“总结”按钮，调一次 API 返回摘要。* |
| **3** | **Chain（链式调用）** | 🗣️ LLM<br>*(多步)* | 👩‍💻 代码 | 👩‍💻 代码 | **固定流水线（Pipeline）**。把多个 LLM 调用串联起来，每一步的内容由 LLM 生成，但**步骤的先后顺序是代码写死的**（A → B → C）。<br>*例子：先让 LLM 把中文翻译成英文（Step 1），再让 LLM 把英文润色成商务邮件（Step 2）。* |
| **4** | **Router（路由模式 / DAG）** | 🗣️ LLM | 🗣️ LLM<br>*(无循环 no cycles)* | 👩‍💻 代码 | **LLM 开始接管“分支判断（if/else）”**。LLM 根据用户输入决定下一步该走哪条分支，但**只能单向往前走，不能回头重试**（有向无环图 DAG），且所有可选分支依然是程序员预设好的。<br>*例子：客服意图识别，LLM 判断用户是“查订单”、“退货”还是“闲聊”，然后分发给对应的下游处理模块。* |
| **5** | **State Machine（状态机 / 循环图）** | 🗣️ LLM | 🗣️ LLM<br>*(有循环 cycles)* | 👩‍💻 代码 | **引入“循环（Loop）”与自我纠错**。LLM 不仅能选分支，还能决定“结果不够好，退回上一步重做”或“继续调用工具直到满足条件”。但**状态机里有哪些节点、允许哪些连线（护栏），依然是人类用代码框定的**。<br>*例子：LangGraph 架构——LLM 写 SQL → 执行报错 → LLM 看报错改写 SQL → 再执行，直到成功才输出结果。* |
| **6** | **Agent（完全自主智能体）** | 🗣️ LLM | 🗣️ LLM | 🗣️ LLM<br>*(Autonomous)* | **完全自主（Autonomous）**。不仅单步输出和路径选择归 LLM，连**“整个任务要拆成哪几步、怎么组合动作序列”**也完全交给 LLM 自主规划（甚至自己写代码/脚本来创造新工具），没有任何预设的固定流程图。 |

### 工程实践中的核心启示

这张图最大的价值在于帮我们在设计 AI 系统时做**权衡（Trade-off）**：

* **越往上（1 → 3）**：系统**越可控、延迟越低、成本越低、越稳定**，但不够灵活，遇到预设流程之外的情况就会卡住。
* **越往下（4 → 6）**：系统**越聪明、越灵活、上限越高**，但不可控性（幻觉死循环、耗时不可预期、Token 消耗失控）也会急剧上升。
* **黄金甜点区（Level 4 & Level 5）**：在绝大多数工业级生产环境（尤其是企业内部数据、制造业质量分析、自动化工作流）中，**Level 4（Router）和 Level 5（State Machine / Agentic Workflow）** 是最推荐的架构——既利用了 LLM 的推理与自省能力（Cycles），又由程序员牢牢锁死了系统的状态边界（列 3 保持为 👩‍💻），兼顾了智能与可靠性。

---

## Basic Reflection（基础反思/自省模式）

<img src="images/langgraph_02.jpg" width=80%/>

这张图展示的是 AI Agent 设计模式中最核心、最经典的机制之一：**Basic Reflection（基础反思/自省模式）**，常见于 LangGraph 等智能体框架的教程中（吴恩达 Andrew Ng 提出的 4 大 Agentic 设计模式之首就是 Reflection）。

如果结合上一张图来看，**Reflection 就是“第 5 阶段：State Machine（带循环 cycles 的状态机）”最典型的落地应用**。

它的核心思想非常直观：**不让大模型把第一次脱口而出的结果（初稿）直接发给用户，而是引入一个“审稿人”角色，在后台经过“写初稿 → 挑刺审稿 → 根据意见重写”的循环打磨后，再把最终成品呈现给用户。**

### 图中核心角色（两个大脑 🧠）

* **上方大脑 `Generate`（生成器 / 撰稿人）**：负责干活。根据用户的需求生成回答，或者根据审稿意见修改回答。
* **下方大脑 `Reflect`（反思器 / 审稿人 / Critic）**：负责挑刺。它代入“严格导师”或“质检员”的视角，专门检查生成器的产出有什么漏洞。（注：这两个大脑在底层可以是同一个 LLM，只是使用了不同的 System Prompt）。

### 图中 1 ~ 5 步完整工作流拆解

1. **`1. User Request`（用户提问）**
   * 用户向系统提出一个请求（例如：“帮我写一段分析良率下降原因的 Python 脚本”或“写一封给老板的英文汇报邮件”）。
2. **`2. Generate -> Initial response`（生成初稿）**
   * `Generate` 节点接收到请求，生成第一版回答（`Initial response`）。**注意：此时初稿并没有直接发给用户**。
3. **`3. Initial response -> Reflect`（送审）**
   * 初稿被传给下方的 `Reflect`（反思）节点进行审阅。
4. **`4. Reflect -> Reflections`（生成审稿意见）**
   * `Reflect` 节点对初稿进行结构化评估，输出一份反思报告（`Reflections`），图中列出了三个常见维度：
     * **Critique（批评/缺陷）**：哪里写错了？逻辑有什么漏洞？有没有遗漏用户的要求？
     * **Merits（优点）**：哪些部分写得好，修改时需要保留？
     * **Recs（Recommendations，修改建议）**：具体应该怎么改？
5. **`5. Reflections -> Generate`（回炉重造）**
   * 这份审稿意见连同最初的上下文一起传回给 `Generate` 节点，让它根据修改建议重新生成一版更好的回答。
* **中间的 `Repeat N times`（循环 N 次）**
   * 步骤 2 → 3 → 4 → 5 会在后台循环执行 N 次（比如固定循环 2~3 次，或者直到 `Reflect` 节点认为“没有任何问题，可以通过”为止）。
* **`End. Respond to user`（最终交付）**
   * 循环结束后，`Generate` 将千锤百炼后的最终版本输出给用户。

### 为什么要用这种模式？（优缺点）

* **核心优势（用时间换质量）**：
  大模型直接生成（Zero-shot）时很容易顾此失彼（比如写了代码但漏了异常处理，或者写了文章但语气不对）。通过把“生成”和“检查”拆成两个独立的步骤，能够显著降低幻觉、提升代码准确率和文本质量。
* **局限性与演进**：
  图中之所以叫 **Basic（基础）** Reflection，是因为这里的 `Reflect` 节点**只靠大模型自己的脑子空想来审稿**，没有调用外部工具。在更高级的反思模式（如 *Reflexion* 或 *Tool-based Reflection*）中，`Reflect` 节点会真正去运行单元测试、查询数据库或搜索网页，拿着真实的报错信息或客观数据来指导 `Generate` 修改。

---

## LangGraph 中的 Basic Reflection 状态机实现图

<img src="images/langgraph_03.jpg" width=60%/>

这张图是**上一张“Basic Reflection（基础反思模式）”在 LangGraph 框架中的代码级状态机实现图**（通过 LangGraph 内置的可视化工具直接渲染出来的流程图）。

字幕里的“**包含环的图（Graph with cycles）**”正是 LangGraph 诞生的核心原因——早期的 LangChain 只能写单向流水线（DAG，无环图），而 LangGraph 专门用来构建这种带循环的状态机（对应第一张图里的 **Level 5: State Machine**）。

### 图中各个节点的含义

1. **`__start__`（黄色框 - 起点）**
   * 状态机的入口。用户的初始请求（User Request）从这里进入整个图（Graph）的状态列表（State / Messages）中。
2. **`generate`（粉色椭圆 - 生成节点）**
   * 对应上一张图的 `Generate` 大脑。
   * 第一次进入时，它根据用户问题生成初稿；如果是从 `reflect` 绕回来的，它就根据历史消息里的“审稿意见”生成修改稿。
3. **`should_continue`（粉色椭圆 - 条件边 / 路由判断函数）**
   * 这是把概念变成代码最关键的一步：**循环终止条件判断（Conditional Edge）**。因为程序不能无限死循环下去，所以每次 `generate` 生成完后，都会经过这个判断函数（对应上一张图的 `Repeat N times`）。
   * 它会检查当前状态（比如：循环次数是否已经达到预设的 N 次？或者审稿人是否已经打出了“合格”标签？），然后决定走哪条分支：
     * **分支 A（走 `reflect`）**：如果还没达到循环次数（比如设了最多改 3 次，现在才第 1 次），就跳转到下方的 `reflect` 节点继续挑刺。
     * **分支 B（走 `__end__`）**：如果已经改够了次数，或者质量已经达标，就直接跳出循环，走向终点。
4. **`reflect`（底部粉色椭圆 - 反思节点）**
   * 对应上一张图的 `Reflect` 大脑。它读取 `generate` 刚写好的内容，输出批评和修改建议（Critique / Recs），追加到消息历史中，然后通过**右侧向上的箭头（环 / Cycle）**强制指回 `generate` 节点，触发下一轮重写。
5. **`__end__`（绿色框 - 终点）**
   * 状态机执行完毕，将最后一次 `generate` 生成的结果作为最终回复返回给用户（对应上一张图的 `End. Respond to user`）。

### 对应的 LangGraph 伪代码

这张图在 Python (LangGraph) 里其实只用十几行代码就能定义出来，和图是一一对应的：

```python
from langgraph.graph import StateGraph, START, END

builder = StateGraph(State)

# 1. 添加两个干活的节点 (对应图中的 generate 和 reflect 椭圆)
builder.add_node("generate", generate_node)
builder.add_node("reflect", reflect_node)

# 2. 定义起点指向 generate (__start__ -> generate)
builder.add_edge(START, "generate")

# 3. 定义条件分支 (generate -> should_continue -> reflect 或 __end__)
def should_continue(state: State):
    if len(state["messages"]) > 6:  # 例如：来回超过3轮（6条消息）就停止
        return END
    return "reflect"

builder.add_conditional_edges("generate", should_continue)

# 4. 关键的“环”：reflect 结束后，无条件回到 generate (reflect -> generate)
builder.add_edge("reflect", "generate")

# 编译成图（画出来的就是截图里的样子）
graph = builder.compile()
```

---

## Agents typically use tools-calling to execute steps（工具调用机制）

<img src="images/langgraph_04.jpg" width=80%/>

这张图解释了 AI Agent 能够与真实世界交互、执行具体动作的底层核心机制：**Tool Calling（工具调用 / Function Calling）**。

标题 **"Agents typically use tools-calling to execute steps"** 的意思是：**智能体（Agent）通常通过“工具调用”来决定并执行具体的步骤**（这就回答了第一张图里，LLM 是如何做到“自己决定下一步走哪条路”的）。

### 拆解图中的四个部分（从左到右）

1. **左下角：人类用代码定义工具（`@tool`）**
   ```python
   @tool
   def step_2(foo):
       ...
       return bar
   ```
   * 程序员写了一个普通的 Python 函数 `step_2`，接收参数 `foo`（比如查询数据库、调用 API、算数学题）。
   * 加上 `@tool` 装饰器后，框架（如 LangChain）会自动提取这个函数的名字、文档注释（Docstring）和参数类型，把它包装成一个 **`Structured Tool`（结构化工具说明书 / JSON Schema）**。

2. **中间红框：`Bind tool to LLM`（将工具绑定给大模型）**
   * 在调用大模型之前，通过代码（如 `llm.bind_tools([step_2])`）把刚才生成的“工具说明书”塞进大模型的上下文里。
   * 相当于告诉大模型：“你现在手头有一个叫 `step_2` 的工具，它需要一个叫 `foo` 的参数。”

3. **左上角：`Natural language`（自然语言输入）**
   * 用户用自然语言提问：`"What is step_2(3)"`（或者更日常的说法，比如“帮我查一下编号为 3 的订单”）。

4. **右侧输出：结构化的调用指令（重点！）**
   ```text
   name: step_2
   arguments: '{"foo": 3}'
   ```
   * 大模型大脑（🧠）收到自然语言问题后，结合手头的“工具说明书”，推理出自己需要用 `step_2` 这个工具，并且把自然语言里的 `3` 提取出来，组装成了严格符合格式的 JSON 参数 `'{"foo": 3}'`。

### 最容易误解的关键点（大模型并没有真正运行代码！）

看这张图时，最重要的一点是理解**“决策”和“执行”是分开的**：

* **大模型（🧠）只负责“点菜（开处方）”**：它**不会**自己去跑 `def step_2(foo)` 里面的代码，它只是输出一段结构化文本（`name: step_2, arguments: '{"foo": 3}'`），意思是“**我建议调用 `step_2` 函数，参数传 `3`**”。
* **外层客户端/框架负责“做菜（抓药）”**：外部的宿主程序（比如 LangGraph 的 `ToolNode`）收到大模型返回的这段 JSON 后，在本地真正执行 `step_2(foo=3)`，拿到返回值 `bar`，然后再把 `bar` 喂回给大模型。

### 底部的经典文献链接

图底部引用的链接 `https://lilianweng.github.io/posts/2023-06-23-agent/` 是前 OpenAI 安全副总裁 **Lilian Weng（翁丽莲）** 写的著名万字长文《*LLM Powered Autonomous Agents*》，也是整个 AI Agent 领域的开山科普圣经，提出了经典的公式：

```text
Agent = LLM（大脑） + Planning（规划） + Memory（记忆） + Tool Use（工具使用）
```

而这张图讲的就是公式里的最后一块拼图——**Tool Use（工具使用）**。

---

## Simplest design is a `for loop` (ReAct 架构)

<img src="images/langgraph_05.jpg" width=80%/>

这张图把前面看的所有概念串联起来了，展示的是 AI Agent 最经典、最基础的架构模式：**ReAct 架构（Reasoning + Acting，推理与行动循环）**。

标题 **"Simplest design is a `for loop` (ReAct)"** 一语道破天机：**表面上看起来高大上的自主智能体（Agent），在代码底层最简单的实现，其实就是一个带工具调用的 `for / while` 循环！**

### 什么是 ReAct？

**ReAct** 来自 2022 年的一篇奠基性论文（`Reason` + `Act` 的缩写，注意不是前端那个 React 框架）。它的核心循环只有三步：
1. **Thought（思考 / 推理）**：大模型分析当前情况，决定下一步要干什么。
2. **Action（行动 / 调工具）**：大模型发出工具调用指令（就是上一张图的 `LLM tool call`）。
3. **Observation（观察结果）**：工具执行完毕后，把返回结果喂回给大模型，大模型**观察结果**后再进入下一轮思考。

### 图中完整流程拆解

1. **`Start` → 大脑 🧠（绑定了 `Tool 1`, `Tool 2`）**
   * 用户输入一个问题，进入大模型（🧠）。此时大模型手里已经绑定了工具箱（`Tools`）。
2. **大脑 🧠 → 黑色菱形 `♦`（路由判断 / 分支决策）**
   * 大模型经过思考后，输出响应。程序走到黑色菱形处检查大模型的输出：
   * **情况 A（走右下角 `LLM tool call`）**：大模型认为“我还需要查点数据才能回答”，于是输出了工具调用请求（比如调用 `Tool 1`）。
   * **情况 B（走右上角 `End`）**：大模型认为“信息已经足够了，不需要再调任何工具了”，于是直接输出自然语言答案，循环结束（`End`）。
3. **右下角 `🛠️ Tool call`（执行工具）**
   * 宿主程序真正去运行被选中的工具（比如跑 SQL、查天气、搜网页）。
4. **`Observe tool response`（观察工具返回结果 —— 核心闭环！）**
   * 工具运行完拿到的结果（比如查询到的良率数据，或者一段报错信息），顺着底部的箭头**重新喂回给大脑 🧠**。
   * 大脑看到这个结果（Observe）后，再次思考：“数据拿到了，够不够回答用户问题？还是要接着调 `Tool 2`？”——这就形成了一个 **`for loop`（循环）**。

### 用一段极简 Python 伪代码看懂“为什么它只是一个 `for loop`”

剥开所有框架的外衣，这张图在代码里其实就是这样一个循环：

```python
def run_react_agent(user_prompt, max_steps=10):
    messages = [{"role": "user", "content": user_prompt}]
    
    # 标题说的 "Simplest design is a for loop"：
    for step in range(max_steps):
        # 1. 大脑思考 (Start / Observe -> 🧠)
        response = llm_with_tools.invoke(messages)
        messages.append(response)
        
        # 2. 黑色菱形判断 (♦)：大模型有没有要求调工具？
        if not response.tool_calls:
            # 没有调工具 -> 走右上角 End，直接把最终答案返回给用户
            return response.content
            
        # 3. 走右下角 Tool call (🛠️)：执行工具
        for tool_call in response.tool_calls:
            tool_result = execute_tool(tool_call.name, tool_call.args)
            
            # 4. Observe tool response：把工具结果追加到消息历史，自动进入下一轮循环喂给大脑！
            messages.append({
                "role": "tool",
                "content": tool_result
            })
```

### 和前面几张图的联系

* **上一张图（Tool Calling）**：只画了从 `🧠` 到 `🛠️ Tool call` 那**单次的一步**。
* **这一张图（ReAct）**：在 Tool Calling 的外面套了一个 **循环箭头（`Observe tool response`）**，让大模型可以**连续多次、动态组合**调用不同的工具（比如先调 `Tool 1` 查出异常机台号，看到结果后再决定调 `Tool 2` 查该机台的维修记录），直到问题彻底解决才走向 `End`。

---

## What is LangGraph?（LangGraph 的四大核心支柱）

<img src="images/langgraph_06.jpg" width=80%/>

这张图是对 **LangGraph** 框架的官方核心定义与总结，回答了前面铺垫之后的终极问题：**既然用一个简单的 `for` 循环就能写 ReAct Agent，为什么我们还需要专门用 LangGraph？**

答案就在左侧列出的 **四大核心支柱（Its core pillars）** 和右侧的**复杂状态机架构图**中。

### 左侧：LangGraph 的四大核心支柱（为什么工业界需要它？）

单纯的 `for` 循环（上一张图的 ReAct）写 Demo 很容易，但一上生产环境就会遇到“不可控、断电就丢状态、不敢让它乱删数据库、等待时间太长”四大痛点。LangGraph 就是专门解决这四个痛点的：

1. **Controllability（高可控性）**
   * **痛点**：纯自主 Agent（第一张图的 Level 6）把所有权限交给大模型，容易乱调工具或陷入死循环。
   * **解决**：LangGraph 让你用**“图（节点 Nodes + 边 Edges）”**的方式，把确定性的代码流程和大模型的动态决策结合起来（即第一张图的 **Level 5: State Machine**）。你可以精准规定：在什么状态下，大模型只能看见哪几个工具、只能往哪几个分支走。
2. **Persistence（状态持久化 / 记忆存档）**
   * **痛点**：普通 `for` 循环跑在内存里，一旦程序报错、重启，或者用户关掉网页第二天再来聊，之前的中间步骤全丢了。
   * **解决**：LangGraph 内置了 Checkpointer（存档点机制）。状态机每走完一个节点，都会自动把当前状态（State）存进数据库。支持随时**断点续传**、**多轮长对话记忆**，甚至支持**“时间旅行（Time Travel）”**——回到前面某一步修改状态后重新往后跑。
3. **Human-in-the-loop（人机协同 / 人工审批介入）**
   * **痛点**：有些高危操作（比如修改生产数据库、发邮件给老板、转账、下达工厂停线指令）绝不能让大模型自己直接执行。
   * **解决**：得益于上面的 Persistence（持久化），LangGraph 可以在执行高危节点前**自动暂停（Interrupt）挂起**，发通知等人类点击“批准（Approve）”或人工修改参数后，再从断点处唤醒继续往下跑（可能等几秒，也可能等几天）。
4. **Streaming（全链路流式输出）**
   * **痛点**：Agent 在后台循环调了 5 次工具、反思了 3 轮，耗时 30 秒，如果让用户对着空白屏幕干等 30 秒，体验极差。
   * **解决**：LangGraph 原生支持多维度的流式传输——不仅可以一个字一个字地流式输出 LLM 的回答（Token-by-token），还能实时向前端推送**“当前走到了图的哪一个节点”、“正在调用什么工具”、“状态发生了什么变化”**。

### 左下角：生态兼容性（`LangGraph also`）

* **Works with or without LangChain（可独立于 LangChain 使用）**
  * 很多人以前嫌弃 LangChain 封装太厚、太黑盒。LangGraph 官方在这里特地强调：**你完全不需要用 LangChain 的组件也能用 LangGraph**！节点里面就是最普通的 Python 函数，你可以直接用原生 OpenAI SDK、Anthropic SDK 或任何自己的代码。
* **Integrates with LangSmith（与 LangSmith 无缝集成）**
  * **LangSmith** 是他们家的可观测性（Observability）与调试平台。Agent 跑起来后，每次循环里大模型到底收到了什么 Prompt、花了多少 Token、在哪一步转错了弯，都能在 LangSmith 后台像看火焰图一样一目了然地追踪（Trace）和评估。

### 右侧流程图：一个真实的工业级状态机例子

右边这张图展示了一个比单纯 `for loop` 严密得多的**多阶段权限控制状态机**：

1. **普通助手阶段（上半部分）**：
   * 从 `__START__` 进入 `assistant`（主助手节点）。
   * 虚线代表**条件边（Conditional Edges）**：如果只是普通查询，它可以调用左侧绿色的 `assistant_tools`（只读的安全工具，比如查询数据），形成一个小循环；如果聊完了就直接走最右侧虚线去 `__END__`。
2. **高危写入子状态（下半部分）**：
   * 当用户要求做“写操作/修改操作”时，`assistant` 不能直接乱改，必须先经过橙色的 **`enter_write_sequence`（进入写入序列节点）**——这里通常会做前置校验或状态切换。
   * 随后移交给专门的粉色 **`write_assistant`（写入专用助手节点）**。
   * 在这个状态下，它才能调用左下角的 **`writer_sensitive_tools`（敏感写入工具）**——这里往往就会配合 **Human-in-the-loop（人工审批）**。
   * 写操作完成后，通过 `leave_write_sequence` 退出写入模式，回到主流程或结束。

**总结一句话**：右侧这张图完美体现了 LangGraph 的精髓——**把一个庞大不可控的 Agent，拆解成职责单一、权限隔离、有明确入口和出口的“受控状态机”**。

---

## LangGraph Agent（Memory / Tools / Planning 架构映射）

<img src="images/langgraph_07.jpg" width=80%/>

这张图是这节视频（*88. Why LangGraph? LangGraph VS LangChain*）的**收尾总结页**。

它的核心作用是：**把前面提到的 Lilian Weng 经典 Agent 三大理论要素（Memory 记忆、Tools 工具、Planning 规划），精准映射到 LangGraph 的三大代码概念（State 状态、Nodes 节点、Edges 边）上**，让你彻底明白用 LangGraph 写 Agent 时，每个组件到底对应什么。

### 三大核心概念的一一映射（图的精华）

| Agent 理论要素 (Lilian Weng) | LangGraph 核心概念 | 图中原文与通俗解释 |
| :--- | :--- | :--- |
| **1. Memory（记忆）** | **`State`（全局共享状态）** | **原文**：`Memory: Shared state across the graph`（贯穿整个图的共享状态）<br>**解释**：字幕里正在说的“*它会保存我们所有的中（间状态/消息）*”指的就是它。在 LangGraph 里，有一个全局的数据字典（State，比如聊天记录列表 `messages` 或自定义变量），像接力棒一样在所有节点之间传递。任何节点都能读取它，也能往里面追加新内容。 |
| **2. Tools（工具使用）** | **`Nodes`（节点：Node 1 / Node 2）** | **原文**：`Tools: Nodes can call tools and modify state`（节点可以调用工具并修改状态）<br>**解释**：图中的圆圈 `Node 1`、`Node 2` 就是干具体活的地方（本质就是一个个普通的 Python 函数）。它们接收当前的 `State`，在里面调用外部工具（或调用大模型），干完活后把新结果写回 `State` 里。 |
| **3. Planning（规划与决策）** | **`Edges`（条件边 + 🧠）** | **原文**：`Planning: Edges can route control flow based on LLM decisions`（边可以根据大模型的决策来路由控制流）<br>**解释**：中间红色的 `Edge`（带大脑 🧠）代表**条件边（Conditional Edge）**。走到十字路口时，由大模型根据当前 `State` 里的情况做判断：是退回 `Node 1` 重新执行（形成左下角的循环箭头），还是前进到绿色的 `Node 2` 走向 `End`？这就是 Agent 的动态规划能力。 |

### 串联理解

1. **图 1（自主性光谱）**：AI 系统从纯代码（Level 1）演进到全自主 Agent（Level 6），最实用的甜点区是**带循环的状态机（Level 5: State Machine）**。
2. **图 2 & 图 3（Reflection 反思模式）**：展示了一个最简单的双节点循环状态机（生成 ↔ 反思），证明了**“环（Cycles）”**能大幅提升大模型输出质量。
3. **图 4 & 图 5（Tool Calling & ReAct）**：展示了 Agent 是如何通过绑定工具（`@tool`）和 `for loop`（思考 → 调工具 → 观察结果）来解决复杂问题的。
4. **图 6 & 图 7（LangGraph Agent）**：最后收尾——用 LangGraph 的 **State（记忆） + Node（工具执行） + Edge（大模型路由规划）**，就能以高可控、可持久化、支持人工介入的方式，把上面所有的模式真正落地到生产环境中。

---

## State Machine（有限状态机：以文档审批流为例）

<img src="images/langgraph_08.jpg" width=80%/>

这张图用现实工作中大家最熟悉的**“文档审批流”**作为例子，直观地科普了计算机科学中的经典概念：**State Machine（有限状态机，Finite State Machine）**。

讲师放这张图的目的，是为了帮你建立直觉：**为什么 LangGraph 把自己的核心类命名为 `StateGraph`（状态图）？因为任何复杂的 AI 工作流，本质上都像这个“文档审批流”一样，是在几个预设的“状态（圆圈）”之间按照规则“流转（箭头）”。**

### 拆解图中的核心元素（状态机三要素）

在状态机里，只有两个核心视觉元素：**圆圈 = 状态（States / Nodes）**，**箭头 = 状态转移/动作（Transitions / Edges）**。

#### 左侧：起草与内部修改闭环
* **`Draft`（橙色圈 - 草稿状态）**
  * **自循环箭头 `Update document`（更新文档）**：只要还在草稿阶段，作者可以反复修改无数次，改完之后状态依然停留在 `Draft`。
  * **向右箭头 `Begin Review`（开始评审）**：草稿写完后提交内审，状态从 `Draft` 变成 `Review`。
* **`Review`（蓝色圈 - 内部评审状态） & `Change Requested`（紫色圈 - 要求修改状态）**
  * 评审人看后觉得有问题，触发 `Change needed`（需要修改），进入紫色的 `Change Requested`（提出修改意见）。
  * 面对修改意见，有两个分支：
    * **`Accept`（接受修改意见）**：打回给 `Draft`（草稿状态），重新改文档。
    * **`Reject`（驳回修改意见/无需修改）**：如果认为评审意见不合理，直接推回 `Review` 重新评审。

#### 右侧：提交客户与最终审批闭环
* **`Submitted to client`（深绿圈 - 已提交给客户）**
  * 内部评审（`Review`）通过后，触发 `Submit`（提交），文档流转到客户手里。
* **`Declined`（红色圈 - 客户拒绝）**
  * 如果客户不满意，触发 `Decline`（拒绝），进入红色的 `Declined` 状态。
  * 随后触发 `Restart Review`（重启评审），退回到蓝色的 `Review` 节点，重新走内部评审和修改流程（形成第二个大循环）。
* **`Approved`（浅绿圈 - 最终批准 / 终点）**
  * 如果客户满意，触发 `Approve`（批准），进入最终的 `Approved` 状态。因为这个圆圈没有任何往外走的箭头，它就是整个状态机的**终止状态（End State）**。

### 这张图如何对应到第一张图的“Level 5: State Machine”？

回头看第一张图（第 5 行 `State Machine`：前两列是 🗣️ LLM，第三列是 👩‍💻 人类代码），再对比这张图，就彻底通透了：

1. **为什么第三列（决定有哪些步骤序列可用）是 👩‍💻 人类代码？**
   * 看这张图：**一共有哪 6 个圆圈、圆圈之间允许画哪几条箭头**，是人类架构师严格画死的！
   * 比如：处于 `Draft`（草稿）状态时，**绝对不允许**直接跳到 `Approved`（最终批准），因为图上根本没有画这条线！这就是状态机带来的**安全护栏（Controllability）**。
2. **为什么前两列（决定每一步产出 & 决定走哪条分支）是 🗣️ LLM？**
   * 当流程走到蓝色的 `Review`（评审）节点时，由 **LLM 扮演评审员**来审阅文档，并由 **LLM 决定下一步走哪条箭头**：是觉得写得不好走左下角的 `Change needed` 打回重写？还是觉得写得很好走右上角的 `Submit` 提交给客户？
3. **随处可见的“环（Cycles）”**
   * 图里的 `Update document`（自环）、`Draft -> Review -> Change Requested -> Draft`（内审环）、`Review -> Submitted -> Declined -> Review`（客户打回环），全都是**循环（Cycles）**。而在 LangGraph 里，你可以极其轻松地把这张手绘审批图 1:1 写成代码。

---

## LangGraph 中的 ReAct Agent 状态机实现图（`agent_reason` ↔ `act`）

<img src="images/langgraph_09.jpg" width=60%/>

这张图是前面第 5 张图 **“Simplest design is a `for loop` (ReAct)” 在 LangGraph 中的标准代码级状态机实现图**（通过 `graph.get_graph().draw_mermaid_png()` 自动渲染生成）。

在 LangGraph 的视觉规范中，**实线箭头（`→`）代表确定性的普通边（Normal Edge）**，而**虚线箭头（`⇢`）代表条件边（Conditional Edge，即分支路由判断）**。

### 图中各个节点与连线的含义

1. **`__start__`（黄色矩形 - 起点） → `agent_reason`**
   * 用户的输入（如问题文本）从 `__start__` 进入状态机，沿着**实线箭头**无条件首先进入 `agent_reason` 节点。
2. **`agent_reason`（粉色椭圆 - 推理/大脑节点）**
   * 对应 ReAct 中的 **Reason（思考/推理）**，内部是一个绑定了工具箱的大语言模型（`llm.bind_tools(tools)`）。
   * 它读取当前 `State` 里的消息列表，思考后生成一条 `AIMessage`（可能包含工具调用请求 `tool_calls`，也可能直接是最终回答）。
3. **两条虚线箭头 `⇢`（条件边 `should_continue` 路由决策）**
   * `agent_reason` 执行完后，LangGraph 通过条件判断函数检查最新一条 `AIMessage` 是否包含 `tool_calls`：
   * **左下虚线分支（指向 `act`）**：如果大模型决定需要调用工具（存在 `tool_calls`），路由到左下角的 `act` 节点去执行工具。
   * **右下虚线分支（指向 `__end__`）**：如果大模型认为信息已经充足、没有发出任何工具调用请求，直接路由到右下角的 `__end__` 节点结束运行。
4. **`act`（左下粉色圆圈 - 行动/工具执行节点） → `agent_reason`**
   * 对应 ReAct 中的 **Act（行动）**，在 LangGraph 中通常由内置的 `ToolNode(tools)` 实现。
   * 它真正运行大模型指定的工具函数，并将工具返回值封装成 `ToolMessage` 追加到 `State` 中。
   * 执行完毕后，沿着中间向上的**实线箭头**无条件回到 `agent_reason` 节点，让大模型观察工具执行结果（Observe）并开始下一轮推理——这就构成了 ReAct 的核心闭环（Cycle）。
5. **`__end__`（绿色矩形 - 终点）**
   * 循环终止，将 `agent_reason` 最后生成的自然语言回答返回给用户。

### 对应的 LangGraph 标准实现代码

```python
from langgraph.graph import StateGraph, START, END, MessagesState
from langgraph.prebuilt import ToolNode

# 1. 定义节点
def agent_reason(state: MessagesState):
    response = llm_with_tools.invoke(state["messages"])
    return {"messages": [response]}

act_node = ToolNode(tools)

# 2. 定义条件边判断函数（对应图中的两条虚线 ⇢）
def should_continue(state: MessagesState):
    last_message = state["messages"][-1]
    if last_message.tool_calls:
        return "act"
    return END

# 3. 组装状态图
builder = StateGraph(MessagesState)
builder.add_node("agent_reason", agent_reason)
builder.add_node("act", act_node)

builder.add_edge(START, "agent_reason")                       # __start__ -> agent_reason (实线)
builder.add_conditional_edges("agent_reason", should_continue) # agent_reason ⇢ act 或 __end__ (虚线)
builder.add_edge("act", "agent_reason")                        # act -> agent_reason (实线回环)

graph = builder.compile()
```

更新日期：12/08/2026
