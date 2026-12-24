# Hybrid RAG

## Resources

* [Retrieval](https://docs.langchain.com/oss/python/deepagents/retrieval)
* [RAG with Deep Agents](https://docs.langchain.com/oss/python/deepagents/rag)

## Hybrid RAG（混合检索增强生成）

<img src="images/deep_agents_01.jpg" width=80%/>

这张图来自 Deep Agents 文档的 [Retrieval](https://docs.langchain.com/oss/python/deepagents/retrieval) 页，画的是 **Hybrid RAG（混合 RAG）** 的控制流。它把 2-Step RAG 的固定检索步骤，和 Agentic RAG 的按需重试结合起来，并在检索之后、生成之后各加一道校验。

绿色框是入口和出口，蓝色框是处理步骤，橙色菱形是判断。整张图的核心是两个环：检索结果不够就改写查询再搜；答案质量不够就换一种做法再搜。只有质量过关，或者已经没有更好的办法，才把当前最好的答案交还给用户。

### 和另外两种 RAG 的位置

官方把 RAG 分成三种架构：

| 架构 | 检索何时发生 | 控制权 | 灵活性 | 延迟 |
| :--- | :--- | :--- | :--- | :--- |
| **2-Step RAG** | 生成之前一定先检索 | 高 | 低 | 快、可预期 |
| **Agentic RAG** | Agent 在推理过程中自己决定何时、如何检索 | 低 | 高 | 不固定 |
| **Hybrid RAG** | 固定流水线之外，再加查询改写、检索校验、答案校验 | 中 | 中 | 不固定 |

2-Step RAG 的路径是 `User Question → Retrieve Relevant Documents → Generate Answer → Return Answer to User`，没有环。Agentic RAG 则把检索做成工具，由 Agent 判断 `Need external info?` 和 `Enough to answer?`。Hybrid RAG 介于两者之间：流程骨架仍由人预先画好，但允许在校验失败时回头重做。

### 图中节点

1. **`User Question`（用户问题）**
   流程入口。用户提出自然语言问题。

2. **`Query Enhancement`（查询增强）**
   检索前先改写问题，提高召回质量。常见做法包括：把含糊的问法写清楚、生成多种问法、补上对话里省略的上下文。

3. **`Retrieve Documents`（检索文档）**
   用增强后的查询去知识库取相关文档。这一步对应普通 RAG 里的 retriever。

4. **`Sufficient Info?`（信息是否足够）**
   第一道校验，检查检索结果是否相关、是否足以回答问题。
   * **Yes**：进入 `Generate Answer`。
   * **No**：进入 `Refine Query`，改写查询后回到 `Retrieve Documents`。这是图上方那条从左到右的回环。

5. **`Generate Answer`（生成答案）**
   根据当前检索到的文档生成回答。此时答案还没有交给用户。

6. **`Answer Quality OK?`（答案质量是否合格）**
   第二道校验，检查答案是否准确、完整，是否和源文档一致。
   * **Yes**：进入 `Return Best Answer`。
   * **No**：进入 `Try Different Approach?`，决定还要不要再试。

7. **`Try Different Approach?`（是否换一种做法）**
   质量不合格时的分支。
   * **Yes**：进入 `Refine Query`，换查询或换检索策略后再搜。
   * **No**：不再重试，进入 `Return Best Answer`，把目前最好的一版交出去。

8. **`Refine Query`（改写查询）**
   两条失败路径的汇合点：检索信息不够，或答案质量不够且决定再试。改写之后回到 `Retrieve Documents`，开始下一轮检索。

9. **`Return Best Answer` → `Return to User`**
   出口。质量合格，或已经决定停止重试时，把当前最好的答案返回给用户。

### 两条回环

**检索环（信息不够）**

```text
Retrieve Documents → Sufficient Info? --No--> Refine Query → Retrieve Documents
```

检索结果撑不起回答时，系统先改查询，再搜一轮。这一环只处理“材料够不够”，还不涉及生成。

**生成环（答案不合格）**

```text
Generate Answer → Answer Quality OK? --No--> Try Different Approach? --Yes--> Refine Query → Retrieve Documents
```

答案已经写出来，但校验没过。如果还有别的检索策略可试，就改写查询，从检索重新走一遍。如果没有更好的办法，就停止循环，返回当前最好的答案。

`Answer Quality OK?` 的 Yes，以及 `Try Different Approach?` 的 No，都会汇到 `Return Best Answer`。图上唯一回到用户的路径是 `Return Best Answer → Return to User`。

### Mermaid 还原

```mermaid
graph TB
    A[User Question] --> B[Query Enhancement]
    B --> C[Retrieve Documents]
    C --> D{Sufficient Info?}
    D -- No --> E[Refine Query]
    E --> C
    D -- Yes --> F[Generate Answer]
    F --> G{Answer Quality OK?}
    G -- No --> H{Try Different Approach?}
    H -- Yes --> E
    H -- No --> I[Return Best Answer]
    G -- Yes --> I
    I --> J[Return to User]
```

### 适合什么场景

官方列出三类适合 Hybrid RAG 的情况：

* 问题含糊、信息不全，需要先改写查询再检索。
* 答案必须经过校验或质量控制，不能把第一次生成直接交给用户。
* 工作流涉及多个数据源，或需要多轮检索、逐步收窄。

Deep Agents 做这类流程时，可以用检索工具、文件系统、子 Agent 和 grading rubric。例如先检索证据并起草答案，再由配置了 `RubricMiddleware` 的 grader 检查答案是否 grounded 在检索材料上，不通过就改写，直到 rubric 通过或达到迭代上限。这对应图里的 `Answer Quality OK?` 和后面的重试分支。
