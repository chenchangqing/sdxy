# 用 OPENAI_BASE_URL 接入智谱

## Resources

* [智谱 OpenAI API 兼容](https://docs.bigmodel.cn/cn/guide/develop/openai/introduction)
* [智谱 API Keys](https://bigmodel.cn/usercenter/proj-mgmt/apikeys)
* [LangChain: OpenAI-compatible endpoints](https://docs.langchain.com/oss/python/concepts/providers-and-models#openai-compatible-endpoints)
* [LangChain: Base URL and proxy settings](https://docs.langchain.com/oss/python/langchain/models#base-url-and-proxy-settings)
* [ChatOpenAI](https://docs.langchain.com/oss/python/integrations/chat/openai)
* [GLM Coding Plan 接入端点](https://docs.bigmodel.cn/cn/coding-plan/quick-start)

本机直连 `api.openai.com` 经常失败。智谱提供 OpenAI 兼容接口，所以可以继续用 `ChatOpenAI` / `init_chat_model`，只把请求地址改到智谱。

课程和其他笔记里常见两种写法：

1. 另起 `ZHIPU_API_KEY`，再在代码里手写 `base_url`
2. 改用 `ChatZhipuAI`

这一页写的是第三种：**变量名继续用 `OPENAI_*`，密钥换成智谱 Key，再用 `OPENAI_BASE_URL` 把地址指过去。** 业务代码不用改，OpenAI 和智谱之间只换配置。

## 方案要点

| 配置 | OpenAI | 智谱 |
| --- | --- | --- |
| `OPENAI_API_KEY` | `sk-` 开头的 OpenAI Key | 智谱 Key，一般是 `id.secret`，中间有一个点 |
| `OPENAI_BASE_URL` | 不设，走默认 `https://api.openai.com/v1` | `https://open.bigmodel.cn/api/paas/v4/` |
| `OPENAI_MODEL` | `gpt-...` | `glm-...`，例如 `glm-4.7-flash`、`glm-5.3-flash`、`glm-5.4` |

`ChatOpenAI` 默认读 `OPENAI_API_KEY`。地址按这个顺序取：

1. 代码里显式传入的 `base_url`
2. 环境变量 `OPENAI_API_BASE`
3. 环境变量 `OPENAI_BASE_URL`，由底层 OpenAI SDK 读取

对应关系是：

```mermaid
graph LR
    envFile[".env"] --> chat["ChatOpenAI"]
    chat --> sdk["OpenAI SDK"]
    sdk -->|"未设置 BASE_URL"| openaiApi["api.openai.com"]
    sdk -->|"OPENAI_BASE_URL=智谱地址"| zhipuApi["open.bigmodel.cn"]
```

`ChatOpenAI` 会读取 `OPENAI_BASE_URL`。不设时请求 `api.openai.com`；写成智谱地址后，请求打到 `open.bigmodel.cn`。

所以 `.env` 写好 `OPENAI_API_KEY` 和 `OPENAI_BASE_URL` 后，下面这种调用就会打到智谱：

```python
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(model="glm-4.7-flash")
```

不要把 `/chat/completions` 写进 Base URL。SDK 会自己拼接这个路径。

## 准备密钥

1. 打开 [智谱开放平台](https://bigmodel.cn)
2. 进入 [API Keys](https://bigmodel.cn/usercenter/proj-mgmt/apikeys)
3. 创建并复制 Key
4. 只把 Key 写进 `.env`，不要提交到 Git，也不要写进笔记正文

智谱 Key 和 OpenAI Key 格式不同。OpenAI 通常以 `sk-` 开头；智谱通常是带一个点的 `id.secret`。

## 写 `.env`

项目根目录的 `.env`：

```ini
OPENAI_API_KEY=你的智谱密钥
OPENAI_BASE_URL=https://open.bigmodel.cn/api/paas/v4/
OPENAI_MODEL=glm-4.7-flash
```

如果账户已经开通更新的模型，可以把 `OPENAI_MODEL` 换成 `glm-5.3-flash` 或 `glm-5.4`。模型代码必须是智谱认识的 GLM 名称。地址已经指向智谱时，如果还传 `gpt-...`，接口会返回“模型不存在”。

`.gitignore` 里要有 `.env`。

检查是否读到配置，不要打印密钥原文：

```python
from dotenv import load_dotenv
import os

load_dotenv()
print("API Key 已读取：", "是" if os.getenv("OPENAI_API_KEY") else "否")
print("Base URL：", os.getenv("OPENAI_BASE_URL", "未设置"))
print("模型：", os.getenv("OPENAI_MODEL", "未设置"))
```

正常应看到：

```text
API Key 已读取： 是
Base URL： https://open.bigmodel.cn/api/paas/v4/
模型： glm-4.7-flash
```

## 用 ChatOpenAI 调用

先确保有 `langchain-openai` 和 `python-dotenv`：

```bash
uv add langchain-openai python-dotenv
```

`main.py`：

```python
import os

from dotenv import load_dotenv
from langchain_openai import ChatOpenAI

load_dotenv()

llm = ChatOpenAI(
    model=os.getenv("OPENAI_MODEL", "glm-4.7-flash"),
    temperature=0.01,
)

print(llm.invoke("请用中文简单介绍一下什么是 SaaS 软件。").content)
```

这里没有再写 `api_key` 和 `base_url`。`ChatOpenAI` 会从环境变量读取它们。

也可以显式传入，效果一样：

```python
llm = ChatOpenAI(
    model=os.getenv("OPENAI_MODEL", "glm-4.7-flash"),
    api_key=os.environ["OPENAI_API_KEY"],
    base_url=os.environ["OPENAI_BASE_URL"],
    temperature=0.01,
)
```

`init_chat_model` 同样可以：

```python
from langchain.chat_models import init_chat_model

llm = init_chat_model(
    model=os.getenv("OPENAI_MODEL", "glm-4.7-flash"),
    model_provider="openai",
    temperature=0.01,
    use_responses_api=False,
)
```

`model_provider` 仍然写 `openai`，因为走的是 OpenAI 兼容协议。智谱走 Chat Completions，部分新版本默认会去打 Responses API，所以建议关掉 `use_responses_api`。

## 和另外两种写法的差别

| 写法 | `.env` | 代码 |
| --- | --- | --- |
| `OPENAI_BASE_URL` 方案 | `OPENAI_API_KEY` + `OPENAI_BASE_URL` + GLM 模型名 | 继续 `ChatOpenAI(...)`，不必改构造参数 |
| 单独的智谱变量 | `ZHIPU_API_KEY` 或 `ZHIPUAI_API_KEY` | 必须手写 `api_key=` 和 `base_url=` |
| `ChatZhipuAI` | 通常读 `ZHIPUAI_API_KEY` | 换成社区包里的专用类 |

[Search Agent](../langchain/build_a_search_agent_with_tools.md) 用的是第二种：`.env` 写 `ZHIPU_API_KEY`，`ChatOpenAI` 里写死智谱地址。[Rag](../langchain/rag.md) 用的是 `ChatZhipuAI`。这两种都能通。`OPENAI_BASE_URL` 方案的好处是：原来按 OpenAI 写的 LangChain 代码，切到智谱时主要改 `.env`。

## 接入时要注意的差异

智谱兼容 OpenAI，但不是每一个参数都相同。

### temperature 不能为 0

课程里常见 `ChatOpenAI(temperature=0, model="gpt-5")`。智谱文档写明：`temperature = 0` 这种关闭采样的用法不适用。接到智谱后改成大于 0 的值，例如 `0.01` 或 `0.7`。

### 模型名必须换成 GLM

只改 Key 和 Base URL、模型仍写 `gpt-5` 或 `gpt-6.1-sol`，智谱会报模型不存在。

### 思考内容和专用字段

`ChatOpenAI` 只保证 OpenAI 官方字段。智谱返回的 `reasoning_content` 这类非标准字段，默认不会被完整保留。普通对话读 `response.content` 即可。如果要看思考过程，需要自己处理原始响应，或改用智谱专用集成。

GLM-5.3 / GLM-5.4 系列会强制思考。`reasoning_effort` 只能是 `low`、`high`、`max`，不能传课程里给 GPT 用的 `medium`。Flash 小模型如果只是先验证连通，可以先不传这个参数。

### Coding Plan 要用另一个地址

通用 API：

```text
https://open.bigmodel.cn/api/paas/v4/
```

GLM Coding Plan 的 OpenAI Chat Completions 地址：

```text
https://open.bigmodel.cn/api/coding/paas/v4
```

套餐 Key 和通用 API Key 不通用。用了 Coding 套餐，却仍把 `OPENAI_BASE_URL` 写成通用地址，就走不到套餐额度。

## 切回 OpenAI

1. `OPENAI_API_KEY` 改回 `sk-` 开头的 OpenAI Key
2. `OPENAI_MODEL` 改回 GPT 模型名
3. 删除 `OPENAI_BASE_URL`，或把它留空

代码继续用 `ChatOpenAI`，不用改调用方式。

## 排错

| 现象 | 先检查 |
| --- | --- |
| `401` | Key 是否写成了智谱 Key，有没有多余空格 |
| 模型不存在 | `OPENAI_MODEL` 是否仍是 GPT 名称 |
| 连接被重置 / Connection error | 是否还在请求 `api.openai.com`，也就是 `OPENAI_BASE_URL` 没生效 |
| 参数错误，提到 temperature | 是否还在用 `temperature=0` |
| `该模型始终思考，不支持关闭思考` | GLM-5.3 / 5.4 的 `reasoning_effort` 是否传了 `medium` 这类不支持的值 |
| `429` | 额度、余额或当前模型是否对这个账号开放 |

## 最小验证

```bash
uv run main.py
```

能打印出中文介绍，就说明 Key、Base URL 和模型名这三项已经对齐。

更新日期：12/26/2026
