# Introduction to Jev

## Resources

* [TypeSafe: Introduction](https://docs.typesafe.ai/introduction)
* [TypeSafe: System One](https://docs.typesafe.ai/concepts/system-one)
* [TypeSafe: How to build with TypeSafe](https://docs.typesafe.ai/concepts/how-to-build-with-system-one)
* [TypeSafe: Models](https://docs.typesafe.ai/models)
* [Introducing System One Models & Jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev)
* [LangChain: TypeSafe integration](https://docs.langchain.com/oss/python/integrations/providers/typesafe)
* [TypeSafe](typesafe.md)
* [Jev's Three Question Types](jev_three_question_types.md)
* [jes](jes.md)
* [Tev1](tev1.md)

Jev 是 TypeSafe 的旗舰模型，也是第一个 **System One** 模型。它读自然语言和程序状态，返回带类型的判断和概率，供代码直接分支、排序、路由。聊天模型擅长写给人看的文字；Jev 把判断收成软件能依赖的结构化答案。

一次调用的输入是 **state**（字符串、JSON，也可以带图片）加上一组 **questions**。输出是每个问题对应的类型化答案。三种基本问法是 Noul、Choice、Score，详见 [Jev's Three Question Types](jev_three_question_types.md)。较新的 Jev 还支持 Box，用来在图片里定位区域。

## System 1 vs System 2

<img src="images/jev_02.jpg" width=80%/>

这张图讲的是 Daniel Kahneman 在 *Thinking, Fast and Slow* 里普及的两种思维模式。TypeSafe 用 **System One** 给这类模型命名，强调的是快、聚焦的判断。

图的读法是左右对照：左边是 System 1，右边是 System 2，中间的 `VS` 把两种模式分开，底部从 `Fast intuition` 过渡到 `deliberate reasoning`。

### 左右两栏

| 图中条目 | System 1 | System 2 |
| :--- | :--- | :--- |
| 标题 | FAST THINKING | SLOW THINKING |
| 节奏 | Fast & intuitive | Slow & deliberate |
| 控制 | Automatic | Conscious |
| 消耗 | Low effort | Effortful |
| 适用 | 熟悉的日常判断 | 复杂、新颖的问题 |

System 1 像看见一张熟悉的脸、立刻判断“这是账单问题”。System 2 像坐下来核对条款、权衡多种因素、写出完整论证。

### 这和 Jev 有什么关系

Jev 做的是 System 1 那种判断：问题问得窄，几秒内就能给出带概率的答案。代码负责把这些答案拼进更大的流程。需要长推理、写代码、写解释时，仍然交给聊天模型或推理模型。

官方也提醒：日常语言里的 System 1 常被理解成容易出错。System One 模型用校准过的概率表达不确定性，目标是让这类快速判断在软件里更可靠。

名字 **Jev** 来自经济学家 William Stanley Jevons。蒸汽机效率提高后，煤炭需求反而上升。TypeSafe 的判断是：智能成本每下降一个数量级，会打开更多自动化场景。

## State in，Typed decisions out

<img src="images/jev_01.jpg" width=80%/>

这张图把 Jev 画成一条从左到右的流水线：左边是杂乱的文档和对话，中间经过漏斗变成 **STATE IN**，进入橙色芯片 **JEV**，右边吐出 **TYPED DECISIONS OUT**。上方三块卡片是发布时被反复引用的三个数字。

图的读法是：先看左边输入有多乱，再看中间 Jev 只做判断，最后看右边答案已经带好类型，代码可以直接用。

### 左边：State in

左边堆着文件和聊天气泡，表示输入是非结构化的：工单、邮件、日志、对话。漏斗把这些材料收成一份 **state**。Jev 读的是这份状态，再按你提出的问题作答。

State 可以是一段字符串，也可以是嵌套 JSON。问题里可以用路径指向某个字段，例如工单正文、客户套餐、退款政策。只放当前问题需要的上下文，判断会更稳。

### 中间：Jev

橙色芯片是模型本身。它理解自然语言，也理解图片。它返回类型化决策和概率，答案空间由你事先用问题类型框定。

多个问题可以放进同一次请求。它们对着同一份 state **并行、独立** 评估。加问题几乎不增加耗时，一个问题的结果也不会变成另一个问题的隐藏上下文。多数调用大约在 100 毫秒量级完成，官方给出的端到端时间大约是 70ms–500ms。

### 右边：Typed decisions out

右边四条输出，正好对应课里的三种问法：

| 图中输出 | 问法 | 代码拿到什么 |
| :--- | :--- | :--- |
| `TRUE 0.94` | Noul | “是”的概率，0 到 1 |
| `ROUTE: BILLING` | Choice | 从你给的标签里选出一个，并带上各标签概率 |
| `SCORE 7/10` | Score | 落在有序量表上的分数（图里用 7/10 做示意） |
| `STOP 0.81` | Noul | 另一个是/否判断，例如“现在该停吗” |

`TRUE 0.94` 的意思是：这件事为真的概率大约是 0.94。代码自己决定阈值，例如 `if noul >= 0.8` 就走某条分支。`ROUTE: BILLING` 是从 `billing`、`technical` 这类标签里选出的结果。`SCORE 7/10` 表示程度；实际 API 里 Score 的刻度由你列出的 levels 决定，从 0 开始编号。`STOP 0.81` 同样是概率，用来决定继续还是停。

因为答案已经带类型，代码可以直接 `if`、排序、加权，再决定执行、人工复核，或升级给更贵的推理模型。

### 上方三块数字

| 图中数字 | 含义 |
| :--- | :--- |
| `13% OF PAID TEAMS IN 24H` | Vercel 公布：Jev 上线后 24 小时内，约 13% 的 AI Gateway 付费团队调用过它。这是试用覆盖，统计的是至少打过一次的团队。 |
| `$0.042 / M INPUT TOKENS` | 标准价：每百万输入 token 0.042 美元。官方 Models 页写明，2026 年 12 月 31 日前 `jev-1.16.0` 有五折，入门价是每百万 0.021 美元；2027 年 1 月 1 日 00:00 UTC 起恢复 0.042。 |
| `OUTPUT FREE` | 输出不计费。Jev 返回的是短的类型化结果，输出 token 免费。 |

计费按输入 token。上下文默认是每次请求 64k、每个问题 32k。生产环境建议钉死版本号，例如 `jev-1.16.0`，避免别名 `jev-latest` 切换后，你调过的概率阈值跟着漂。

## 和聊天模型怎么分工

聊天模型的输出是字符串：回复、代码、解释都可以写。软件要用这些结果，通常还要解析和校验。

Jev 的输出空间事先定好。可能的答案就是你给出的选项、量表或是/否，并附上校准概率。训练方法叫 **RLCD**（Reinforcement Learning for Calibrated Decisions）：概率对着真实结果优化，用来反映不确定性。校准是对一组预测而言的，单条答案仍可能判错。

适合交给 Jev 的，是代码里那些“聪明的 if”：分类、路由、打分、安全检查、判断要不要升级。控制流、确定性规则、副作用留在代码里。宽问题拆成几个窄问题，一次问完，再在代码里组合。

一次典型流程是：

1. 把客户消息、相关订单、政策收成 state。
2. 同时问几个独立问题：有没有要求退款、证据是否指向重复扣款、政策是否支持退款。
3. 用代码里的确定性规则组合答案，再路由去执行或人工复核。

LangChain 里对应的入口是 `TypeSafeClassifier`。它实现 Decisions API，也是一个 `Runnable`，可以 `invoke`、`batch`，并在 LangSmith 里留下决策和 token 用量。

```python
from langchain_core.decisions import Choice, Noul, Score
from langchain_typesafe import TypeSafeClassifier

classifier = TypeSafeClassifier()

response = classifier.invoke({
    "state": "The deploy failed twice and customers are seeing 500s. Can someone look now?",
    "questions": {
        "urgent": Noul(instructions="Does this need attention right now?"),
        "team": Choice(
            instructions="Which team should pick this up?",
            criteria={
                "infra": "Deploys, availability, and on-call incidents.",
                "billing": "Payments, invoices, and subscriptions.",
            },
        ),
        "severity": Score(
            instructions="How severe is the impact?",
            criteria=["Cosmetic.", "Degraded for some users.", "Full outage."],
        ),
    },
})
```

三种问法各自返回什么、阈值怎么读，见下一篇 [Jev's Three Question Types](jev_three_question_types.md)。

更新日期：12/25/2026
