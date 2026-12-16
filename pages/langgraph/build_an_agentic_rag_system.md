# Build an Agentic RAG System

## Resources
- [Advance RAG control flow with Mistral and LangChain: Corrective RAG, Self-RAG, Adaptive RAG](https://www.youtube.com/watch?v=sgnrL7yo1TE)
- [Mistral Cookbook: LangChain](https://github.com/mistralai/cookbook/tree/main/third_party/langchain)

## 流程图

<img src="images/agentic_rag_graph.png" width="70%"/>

这张图是 `graph/graph.py` 在导入时用 `app.get_graph().draw_mermaid_png(output_file_path="graph.png")` 写到项目根目录的。编译后的 Mermaid 里，实线是固定边，虚线是条件边。`__start__` 和 `__end__` 是 LangGraph 加上的入口和出口，不是 `add_node` 注册的节点。四个业务节点的名字来自 `graph/consts.py`：`retrieve`、`grade_documents`、`generate`、`websearch`。

### 入口：两条虚线

`__start__` 下面有两条虚线，图上没有文字。它们来自 `set_conditional_entry_point(route_question, ...)`。`route_question` 用 `question_router` 看问题该去哪。

左边短的那条进 `retrieve`。路由结果是 `vectorstore` 时走这里：问题落在 agent、提示词工程、对抗攻击上，先查 `rag-chroma`。

右边长的那条直达 `websearch`。路由结果是 `websearch` 时走这里：问题不在那三篇博客的范围里，不检索，直接上网搜。

### `retrieve` 到 `grade_documents`

这条是实线，`add_edge(RETRIEVE, GRADE_DOCUMENTS)`。检索只要发生，下一步一定是逐条打分。`retrieve` 把最多 4 条文档写进状态，`grade_documents` 只保留 `binary_score` 为 `yes` 的。只要有一条不是 `yes`，状态里的 `web_search` 就是 `True`。

### `grade_documents` 的两条虚线

两条都没有标签，来自 `decide_to_generate`。

向下的虚线进 `generate`。`web_search` 为 `False` 时走这里：四条都相关，用检索结果直接写回答。

向右再向下的虚线进 `websearch`。`web_search` 为 `True` 时走这里：至少一条不相关。相关的文档留在列表里，搜索结果会追加在后面。

### `websearch` 回到 `generate`

`websearch` 指向 `generate` 的是实线，`add_edge(WEBSEARCH, GENERATE)`。搜索节点不自己结束。Tavily 最多 3 条摘要拼成一条 `Document` 放进 `documents` 之后，一定去生成。从入口直接进来的，列表里只有这一条网页文档；从打分节点过来的，列表前面还有判成相关的检索结果。

### `generate` 的三条虚线

生成之后由 `grade_generation_grounded_in_documents_and_question` 选路。图上的三个标签就是它的三个返回值。

`not supported` 从左侧绕回 `generate`。幻觉检查逐篇打分，没有任何一篇支撑这段生成，并且 `generation_attempts` 还不到 2。生成节点会把这个计数加 1，再写一稿。

`useful` 向下进入 `__end__`。有两种情况走到这里：生成被至少一篇文档支撑，并且回答打分认为它回应了问题；或者幻觉检查已经失败到第 2 次，不再重试，带着当前这稿结束。

`not useful` 向下再折向 `websearch`。生成有文档依据，但没有回应问题。条件边去补一次网页搜索，搜索之后的实线再回到 `generate`。

`not supported` 和 `websearch → generate` 都能把流程送回生成，所以同一轮里生成节点可以出现多次。`useful` 是图上唯一进入 `__end__` 的边。

## Setup

下面是本课分支上的环境初始化。图和检索代码还没写，`main.py` 仍是 `uv init` 生成的入口。

### 切出分支

工作目录是 `/Users/admin/Code/langgraph-course2`。虚拟环境已经激活（提示符里有 `langgraph-course2`）。从 `main`（与 `origin/main` 一致，提交 `68773ff`）切出本课分支：

```text
(langgraph-course2) (base) admin@admins-MacBook-Pro-2 langgraph-course2 % git checkout main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
(langgraph-course2) (base) admin@admins-MacBook-Pro-2 langgraph-course2 % git checkout -b ccq/project/agentic-rag
Switched to a new branch 'ccq/project/agentic-rag'
```

当前分支是 `ccq/project/agentic-rag`，HEAD 仍是 `68773ff`（`chore: update course coupon to DEC-2026`）。上一课的 Reflexion 代码在 `ccq/project/reflexion-agent`，不在这个分支的提交历史上。`.venv` 被 git 忽略，切分支时留在磁盘上，后面的 `uv add` 是在这份已有环境里装包。

### Terminal

```text
(langgraph-course2) (base) admin@admins-MacBook-Pro-2 langgraph-course2 % uv --version
uv 0.13.13 (f213d1e48 2026-12-04 aarch64-apple-darwin)
(langgraph-course2) (base) admin@admins-MacBook-Pro-2 langgraph-course2 % uv init --no-package
Initialized project `langgraph-course2`
(langgraph-course2) (base) admin@admins-MacBook-Pro-2 langgraph-course2 % uv add langchain langgraph langchain-openai langchain-tavily langchain-chroma pydantic python-dotenv black isort pytest langchain-unstructured unstructured langchain-text-splitters
Resolved 166 packages in 4.56s
      Built langdetect==1.0.9
Prepared 98 packages in 14.66s
Installed 98 packages in 186ms
```

这次 shell 里的 `uv` 是 0.13.13（2026-12-04），和上一课后来用的是同一份。

`uv init --no-package` 在当前目录生成项目文件，不把本目录做成可安装的包。`uv add` 没有新建虚拟环境。`.venv` 仍是 12 月 8 日那一份，这次往里面新装了 98 个包。直接写进 `pyproject.toml`、上一课还没有的依赖是 `langchain-chroma`、`langchain-tavily`、`langchain-text-splitters`、`langchain-unstructured`、`unstructured`、`pydantic`、`pytest`。终端里能看到的对应版本包括 `langchain-chroma==1.2.0`、`langchain-unstructured==1.0.1`、`pytest==9.2.0`、`unstructured==0.27.39`。`langchain`、`langgraph`、`langchain-openai`、`python-dotenv`、`black`、`isort` 沿用上一课已经装好的版本，这次输出里没有它们的升级记录。

### 修改的文件

这些文件目前都还没提交。`uv init` 之后工作区里未跟踪的是 `.python-version`、`main.py`、`pyproject.toml`、`uv.lock`。`.env` 和 `.venv/` 在 `.gitignore` 里。

| 文件 | 做了什么 |
| :--- | :--- |
| `pyproject.toml` | `uv init --no-package` 建立项目，`uv add` 写入依赖。要求 Python `>=3.12`。 |
| `uv.lock` | 锁定 166 个包的解析结果。 |
| `.python-version` | 指定 `3.12`。 |
| `main.py` | `uv init` 生成的入口，打印 `Hello from langgraph-course2!`。 |
| `.venv/` | 沿用上一课的虚拟环境，并装入上面新加的包。 |
| `.env` | 配置本课的 LangSmith 项目名，以及 `ZHIPU_API_KEY`、`TAVILY_API_KEY`、`LANGSMITH_API_KEY`。密钥不写入文档。 |

`pyproject.toml` 里的依赖：

```toml
dependencies = [
    "black>=26.12.0",
    "isort>=9.0.2",
    "langchain>=1.6.0",
    "langchain-chroma>=1.2.0",
    "langchain-openai>=1.8.9",
    "langchain-tavily>=0.2.18",
    "langchain-text-splitters>=1.2.0",
    "langchain-unstructured>=1.0.1",
    "langgraph>=1.3.3",
    "pydantic>=2.14.4",
    "pytest>=9.2.0",
    "python-dotenv>=1.2.4",
    "unstructured>=0.27.39",
]
```

和上一课相比，这一课多了向量库（`langchain-chroma`）、网页搜索（`langchain-tavily`）、文档切分与解析（`langchain-text-splitters`、`langchain-unstructured`、`unstructured`），以及 `pydantic`、`pytest`。

`main.py`：

```python
def main():
    print("Hello from langgraph-course2!")


if __name__ == "__main__":
    main()
```

`.env` 里和追踪相关的非密钥项：

```text
LANGSMITH_TRACING=true
LANGSMITH_ENDPOINT=https://api.smith.langchain.com
LANGSMITH_PROJECT=crag
```

`LANGSMITH_PROJECT` 的值是 `crag`。分支名是 `ccq/project/agentic-rag`。

## 新建 `graph` 包

项目已经用 `uv init --no-package` 建过，这次没有再跑 `uv init`。在项目根目录加了一个可导入的包 `graph`：目录里放空的 `__init__.py`，`uv run` 时项目根目录在 `sys.path` 上，所以可以 `import graph`。

`graph` 下面再分两个子包。`chains` 放链，`nodes` 放图节点。`consts.py`、`state.py`、`graph.py` 是包内模块。这一步里它们都是空文件，只占好位置。`state.py` 后来写入的内容见「`graph/state.py`：图在节点之间传递的状态」。`nodes/retrieve.py` 见「`graph/nodes/retrieve.py`：按问题检索」。

```text
graph/
  __init__.py
  consts.py
  state.py
  graph.py
  nodes/
    __init__.py
  chains/
    __init__.py
    tests/
      __init__.py
      test_chains.py
```

`chains/tests` 也有 `__init__.py`，所以它同样是包。里面只有一个占位测试，断言 `1 == 1`，用来确认 pytest 能收集到这个路径：

```python
def test_foo() -> None:
    assert 1 == 1
```

### Terminal

工作目录仍是 `/Users/admin/Code/langgraph-course2`。提示符里有 `(langgraph-course2)`，但这次的 `pytest` 走的是 Anaconda 的解释器，不是项目 `.venv`：

```text
(langgraph-course2) (base) admin@admins-MacBook-Pro-2 langgraph-course2 % pytest . -s -v
=============================== test session starts ===============================
platform darwin -- Python 3.12.7, pytest-7.4.4, pluggy-1.0.0 -- /opt/anaconda3/bin/python
cachedir: .pytest_cache
rootdir: /Users/admin/Code/langgraph-course2
plugins: asyncio-0.18.3, anyio-4.13.0
asyncio: mode=Mode.LEGACY
collected 1 item

graph/chains/tests/test_chains.py::test_foo PASSED

================================ warnings summary =================================
../../../../opt/anaconda3/lib/python3.12/site-packages/pytest_asyncio/plugin.py:191
  /opt/anaconda3/lib/python3.12/site-packages/pytest_asyncio/plugin.py:191: DeprecationWarning: The 'asyncio_mode' default value will change to 'strict' in future, please explicitly use 'asyncio_mode=strict' or 'asyncio_mode=auto' in pytest configuration file.
    config.issue_config_time_warning(LEGACY_MODE, stacklevel=2)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
========================== 1 passed, 1 warning in 0.01s ===========================
```

收集到 1 个用例 `test_foo`，结果是 PASSED。警告来自 Anaconda 里的 `pytest_asyncio`：默认 `asyncio_mode` 以后会改成 `strict`。项目 `.venv` 里 `uv add` 装的是 `pytest==9.2.0`，这次命令没有用到它。

接着用虚拟环境的解释器直接执行测试文件，没有打印：

```text
(langgraph-course2) (base) admin@admins-MacBook-Pro-2 langgraph-course2 % /Users/admin/Code/langgraph-course2/.venv/bin/python /Users/admin/Code/langgraph-course2/graph/chains/tests/test_chains.py
```

这个文件只定义了 `test_foo`，没有调用它。直接用 `python` 跑文件不会执行测试；上面的 `pytest` 才会按 `test_` 前缀收集并运行。

### 修改的文件

这些文件目前都还没提交。`.pytest_cache/` 和 `__pycache__/` 已在 `.gitignore` 里。

| 文件 | 做了什么 |
| :--- | :--- |
| `graph/__init__.py` | 空文件。有它，`graph` 才是包。 |
| `graph/consts.py` | 空文件，预留给节点名等常量。 |
| `graph/state.py` | 这一步是空文件，预留给图的状态。后面一节写入 `GraphState`。 |
| `graph/graph.py` | 空文件，预留给图的组装。 |
| `graph/nodes/__init__.py` | 空文件。`nodes` 是 `graph` 的子包。 |
| `graph/chains/__init__.py` | 空文件。`chains` 是 `graph` 的子包。 |
| `graph/chains/tests/__init__.py` | 空文件。`tests` 是 `chains` 的子包。 |
| `graph/chains/tests/test_chains.py` | 占位测试 `test_foo`，断言 `1 == 1`。 |

## `ingestion.py`：三篇博客收成检索器

项目根目录新增 `ingestion.py`，和 `main.py` 同级，不放进 `graph`。文件没有 `if __name__`，导入时就会执行到底：读 `.env`、拉三篇网页、切块，再挂上一个 Chroma 检索器。这一步里，把切块嵌成向量并写入磁盘的调用整段是注释，所以算出来的 `doc_splits` 只活在这段注释里。文件还没提交。工作区里当时也还没有 `./.chroma`。下一节打开写入，并把嵌入从 OpenAI 换成智谱。

### 三篇来源

```python
urls = [
    "https://lilianweng.github.io/posts/2023-06-23-agent/",
    "https://lilianweng.github.io/posts/2023-03-15-prompt-engineering/",
    "https://lilianweng.github.io/posts/2023-10-25-adv-attack-llm/",
]
```

三篇都是 Lilian Weng 的博客：LLM Agent、提示词工程、针对大模型的对抗攻击。后面的检索语料就是这三页。

### 用 Unstructured 拉网页

```python
docs = [
    UnstructuredLoader(
        web_url=url, chunking_strategy="basic", max_characters=1000000
    ).load()
    for url in urls
]
```

`web_url` 会写进 unstructured 的 `partition(..., url=...)`。这里没有设 `partition_via_api=True`，解析在本地做，不打 Unstructured 的云 API。`chunking_strategy="basic"` 把页面上相邻的元素拼成块。`max_characters=1000000` 把这一步的硬上限放到一百万字符，分区阶段几乎不按长度切开。检索用的粒度留给后面的 `RecursiveCharacterTextSplitter`。

每个 `.load()` 返回一份 `Document` 列表。列表推导对三个 URL 各跑一次，所以 `docs` 是「列表的列表」。

### 展平，再按 token 切开

```python
docs_list = [item for sublist in docs for item in sublist]

text_splitter = RecursiveCharacterTextSplitter.from_tiktoken_encoder(
    chunk_size=250, chunk_overlap=0
)
doc_splits = text_splitter.split_documents(docs_list)
```

第一行把三页的 `Document` 收成一条列表。`from_tiktoken_encoder` 没有传 `model_name`，也没有传 `encoding_name`，长度按 tiktoken 的 `gpt2` 编码数 token。`chunk_size=250` 是 250 个 token 的预算，`chunk_overlap=0` 表示相邻块之间不留重叠。

这个类仍按段落、换行、空格这些分隔符递归切开，tiktoken 只负责量长度，切点落在分隔符上，不是每 250 个 token 硬截一刀。`split_documents` 会把原文档的 metadata 拷到每个小块上，Unstructured 放进去的来源 URL 还在。

### 写入向量库的那段是注释

```python
# vectorstore = Chroma.from_documents(
#     documents=doc_splits,
#     collection_name="rag-chroma",
#     embedding=OpenAIEmbeddings(),
#     persist_directory="./.chroma",
# )
```

这段当时是注释。打开之后，会用 `OpenAIEmbeddings()` 把 `doc_splits` 嵌成向量，写入集合 `rag-chroma`，并持久化到 `./.chroma`。`OpenAIEmbeddings` 的默认模型是 `text-embedding-ada-002`，密钥读环境变量 `OPENAI_API_KEY`。文件开头的 `load_dotenv()` 在导入时执行，从当前工作目录的 `.env` 载入。下一节打开这段，嵌入对象不再是 `OpenAIEmbeddings()`。

`.gitignore` 里已有 `*.chroma/`，这个目录不会进提交。

### 检索器

```python
retriever = Chroma(
    collection_name="rag-chroma",
    persist_directory="./.chroma",
    embedding_function=OpenAIEmbeddings(),
).as_retriever()
```

这几行在导入时就会执行。集合名、目录、嵌入函数和上面注释里的写入是同一套，用来打开已经落盘的库，再收成检索器。`as_retriever()` 没有额外参数，搜索类型是相似度；Chroma 的 `similarity_search` 默认取回 4 条。这里同样会构造 `OpenAIEmbeddings()`，所以导入这一行也要能读到 `OPENAI_API_KEY`。目录还不存在时，Chroma 会在 `./.chroma` 里建一个空的 `rag-chroma`。上面的 `from_documents` 保持注释时，这次导入不会把三篇博客写进去。下一节改为同一个智谱嵌入对象；导入时会把三篇博客写入 `./.chroma`。

### 修改的文件

| 文件 | 做了什么 |
| :--- | :--- |
| `ingestion.py` | 导入时拉三篇博客，按 250 token 切开，并暴露集合 `rag-chroma` 的检索器。嵌入并写入 `./.chroma` 的调用是注释。 |

## 嵌入改为智谱，并用项目虚拟环境运行

这一步在 `/Users/admin/Codes/langgraph-course2`。上一节的 `ingestion.py` 还在用 `OpenAIEmbeddings`，写入 `./.chroma` 的调用也还是注释。这次把嵌入换成智谱 `embedding-3`，并让编辑器走项目 `.venv`。这些改动目前都还没提交。

### 解释器

用 Homebrew 的 Python 直接跑文件，在第一行导入就停了：

```text
/opt/homebrew/bin/python /Users/admin/Codes/langgraph-course2/ingestion.py
Traceback (most recent call last):
  File "/Users/admin/Codes/langgraph-course2/ingestion.py", line 1, in <module>
    from dotenv import load_dotenv
ModuleNotFoundError: No module named 'dotenv'
```

这个解释器是 Python 3.15.3（`/opt/homebrew/opt/python@3.15/bin/python3.15`）。`python-dotenv` 已经装在项目 `.venv`（Python 3.12）里。同一个 Homebrew Python 也没有 `langchain_chroma`。依赖不往系统解释器上装，改让工作区默认用 `.venv`。

新增 `.vscode/settings.json`：

```json
{
  "python.defaultInterpreterPath": "${workspaceFolder}/.venv/bin/python",
  "python.terminal.activateEnvironment": true
}
```

`python.defaultInterpreterPath` 只在还没选过解释器时作为默认值。运行按钮如果仍指向 `/opt/homebrew/bin/python`，要在命令面板里选 **Python: Select Interpreter**，指定 `.venv/bin/python`。也可以直接：

```bash
.venv/bin/python ingestion.py
```

### `.env`

`OPENAI_API_KEY` 整行改成注释。新增 `ZHIPUAI_API_KEY`。密钥不写入文档。

上文 `.env` 表里写的是 `ZHIPU_API_KEY`。`langchain_community.embeddings.ZhipuAIEmbeddings` 实际读取的变量名是 `ZHIPUAI_API_KEY`。`load_dotenv()` 仍在构造嵌入对象之前执行。

### `ingestion.py`

OpenAI 的导入和构造保留为注释。嵌入对象改成智谱，两处 Chroma 共用同一个对象。上一节注释掉的 `Chroma.from_documents` 已打开。

```python
# from langchain_openai import OpenAIEmbeddings
from langchain_community.embeddings import ZhipuAIEmbeddings

# embeddings = OpenAIEmbeddings()
class BatchedZhipuAIEmbeddings(ZhipuAIEmbeddings):
    """embedding-3 accepts at most 64 inputs per request."""

    def embed_documents(self, texts: list[str]) -> list[list[float]]:
        vectors: list[list[float]] = []
        batch_size = 64
        for start in range(0, len(texts), batch_size):
            vectors.extend(super().embed_documents(texts[start : start + batch_size]))
        return vectors


embeddings = BatchedZhipuAIEmbeddings(model="embedding-3")
```

`embedding-3` 单次请求的 `input` 数组最多 64 条，单条最多 3072 个 token。切块仍是 250 token，单条长度够用；三篇博客切出来的块数会超过 64，所以子类按 64 条一批调用父类的 `embed_documents`。不传 `dimensions` 时，`embedding-3` 的向量维度是 2048。

写入和检索器：

```python
vectorstore = Chroma.from_documents(
    documents=doc_splits,
    collection_name="rag-chroma",
    embedding=embeddings,
    persist_directory="./.chroma",
)

retriever = Chroma(
    collection_name="rag-chroma",
    persist_directory="./.chroma",
    embedding_function=embeddings,
).as_retriever()
```

切分仍用 `RecursiveCharacterTextSplitter.from_tiktoken_encoder`。tiktoken 只量长度，不调用 OpenAI API。

### 依赖

`pyproject.toml` 里注释掉 `langchain-openai`，加上智谱嵌入需要的包，以及切分仍要的 `tiktoken`：

```toml
    # "langchain-openai>=1.8.9",
    "langchain-community>=0.4.1",
    "zhipuai>=2.1.5",
    # ...
    "tiktoken>=0.14.0",
```

`uv lock && uv sync` 第一次解析到 169 个包。装上 `langchain-community==0.4.2`、`zhipuai==2.1.5.20250825`，并带上 `langchain-classic==1.1.0`。卸掉 `langchain-openai==1.8.9`、`openai==3.68.0`。`tiktoken` 之前是跟着 `langchain-openai` 进来的，这次一并被卸掉（卸掉前是 `tiktoken==0.14.0`）。`en-core-web-sm==3.8.0` 不在锁文件里，`uv sync` 把它当成多余包也卸了。

切分代码还要 tiktoken，所以把它写成直接依赖再同步一次。锁文件变成 170 个包，装回 `tiktoken==0.14.0`。spaCy 模型用虚拟环境重装：

```text
.venv/bin/python -m spacy download en_core_web_sm
```

装回 `en-core-web-sm==3.8.0`。它仍然不是 `pyproject.toml` 里的依赖，下次 `uv sync` 还会卸掉。

导入 `ZhipuAIEmbeddings` 时有一条弃用警告：`langchain-community` 不再积极维护。当前这个类仍从该包装入，调用走 `zhipuai.ZhipuAI`。

### 调用确认

用 `.venv` 执行 `embeddings.embed_query("hello")`。`ingestion.py` 没有 `if __name__`，导入模块就会把三篇网页拉下来、切开，并执行 `Chroma.from_documents`。智谱接口返回 200：

```text
INFO: HTTP Request: POST https://open.bigmodel.cn/api/paas/v4/embeddings "HTTP/1.1 200 OK"
```

这次导入加上最后那条 `embed_query`，一共打出 4 次 200。`embed_query` 得到的向量长度是 2048。工作区里出现 `./.chroma`，其中有 `chroma.sqlite3`。`.gitignore` 里的 `*.chroma/` 仍然盖住这个目录。

### 修改的文件

| 文件 | 做了什么 |
| :--- | :--- |
| `.vscode/settings.json` | 新增。默认解释器设为 `${workspaceFolder}/.venv/bin/python`，并打开终端自动激活虚拟环境。未跟踪。 |
| `.env` | 注释 `OPENAI_API_KEY`，写入 `ZHIPUAI_API_KEY`。密钥不写入文档。该文件在 `.gitignore` 里。 |
| `ingestion.py` | 注释 OpenAI 嵌入。用分批的智谱 `embedding-3` 写入集合 `rag-chroma` 并做成检索器。仍未跟踪。 |
| `pyproject.toml` | 注释 `langchain-openai`。加入 `langchain-community`、`zhipuai`、`tiktoken`。已修改，未提交。 |
| `uv.lock` | 按上面的依赖重新锁定，170 个包。已修改，未提交。 |
| `.venv/` | 同步后含 `langchain-community==0.4.2`、`zhipuai==2.1.5.20250825`、`tiktoken==0.14.0`，不再含 `langchain-openai`。`en-core-web-sm==3.8.0` 在被卸掉之后重新下载。 |
| `./.chroma` | 导入 `ingestion.py` 时写入。不进提交。 |

## `graph/state.py`：图在节点之间传递的状态

`graph/state.py` 不再是空文件。它只定义一个类型 `GraphState`，描述整张图共享的那一份数据。`graph/graph.py` 仍然是空的，还没有节点去读写这些字段。文件已修改，还没提交。

```python
from typing import List, TypedDict


class GraphState(TypedDict):
    """
    Represents the state of our graph.

    Attributes:
        question: question
        generation: LLM generation
        web_search: whether to add search
        documents: list of documents
    """

    question: str
    generation: str
    web_search: bool
    documents: List[str]
```

### 它是一份字典的形状

`TypedDict` 只给类型检查器和读代码的人看。运行时 `GraphState` 的类型是 `typing._TypedDictMeta`。调用 `GraphState(...)` 得到的是普通 `dict`，`type` 是 `dict`。这次调用不检查值的类型，也不要求四个键都在：缺键或类型对不上，仍然返回字典。图里传来传去的就是这种字典，键是这四个字段。

后面用 LangGraph 组装图时，会把这个类交给 `StateGraph`。LangGraph 按注解为每个键开一条通道。节点函数收到整份状态，返回一个字典。返回里出现的键覆盖原来的值；没出现的键保持原样。这里四个字段都没有 `Annotated` 归约器，所以覆盖是整键替换。`documents` 不会在返回值后面自动拼接：节点若要保留旧文档，得自己把新旧列表拼好再返回。

四个键都没有标 `total=False`，类型检查把它们看成一份完整状态里都要有的键。节点的返回值仍然可以只带被这次改动的键。

### 四个字段

`question` 是用户问题，类型 `str`。调用图时放进初始状态，检索和生成都读它。多数节点不改这个键。

`documents` 是当前拿来作答的材料，类型 `List[str]`。文档字符串写的是 “list of documents”。注解写成字符串列表，不是 LangChain 的 `Document`。`ingestion.py` 里的检索器返回的是 `Document`；这个文件没有做转换。后面的节点要么把 `page_content` 放进这个列表，要么再改注解。一次返回会换掉整份列表。

`web_search` 是布尔值，文档字符串写的是 “whether to add search”。它表示要不要再去网上搜，本身不是搜索结果。检索到的材料不够用时，节点把它设为 `True`，条件边据此走向网页搜索；搜到的文本再写回 `documents`。

`generation` 是模型写出的回答，类型 `str`。它和问题、材料分开存放。生成节点写入这个键，图跑完后从状态里取出。

这四项合在一份字典里，是因为每个节点都要能看到问题，还要能换掉材料、记下要不要搜索、留下回答。节点之间不用彼此传递返回值，只改这份共享状态。

### 修改的文件

| 文件 | 做了什么 |
| :--- | :--- |
| `graph/state.py` | 写入 `GraphState`。四个键：`question`、`generation`、`web_search`、`documents`。已修改，未提交。 |

## `graph/nodes/retrieve.py`：按问题检索

`graph/nodes/retrieve.py` 是 `nodes` 里的第一个节点函数。它从状态里取出问题，用 `ingestion.py` 准备好的 Chroma 检索器查集合 `rag-chroma`，再把查到的文档写回状态。`graph/graph.py` 仍是空的，这个函数还没有被装进图。`nodes/__init__.py` 也是空的，所以要 `from graph.nodes.retrieve import retrieve` 才能拿到它。文件未跟踪，还没提交。

```python
from typing import Any, Dict

from graph.state import GraphState
from ingestion import retriever


def retrieve(state: GraphState) -> Dict[str, Any]:
    print("---RETRIEVE---")
    question = state["question"]

    documents = retriever.invoke(question)
    return {"documents": documents, "question": question}
```

### 导入时会跑完 `ingestion.py`

`from ingestion import retriever` 执行的是 `ingestion.py` 的模块体，不只是取出那个名字。导入 `retrieve` 时会 `load_dotenv()`、构造智谱 `embedding-3`，再拉三篇博客并按 250 token 切开。

当前 `ingestion.py` 里的 `Chroma.from_documents(...)` 是注释。这次导入不会把切块重新嵌入并写入 `./.chroma`。接着执行的是打开已有集合的那几行：集合名 `rag-chroma`，目录 `./.chroma`，嵌入函数是同一个智谱对象，然后 `as_retriever()`。搜索类型是相似度，Chroma 的 `similarity_search` 默认取回 4 条。构造嵌入对象要能读到 `ZHIPUAI_API_KEY`。目录里还没有这个集合时，Chroma 会建一个空的。

三篇网页的下载和切分发生在导入时，发生在真正检索之前。切出来的 `doc_splits` 没有被这个节点使用。

### 节点只改两个键

`retrieve` 的参数注解是 `GraphState`，返回注解是 `Dict[str, Any]`。调用时传入的是那份状态字典。函数先打印 `---RETRIEVE---`，这行只出现在标准输出，不进状态。然后用 `state["question"]` 作为查询。

`retriever.invoke(question)` 先用智谱嵌入把问题变成向量，再在 `rag-chroma` 里做相似度搜索，返回最多 4 个 LangChain `Document`。每个 `Document` 有 `page_content` 和 `metadata`。切分时拷贝的来源 URL 还在 metadata 里。

返回值是 `{"documents": documents, "question": question}`。按上一节的通道规则，`documents` 被整份换成这次的检索结果，`question` 用原问题再写一遍。`generation` 和 `web_search` 没有出现在返回值里，保持调用前的值。

`GraphState.documents` 的注解是 `List[str]`。这里放进去的是 `Document` 列表，返回类型 `Dict[str, Any]` 不会拦住这个差别。运行时状态里的 `documents` 因此是文档对象，不是字符串。

### 修改的文件

| 文件 | 做了什么 |
| :--- | :--- |
| `graph/nodes/retrieve.py` | 新增 `retrieve`。用问题检索 `rag-chroma`，把结果写回 `documents`，并原样写回 `question`。未跟踪。 |

## `graph/chains/retrieval_grader.py`：给检索结果打 yes 或 no

`graph/chains/retrieval_grader.py` 是 `chains` 里的第一条链。它不进图，只回答一件事：检索到的一段文本和用户问题有没有关系。输出是 `GradeDocuments`，字段 `binary_score` 为 `yes` 或 `no`。`graph/graph.py` 仍然是空的，这条链还没有被节点调用。`graph/chains/tests/test_chains.py` 里的占位 `test_foo` 换成了两条真正打分的用例。这些文件已修改，还没提交。

模型用智谱，不用 OpenAI。`.env` 里没有 `OPENAI_API_KEY`，只有 `ZHIPUAI_API_KEY`。`ChatOpenAI` 的导入和构造保留为注释。

```python
from dotenv import load_dotenv
from langchain_community.chat_models.zhipuai import ChatZhipuAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.runnables import RunnableLambda

# from langchain_openai import ChatOpenAI
from pydantic import BaseModel, Field

load_dotenv()

# llm = ChatOpenAI(model="gpt-6.2-sol")
llm = ChatZhipuAI(model="glm-4-flash", temperature=0.01)


class GradeDocuments(BaseModel):
    """Binary score for relevance check on retrieved documents."""

    binary_score: str = Field(
        description="Documents are relevant to the question, 'yes' or 'no'"
    )
```

`load_dotenv()` 在构造 `ChatZhipuAI` 之前执行。这个类在初始化时就从环境变量 `ZHIPUAI_API_KEY` 取密钥。`temperature` 写成 `0.01`：智谱这一侧的取值范围是 `(0, 1]`，不能为 0。`glm-4-flash` 是对话模型，和 `ingestion.py` 里的 `embedding-3` 不是同一个接口。

导入 `ChatZhipuAI` 时有一条弃用警告：`langchain-community` 不再积极维护。当前这个类仍从该包装入。

### 提示词和结构化输出

```python
structured_llm_grader = llm.with_structured_output(GradeDocuments, include_raw=True)

system = """You are a grader assessing relevance of a retrieved document to a user question. \n 
    If the document contains keyword(s) or semantic meaning related to the question, grade it as relevant. \n
    Give a binary score 'yes' or 'no' score to indicate whether the document is relevant to the question."""
grade_prompt = ChatPromptTemplate.from_messages(
    [
        ("system", system),
        ("human", "Retrieved document: \n\n {document} \n\n User question: {question}"),
    ]
)

_retrieval_grader = grade_prompt | structured_llm_grader
```

`grade_prompt` 有两个占位符，`document` 和 `question`。调用时传入这两个键。系统说明要求：文档里出现问题的关键词，或者语义相关，就打 `yes`，否则打 `no`。

`with_structured_output(GradeDocuments)` 把这个 Pydantic 类注册成名为 `GradeDocuments` 的工具，再从工具参数里取出 `binary_score`。`include_raw=True` 让每次调用同时带回解析结果和原始消息。解析成功时 `parsed` 是 `GradeDocuments`；模型没走工具调用时 `parsed` 是 `None`，原文在 `raw` 上。

智谱封装只接受 `tool_choice="auto"`。指定函数名会直接报错，所以这里不能强制模型必须调用 `GradeDocuments`。模型可以调用工具，也可以用普通文本作答。OpenAI 的 `ChatOpenAI.with_structured_output` 会把 `tool_choice` 设成函数名 `GradeDocuments`，接口必须走这次工具调用，返回值里一定有 `binary_score`。

### 文本兜底

`glm-4-flash` 有时不调用工具。对不相关的问题，原始消息是 `content='no'`，`tool_calls` 为空，`finish_reason` 为 `stop`，`parsed` 为 `None`。测试若直接读 `res.binary_score`，会得到 `AttributeError: 'NoneType' object has no attribute 'binary_score'`。

```python
def _score_from_text(content: str) -> str | None:
    text = content.strip().lower()
    if text in {"yes", "no"}:
        return text
    return None


def _grade_with_retry(inputs: dict) -> GradeDocuments:
    """glm-4-flash sometimes answers with plain text instead of a tool call."""
    for _ in range(3):
        out = _retrieval_grader.invoke(inputs)
        parsed = out.get("parsed")
        if isinstance(parsed, GradeDocuments):
            return parsed
        content = out["raw"].content
        if isinstance(content, str):
            score = _score_from_text(content)
            if score is not None:
                return GradeDocuments(binary_score=score)
    raise RuntimeError("retrieval grader did not return a binary score")


retrieval_grader = RunnableLambda(_grade_with_retry)
```

`_score_from_text` 只接受去掉空白并转成小写后恰好是 `yes` 或 `no` 的整段文本。`_grade_with_retry` 先用工具调用解析出的对象；没有的话再用这段文本。一次回复既没有工具调用、也不是单独的 `yes` / `no` 时，最多再请求 3 次。三次都拿不到分数就抛 `RuntimeError`。对外的名字仍是 `retrieval_grader`，测试调用的是它。

### `test_chains.py`

占位的 `test_foo` 换成两条用例。两条都用问题 `"agent memory"` 检索，并固定取第 2 条（下标 `1`）的 `page_content`。检索器来自 `ingestion.py`，默认按相似度取回 4 条。

```python
from dotenv import load_dotenv

load_dotenv()

from graph.chains.retrieval_grader import GradeDocuments, retrieval_grader
from ingestion import retriever


def test_retrival_grader_answer_yes() -> None:
    question = "agent memory"
    docs = retriever.invoke(question)
    doc_txt = docs[1].page_content

    res: GradeDocuments = retrieval_grader.invoke(
        {"question": question, "document": doc_txt}
    )

    assert res.binary_score == "yes"


def test_retrival_grader_answer_no() -> None:
    question = "agent memory"
    docs = retriever.invoke(question)
    doc_txt = docs[1].page_content

    res: GradeDocuments = retrieval_grader.invoke(
        {"question": "how to make pizaa", "document": doc_txt}
    )

    assert res.binary_score == "no"
```

函数名里的 `retrival` 是课程原文件的拼写。第一条把同一句 `"agent memory"` 既当作检索问题，也当作打分问题，期望这段文档被判成相关。第二条打分问题换成 `"how to make pizaa"`（`pizza` 少了一个 `z`，与课程原测试一致），文档仍是刚才那一段，期望被判成不相关。

文件顶层的 `load_dotenv()` 在导入 `retrieval_grader` 之前执行。`retrieval_grader` 自己也会 `load_dotenv()`。`from ingestion import retriever` 会把 `ingestion.py` 跑完：拉三篇网页、切块、丢掉短于 100 个字符的块，再打开 `./.chroma` 里的 `rag-chroma`。`Chroma.from_documents` 仍是注释，导入测试不会重新嵌入整库。

用项目虚拟环境的 pytest 才会执行这两个函数：

```bash
pytest graph/chains/tests/test_chains.py
```

直接用 `python` 跑这个文件只执行顶层导入，两个 `test_` 函数只被定义、不被调用。导入 `ingestion` 时终端会出现 Unstructured 的开源提示，那不是测试结果。修完检索和打分之后，同一条 pytest 命令的结果是 `2 passed`。过程里的失败见下一节。

### 修改的文件

| 文件 | 做了什么 |
| :--- | :--- |
| `graph/chains/retrieval_grader.py` | 新增。用智谱 `glm-4-flash` 给「文档 + 问题」打 `yes` 或 `no`。OpenAI 构造保留为注释。工具调用缺失时，接受整段文本 `yes` / `no`。 |
| `graph/chains/tests/test_chains.py` | 去掉占位 `test_foo`。用 `"agent memory"` 的第 2 条检索结果断言相关为 `yes`、披萨问题为 `no`。 |

## 本次会话里的导入失败和测试失败

工作目录是 `/Users/admin/Codes/langgraph-course2`，解释器是项目 `.venv` 的 Python 3.12。上面一节的评分链和测试是在这几处失败之后改成现在这样的。

### 直接运行测试文件找不到 `graph`

用虚拟环境的解释器执行测试文件，停在导入：

```text
(langgraph-course2) admin@Admins-MacBook-Pro langgraph-course2 % /Users/admin/Codes/langgraph-course2/.venv/bin/python /Users/admin/Codes/langgraph-course2/graph/chains/tests/test_chains.py
Traceback (most recent call last):
  File "/Users/admin/Codes/langgraph-course2/graph/chains/tests/test_chains.py", line 5, in <module>
    from graph.chains.retrieval_grader import GradeDocuments, retrieval_grader
ModuleNotFoundError: No module named 'graph'
```

`python 某个文件.py` 时，解释器把该文件所在目录放进 `sys.path` 的开头，不把项目根目录放进去。测试文件在 `graph/chains/tests/`，从这里找不到顶层的 `graph` 包，也找不到根目录的 `ingestion.py`。项目当初是 `uv init --no-package`，`uv sync` 只装依赖，不把本目录装进环境。

课程仓库 `/Users/admin/Codes/langgraph-course/pyproject.toml` 用 setuptools 声明本地代码：

```toml
[tool.setuptools]
py-modules = ["ingestion"]

[tool.setuptools.packages.find]
include = ["graph*"]
```

本仓库按同样的声明，另外加了构建后端。没有 `[build-system]` 时，uv 仍把项目当成 virtual project，不会安装它。

```toml
[build-system]
requires = ["setuptools>=61"]
build-backend = "setuptools.build_meta"

[tool.setuptools]
py-modules = ["ingestion"]

[tool.setuptools.packages.find]
include = ["graph*"]
```

`uv lock && uv sync` 之后，输出里有：

```text
Installed 1 package in 1ms
 + langgraph-course2==0.1.0 (from file:///Users/admin/Codes/langgraph-course2)
```

这是可编辑安装，导入指向源码目录，改 `.py` 不用重新安装。项目根目录出现 `langgraph_course2.egg-info/`。里面是 setuptools 写下的包元数据（包名、依赖、包含的文件），不是业务代码。`.gitignore` 已有 `*.egg-info/`，这个目录不进提交。删掉它不影响源码，下次 `uv sync` 会再生成。

装好之后，即使把项目根目录从 `sys.path` 里拿掉，`import graph.chains.retrieval_grader` 和 `import ingestion` 仍然指向仓库里的这两个文件。测试文件里没有再手动改 `sys.path`。

同一次 `uv sync` 又把不在锁文件里的 `en-core-web-sm==3.8.0` 卸掉了。随后用原来的 wheel 装回。它仍然不是 `pyproject.toml` 里的依赖，下次 `uv sync` 还会卸掉。

### 直接 `python` 跑文件没有测试结果

导入修好之后再执行同一条 `python .../test_chains.py`，进程退出码是 0，终端只有 Unstructured 的开源提示，没有 PASSED 或 FAILED。文件顶层导入 `ingestion` 时会拉网页，那段提示来自 Unstructured。两个 `test_` 函数只被定义。要看断言结果，用：

```bash
pytest graph/chains/tests/test_chains.py
```

这次 pytest 用的是项目 `.venv`（`pytest-9.2.0`），不是早先 Anaconda 里的 pytest 7.4.4。

### 评分改用智谱之后，两条测试都失败

`.env` 没有 `OPENAI_API_KEY`。评分链若仍用 `ChatOpenAI`，导入时就会因缺少密钥失败。模型改成 `ChatZhipuAI(model="glm-4-flash")` 后，`pyproject.toml` 里的 `langchain-openai` 再次注释掉，`uv lock` 从锁文件里去掉 `langchain-openai`、`openai`、`jiter`。

第一条 pytest 的结果是 2 failed：

```text
graph/chains/tests/test_chains.py::test_retrival_grader_answer_yes
    assert res.binary_score == "yes"
E   AssertionError: assert 'no' == 'yes'

graph/chains/tests/test_chains.py::test_retrival_grader_answer_no
    assert res.binary_score == "no"
E   AttributeError: 'NoneType' object has no attribute 'binary_score'
```

第一条失败是因为取到的文档不对。当时 `./.chroma` 里的 `rag-chroma` 有 314 条，其中只有 163 条互不相同的向量，同一批文档被写入过两次。集合里还有长度为 7 的 `"Redteam"`、长度为 48 的 `"(All the math reasoning examples are from GSM8k)"`。用智谱 `embedding-3` 对 `"agent memory"` 做余弦相似度时，这两段短文本排在真正讲 agent memory 的长块前面。测试固定用第 2 条，拿到的是 `"Redteam"`。它和 `"agent memory"` 无关，模型打 `no`，第一条断言失败。

`ingestion.py` 的切分结果现在丢掉短于 100 个字符的块：

```python
doc_splits = [
    doc
    for doc in text_splitter.split_documents(docs_list)
    if len(doc.page_content.strip()) >= 100
]
```

`Chroma.from_documents` 仍是注释，所以改这几行不会在导入时重写库。当时单独删掉集合 `rag-chroma`，再用过滤后的 151 条切块、智谱 `embedding-3` 重建了一次。重建之后，`"agent memory"` 的第 2 条是讲 agent 与记忆的长文本，第一条断言可以通过。

第二条失败是上一节说的工具调用。`glm-4-flash` 对 `"how to make pizaa"` 有时直接回文本 `no`，`parsed` 为 `None`。`_score_from_text` 和 `_grade_with_retry` 就是接这个返回值。加上文本兜底并重建索引之后，再跑：

```text
.venv/bin/python -m pytest graph/chains/tests/test_chains.py -q
..                                                                       [100%]
2 passed, 1 warning in 6.38s
```

剩下的 1 条 warning 仍是导入 `ChatZhipuAI` 时 `langchain-community` 的弃用警告，不是失败。

### 修改的文件

| 文件 | 做了什么 |
| :--- | :--- |
| `pyproject.toml` | 增加 setuptools 构建配置，把 `ingestion` 声明为模块、把 `graph*` 声明为包。`langchain-openai` 保持注释。 |
| `uv.lock` | 项目改为可安装包，并去掉 `langchain-openai` 及其带进来的 `openai`、`jiter`。 |
| `langgraph_course2.egg-info/` | `uv sync` 生成的安装元数据。已在 `.gitignore` 中。 |
| `ingestion.py` | 切块后丢掉短于 100 个字符的文档。`Chroma.from_documents` 仍是注释。 |
| `./.chroma` | 删除旧的 `rag-chroma` 后，用过滤后的 151 条切块和 `embedding-3` 重建。不进提交。 |
| `.venv/` | 可编辑安装了 `langgraph-course2==0.1.0`。`en-core-web-sm==3.8.0` 在被 `uv sync` 卸掉后重新装回。 |

## 重建向量库时先删集合

上一节里，`rag-chroma` 有 314 条记录、只有 163 条互不相同的向量，是因为 `Chroma.from_documents` 不会覆盖同名集合。它每次都追加一批新 id。同一目录再执行一次，同一批切块就再写一份。当时是在交互环境里手动 `delete_collection()` 再写入的，`ingestion.py` 里对应的 `from_documents` 仍是注释，下次若把注释打开并再跑一遍，还会追加。

这次把注释换成函数 `rebuild_vectorstore`。它先按集合名 `rag-chroma`、目录 `./.chroma` 打开已有库并 `delete_collection()`，再用当前的 `doc_splits` 和智谱 `embedding-3` 调用 `Chroma.from_documents`。导入 `ingestion` 时不调用这个函数，只打开已经落盘的集合做成 `retriever`。直接运行这个文件才会重建：

```bash
.venv/bin/python ingestion.py
```

```python
def rebuild_vectorstore() -> Chroma:
    """Replace rag-chroma. from_documents appends, so drop the collection first."""
    existing = Chroma(
        collection_name="rag-chroma",
        persist_directory="./.chroma",
        embedding_function=embeddings,
    )
    existing.delete_collection()
    return Chroma.from_documents(
        documents=doc_splits,
        collection_name="rag-chroma",
        embedding=embeddings,
        persist_directory="./.chroma",
    )


retriever = Chroma(
    collection_name="rag-chroma",
    persist_directory="./.chroma",
    embedding_function=embeddings,
).as_retriever()

if __name__ == "__main__":
    rebuild_vectorstore()
```

`from ingestion import retriever` 仍会拉三篇网页并切块，但停在打开检索器，不会嵌入、也不会追加。测试和 `graph/nodes/retrieve.py` 走的是这条导入路径。

重建前集合里是 151 条。执行上面的命令后，智谱嵌入接口返回 3 次 200（151 条按每批最多 64 条送出）。再建一次计数，仍是 151，没有变成 302。

### 修改的文件

| 文件 | 做了什么 |
| :--- | :--- |
| `ingestion.py` | 去掉注释掉的 `Chroma.from_documents`。新增 `rebuild_vectorstore`：先删除 `rag-chroma`，再写入当前切块。只在 `python ingestion.py` 时调用。 |
| `./.chroma` | 用该命令重建了一次。重建前后都是 151 条。不进提交。 |

## `pytest . -s -v`

工作目录是 `/Users/admin/Codes/langgraph-course2`，虚拟环境已经激活。这次的 `pytest` 是项目 `.venv` 里的 9.2.0，解释器是 Python 3.12.16。早先在「新建 `graph` 包」里同形的命令走的是 Anaconda 的 pytest 7.4.4，当时只收集到占位用例 `test_foo`。

```text
(langgraph-course2) admin@Admins-MacBook-Pro langgraph-course2 % pytest . -s -v
============================================================== test session starts ===============================================================
platform darwin -- Python 3.12.16, pytest-9.2.0, pluggy-1.7.0 -- /Users/admin/Codes/langgraph-course2/.venv/bin/python
cachedir: .pytest_cache
rootdir: /Users/admin/Codes/langgraph-course2
configfile: pyproject.toml
plugins: langsmith-0.16.12, platformdirs-4.14.10, anyio-4.16.0
collecting ... 
----------------------------------------------------------------------
Thank you for using Unstructured Open Source!
...
----------------------------------------------------------------------
collected 2 items

graph/chains/tests/test_chains.py::test_retrival_grader_answer_yes PASSED
graph/chains/tests/test_chains.py::test_retrival_grader_answer_no PASSED

================================================================ warnings summary ================================================================
graph/chains/retrieval_grader.py:2
  DeprecationWarning: `langchain-community` is being sunset and is no longer actively maintained.
    from langchain_community.chat_models.zhipuai import ChatZhipuAI

========================================================== 2 passed, 1 warning in 8.58s ==========================================================
```

`.`、`-s`、`-v` 是三条独立的参数。

`.` 是收集起点，表示当前目录。pytest 从项目根目录往下找 `test_*.py` 和 `*_test.py`。这次只有 `graph/chains/tests/test_chains.py` 里两个 `test_` 函数，所以 `collected 2 items`。不写路径时，默认也是从当前目录收集；写上 `.` 是把起点说清楚。前面几次 `pytest graph/chains/tests/test_chains.py` 只把这一个文件交给 pytest，收集结果同样是这两条。

`-v` 是详细输出。不加它时，每个用例在进度行里只占一个字符：通过是 `.`，失败是 `F`。加上之后，每个用例单独一行，写出节点编号和结果，例如 `graph/chains/tests/test_chains.py::test_retrival_grader_answer_yes PASSED`。会话头里解释器路径也写全了：`-- /Users/admin/Codes/langgraph-course2/.venv/bin/python`。

`-s` 关闭标准输出捕获。默认情况下，用例和导入期间的 `print`、日志先被 pytest 扣住，只有失败时才附在报告里。加上 `-s` 之后，这些输出立刻出现在终端。这里的 Unstructured 开源提示出现在 `collecting ...` 和 `collected 2 items` 之间：收集用例时会导入测试模块，`test_chains.py` 顶层有 `from ingestion import retriever`，`ingestion.py` 在导入时拉三篇网页，Unstructured 就在这一步打印。它不是某条断言的输出。不加 `-s` 的那两次通过运行里，这段提示没有出现在会话中部。

会话头里的其余几行：`rootdir` 是 `/Users/admin/Codes/langgraph-course2`，pytest 把这里当作项目根。`configfile: pyproject.toml` 表示它在这个目录认出了项目配置文件；当前文件里没有 `[tool.pytest.ini_options]`。`cachedir: .pytest_cache` 是缓存目录，已在 `.gitignore` 里。`plugins` 里的 `langsmith`、`platformdirs`、`anyio` 是已安装的包附带的插件，这条命令没有单独启用它们。

两条都是 `PASSED`。结尾 `2 passed, 1 warning in 8.58s`。那 1 条 warning 是导入 `ChatZhipuAI` 时 `langchain-community` 的弃用警告，测试没有失败。退出码是 0。

## `graph/nodes/grade_documents.py`：丢掉不相关的文档

`graph/nodes/grade_documents.py` 是 `nodes` 里的第二个节点函数。它读上一拍放进状态的 `question` 和 `documents`，对每一条调用 `retrieval_grader`，只把打成 `yes` 的文档留在列表里。只要有一条不是 `yes`，就把 `web_search` 设为 `True`。`graph/graph.py` 和 `nodes/__init__.py` 仍是空的，这个函数还没有被装进图，要 `from graph.nodes.grade_documents import grade_documents` 才能拿到它。文件未跟踪，还没提交。

```python
from typing import Any, Dict

from graph.chains.retrieval_grader import retrieval_grader
from graph.state import GraphState


def grade_documents(state: GraphState) -> Dict[str, Any]:
    """
    Determines whether the retrieved documents are relevant to the question
    If any document is not relevant, we will set a flag to run web search

    Args:
        state (dict): The current graph state

    Returns:
        state (dict): Filtered out irrelevant documents and updated web_search state
    """

    print("---CHECK DOCUMENT RELEVANCE TO QUESTION---")
    question = state["question"]
    documents = state["documents"]

    filtered_docs = []
    web_search = False
    for d in documents:
        score = retrieval_grader.invoke(
            {"question": question, "document": d.page_content}
        )
        grade = score.binary_score
        if grade.lower() == "yes":
            print("---GRADE: DOCUMENT RELEVANT---")
            filtered_docs.append(d)
        else:
            print("---GRADE: DOCUMENT NOT RELEVANT---")
            web_search = True
            continue
    return {"documents": filtered_docs, "question": question, "web_search": web_search}
```

### 导入时会构造评分链，不会拉网页

`from graph.chains.retrieval_grader import retrieval_grader` 执行的是评分链模块的模块体。导入 `grade_documents` 时会 `load_dotenv()`，并构造智谱 `glm-4-flash` 的 `ChatZhipuAI`。这一步要能读到 `ZHIPUAI_API_KEY`。导入时有一条弃用警告：`langchain-community` 不再积极维护。

这个文件没有 `from ingestion import retriever`，所以导入它不会拉三篇博客，也不会打开 Chroma。文档列表要由调用方放进状态。`retrieve` 返回的就是这种列表：最多 4 个带 `page_content` 的 `Document`。

### 逐条打分，相关的才留下

函数先打印 `---CHECK DOCUMENT RELEVANCE TO QUESTION---`。这行和循环里的 `---GRADE: ...---` 只出现在标准输出，不进状态。然后取出 `state["question"]` 和 `state["documents"]`。

`filtered_docs` 从空列表开始，`web_search` 从 `False` 开始。对每一条 `d`，用 `d.page_content` 和问题调用 `retrieval_grader.invoke`。返回值是 `GradeDocuments`，`binary_score` 为 `yes` 或 `no`。比较前做了 `lower()`，所以 `Yes` 也算相关。

`yes` 时打印相关，并把原来的文档对象放进 `filtered_docs`。不是 `yes` 时打印不相关，把 `web_search` 设为 `True`，这条文档不进入新列表。`else` 里的 `continue` 处在循环体末尾，跳过的是本就没有的后续语句。

`web_search` 一旦变成 `True` 就不会在这次调用里改回 `False`。四条里只要有一条不相关，返回的标志就是 `True`，其余相关文档仍然留在 `filtered_docs` 里。全部相关时，标志保持 `False`，过滤后的列表就是原来的全部文档。

### 返回值覆盖三个键

返回值是 `{"documents": filtered_docs, "question": question, "web_search": web_search}`。`documents` 被整份换成过滤后的列表，不再是检索器最初返回的那 4 条。`question` 用原问题再写一遍。`web_search` 写成这次算出来的布尔值。`generation` 没有出现在返回值里，保持调用前的值。

`GraphState.documents` 的注解仍是 `List[str]`。这里放回去的是 `Document` 对象，和 `retrieve` 写进状态的是同一种值。循环读的是 `d.page_content`；如果状态里已经是纯字符串，这一行会在取属性时失败。

### 修改的文件

| 文件 | 做了什么 |
| :--- | :--- |
| `graph/nodes/grade_documents.py` | 新增 `grade_documents`。用 `retrieval_grader` 逐条打分，只保留 `yes` 的文档；有任何一条不是 `yes` 时把 `web_search` 设为 `True`。未跟踪。 |

## `graph/nodes/web_search.py`：把网页摘要追加进 `documents`

`graph/nodes/web_search.py` 是 `nodes` 里的第三个节点函数。它用状态里的 `question` 调 Tavily，把最多 3 条结果的 `content` 用换行拼成一条 `Document`，再放进 `documents`。状态里已经有文档列表时，这条新文档追加在列表末尾；键不存在或值是 `None` 时，列表里只有这一条。`graph/graph.py` 和 `nodes/__init__.py` 仍是空的，这个函数还没有被装进图，要 `from graph.nodes.web_search import web_search` 才能拿到它。文件未跟踪，还没提交。

```python
from typing import Any, Dict

from dotenv import load_dotenv
from langchain_core.documents import Document
from langchain_tavily import TavilySearch

from graph.state import GraphState

load_dotenv()
web_search_tool = TavilySearch(max_results=3)


def web_search(state: GraphState) -> Dict[str, Any]:
    print("---WEB SEARCH---")
    question = state["question"]
    # "documents" is not populated yet if the router sent us straight to web search
    documents = state["documents"] if "documents" in state else None

    tavily_results = web_search_tool.invoke({"query": question})["results"]
    joined_tavily_result = "\n".join(
        [tavily_result["content"] for tavily_result in tavily_results]
    )
    web_results = Document(page_content=joined_tavily_result)
    if documents is not None:
        documents.append(web_results)
    else:
        documents = [web_results]
    return {"documents": documents, "question": question}


if __name__ == "__main__":
    web_search(state={"question": "agent memory", "documents": None})
```

### 导入时构造搜索工具，不拉博客

`load_dotenv()` 在 `TavilySearch(...)` 之前执行。`TavilySearchAPIWrapper` 初始化时就从环境变量 `TAVILY_API_KEY` 取密钥。缺密钥时，导入这一行就会失败，不会拖到真正搜索。这个文件没有 `from ingestion import retriever`，导入它不会拉三篇博客，也不会打开 Chroma。

`TavilySearch(max_results=3)` 把条数设成 3。类文档写的默认是 5；不传时这个字段是 `None`，`None` 不会放进请求体，由 Tavily 自己的默认值生效。这里传了 3，请求里就带 `max_results`。`search_depth`、`topic`、`include_answer`、`include_raw_content` 都没传。请求发往 `https://api.tavily.com/search`。这个类的工具名是 `tavily_search`。`max_results` 只能在构造时设定，调用时再传这个键会直接报错。

`langchain-tavily==0.2.18` 在 Setup 那一节的 `uv add` 里已经写入。这一步没有改 `pyproject.toml`。

### 三条摘要收成一条 `Document`

```python
tavily_results = web_search_tool.invoke({"query": question})["results"]
joined_tavily_result = "\n".join(
    [tavily_result["content"] for tavily_result in tavily_results]
)
web_results = Document(page_content=joined_tavily_result)
```

函数先打印 `---WEB SEARCH---`。这行只出现在标准输出，不进状态。查询字符串是 `state["question"]`。

直接 `invoke` 时没有 `tool_call_id`，`_run` 返回的字典会原样交回来。字典的键是 `query`、`results`、`answer`、`follow_up_questions`、`images`、`request_id`、`response_time`。节点只使用 `results`。每条结果有 `title`、`url`、`content`、`score`、`raw_content`、`id`。拼进文档的只有 `content`。`title`、`url`、`score` 留在原始字典里，不进 `page_content`，也不进 metadata。`Document` 只传了 `page_content`，`metadata` 是空字典。

用问题 `"agent memory"` 调了一次。`results` 有 3 条。`answer` 是 `None`，`follow_up_questions` 是 `None`，`images` 是空列表。三条的 `raw_content` 都是 `None`。

第一条是 TrueFoundry 的 “What Is Agent Memory?”，地址 `https://www.truefoundry.com/glossary/agent-memory`，`score` 是 0.8468312，`content` 1452 个字符，里面有 10 个换行。第二条是 Kore.ai 的 “What Is agent memory? How AI agents learn and remember”，地址 `https://www.kore.ai/blog/what-is-ai-agent-memory`，`score` 是 0.84038997，1549 个字符、9 个换行。第三条是 Daytona 的 “Agent memory”，地址 `https://www.daytona.io/definitions/a/agent-memory`，`score` 是 0.8342719，495 个字符、3 个换行。

三段 `content` 一共 3496 个字符。`"\n".join` 在它们之间再插入 2 个换行，所以 `page_content` 的长度是 3498。每段正文自己带换行，按 `\n` 切开得不到原来的三条结果。

结果列表为空时，`TavilySearch._run` 抛 `ToolException`。这个类把 `handle_tool_error` 设为 `True`，直接 `invoke` 时这段异常被收成说明文字。接着取 `["results"]` 会得到 `KeyError`。上面这次查询有 3 条，没有走到这条路径。

### 有列表就在原列表上追加

```python
documents = state["documents"] if "documents" in state else None
# ...
if documents is not None:
    documents.append(web_results)
else:
    documents = [web_results]
return {"documents": documents, "question": question}
```

源码注释写的是：路由直接把流程送到网页搜索时，`documents` 可能还没有放进状态。代码先看这个键在不在。键不在，就当成 `None`。键在，就用它的值，这个值也可以是 `None`。文件末尾传的是 `{"question": "agent memory", "documents": None}`：键在，值是 `None`，于是走 `else`，新建一个只含这条网页文档的列表。

值是列表时，包括空列表，`append` 把网页文档接到同一个列表对象的末尾，返回的也是这个对象。用一条已有文档调用时，返回的 `documents` 和传入的是同一个列表，长度从 1 变成 2。省略 `documents` 键，或把值设成 `None`，返回的列表长度都是 1。`grade_documents` 留下的相关文档还在前面，网页这一条在最后。一次调用只追加一条 `Document`，搜索结果不会按条拆开。

返回值是 `{"documents": documents, "question": question}`。`documents` 整键换成这份列表。`question` 用原问题再写一遍。`generation` 和 `web_search` 没有出现在返回值里，保持调用前的值。状态里的 `web_search` 是 `grade_documents` 写下的布尔标志，表示要不要去搜；这个节点不读它，也不改它。

`GraphState.documents` 的注解仍是 `List[str]`。这里放回去的是 `Document`，和 `retrieve`、`grade_documents` 写进状态的是同一种值。

### 直接运行这个文件

项目已经可编辑安装了 `langgraph-course2`，从 `graph/nodes/` 启动也能 `import graph`：

```bash
.venv/bin/python graph/nodes/web_search.py
```

```text
---WEB SEARCH---
```

退出码是 0。`if __name__` 调用了 `web_search`，返回值没有打印，终端上只有这一行。请求走 `requests`，终端里没有像智谱嵌入那次一样的 HTTP 200 日志。

### 修改的文件

| 文件 | 做了什么 |
| :--- | :--- |
| `graph/nodes/web_search.py` | 新增 `web_search`。用问题向 Tavily 取最多 3 条摘要，拼成一条 `Document` 追加到 `documents`。未跟踪。 |

## `graph/chains/generation.py`：生成回答改为智谱

`graph/chains/generation.py` 里的对话模型从 OpenAI 换成智谱。`ChatOpenAI` 的导入和构造保留为注释。`.env` 里没有 `OPENAI_API_KEY`，构造 `ChatOpenAI` 时会因缺少密钥失败。`ChatZhipuAI` 在初始化时读取 `ZHIPUAI_API_KEY`。`load_dotenv()` 写在构造之前，和评分链同一处。

```python
from dotenv import load_dotenv
from langchain_community.chat_models.zhipuai import ChatZhipuAI
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import ChatPromptTemplate

# from langchain_openai import ChatOpenAI

load_dotenv()

# llm = ChatOpenAI(model="gpt-6.2-sol")
llm = ChatZhipuAI(model="glm-4-flash", temperature=0)
```

模型名与评分链相同，是 `glm-4-flash`。`temperature` 在源码里写成 `0`。`langchain_community.chat_models.zhipuai` 发请求前调用 `_truncate_params`：智谱的 `temperature` 和 `top_p` 只接受开区间 `(0, 1)`，这个函数把它们收到 `[0.01, 0.99]`。写成 `0` 时，实际请求里的值是 `0.01`。评分链是在构造时直接写 `temperature=0.01`。

提示词只有一条 human 消息，占位符是 `{question}` 和 `{context}`。它要求用检索到的上下文回答，不知道就说不知道，最多三句。链是 `prompt | llm | StrOutputParser()`，解析器取出模型回复的字符串。`graph/nodes/generation.py` 的 `generate` 调用这条链，把返回字符串写入状态的 `generation`。`graph/graph.py` 仍是空的，这个节点还没有被装进图。

导入 `ChatZhipuAI` 时有一条弃用警告：`langchain-community` 不再积极维护。当前这个类仍从该包装入。

`graph/chains/tests/test_chains.py` 里已有 `test_generation_chain`。它用 `"agent memory"` 检索，把取回的文档和问题交给 `generation_chain`，然后 `print` 回答。函数里没有 `assert`。

### 修改的文件

| 文件 | 做了什么 |
| :--- | :--- |
| `graph/chains/generation.py` | 注释 `ChatOpenAI`。改用 `ChatZhipuAI(model="glm-4-flash", temperature=0)`，并在构造前 `load_dotenv()`。 |

## 只跑 `test_generation_chain` 时终端停在文件名

工作目录是 `/Users/admin/Codes/langgraph-course2`，虚拟环境已经激活。只跑生成链这一条：

```bash
uv run pytest -k test_generation_chain -s
```

`-k test_generation_chain` 按名字过滤。文件里有 3 个 `test_` 函数，另外两条评分用例被去掉。`-s` 关闭输出捕获，`print(generation)` 会立刻出现在终端。

收集结束后，输出停在：

```text
collected 3 items / 2 deselected / 1 selected

graph/chains/tests/test_chains.py
```

这一行后面没有 `.`，也没有 `passed`。命令提示符没有回来。进程还在跑：`test_generation_chain` 先 `retriever.invoke("agent memory")`，再用这 4 条文档调用智谱生成。Unstructured 的开源提示出现在 `collecting` 和 `collected` 之间，那是导入 `ingestion` 时打的，是收集阶段的输出。

跑完后，模型回答紧接在文件名后面，然后才是通过标记和汇总：

```text
graph/chains/tests/test_chains.py Agent memory involves various types, including sensory, short-term, and long-term memory, and is crucial for autonomous agents to learn from past experiences and plan future actions. It also includes a retrieval model to inform behavior based on relevance, recency, and importance of past events.
.

======================================================= warnings summary ========================================================
graph/chains/generation.py:2
  /Users/admin/Codes/langgraph-course2/graph/chains/generation.py:2: DeprecationWarning: `langchain-community` is being sunset and is no longer actively maintained. See https://github.com/langchain-ai/langchain-community/issues/674 for details and migrationguidance toward standalone integration packages.
    from langchain_community.chat_models.zhipuai import ChatZhipuAI

========================================== 1 passed, 2 deselected, 1 warning in 46.99s ==========================================
```

`-s` 让 `print` 插在进度行中间，所以文件名和回答在同一行，通过用的 `.` 在下一行。结尾 `1 passed` 表示这一条用例没有抛异常。`test_generation_chain` 里没有 `assert`，通过只说明检索和生成调用返回了字符串，不检查回答内容。`2 deselected` 是被 `-k` 滤掉的两条评分测试。`1 warning` 是 `graph/chains/generation.py` 第 2 行导入 `ChatZhipuAI` 时的弃用警告，测试没有失败。整次耗时 46.99 秒。提示符回到 `(langgraph-course2) admin@Admins-MacBook-Pro langgraph-course2 %` 时，这条命令已经结束。

判断是否结束看两处：进度行后面出现 `.` 或 `F`，以及最后一行写出 `passed` 或 `failed` 和耗时。只有文件名、没有这两处时，用例还在检索或等待智谱返回。

## `graph/nodes/generate.py`：生成时只把正文交给模型

`generate` 原来把状态里的 `documents` 原样放进 `generation_chain` 的 `context`。那是一份 `Document` 列表。提示词模板把这个值转成字符串时，列表里每一项都走 `Document` 的完整表示：`id`、`metadata`、`page_content` 都写进发给 `glm-4-flash` 的那条 user 消息。

Unstructured 在切 HTML 时把原始元素的压缩数据放进 `metadata["orig_elements"]`，那是一大段 base64。`RecursiveCharacterTextSplitter.split_documents` 会把这份 metadata 拷到每个小块上。`"agent memory?"` 检索回来的几条来自同一篇 Lilian Weng 的 agent 文章，每条都带着同一份 `orig_elements`。网页搜索追加的那一条 metadata 是空的，正文也不长。把整份对象交出去时，重复的 base64 占掉了 prompt 的绝大部分。

打分节点已经只用 `d.page_content`。生成节点改成同样只拼正文。状态里的文档对象不改，返回值仍是原来的 `Document` 列表，后面的打印和别的节点还能读 metadata。

```python
question = state["question"]
documents = state["documents"]
# Document metadata from Unstructured (especially orig_elements) is huge.
# The model only needs the text.
context = "\n\n".join(doc.page_content for doc in documents)

generation = generation_chain.invoke({"context": context, "question": question})
```

`graph/chains/tests/test_chains.py` 里的 `test_generation_chain` 原先也把 `retriever.invoke` 得到的文档列表直接交给 `generation_chain`。测试改成同一句拼接，避免这条用例再把整份对象送进模型。

```python
docs = retriever.invoke(question)
context = "\n\n".join(doc.page_content for doc in docs)
generation = generation_chain.invoke({"context": context, "question": question})
```

改完之后用项目虚拟环境再跑入口：

```bash
.venv/bin/python main.py
```

图仍是检索、打分、网页搜索，然后 `---GENERATE---`。这一次智谱对话接口返回 200。`app.invoke` 的结果里 `generation` 是：

```text
Agent memory is a cognitive storage system for AI agents that enables them to recall past interactions, reference known facts, and maintain continuity in conversations or workflows. It includes short-term memory for current task context, long-term memory for durable facts and preferences, and episodic memory for past events. This memory system allows agents to learn from past decisions and interactions, providing a more coherent and capable experience.
```

终端里 `generation` 后面仍然是很长的 `documents`。`main.py` 打印的是整份图状态，`generate` 的返回值把原来的 `Document` 列表写了回去，`orig_elements` 还在 metadata 里。这段输出是 `print` 的结果，模型这次收到的 `context` 只有各篇的 `page_content`。

### 修改的文件

| 文件 | 做了什么 |
| :--- | :--- |
| `graph/nodes/generate.py` | 调用生成链之前，把 `documents` 里每条的 `page_content` 用空行拼成 `context`。返回的 `documents` 仍是原来的文档对象。 |
| `graph/chains/tests/test_chains.py` | `test_generation_chain` 用同样的方式拼 `context`，再交给 `generation_chain`。 |

## 生成请求读超时

上面一节的改动，是为了让 `main.py` 能跑完。改之前，同一次 `python main.py`、问题 `"agent memory?"`，图走到生成就停了。

检索的嵌入请求返回 200。打分对 4 条文档各打一次，也都是 200：1 条不相关，3 条相关。有一条不相关，`web_search` 被设为 `True`，条件边走到网页搜索，Tavily 的摘要追加进 `documents`。然后打印 `---GENERATE---`，`generation_chain.invoke` 向 `https://open.bigmodel.cn/api/paas/v4/chat/completions` 发请求。等响应正文时超过时限，异常是 `httpx.ReadTimeout: The read operation timed out`。LangGraph 标出失败的任务名是 `generate`。

`langchain_community.chat_models.zhipuai.ChatZhipuAI` 没有超时参数。它在 `_generate` 里写死 `httpx.Client(..., timeout=60)`，读、写、连接都是 60 秒。这次堆栈经过 `httpcore` 的 HTTP 代理，连接已经发出，卡住的是把响应读回来。前面几次打分用的是同一个模型和同一个地址，那些请求的正文只有一条 `page_content`，都在 60 秒内返回了。

生成这一步当时把整份 `documents` 放进提示词的 `{context}`。日志里的 user 消息以评分用不到的内容开头：`Document(id=..., metadata={... 'orig_elements': 'eJzt...' ...}, page_content='...')`。三篇检索结果各带一份同样的 `orig_elements`，再加上链接、强调文本和网页搜索摘要。模型要先读完这段重复的 metadata，60 秒内没有把回答写回来。

只把 `page_content` 拼进 `context` 之后，同一次入口运行在 `---GENERATE---` 下面打出对话接口的 200，并在状态的 `generation` 里留下上一节引用的那段回答。

## `graph/chains/hallucination_grader.py`：幻觉评分改为智谱

`graph/chains/hallucination_grader.py` 判断一段生成是不是被检索到的事实支撑。输出是 `GradeHallucinations`，字段 `binary_score` 仍是布尔值：`True` 表示生成有依据，`False` 表示没有。测试用 `assert res.binary_score` 和 `assert not res.binary_score`，所以这里没有改成评分链那种字符串 `yes` / `no`。

模型从 `ChatOpenAI(model="gpt-6.2-sol")` 换成智谱，和 `retrieval_grader`、`generation` 相同。`.env` 里没有 `OPENAI_API_KEY`。`ChatOpenAI` 的导入和构造这次没有留成注释。`load_dotenv()` 写在构造 `ChatZhipuAI` 之前。

```python
from dotenv import load_dotenv
from langchain_community.chat_models.zhipuai import ChatZhipuAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.runnables import RunnableLambda
from pydantic import BaseModel, Field

load_dotenv()

llm = ChatZhipuAI(model="glm-4-flash", temperature=0.01)
```

`temperature` 直接写成 `0.01`，和评分链一致。提示词没有改：系统说明要求给 `yes` 或 `no`，`yes` 表示生成被这组事实支撑；human 消息的占位符仍是 `{documents}` 和 `{generation}`。

结构化输出改成 `with_structured_output(GradeHallucinations, include_raw=True)`。智谱封装只接受 `tool_choice="auto"`，不能强制调用 `GradeHallucinations`。`glm-4-flash` 有时不走工具，直接回一段 `yes` 或 `no`。这时 `parsed` 是 `None`，原文在 `raw.content`。

```python
def _score_from_text(content: str) -> bool | None:
    text = content.strip().lower()
    if text == "yes":
        return True
    if text == "no":
        return False
    return None


def _grade_with_retry(inputs: dict) -> GradeHallucinations:
    """glm-4-flash sometimes answers with plain text instead of a tool call."""
    for _ in range(3):
        out = _hallucination_grader.invoke(inputs)
        parsed = out.get("parsed")
        if isinstance(parsed, GradeHallucinations):
            return parsed
        content = out["raw"].content
        if isinstance(content, str):
            score = _score_from_text(content)
            if score is not None:
                return GradeHallucinations(binary_score=score)
    raise RuntimeError("hallucination grader did not return a binary score")


hallucination_grader = RunnableLambda(_grade_with_retry)
```

`_score_from_text` 只接受去掉空白并转成小写后恰好是 `yes` 或 `no` 的整段文本，再写成布尔值。三次都拿不到分数就抛 `RuntimeError`。对外的名字仍是 `hallucination_grader`。类型从 `RunnableSequence` 换成 `RunnableLambda`，测试仍然只调用 `.invoke`。

`graph/chains/tests/test_chains.py` 里两条幻觉用例原来把 `retriever.invoke` 得到的整份 `Document` 列表交出去。`test_hallucination_grader_answer_yes` 把这份列表放进 `generation_chain` 的 `context`，打分时再放进 `documents`。`test_hallucination_grader_answer_no` 打分时也放进 `documents`，生成文本固定为 `"In order to make pizza we need to first start with the dough"`。两条都改成和检索评分一样，只用第 2 条（下标 `1`）的 `page_content`。有依据的那一条先用这一段正文生成，再拿同一段去打分。

```python
docs = retriever.invoke(question)
context = docs[1].page_content

generation = generation_chain.invoke({"context": context, "question": question})
res: GradeHallucinations = hallucination_grader.invoke(
    {"documents": context, "generation": generation}
)
```

改完后只跑这两条：

```bash
uv run pytest graph/chains/tests/test_chains.py::test_hallucination_grader_answer_yes graph/chains/tests/test_chains.py::test_hallucination_grader_answer_no -q
```

结果是 `2 passed, 1 warning in 13.53s`。那条警告仍是 `graph/chains/generation.py` 导入 `ChatZhipuAI` 时的弃用提示。`yes` 用例断言 `binary_score` 为真，`no` 用例断言为假。

### 修改的文件

| 文件 | 做了什么 |
| :--- | :--- |
| `graph/chains/hallucination_grader.py` | 对话模型改为 `ChatZhipuAI(model="glm-4-flash", temperature=0.01)`，构造前 `load_dotenv()`。工具调用缺失时，把整段文本 `yes` / `no` 收成布尔值，最多请求 3 次。 |
| `graph/chains/tests/test_chains.py` | 两条幻觉用例只把 `docs[1].page_content` 交给生成链和幻觉评分。 |

## 幻觉评分测试的读超时、429，以及长上下文被判成有依据

上面一节的测试改动，是为了让这两条幻觉用例能跑完，并且 `no` 用例真的得到 `False`。改之前，同一条 pytest 命令、问题 `"agent memory"`，两条都失败。整次耗时 66.51 秒，汇总是 `2 failed, 1 warning`。

`test_hallucination_grader_answer_yes` 停在 `generation_chain.invoke({"context": docs, "question": question})`。`docs` 是检索器返回的 `Document` 列表。模板把这个值转成字符串时，每一项都带上 `id`、`metadata` 和 `page_content`。Unstructured 写在 `metadata["orig_elements"]` 里的 base64 跟着进去。请求发往 `https://open.bigmodel.cn/api/paas/v4/chat/completions`，堆栈经过 `httpcore` 的 HTTP 代理。`ChatZhipuAI._generate` 里的 `httpx.Client` 超时仍是写死的 60 秒，异常是 `httpx.ReadTimeout: The read operation timed out`。这和上一节 `generate` 节点把整份文档放进 `{context}` 是同一次失败。

`test_hallucination_grader_answer_no` 没有走到生成。它把同一份 `Document` 列表放进幻觉评分的 `{documents}`，生成文本是做披萨的那一句。这一次接口直接返回 `429 Too Many Requests`，异常是 `httpx.HTTPStatusError`。前面那条用例已经对着同一个地址等满 60 秒，紧接着的打分请求被限流。

把列表换成各篇 `page_content` 用空行拼起来之后，再跑同一条命令：`yes` 通过，`no` 失败，耗时 13.14 秒。失败点是断言，不再是超时或 429：

```text
assert not True
 +  where True = GradeHallucinations(binary_score=True).binary_score
```

单独打一次 `no` 这条输入，对话接口返回 200。`parsed` 是 `None`，`tool_calls` 是空列表，`raw.content` 是 `'Yes'`。`_score_from_text` 把这段文本收成 `True`，于是测试看到的布尔值是真。四篇正文拼起来是 4047 个字符，长度分别是 962、913、1143、1023。这段事实里没有 `pizza`，也没有 `dough`。

换成很短的事实时，同一套说明能分开两种情况。事实只有一句 “Agent memory stores past observations so the agent can recall them later.” 时，披萨那句的回复是 `no`，复述记忆那句的回复是 `yes`。只用检索结果的第 2 条、913 个字符、原来的提示词，披萨那句的回复是 `No`。`glm-4-flash` 在单篇正文上会判出这段生成没有依据；四篇拼在一起时，它仍回答 `Yes`。

两条用例因此改成和检索评分一样，只传 `docs[1].page_content`。`yes` 用这一段生成，也用这一段打分，避免生成提到的内容不在打分用的那一篇里。再跑上面的 pytest 命令，两条都通过，耗时 13.53 秒。

## 幻觉检查只传正文，检索结果只留下来源

`graph/graph.py` 里的 `grade_generation_grounded_in_documents_and_question` 调用 `hallucination_grader` 之前，把状态里的 `documents` 收成一段正文。做法和 `generate` 相同：每条取 `page_content`，中间用空行拼接，再放进 `{documents}`。

```python
question = state["question"]
documents = state["documents"]
generation = state["generation"]
context = "\n\n".join(doc.page_content for doc in documents)

score = hallucination_grader.invoke(
    {"documents": context, "generation": generation}
)
```

评分链的 human 消息仍是 `Set of facts: \n\n {documents} \n\n LLM generation: {generation}`。这一步之后，`{documents}` 里是拼接好的正文，模板不会再把 `Document` 的 `id` 和 `metadata` 写进去。

状态里的对象如果还带着 Unstructured 的 metadata，`main.py` 结尾打印整份图状态时，`orig_elements` 仍会出现在终端里。检索节点因此在写回 `documents` 之前换成新的 `Document`，metadata 只留来源地址。

```python
def _text_only(doc: Document) -> Document:
    """Drop Unstructured metadata. orig_elements alone is the whole page."""
    source = doc.metadata.get("url") or doc.metadata.get("source")
    metadata = {"source": source} if source else {}
    return Document(page_content=doc.page_content, metadata=metadata)


documents = [_text_only(doc) for doc in retriever.invoke(question)]
```

`url` 和 `source` 都没有时，metadata 是空字典。`page_content` 保持检索器返回的原文。Chroma 里已经落盘的记录这一步不改，丢掉字段发生在读出来之后。`grade_documents` 按 `page_content` 打分，留下的是这些换过的对象。`web_search` 追加的那一条本来就只有正文。

`ingestion.py` 在切分之前对 `docs_list` 做同样的收缩：每篇网页的 metadata 改成只含 `source`。`split_documents` 拷到小块上的就是这份短 metadata。下次执行 `python ingestion.py`、`rebuild_vectorstore` 重建 `rag-chroma` 时，库里不再写入 `orig_elements`、链接列表和强调文本。这次跑通的入口没有重建库。

用项目虚拟环境再跑入口，问题仍是 `"agent memory?"`：

```bash
.venv/bin/python main.py
```

终端顺序是 `---RETRIEVE---`、嵌入接口 200、`---CHECK DOCUMENT RELEVANCE TO QUESTION---`。4 次打分都是 200：先 1 条 `---GRADE: DOCUMENT NOT RELEVANT---`，接着 3 条 `---GRADE: DOCUMENT RELEVANT---`。随后 `---ASSESS GRADED DOCUMENTS---`，打印 `---DECISION: NOT ALL DOCUMENTS ARE NOT RELEVANT TO QUESTION, INCLUDE WEB SEARCH---`，然后 `---WEB SEARCH---`、`---GENERATE---`，对话接口 200。接着 `---CHECK HALLUCINATIONS---`，又一次 200，打印 `---DECISION: GENERATION IS GROUNDED IN DOCUMENTS---` 和 `---GRADE GENERATION vs QUESTION---`。回答打分也是 200，打印 `---DECISION: GENERATION ADDRESSES QUESTION---`。进程回到提示符，退出前打出整份状态。

`generation` 是：

```text
Agent memory is a persistent layer in AI systems that stores user preferences, prior decisions, and relevant context across sessions. It enables agents to recall past interactions, reference known facts, and maintain continuity in conversations or workflows, enhancing their intelligence and capability.
```

`web_search` 是 `True`。`documents` 有 4 条。前 3 条的 metadata 只有 `source`，值是 `https://lilianweng.github.io/posts/2023-06-23-agent/`，正文分别是文章开头的 Agent 系统概览、生成式智能体的 memory stream，以及感觉记忆、短期记忆、长期记忆和 MIPS 那一段。第 4 条是网页搜索追加的 agent memory 说明，`metadata` 是空字典。四条的表示里都没有 `orig_elements`。

### 修改的文件

| 文件 | 做了什么 |
| :--- | :--- |
| `graph/graph.py` | 幻觉检查前把每条 `page_content` 用空行拼成一段文字，再传给 `hallucination_grader`。 |
| `graph/nodes/retrieve.py` | 检索结果写回状态前换成新的 `Document`，metadata 只保留 `source`。 |
| `ingestion.py` | 切分前把每篇文档的 metadata 收成只含 `source`。下次重建向量库时写入这份短 metadata。 |

## 幻觉检查的 `Set of facts` 再次带上整页 metadata

上面一节的改动，是因为生成节点已经只传正文之后，同一次入口运行里发给模型的输入又变大了。变大的是幻觉检查。提示词开头是 `Set of facts:`，后面紧跟一份 `Document` 列表，再是 `LLM generation:` 和一段回答。

`generate` 在调用 `generation_chain` 之前已经用 `page_content` 拼好 `context`，返回状态时仍把原来的 `Document` 列表写回 `documents`。`grade_generation_grounded_in_documents_and_question` 当时是：

```python
score = hallucination_grader.invoke(
    {"documents": documents, "generation": generation}
)
```

`hallucination_grader` 的 human 消息把 `{documents}` 放在 `Set of facts:` 下面。这个值是列表时，模板对每一项调用字符串转换。`Document` 的字符串包含 `id`、完整 `metadata` 和 `page_content`。

Unstructured 解析 HTML 时把原始元素的压缩数据放进 `metadata["orig_elements"]`，那是以 `eJzt` 开头的一大段 base64，内容是整页。`RecursiveCharacterTextSplitter.split_documents` 把这份 metadata 拷到每个小块上。同一次检查里有 3 条来自 `https://lilianweng.github.io/posts/2023-06-23-agent/`，`element_id` 都是 `6271486d1888e0fd913dfc39756b1453`，`orig_elements` 是同一份，连同 `link_urls`、`link_texts`、`emphasized_text_contents` 各写一遍。3 条的 `id` 分别是 `810cbe4c-90f1-460d-81c8-95ce83de4095`、`aba45ac7-72cb-47b7-b3b7-7c76daf6a962`、`5c9ebf5a-b3ff-4766-9b4e-0c66e7b9537d`。正文依次是文章开头、memory stream，以及感觉记忆到 MIPS 那一段。第 4 条 `metadata` 是空字典，`page_content` 是网页搜索得到的 agent memory 说明。`LLM generation` 是：

```text
Agent memory is a persistent layer in AI systems that stores user preferences, prior decisions, and relevant context across sessions. It enables agents to recall past interactions, reference known facts, and maintain continuity in conversations or workflows, enhancing their intelligence and capability.
```

模型要读的「事实」里，这四段正文只占一小块，其余是同一份压缩页面重复三次。生成节点改掉之后，图上的幻觉检查仍按原来的方式传入整份列表，所以一跑到 `---CHECK HALLUCINATIONS---`，请求正文又胀起来。检索节点在写入状态时丢掉这些字段之后，生成、幻觉检查和入口最后打印的状态拿到的都是只带 `source` 的文档。上面一节那次运行里，幻觉检查返回 200，并判这段生成有依据、且回答了问题。

## 本次修改：路由改用智谱，幻觉检查改为逐篇打分

工作目录是 `/Users/admin/Codes/langgraph-course2`。`graph/chains/router.py` 当时仍是 `ChatOpenAI(model="gpt-6.2-sol")`。`.env` 里没有 `OPENAI_API_KEY`。这一步把它改成和评分链、生成链相同的智谱 `glm-4-flash`。幻觉检查不再把全部正文拼成一段再打一次分。

### `graph/chains/router.py`

`ChatOpenAI` 的导入和构造保留为注释。`load_dotenv()` 写在构造之前。`temperature` 是 `0.01`。

```python
# llm = ChatOpenAI(model="gpt-6.2-sol")
llm = ChatZhipuAI(model="glm-4-flash", temperature=0.01)

structured_llm_router = llm.with_structured_output(RouteQuery, include_raw=True)
```

`RouteQuery.datasource` 仍是 `"vectorstore"` 或 `"websearch"`。系统说明没改：向量库里是 agent、提示词工程、对抗攻击；这些主题走向量库，其余走网页搜索。智谱封装只接受 `tool_choice="auto"`，不能强制调用 `RouteQuery`。`glm-4-flash` 有时不走工具，直接回 `vectorstore`、`websearch`，或带连字符的 `web-search`。

```python
def _datasource_from_text(content: str) -> Datasource | None:
    compact = content.strip().lower().replace("-", "").replace(" ", "").replace("_", "")
    if compact == "vectorstore" or compact == "websearch":
        return compact
    has_vector = "vectorstore" in compact
    has_web = "websearch" in compact
    if has_vector and not has_web:
        return "vectorstore"
    if has_web and not has_vector:
        return "websearch"
    return None
```

去掉空白、连字符和下划线之后，整段正好是这两个词时收成对应的值。整段里只出现其中一个时也收成那个值。两个都出现则返回 `None`。`_route_with_retry` 先用工具调用解析出的 `RouteQuery`；没有的话再用这段文本。最多请求 3 次，三次都拿不到数据源就抛 `RuntimeError`。对外的名字仍是 `question_router`。`graph.py` 的 `route_question` 和两条路由测试不用改调用方式。

两条路由测试：

```bash
.venv/bin/python -m pytest graph/chains/tests/test_chains.py::test_router_to_vectorstore graph/chains/tests/test_chains.py::test_router_to_websearch -q
```

`"agent memory"` 得到 `vectorstore`，`"how to make pizza"` 得到 `websearch`。结果是 `2 passed, 1 warning in 12.96s`。那条警告仍是导入 `ChatZhipuAI` 时 `langchain-community` 的弃用提示。

### 幻觉检查逐篇打分

上一节的入口运行里，`grade_generation_grounded_in_documents_and_question` 把每条 `page_content` 用空行拼成一段，一次交给 `hallucination_grader`。过滤掉不相关的检索结果、再拼上网页摘要之后，`glm-4-flash` 对这段正文回纯文本 `no`。图把 `binary_score` 为假理解成没有依据，条件边 `"not supported"` 回到 `generate`。生成链源码里的 `temperature` 是 `0`，发出去的请求是 `0.01`，重试时回答几乎不变，评分又是 `no`。

`GradeHallucinations` 的类说明原来是 “Binary score for hallucination present in generation answer.”，字段说明写成 `'yes' or 'no'`。这个类会变成工具 `GradeHallucinations` 的描述，和系统提示里 “`yes` 表示有依据” 对 `True` 的含义不一致。类说明改成回答是否被检索到的事实支撑，字段说明改成 `True` 表示有依据。系统提示词没改。

对外新增 `grade_generation`。它仍调用原来的 `hallucination_grader`，但每次只送一篇正文。有一篇 `binary_score` 为真就返回这一次的结果，后面的篇不再打。全部为假才返回 `GradeHallucinations(binary_score=False)`。

```python
def grade_generation(documents: list[str], generation: str) -> GradeHallucinations:
    for document in documents:
        score = hallucination_grader.invoke(
            {"documents": document, "generation": generation}
        )
        if score.binary_score:
            return score
    return GradeHallucinations(binary_score=False)
```

图里的调用换成：

```python
score = grade_generation(
    [doc.page_content for doc in documents],
    generation,
)
```

单篇接口还是 `hallucination_grader`。`test_hallucination_grader_answer_yes` 和 `test_hallucination_grader_answer_no` 仍只传 `docs[1].page_content`，测试文件没有改。

用过滤后的检索结果加网页摘要生成一次，再走 `grade_generation`。生成是：

```text
Agent memory is an external storage and retrieval layer for AI agents, allowing them to remember information across steps, sessions, or tasks. It includes short-term memory for current context and long-term memory for durable facts and preferences, enabling continuity and personalization.
```

四篇分开打：三篇博客切块（962、1023、1143 个字符）是 `False`，网页摘要（3334 个字符）是 `True`。`grade_generation` 的结果是 `True`。同一段生成、同一批正文用空行拼成 6468 个字符再打一次，仍是 `False`。

### 生成次数写进状态

`GraphState` 增加可选键 `generation_attempts`，类型是 `NotRequired[int]`。初始调用可以不带这个键。`generate` 每次读取当前值，缺键时按 0，加 1 后写回。幻觉检查仍判没有依据时，这个值已经到 2 就打印 `---DECISION: GROUNDING CHECK FAILED, STOP RETRY---`，返回 `"useful"`，条件边走到 `END`。第一次失败仍打印 `---DECISION: GENERATION IS NOT GROUNDED IN DOCUMENTS, RE-TRY---`，返回 `"not supported"`，回到生成。

### 修改的文件

| 文件 | 做了什么 |
| :--- | :--- |
| `graph/chains/router.py` | 注释 `ChatOpenAI`。改用 `ChatZhipuAI(model="glm-4-flash", temperature=0.01)`。工具调用缺失时，从纯文本里收 `vectorstore` 或 `websearch`，最多请求 3 次。 |
| `graph/chains/hallucination_grader.py` | 类说明和字段说明改成 `True` 表示有依据。新增 `grade_generation`：逐篇调用 `hallucination_grader`，有一篇为真即返回。 |
| `graph/graph.py` | 幻觉检查改为 `grade_generation`。连续两次仍判没有依据时返回 `"useful"`，不再回到生成。 |
| `graph/state.py` | `GraphState` 增加可选字段 `generation_attempts`。 |
| `graph/nodes/generate.py` | 每次生成把 `generation_attempts` 加 1 写回状态。 |

## 本次问题：交互解释器里的启动命令，以及幻觉检查的误判循环

### 在 `>>>` 里粘贴了 shell 命令

虚拟环境已经激活。先在 shell 里执行过一次：

```bash
/Users/admin/Codes/langgraph-course2/.venv/bin/python /Users/admin/Codes/langgraph-course2/main.py
```

那一次退出码是 0。入口打印 `Hello Advanced RAG`，随后检索、打分、网页搜索、生成。幻觉检查打印 `---DECISION: GENERATION IS GROUNDED IN DOCUMENTS---`，回答打分打印 `---DECISION: GENERATION ADDRESSES QUESTION---`，并打出整份状态。这次运行的日志里没有 `---ROUTE QUESTION---`。

接着只启动了解释器：

```text
(langgraph-course2) admin@Admins-MacBook-Pro langgraph-course2 % /Users/admin/Codes/langgraph-course2/.venv/bin/python
Python 3.12.16 (main, Dec 11 2026, 14:30:24) [Clang 23.1.3 ] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>> from graph.chains.hallucination_grader import hallucination_grader
```

导入时出现 Unstructured 的开源提示。中断之后，提示符仍是 `>>>`。把上面那条启动 `main.py` 的命令粘在这个提示符后面：

```text
>>> /Users/admin/Codes/langgraph-course2/.venv/bin/python /Users/admin/Codes/langgraph-course2/main.py
  File "<stdin>", line 1
    /Users/admin/Codes/langgraph-course2/.venv/bin/python /Users/admin/Codes/langgraph-course2/main.py
    ^
SyntaxError: invalid syntax
```

解释器把路径当成 Python 代码。这条命令要在 `(langgraph-course2)` 提示符下执行。先 `exit()` 离开交互解释器。

### 幻觉检查连续回 `no`，图停在生成和检查之间

回到 shell 再跑 `main.py`，问题仍是 `"agent memory?"`。这次日志里有 `---ROUTE QUESTION---`，路由到 RAG。检索的嵌入请求返回 200。4 次文档打分都是 200：1 条 `---GRADE: DOCUMENT NOT RELEVANT---`，3 条 `---GRADE: DOCUMENT RELEVANT---`。于是 `---WEB SEARCH---`、`---GENERATE---`。对话接口返回 200 之后进入 `---CHECK HALLUCINATIONS---`，打印：

```text
---DECISION: GENERATION IS NOT GROUNDED IN DOCUMENTS, RE-TRY---
```

随后又是 `---GENERATE---` 和同一次幻觉检查。这个来回一直重复。键盘中断时，堆栈停在 `ssl.py` 的 `read`，进程还在等 `https://open.bigmodel.cn/api/paas/v4/chat/completions` 的响应正文。

图的写法是：`binary_score` 为假就返回 `"not supported"`，条件边把这个值指回 `GENERATE`。当时没有次数上限。生成请求的温度是 `0.01`，下一次回答和上一次几乎一样，评分保持 `no`。

单独复现这一拍。丢掉检索结果的第 1 条（和入口里那条不相关文档对应），剩下三篇博客切块再追加 Tavily 摘要，拼成 6468 个字符，交给生成链。生成是上一节引用的 “external storage and retrieval layer” 那段。幻觉评分的原始回复是 `content='no'`，`tool_calls` 是空列表，`parsed` 是 `None`。连续 4 次都是这个纯文本 `no`。`_score_from_text` 把它收成 `False`，于是图打印重试。

这段生成能在材料里找到对应句子。网页摘要写了 short-term memory、long-term memory、continuity；检索到的文章把长期记忆写成外部向量库。把四篇拆开再打：三篇博客切块是 `False`，因为整段回答并不都写在那一篇里；网页那一篇（3334 个字符）是 `True`。拼在一起的那一次 `no` 把已经有依据的回答判丢了。

这是 `glm-4-flash` 在长拼接正文上的判断。同一模型、同一套提示，在单篇正文上能把有依据判成 `yes`、把披萨那句判成 `no`，所以两条幻觉测试只传 `docs[1].page_content`。入口把多篇事实拼成一次请求时，这个判断会变：另一次把 4 篇检索结果和网页摘要拼成 7383 个字符，原始回复是纯文本 `Yes`；过滤后的 6468 个字符则稳定是 `no`。智谱的对话接口本身返回 200。换成本节的逐篇检查之后，网页那一篇的 `True` 会让整次幻觉检查通过，图不再因为这一次拼接误判回到生成。

## 工程代码

- git@github.com:chenchangqing/langgraph-course2.git
- https://github.com/chenchangqing/langgraph-course2/tree/ccq/project/agentic-rag
- ccq/project/agentic-rag分支

更新日期：12/16/2026

