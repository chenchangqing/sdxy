# Build an Agentic RAG System

## Resources
- [Advance RAG control flow with Mistral and LangChain: Corrective RAG, Self-RAG, Adaptive RAG](https://www.youtube.com/watch?v=sgnrL7yo1TE)
- [Mistral Cookbook: LangChain](https://github.com/mistralai/cookbook/tree/main/third_party/langchain)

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

`graph` 下面再分两个子包。`chains` 放链，`nodes` 放图节点。`consts.py`、`state.py`、`graph.py` 是包内模块，目前都是空文件，只占好位置。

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
| `graph/state.py` | 空文件，预留给图的状态。 |
| `graph/graph.py` | 空文件，预留给图的组装。 |
| `graph/nodes/__init__.py` | 空文件。`nodes` 是 `graph` 的子包。 |
| `graph/chains/__init__.py` | 空文件。`chains` 是 `graph` 的子包。 |
| `graph/chains/tests/__init__.py` | 空文件。`tests` 是 `chains` 的子包。 |
| `graph/chains/tests/test_chains.py` | 占位测试 `test_foo`，断言 `1 == 1`。 |

