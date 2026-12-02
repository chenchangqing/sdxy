# Streamlit

## Resources

* [Streamlit.io](https://streamlit.io)
* [Streamlit Documentation](https://docs.streamlit.io/)
* [Streamlit Github Repository](https://github.com/streamlit/streamlit)
* [Streamlit Chat Component Github Repository](https://github.com/AI-Yash/st-chat)
* [Streamlit Session State Documentation](https://docs.streamlit.io/develop/api-reference/caching-and-state/st.session_state)

## 修改代码逻辑

`uv init` 留下的 `main.py` 只打印一行 Hello。前端改成 Streamlit 聊天页，输入问题后调用 `backend.core.run_llm`，把回答和来源画出来。检索仍走智谱 `embedding-3`、索引 `langchain-docs-zhipu` 和 `glm-4-plus`，这一层在 [Retrieval](./retrieval.md)。

页面标题是 LangChain Documentation Helper，布局居中。侧边栏的 Clear chat 删掉 `st.session_state["messages"]` 后立刻 `st.rerun()`，下一轮会重新写入欢迎语。

```
st.set_page_config(page_title="LangChain Documentation Helper", layout="centered")
st.title("LangChain Documentation Helper")

with st.sidebar:
    st.subheader("Session")
    if st.button("Clear chat", use_container_width=True):
        st.session_state.pop("messages", None)
        st.rerun()
```

`messages` 不在 session 里时，先放一条助手欢迎语。脚本每次重跑都按这份列表重画。某条消息带 `sources` 时，来源放进折叠框。

```
if "messages" not in st.session_state:
    st.session_state.messages = [
        {
            "role": "assistant",
            "content": "Ask me anything about LangChain docs. I’ll retrieve relevant context and cite sources.",
            "sources": [],
        }
    ]

for msg in st.session_state.messages:
    with st.chat_message(msg["role"]):
        st.markdown(msg["content"])
        if msg.get("sources"):
            with st.expander("Sources"):
                for s in msg["sources"]:
                    st.markdown(f"- {s}")
```

输入框拿到问题后，先把用户消息追加进 session 并画出来，再调用 `run_llm`。`answer` 取返回字典里的字符串，空白时显示 `(No answer returned.)`。`_format_sources` 从 `context` 的 Document 上读 `metadata["source"]`，没有来源时写成 `Unknown`。回答和来源再写回 session，下次重跑还在。调用失败时页面显示错误和异常，进程继续跑。

```
def _format_sources(context_docs: List[Any]) -> List[str]:
    return [
        str((meta.get("source") or "Unknown"))
        for doc in (context_docs or [])
        if (meta := (getattr(doc, "metadata", None) or {})) is not None
    ]

prompt = st.chat_input("Ask a question about LangChain…")
if prompt:
    st.session_state.messages.append({"role": "user", "content": prompt, "sources": []})
    result = run_llm(prompt)
    answer = str(result.get("answer", "")).strip() or "(No answer returned.)"
    sources = _format_sources(result.get("context", []))
    st.session_state.messages.append(
        {"role": "assistant", "content": answer, "sources": sources}
    )
```

## 测试运行及问题解决

在项目目录按课程命令启动：

```
pipenv run streamlit run main.py
```

```
zsh: command not found: pipenv
```

本机没有 `pipenv`。仓库在 `8fca045` 已换成 `uv`，依赖在 `.venv`，锁文件是 `uv.lock`。用 `uv run` 才会进这个环境。直接敲 `streamlit` 会落到终端里的 Anaconda `(base)`，那边是 1.37.1；项目要求 `streamlit>=1.67.0`，`.venv` 里是 1.67.0。

```
uv run streamlit run main.py --server.headless true
```

`--server.headless true` 让 Streamlit 以无界面模式启动：只在后台提供网页，启动时不自动打开浏览器。在自己的终端里希望弹出浏览器时，去掉这个参数：

```
uv run streamlit run main.py
```

启动成功，Uvicorn 听在 8501：

```
Collecting usage statistics. To deactivate, set browser.gatherUsageStats to false.

2026-12-02 16:10:13.043 Uvicorn server started on :::8501

  You can now view your Streamlit app in your browser.

  Local URL: http://localhost:8501
  Network URL: http://17.243.166.78:8501
  External URL: http://114.94.64.20:8501

  For better performance, install the Watchdog module:

  $ xcode-select --install
  $ pip install watchdog
```

浏览器打开 http://localhost:8501。日志里的 Watchdog 是文件变更监控的性能提示，不装也能改完代码后自动重跑，只是检测会慢一些。要关掉启动时的用量统计，在用户目录的 Streamlit 配置里把 `browser.gatherUsageStats` 设为 `false`。

页面左侧是 Session，Clear chat 在侧边栏。主区域先是欢迎语，接着是两轮对话：先问「你好」，再问「什么是LangChain」。第二轮回答按检索结果写出定义和核心功能，输入框停在底部。

![](./images/assistant_04.png)

`.env` 里开了 `LANGSMITH_TRACING`，项目名是 `documentation-helper`。同一次「什么是LangChain」在 LangSmith 里是一条 LangGraph trace，4:10 PM，总时长 6.94 秒，7 步。瀑布图先走 `glm-4-plus`（0.94 秒，266 tokens），再调用 `retrieve_context`（1.63 秒，里面是 `VectorStoreRetriever`），最后再走一次 `glm-4-plus`（4.36 秒，3.574K tokens）写出回答。右侧 Input 是用户问题，Output 是中文回答；`retrieve_context` 的来源是 `https://docs.langchain.com/oss/python/langgraph/overview.md`。

![](./images/assistant_03.png)

[ccq/3-frontend-finish](https://github.com/chenchangqing/documentation-helper/tree/ccq/3-frontend-finish)

26.12.02
