# TypeSafe

## Resources

* [TypeSafe AI Playground](https://console.typesafe.ai/playground)
* [TypeSafe AI Docs](https://docs.typesafe.ai/introduction/quickstart)
* [Example In Video](https://console.typesafe.ai/playground?share=shr_14f6c0b5755747147d18e0222e2aecafc60)
* [Introduction to Jev](introduction_to_jev.md)
* [Jev's Three Question Types](jev_three_question_types.md)
* [jes](jes.md)
* [Tev1](tev1.md)
* [TypeSafe: Introduction](https://docs.typesafe.ai/introduction)
* [TypeSafe: State](https://docs.typesafe.ai/concepts/state)
* [TypeSafe: Primitives](https://docs.typesafe.ai/primitives)
* [TypeSafe Python SDK](https://docs.typesafe.ai/sdk/python)
* [LangChain: TypeSafe integration](https://docs.langchain.com/oss/python/integrations/providers/typesafe)

TypeSafe 是做 **System One** 模型的公司。旗舰模型叫 **Jev**：读一份 **state**，回答一组带类型的 **questions**，返回代码能直接用的判断和概率。聊天模型写给人看的文字；Jev 把判断收成软件能依赖的结构化答案。概念见 [Introduction to Jev](introduction_to_jev.md)，三种问法见 [Jev's Three Question Types](jev_three_question_types.md)。

官方 Quick start 给了四条上手路径：浏览器里的 **Playground**、Python / JavaScript SDK、直接调 HTTP API、以及给 coding agent 用的 TypeSafe skill。这一篇按课里的顺序走：先在 Playground 里跑通，再对照文档发出第一次请求。

## 登录 Console

Playground、API key、用量都在 TypeSafe Console 里。打开 [Playground](https://console.typesafe.ai/playground) 会先到登录页：

* **Continue with Google**
* 或填邮箱，用一次性验证码登录

登录后可以进 Playground，也可以在 Console 里创建 API key。SDK 和 HTTP 调用读环境变量 `TYPESAFE_API_KEY`。密钥只放在本机环境或 `.env` 里，不要写进笔记或提交到仓库。

## 一次请求长什么样

每次调用都是同一形状：一份 state，加上一组 questions，返回每个问题各自的答案。

```mermaid
flowchart LR
    state["state<br/>要判断的文本、JSON 或图片"]
    questions["questions<br/>针对这份 state 要问的事"]
    state --> jev["Jev"]
    questions --> jev
    jev --> answers["answers<br/>每个问题一个类型化结果"]
```

| 问法 | 问的是什么 | 拿回来什么 |
| :--- | :--- | :--- |
| Choice | 从给定选项里选一个 | `choice`、`probabilities`、`confidence` |
| Score | 按一把有序量表打分 | `score`、`probabilities`、`confidence` |
| Noul | 这句话是否为真 | `noul`，0 到 1 的概率 |
| Box | 目标在图片的哪里 | `box`（`top` / `bottom` / `left` / `right`）、`confidence` |

课里先练前三种。Box 用在图片定位。同一请求可以混用多种问法；它们对着同一份 state **并行、独立** 评估。

State 可以是字符串、JSON 对象或数组，也可以带图片。问题写在 `instructions` 里。Choice 和 Score 还要给 `criteria`：选项说明，或从低到高的量表等级。Noul 的 `criteria` 可选，用来写清楚“是”和“否”各指什么。

## 在 Playground 里跑通

[Playground](https://console.typesafe.ai/playground) 在浏览器里跑 Jev：贴上 state，加上问题，直接看答案，不用先写代码。界面大致是上下两块：上面放 state，下面放 questions。可以点 Noul / Choice / Score 插入对应 JSON，再改问题名、`instructions` 和 `criteria`。

官方 Quick start 的试用步骤：

1. 打开 Playground 并登录。
2. 把下面这段文字贴进 state：

```text
Our API integration started returning 500 errors on every request about 20 minutes ago, and we can't process any customer orders until this is fixed.
```

3. 加一个 Noul 问题：

```json
{
  "urgency": {
    "type": "noul",
    "instructions": "Does this message express urgency?"
  }
}
```

4. 再混进 Choice、Score，一次请求里看全部结果。

跑完后看三样东西：类型化答案本身、各选项或各等级的概率、以及延迟和 token 用量。Noul 看的是“为真”的概率。Choice 和 Score 还会给出 `confidence`，用来决定是直接执行、请人复核，还是升级给更贵的模型。

课里的工单也可以直接拿来试：

```text
Hi, I've been trying to connect my Stripe account for 3 days and the integration keeps failing. I'm losing sales. Please help ASAP
```

对着这份 state 同时问紧急程度（Noul）、该哪个团队处理（Choice）、客户有多不满（Score），就能看到三种问法各自的返回形状。细节对照 [Jev's Three Question Types](jev_three_question_types.md)。

## 视频里的例子

[Example In Video](https://console.typesafe.ai/playground?share=shr_14f6c0b5755747147d18e0222e2aecafc60) 是一条 Playground 分享链接。`share=shr_...` 会还原当时保存的 state 和 questions。登录后打开，就能看到视频里用过的那次请求，改一改再跑。

分享链接同样要先登录。没登录时会停在 TypeSafe 的登录页。

## 用 SDK 发出第一次请求

文档里的完整例子在 [Quick start](https://docs.typesafe.ai/introduction/quickstart)。下面按 Python 走一遍。需要 Python 3.10 或更新版本。

先准备目录和 API key：

```bash
mkdir typesafe-quickstart
cd typesafe-quickstart
export TYPESAFE_API_KEY="your-api-key"
```

用 uv 安装官方 SDK：

```bash
uv init --bare
uv add typesafe-sdk
```

把下面保存为 `route_ticket.py`。同一份工单一次问三件事：该哪个团队处理、客户有多不满、是否紧急。

```python
from typesafe_sdk import Choice, Noul, Score, TypeSafeClient

ticket = "Our API integration started returning 500 errors on every request about 20 minutes ago, and we can't process any customer orders until this is fixed."

with TypeSafeClient(model="jev-latest") as client:  # Reads TYPESAFE_API_KEY.
    response = client.system_one(
        state=ticket,
        questions={
            "department": Choice(
                instructions="Which team should handle this",
                criteria={
                    "billing": "Payment or subscription issues",
                    "technical": "Bugs or integration problems",
                    "sales": "Pricing or account questions",
                },
            ),
            "frustration": Score(
                instructions="How frustrated the customer appears",
                criteria=[
                    "Calm, just stating facts",
                    "Frustrated but civil",
                    "Very angry, strong language",
                ],
            ),
            "is_urgent": Noul(
                instructions="The message conveys urgency or time-sensitivity",
            ),
        },
    )

print(response.choices["department"].choice)
print(response.scores["frustration"].score)
print(response.nouls["is_urgent"].noul)
```

运行：

```bash
uv run python route_ticket.py
```

官方示例输出类似：

```text
technical
0.59
0.99
```

`choice` 是选中的团队标签，`score` 落在三级不满量表上（从 0 起编号），`noul` 是紧急的概率。具体数字会随模型版本变化。生产环境建议钉死版本号，例如 `jev-1.16.0`，避免 `jev-latest` 切换后阈值跟着漂。

LangChain 里对应的入口是 `TypeSafeClassifier`，写法见 [Introduction to Jev](introduction_to_jev.md)。

## 直接调 API

SDK 最终打到同一个端点：

```http
POST https://api.typesafe.ai/v1/systemone
Authorization: Bearer <API_KEY>
Content-Type: application/json
```

请求体就是 `state`、`model` 和 `questions`。响应按问题 ID 给出答案，并带上 `model` 和 `usage`。文档里这份示例响应的要点是：

* `department` 选中 `technical`，该选项概率为 1.0
* `frustration` 的 score 约为 0.59，legend 把 0/1/2 映射回三级描述
* `is_urgent` 的 noul 为 0.99
* `usage` 记录这次请求的 input / output tokens

完整 JSON 见 [Quick start 的 Raw Response](https://docs.typesafe.ai/introduction/quickstart)。字段说明见 [System One API](https://docs.typesafe.ai/api/system-one)。

## 接下来读什么

Quick start 跑通之后，官方建议继续看：

* [Primitives](https://docs.typesafe.ai/primitives)：怎么选题型、怎么把宽问题拆成窄问题
* [State](https://docs.typesafe.ai/concepts/state)：字符串、JSON、图片分别怎么放
* [How to build with TypeSafe](https://docs.typesafe.ai/concepts/how-to-build-with-system-one)：控制流留在代码里，Jev 只做窄判断
* [Machine Learning Primer](https://docs.typesafe.ai/introduction/machine-learning-primer)：为什么返回校准概率，而不是生成文本

更新日期：12/25/2026
