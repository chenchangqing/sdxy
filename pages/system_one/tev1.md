# Tev1

## Resources

* [Ollama: tev1](https://ollama.com/library/tev1)
* [Ollama blog: decision models](https://ollama.com/blog/ollama-now-supports-decision-models)
* [Together AI: How to train your own Jev](https://www.together.ai/blog/how-to-train-your-own-jev)
* [GitHub: togethercomputer/tev1](https://github.com/togethercomputer/tev1)
* [Hugging Face: Tev1-4B-experimental](https://huggingface.co/togethercomputer/Tev1-4B-experimental)
* [Hugging Face: Tev1-0.8B-experimental](https://huggingface.co/togethercomputer/Tev1-0.8B-experimental)
* [Introduction to Jev](introduction_to_jev.md)
* [TypeSafe](typesafe.md)
* [Jev's Three Question Types](jev_three_question_types.md)
* [jes](jes.md)
* [Use Ollama](../langchain/use_ollama.md)
* [工程分支 project/system-one-models](https://gitee.com/learnany/langchain/tree/project/system-one-models)
* [提交 049de23](https://gitee.com/learnany/langchain/commit/049de231e90be99e295558a139957ae4d27bb872)

**Tev1** 是 Together AI 做的开源决策模型，用来在本机跑和 Jev 同类的判断：读一份 **state**，回答一组带类型的 **questions**，返回概率和选项。它从 Qwen3.5 微调而来，有 **4B** 和 **0.8B** 两个尺寸。4B 更准，0.8B 下载大约 812MB，适合内存紧的机器。

托管 Jev 走 TypeSafe 云端，需要 `TYPESAFE_API_KEY`。Tev1 走本机 Ollama，同一套 System One 请求形状：`POST /v1/systemone`。LangChain 里仍然用 `TypeSafeClassifier`，只是把 `base_url` 指到本机。概念见 [Introduction to Jev](introduction_to_jev.md)，三种问法见 [Jev's Three Question Types](jev_three_question_types.md)。Ollama 的安装和启停见 [Use Ollama](../langchain/use_ollama.md)。

官方页写明：Tev1 需要 **Ollama 0.35 或更新**。这台机器当时是 `0.40.25`。决策模型走 `/v1/systemone`。普通聊天接口里，Tev1 容易改写成散文，不要用 `ollama run` 来做分类。

## 两个尺寸

打开 [Ollama: tev1](https://ollama.com/library/tev1) 能看到标签：

| 标签 | 大约体积 | 说明 |
| :--- | :--- | :--- |
| `tev1:4b` | 4.4GB–4.6GB | 4B，页面上的 `latest` |
| `tev1:latest` | 4.4GB–4.6GB | 和 4B 同一档 |
| `tev1:0.8b` | 834MB–1.5GB | 更小、更快，准确率低于 4B |

课里拉的是 4B：

```bash
ollama pull tev1:4b
```

更小的模型：

```bash
ollama pull tev1:0.8b
```

拉完后看本机实际名字：

```bash
ollama list
```

这台机器当时的结果是：

```text
NAME       ID              SIZE      MODIFIED
tev1:4b    4d24c6f6d61a    4.4 GB    ...
```

代码里的 `model` 必须和 `ollama list` 里的名字一致。官方示例常写 `tev1`，表示 4B。本机如果只列出 `tev1:4b`，请求里就要写 `tev1:4b`。写错名字时，Ollama 会回 `404`，正文类似 `model 'tev1' not found`。

`ollama show tev1:4b` 能看到它是决策模型：`Capabilities` 里有 `decision`，上下文实际按大约 2048 token 在跑。输入要短。官方提醒：每个问题都会带上完整 state 和问题集，最长训练样本大约 1500 token。

## 本机端口

Ollama 默认 HTTP API 在 **11434**。LangChain 和 curl 都打：

```text
http://localhost:11434
```

`TypeSafeClassifier` 会在这个根地址下面请求 `/v1/systemone`。

自己核对端口：

```bash
echo $OLLAMA_HOST
lsof -nP -iTCP -sTCP:LISTEN | grep ollama
curl http://127.0.0.1:11434/api/version
```

* `OLLAMA_HOST` 没设置时，就是 `11434`。如果改成了 `127.0.0.1:11435` 这类值，代码里的 `base_url` 要跟着改。
* `lsof` 里应能看到 `ollama` 在听 `127.0.0.1:11434`。旁边如果还有一个随机端口，那是模型 runner 的内部端口，脚本不要用它。
* `curl` 能返回版本号，说明服务已经起来。

Ollama 没在跑时，先打开应用，或执行 `ollama serve` / `brew services start ollama`。

## 用 curl 打一次

```bash
curl http://localhost:11434/v1/systemone \
  -H "Content-Type: application/json" \
  -d '{
    "model": "tev1:4b",
    "state": "The deploy failed twice and customers are seeing 500s. Can someone look now?",
    "questions": {
      "urgent": {
        "type": "noul",
        "instructions": "Does this message need attention right now?"
      }
    }
  }'
```

成功时响应里有 `model`、`answers.urgent.noul` 和 `usage`。`noul` 是“是”的概率，0 到 1。

官方 TypeSafe SDK 也可以指到本机。SDK 要求有 API key，Ollama 会忽略它，所以写成 `ollama` 即可：

```bash
export TYPESAFE_BASE_URL=http://localhost:11434
export TYPESAFE_API_KEY=ollama
export TYPESAFE_DEFAULT_MODEL=tev1:4b
```

## 课里的代码

`01_hello_jev.py` 问一件事：这条消息现在要不要处理。Noul 返回概率，代码用 `0.8` 做阈值。

```python
"""01 · One yes/no question. Jev returns a probability.

Needs TYPESAFE_API_KEY for managed Jev, or `ollama pull tev1:4b` for local.
"""

import time

from dotenv import load_dotenv
from langchain_typesafe import Noul, TypeSafeClassifier

load_dotenv()

# Managed Jev:
# classifier = TypeSafeClassifier()

# Local Jev on Ollama. Same class, same API.
classifier = TypeSafeClassifier(
    base_url="http://localhost:11434", model="tev1:4b", api_key="ollama"
)


# The key ("urgent") is how you read the answer back.
QUESTIONS = {
    "urgent": Noul(instructions="Does this message need attention right now?"),
}

STATE = "The deploy failed twice and customers are seeing 500s. Can someone look now?"

start = time.perf_counter()
response = classifier.invoke({"state": STATE, "questions": QUESTIONS})
elapsed_ms = (time.perf_counter() - start) * 1000

urgency = response.nouls["urgent"].noul

print(f"model:    {response.model}")
print(f"urgent:   {urgency:.3f}  (probability the answer is yes)")
print(f"latency:  {elapsed_ms:.0f} ms")

# Plain code branches on the number. No parsing.
if urgency >= 0.8:
    print("→ paging the on-call engineer")
else:
    print("→ Open regular Support ticket")
```

本机跑通时的输出类似：

```text
model:    tev1:4b
urgent:   0.976  (probability the answer is yes)
latency:  16 ms
→ paging the on-call engineer
```

具体数字会随模型和机器变化。`0.976 >= 0.8`，所以走呼叫值班。阈值是代码自己定的，模型只给概率。

走托管 Jev 时，把上面本地那三行注释掉，改回 `classifier = TypeSafeClassifier()`，并在环境或 `.env` 里放 `TYPESAFE_API_KEY`。密钥不要写进笔记或提交到仓库。

## 使用时注意

* 用 `/v1/systemone`，不要用普通 chat。
* 一次请求可以问 1 到 64 个问题。Choice 和 Score 的选项数官方写的是 2 到 26；Tev1 训练时是 2 到 24，尽量待在这个范围。
* 选项可能都不合适时，加一个 `none` 或 `other`。
* 它可以判错。高风险决定不要只靠这一次分类。
* Together AI 还没有充分测过 prompt injection、非英语、校准，以及和训练数据差很远的输入。
* 请求体上限 64 KiB。

Ollama 上的公开评测（Bespoke Labs 13 个带人工标签的数据集，共 3880 次判断）里，Tev1 4B 平均准确率 73.3%，0.8B 是 63.5%，同表里的 Jev 1.13 是 76.0%。这是对照数字，用来知道本机模型和托管 Jev 不是同一档。

## 本次会话问题

### 1. 托管 Jev 缺少 API key

第一次直接跑：

```python
classifier = TypeSafeClassifier()
```

报错：

```text
pydantic_core._pydantic_core.ValidationError: 1 validation error for TypeSafeClassifier
api_key
  Value error, TypeSafe API key is required. Pass `api_key` or set `TYPESAFE_API_KEY`.
```

`TypeSafeClassifier()` 默认打 `https://api.typesafe.ai`，会读 `TYPESAFE_API_KEY`。当时 `.env` 里没有这个变量。

处理：本机练习改走 Ollama，传入 `base_url`、`model` 和 `api_key="ollama"`。如果要走托管 Jev，就在 `.env` 里设置 `TYPESAFE_API_KEY`。

### 2. 模型名写成 `tev1`，本机实际是 `tev1:4b`

改成本地调用后，脚本写成：

```python
classifier = TypeSafeClassifier(
    base_url="http://localhost:11434", model="tev1", api_key="ollama"
)
```

报错：

```text
langchain_typesafe.client.TypeSafeNotFoundError: POST http://localhost:11434/v1/systemone: 404 Not Found
```

当时 Ollama 已经在跑，`/v1/systemone` 这个路径也在。404 来自模型名：`ollama list` 只有 `tev1:4b`。用 curl 对照：

```text
model: tev1     → {"error":"model 'tev1' not found"}  HTTP 404
model: tev1:4b  → HTTP 200，返回 noul
```

处理：`model` 改成 `ollama list` 里的 `tev1:4b`。拉模型用用户指定的命令：

```bash
ollama pull tev1:4b
```

### 3. `11434` 这个端口从哪里看

`base_url="http://localhost:11434"` 里的端口是 Ollama 本地 HTTP API 的默认端口。

查看方法：

1. `echo $OLLAMA_HOST`：没设置就是 11434。
2. `lsof -nP -iTCP -sTCP:LISTEN | grep ollama`：看 `ollama serve` 实际在听哪个端口。
3. `curl http://127.0.0.1:11434/api/version`：能返回版本号就说明端口对了。

这台机器当时 `OLLAMA_HOST` 未设置，`ollama serve` 监听 `127.0.0.1:11434`。

## 工程代码

- 远程分支：https://gitee.com/learnany/langchain/tree/project/system-one-models
- 提交记录：https://gitee.com/learnany/langchain/commit/049de231e90be99e295558a139957ae4d27bb872

更新日期：12/25/2026
