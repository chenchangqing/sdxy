# Building a Harness Model Router

## Resources

* [How to Build a Model Router in the Harness](https://www.langchain.com/blog/how-to-build-a-model-router-in-the-harness)
* [Building a Harness with Jev](https://www.langchain.com/blog/building-a-harness-with-jev)
* [Prebuilt middleware → Model router](https://docs.langchain.com/oss/python/langchain/middleware/built-in)
* [Introduction to Jev](introduction_to_jev.md)
* [Jev's Three Question Types](jev_three_question_types.md)
* [Building a Harness Auto Mode](building_a_harness_auto_mode.md)

## 路由怎么走

<img src="images/model_router_flow.jpg" width=100%/>

这张图从左到右画了一次 Agent 运行里，模型路由中间件做什么。简单任务走便宜、快的模型；复杂任务走更强的模型。选哪条路，由 Jev 在 Agent 真正开始前判断一次。

图的读法是：先看左边用户消息进来，再看菱形里 Jev 选 `fast` 还是 `powerful`，然后看中间把结果写进 state，最后看右边换成对应模型去回答。

### 图中节点

1. **`User message`**
   用户发来的最新一条消息。路由看的就是这条消息。

2. **`before_agent` / `Jev: fast or powerful?`**
   Agent 开始执行前，中间件问 Jev：这条任务该走快模型，还是强模型。Jev 做的是 Choice：从你事先写好的标签里选出一个。

3. **`state['model_route']`**
   选中的结果写进 Agent state，键名是 `model_route`。后面换模型时读这份结果。

4. **`wrap_model_call` / `swap model`**
   每次发给聊天模型之前，中间件按 `model_route` 换掉这次调用要用的模型。同一轮运行里，后面的模型调用继续用这个选择。

5. **`fast` → `gpt-6-luna`**
   简单、范围清楚的任务走 Luna。

6. **`powerful` → `gpt-6-sol`**
   需要更深推理的任务走 Sol。

7. **`Answer`**
   无论走哪条路，最后都把回答交回用户。

对应关系可以记成一张表：

| 图上的位置 | 谁在干活 | 结果 |
| :--- | :--- | :--- |
| `before_agent` | Jev | 选出 `fast` 或 `powerful` |
| `state['model_route']` | 中间件 | 把选择存进 state |
| `wrap_model_call` | 中间件 | 换成 Luna 或 Sol |
| `Answer` | 被选中的聊天模型 | 生成回复 |

## 课里的代码：`04_model_router_middleware.py`

上一节按图走了一遍。这一节对照课里的 `04_model_router_middleware.py`，看这些步骤在代码里分别落在哪几行。文件开头写明需要两个密钥：`TYPESAFE_API_KEY` 给 Jev 做路由，`OPENAI_API_KEY` 给真正回答问题的聊天模型。

```python
"""04 · ModelRouterMiddleware: Jev picks the fast or powerful model per request.

Needs TYPESAFE_API_KEY and OPENAI_API_KEY.
"""

from dotenv import load_dotenv
from langchain.agents import create_agent
from langchain.agents.middleware import ModelChoice, ModelRouterMiddleware
from langchain_typesafe import TypeSafeClassifier

load_dotenv()

router = ModelRouterMiddleware(
    choices={
        "fast": ModelChoice(
            model="openai:gpt-6-luna",
            criteria="Direct lookups, short factual answers, and small localized edits.",
        ),
        "powerful": ModelChoice(
            model="openai:gpt-6.2-sol",
            criteria="Multi-step reasoning, architecture, and high-stakes decisions.",
        ),
    },
    instructions="Choose the least costly model that can complete the task well.",
    classifier=TypeSafeClassifier(),
)

# Placeholder model; the router picks the real one.
agent = create_agent("openai:gpt-6-luna", middleware=[router])


if __name__ == "__main__":
    for task in [
        "What is the capital of Australia? Answer in one word.",
        "We're migrating a monolith with a 2TB Postgres database to microservices "
        "with zero downtime. Propose a phased plan and call out the two riskiest steps.",
    ]:
        result = agent.invoke({"messages": [{"role": "user", "content": task}]})

        # The full ChoiceAnswer lives in state.
        route = result["model_route"]
        reply = result["messages"][-1]
        print(f"task:   {task!r}")
        print(f"jev:    {route.choice}  (confidence {route.confidence:.3f})")
        print(f"model:  {reply.response_metadata.get('model_name')}")
        print(f"answer: {reply.text[:160]!r}{'…' if len(reply.text) > 160 else ''}")
        print()
```

`load_dotenv()` 从 `.env` 读密钥。`TypeSafeClassifier()` 不传参数时，走托管 Jev，默认模型是 `jev-latest`。Choice 的读法见 [Jev's Three Question Types](jev_three_question_types.md)。

### `ModelRouterMiddleware` 三个参数

路由中间件要你事先写好三件事：有哪些路、怎么选、谁来选。

| 参数 | 课里写的值 | 作用 |
| :--- | :--- | :--- |
| `choices` | `fast`、`powerful` | 路由标签。Jev 只能从这些键里选一个。 |
| `instructions` | `Choose the least costly model that can complete the task well.` | 告诉 Jev：能把任务做好的前提下，选最便宜的那个。 |
| `classifier` | `TypeSafeClassifier()` | 做判断的决策模型。这里就是 Jev。 |

每个 `ModelChoice` 有两块：

* `model`：这条路真正调用的聊天模型。字符串会交给 `init_chat_model`，例如 `openai:gpt-6-luna`。
* `criteria`：这条路适合什么样的任务。Jev 对照的是这段说明，不是模型名字本身。

课里两条路的分工是：

| 标签 | 模型 | 适合的任务 |
| :--- | :--- | :--- |
| `fast` | `openai:gpt-6-luna` | 直接查找、短事实回答、小范围修改 |
| `powerful` | `openai:gpt-6.2-sol` | 多步推理、架构设计、高风险决定 |

中间件拿到 `choices` 后，会自己组一道 Choice 题。问题 ID 固定是 `model_route`，`instructions` 用你传入的那句，`criteria` 则是每个标签对应的说明。所以 Jev 看到的不是“请选 Luna 还是 Sol”，而是“按任务说明，在 `fast` 和 `powerful` 里选一个”。

### `create_agent` 里的模型是占位

```python
agent = create_agent("openai:gpt-6-luna", middleware=[router])
```

`create_agent` 必须先给一个模型，Agent 才能建起来。注释写得很清楚：这是 placeholder，真正用哪个模型由 router 决定。每次调用聊天模型前，中间件会按 `state["model_route"]` 把这次请求换成选中的模型。

一次 `invoke` 里，中间件做两步，对应上一节图中的两个节点：

1. **`before_agent`**：取出最新一条人类消息，交给 Jev。Jev 返回完整的 Choice 答案，中间件把它写进 `state["model_route"]`。
2. **`wrap_model_call`**：读 `model_route.choice`，把这次调用的模型换成 `fast` 或 `powerful` 对应的那一个。同一轮运行里，后面的模型调用继续用这个选择。

路由看的是最新一条人类消息。state 里如果没有 `HumanMessage`，中间件会直接报 `ValueError`。Jev 调用失败时，错误会往上抛，这次运行结束，不会悄悄改用另一个模型。

### 两条测试任务

`if __name__ == "__main__":` 里故意放了难易不同的两句：

1. `What is the capital of Australia? Answer in one word.`
   短事实题，应对上 `fast` 的 criteria。
2. 把 2TB Postgres 单体迁到微服务、还要零停机，并指出最危险的两步。
   要分阶段计划，应对上 `powerful` 的 criteria。

每条任务单独 `invoke` 一次。路由发生在这一次运行开始前，所以两句话会各自选一次模型。

### 结果怎么读

```python
route = result["model_route"]
reply = result["messages"][-1]
print(f"jev:    {route.choice}  (confidence {route.confidence:.3f})")
print(f"model:  {reply.response_metadata.get('model_name')}")
```

`result["model_route"]` 是完整的 Choice 答案，不只是一个字符串。课里打印了两样：

* `route.choice`：选中的标签，`fast` 或 `powerful`
* `route.confidence`：这次选择有多集中，0 到 1。概率挤在一个标签上时更高；两个标签差不多时更低。它表示分布是否尖锐，不等于“这次一定选对了”。

`reply` 是最后一条消息，也就是聊天模型的回答。`response_metadata["model_name"]` 用来核对实际跑起来的是 Luna 还是 Sol。前面打印的 `jev: fast` 是路由标签，后面的 `model:` 才是供应商返回的模型名。

`answer:` 只截前 160 个字符，方便在终端里并排看两条任务。完整回复仍在 `reply.text` 里。

把打印结果和上一节的表对起来：

| 打印字段 | 对应图上的位置 |
| :--- | :--- |
| `jev: fast` / `powerful` | `before_agent` 里 Jev 的 Choice |
| `model_route` | 写进 state 的那份答案 |
| `model: ...` | `wrap_model_call` 换上的聊天模型 |
| `answer: ...` | 最后交回用户的回复 |

更新日期：12/25/2026
