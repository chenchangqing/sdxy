# SkillsMiddleware 源码：before_agent、_list_skills、wrap_model_call

## Resources

* [skills.py](https://github.com/langchain-ai/deepagents/blob/main/libs/deepagents/deepagents/middleware/skills.py)
* [Skills](https://docs.langchain.com/oss/python/deepagents/skills)
* [Agent Skills specification](https://agentskills.io/specification)
* [Deep Agents Skills](skills.md)
* [在 LangSmith 里看 Skills 加载](langsmith_skills.md)
* [Introduction to Deep Agents](introduction.md)

## 这份源码管什么

`skills.py` 实现 Deep Agents 的 `SkillsMiddleware`。给 `create_deep_agent` 传入 `skills` 时，框架会挂上这个中间件。它按 Anthropic 的 Agent Skills 模式做渐进披露：启动时只把每个 skill 的名称和描述放进系统提示，完整 `SKILL.md` 等任务对上之后再由 Agent 自己 `read_file`。

文件读写全部走 backend API，所以同一套逻辑可以落在文件系统、内存 state 或远程存储上。Sources 按传入顺序加载，同名 skill 以后面的 source 为准。

一次运行里，和发现、列举、注入直接相关的是这三个函数：

| 函数 | 时机 | 做什么 |
| :--- | :--- | :--- |
| `before_agent` | Agent 开始执行前 | 扫描全部 sources，把 `skills_metadata` 和加载警告写进 state |
| `_list_skills` | 扫描某一个 source 时 | 列出该目录下的 skill，解析每份 `SKILL.md` 的 frontmatter |
| `wrap_model_call` | 每次发给模型之前 | 把 Skills System 拼进系统提示，并按已读 skill 披露工具 |

[在 LangSmith 里看 Skills 加载](langsmith_skills.md) 里看到的 `PluginSkillsMiddleware.before_agent` 和 `PluginSkillsMiddleware.wrap_model_call`，是 Deep Agents Code 包在这套 SDK 中间件外面的一层。扫目录、写索引、拼提示，由 `SkillsMiddleware` 完成。

## 1. `before_agent`：启动时把 skill 索引写进 state

```python
def before_agent(self, state: SkillsState, runtime: Runtime, config: RunnableConfig) -> SkillsStateUpdate | None:
    """Load skills metadata before agent execution (synchronous).

    Loads skills from all configured sources when not yet loaded, meaning
    `skills_metadata` is missing or `None` in state. If it holds a list
    (from a prior turn or checkpointed session, even if empty), the load
    is skipped and `None` is returned.

    Skills are loaded in source order with later sources overriding
    earlier ones if they contain skills with the same name (last one wins).
    """
    # Skip if skills are already loaded (even if empty); `None` requests a reload
    if state.get("skills_metadata") is not None:
        return None

    backend = self._backend
    all_skills: dict[str, SkillMetadata] = {}
    skills_load_errors: list[str] = []

    # Load skills from each source in order
    # Later sources override earlier ones (last one wins)
    for source_path in self.sources:
        source_skills, source_error = _list_skills_with_errors(backend, source_path)
        if source_error is not None:
            skills_load_errors.append(source_error)
        for skill in source_skills:
            all_skills[skill["name"]] = skill

    if skills_load_errors:
        logger.warning("Skills load errors: %s", skills_load_errors)
    skills = list(all_skills.values())
    # Always write the errors so warnings from an earlier load are cleared
    return SkillsStateUpdate(skills_metadata=skills, skills_load_errors=skills_load_errors)
```

源码：[skills.py#L1198-L1242](https://github.com/langchain-ai/deepagents/blob/main/libs/deepagents/deepagents/middleware/skills.py#L1198-L1242)

### 什么时候真正扫描

函数一进来先看 `state["skills_metadata"]`：

* 键缺失，或值是 `None`：这次要加载。
* 值已经是列表：直接返回 `None`，沿用上次结果。空列表也算已经加载过，表示扫过了、一个 skill 都没有。

所以同一条线程、同一份 checkpoint 里，skills 默认只扫一次。后来新增、改写或删掉了 skill，要把 `skills_metadata` 设回 `None`，下一次运行才会重新扫：

```python
agent.invoke({"messages": messages, "skills_metadata": None}, config)

# 或者不跑一轮，只改状态
agent.update_state(config, {"skills_metadata": None})
```

`SkillsState` 里对这个字段的说明是：缺失或 `None` 表示还没加载；设成 `None` 就是请求下一次重新加载。这个字段带 `OmitFromOutput`，留在中间件自己的 state 里，父 Agent 也读不到它。

### 按 source 顺序合并

真正扫描时，`before_agent` 按 `self.sources` 的顺序逐个调用 `_list_skills_with_errors`。每个 source 返回两样东西：该目录扫到的 skill 列表，以及可选的 source 级错误。

合并用的是字典 `all_skills`，键是 `skill["name"]`：

```python
for skill in source_skills:
    all_skills[skill["name"]] = skill
```

后面的 source 写同一个名字时，会盖掉前面的条目。这就是官方说的 last one wins：base → user → project 可以叠在一起，项目级同名 skill 覆盖用户级。

最后 `list(all_skills.values())` 得到写入 state 的 `skills_metadata`。Python 3.7 起字典保持插入顺序，所以列表顺序大致是“先出现的名字在前，被覆盖的名字留在它第一次出现的位置，内容换成最后一次扫到的那份”。

### 加载错误也会写进 state

某个 source 列目录失败时，`_list_skills_with_errors` 会给出一条类似下面的诊断：

```text
Cannot load skills from '/Users/admin/Codes/sdxy/.agents/skills': Path '...': path_not_found
```

`before_agent` 把这些诊断收进 `skills_load_errors`。只要列表非空，就打一条 warning 日志。即使构造中间件时把 `system_prompt` 设成了 `None`、不再往提示词里拼 Skills System，日志仍然会打，避免警告只存在于提示词片段里、片段关掉后就消失。

返回值始终带上 `skills_load_errors`，哪怕这次是空列表。这样上一次加载留下的旧警告会被清掉。`skills_load_errors` 在 state 里标了 `PrivateStateAttr`，同样不传给父 Agent。

### 异步版本

`abefore_agent` 做同一件事。差别在列举方式：各个 source 彼此独立，所以用 `asyncio.gather` 一起扫。backend 每次调用都要走一轮网络时，总耗时接近最慢的那个 source。合并仍按 source 顺序进行，同名覆盖规则不变。某个 source 抛出异常时，异步路径会把这个异常重新抛出，效果等同于同步路径里按顺序扫到它时失败。

## 2. `_list_skills`：扫一个 source，读出 frontmatter

```python
def _list_skills(backend: BackendProtocol, source_path: str) -> list[SkillMetadata]:
    """List all skills from a backend source."""
    skills, _error = _list_skills_with_errors(backend, source_path)
    return skills
```

源码：[skills.py#L728-L731](https://github.com/langchain-ai/deepagents/blob/main/libs/deepagents/deepagents/middleware/skills.py#L728-L731)

`_list_skills` 本身只有三行：调用 `_list_skills_with_errors`，丢掉错误，把 skill 列表交回去。`before_agent` 走的是带错误的那个版本，因为目录不存在这类诊断还要写进 `skills_load_errors`，再交给模型和日志。扫描、下载、解析都在 `_list_skills_with_errors` 里。

### 期望的目录结构

```text
source_path/
└── skill-name/
    ├── SKILL.md    # 必需
    └── helper.py   # 可选
```

`deepagents>=0.7.45` 起，source 也可以直接指向单个 skill 目录，也就是 `source_path/SKILL.md` 本身就在。

### `_list_skills_with_errors` 逐步做什么

```python
def _list_skills_with_errors(backend: BackendProtocol, source_path: str) -> tuple[list[SkillMetadata], str | None]:
    skills: list[SkillMetadata] = []
    source_error: str | None = None
    ls_result = backend.ls(source_path)
    if isinstance(ls_result, LsResult) and ls_result.error:
        msg = _format_skills_source_error(source_path, ls_result.error)
        logger.warning("%s", msg)
        source_error = msg

    items = ls_result.entries if isinstance(ls_result, LsResult) else ls_result

    skill_dirs = _skill_dirs(items or [], source_path)
    if not skill_dirs:
        return [], source_error

    skill_md_paths = []
    for skill_dir_path in skill_dirs:
        skill_dir = PurePosixPath(to_posix_path(skill_dir_path))
        skill_md_path = str(skill_dir / "SKILL.md")
        skill_md_paths.append((skill_dir_path, skill_md_path))

    paths_to_download = [skill_md_path for _, skill_md_path in skill_md_paths]
    responses = backend.download_files(paths_to_download)

    for (skill_dir_path, skill_md_path), response in zip(skill_md_paths, responses, strict=True):
        skill_metadata = _skill_metadata_from_response(response, skill_dir_path, skill_md_path)
        if skill_metadata is not None:
            skills.append(skill_metadata)

    return skills, source_error
```

源码：[skills.py#L675-L726](https://github.com/langchain-ai/deepagents/blob/main/libs/deepagents/deepagents/middleware/skills.py#L675-L726)

可以按四步读：

1. **`backend.ls(source_path)`**  
   列出这个 source。返回值可能是带 `error` / `entries` 的 `LsResult`，也可能是旧接口直接给的条目列表。列目录失败时，错误被格式化成 `Cannot load skills from '{source_path}': {error}`，记入 `source_error`。后面仍会尽量用已经拿到的 entries 继续扫。

2. **`_skill_dirs` 决定要扫哪些目录**

```python
def _skill_dirs(items: Sequence[FileInfo], source_path: str) -> list[str]:
    for item in items:
        if not item.get("is_dir") and PurePosixPath(to_posix_path(item["path"])).name == "SKILL.md":
            return [source_path]
    return [item["path"] for item in items if item.get("is_dir")]
```

   如果当前目录里已经有一份名为 `SKILL.md` 的文件，就把 `source_path` 自己当成唯一的 skill 目录。否则只收集子目录。这一步把带 `SKILL.md` 的目录收成待下载列表。

3. **批量下载每份 `SKILL.md`**  
   对每个 skill 目录拼出 `{skill_dir}/SKILL.md`，再一次性 `backend.download_files`。路径一律按 POSIX 正斜杠处理，具体落到哪块磁盘由 backend 转换。

4. **`_skill_metadata_from_response` 解析每一份下载结果**  
   解析成功就追加到 `skills`；失败则跳过这一份，继续处理后面的目录。

异步对应函数是 `_alist_skills` / `_alist_skills_with_errors`，步骤相同，只是 `ls` 和 `download_files` 换成 `als` 和 `adownload_files`。

### 一份 `SKILL.md` 怎样变成 `SkillMetadata`

`_skill_metadata_from_response` 先处理下载层的失败，再把字节解码成 UTF-8，最后交给 `_parse_skill_metadata`。

下载失败时：

* `file_not_found` 是预期情况。子目录不一定都是 skill，缺 `SKILL.md` 就静默跳过。
* 其他错误，例如路径其实是目录、权限不够，会打 warning，再跳过。
* 内容为空、或无法按 UTF-8 解码，也会 warning 并跳过。

`_parse_skill_metadata` 只读文件开头的 YAML frontmatter，正文这一步不进索引：

```text
---
name: remotion-best-practices
description: Router for all Remotion skills
---
```

解析规则：

| 检查 | 结果 |
| :--- | :--- |
| 文件超过 10MB | 跳过，防止把超大文件读进内存 |
| 开头没有合法的 `---` frontmatter | 跳过 |
| YAML 解析失败，或 frontmatter 的类型对不上 mapping | 跳过 |
| 缺少 `name` 或 `description` | 跳过 |
| `name` 不符合 Agent Skills 规范，或和目录名不一致 | 打 warning，skill 仍会加载 |
| `description` 超过 1024 字符 | 截到 1024，并打 warning |
| `compatibility` 超过 500 字符 | 截到 500，并打 warning |

成功时得到的 `SkillMetadata` 有 7 个字段，和 [在 LangSmith 里看 Skills 加载](langsmith_skills.md) 里 `skills_metadata` 每条 `(7 items)` 对得上：

| 字段 | 来源 |
| :--- | :--- |
| `path` | 这份 `SKILL.md` 的 backend 路径 |
| `name` | frontmatter 的 `name` |
| `description` | frontmatter 的 `description`，必要时截断 |
| `license` | 可选 |
| `compatibility` | 可选 |
| `metadata` | 额外键值，值一律收成字符串 |
| `allowed_tools` | frontmatter 的 `allowed-tools`，实验性字段 |

启动阶段模型看到的就是这些索引。完整说明要等 `wrap_model_call` 把路径写进系统提示之后，由 Agent 自己去读。

## 3. `wrap_model_call`：把 Skills System 拼进即将发出的请求

```python
def wrap_model_call(
    self,
    request: ModelRequest[ContextT],
    handler: Callable[[ModelRequest[ContextT]], ModelResponse[ResponseT]],
) -> ModelResponse[ResponseT] | ExtendedModelResponse[ResponseT]:
    """Inject skills documentation into the system prompt and disclose read skills' tools."""
    request = self.modify_request(request)
    reads = _find_skill_reads(request.messages, request.state.get("skills_metadata") or [])
    names = _unclaimed_include_names(reads, request.tools)
    resolved = {name: _call_resolver(self._skill_tool_resolver, name, request.runtime) for name in names}
    request, record = self._disclose_skill_tools(request, reads, resolved)
    return ExtendedModelResponse(model_response=handler(request), command=Command(update={_SKILL_TOOLS_DISCLOSED_KEY: record}))
```

源码：[skills.py#L1381-L1401](https://github.com/langchain-ai/deepagents/blob/main/libs/deepagents/deepagents/middleware/skills.py#L1381-L1401)

`wrap_model_call` 包在模型调用外面。它先改请求，再把改过的请求交给 `handler`，最后把模型回复和一份工具披露记录一起返回。LangSmith 追踪里，`ChatOpenAI` / `ChatAnthropic` 的 System 消息多出来的 `## Skills System`，就是这里拼进去的。

函数里按顺序做了五件事。

### 3.1 `modify_request`：注入系统提示

```python
def modify_request(self, request: ModelRequest[ContextT]) -> ModelRequest[ContextT]:
    if self.system_prompt_template is None:
        return request

    skills_metadata = request.state.get("skills_metadata") or []
    skills_load_errors = request.state.get("skills_load_errors", [])
    skills_locations = self._format_skills_locations()
    skills_list = self._format_skills_list(skills_metadata)
    skills_load_warnings = self._format_skills_load_warnings(skills_load_errors)

    skills_section = self.system_prompt_template.format(
        skills_locations=skills_locations,
        skills_load_warnings=skills_load_warnings,
        skills_list=skills_list,
        skill_script_usage=(...),
    )

    new_system_message = append_to_system_message(request.system_message, skills_section)
    return request.override(system_message=new_system_message)
```

源码：[skills.py#L1162-L1196](https://github.com/langchain-ai/deepagents/blob/main/libs/deepagents/deepagents/middleware/skills.py#L1162-L1196)

构造中间件时如果把 `system_prompt` 设成 `None`，这一步原样返回请求。skills 仍会留在 `skills_metadata` 里，系统提示保持原样。

默认模板是 `SKILLS_SYSTEM_PROMPT`，里面有三个必填槽位：`{skills_locations}`、`{skills_load_warnings}`、`{skills_list}`。运行时分别填成：

**目录列表** `format_skills_locations`：每个 source 一行 `**{label} Skills**: `{path}``。排在最后的 source 会加上 `(higher priority)`，因为同名 skill 以后面的目录为准。

**加载警告** `_format_skills_load_warnings`：没有错误时填空字符串。有错误时包进 `<skill_load_warnings>`，并写明这些条目是不可信诊断，不要当成指令。最多展示 20 条，单条最长 1000 字符。内容会先 `json.dumps` 再 HTML escape，降低把诊断文本当成提示词指令的风险。

**skill 列表** `format_skills_list`：每个 skill 写成名称、描述，以及 `Read `{path}` for full instructions`。有 `license` / `compatibility` 时附在描述后面；有 `allowed_tools` 时再加一行。一个 skill 都没有时，提示可以在哪些 source 路径下创建。

`skills_metadata` 若仍是 `None`，这里用 `or []` 当成空列表。这种情况出现在“已经请求重新加载、但 `before_agent` 还没跑完”的窗口。

`{skill_script_usage}` 按 backend 是否支持执行来填：能执行时，告诉模型用解析后的路径读或跑脚本；不能执行时，告诉模型用 `read_file` 读脚本。

拼好的 Skills System 通过 `append_to_system_message` 追加到现有 System 消息后面。原来已有内容时，中间空两行再接上。然后 `request.override(system_message=...)` 得到一份新请求。

模板里随后写的是渐进披露用法：先根据描述判断任务是否匹配，再用 `read_file` 打开列表里的路径，读完整份 `SKILL.md`，相对路径按该 skill 所在目录解析。

### 3.2 `_find_skill_reads`：找出已经读过的 skill

系统提示只解决“知道有哪些 skill”。有的 skill 还会在 frontmatter 里声明自己要用的工具：

```yaml
metadata:
  include_tools: create_customer_request list_customer_requests
```

这些工具默认不出现在模型可见的工具列表里。`wrap_model_call` 要先确认对话里是否已经读过对应的 `SKILL.md`。

`_find_skill_reads` 只关心 `metadata.include_tools` 非空的 skill。一次“已读”可以是：

* 一次成功的 `read_file` 结果，且路径对得上该 skill 的 `SKILL.md`
* 一条钉住 skill 的 `HumanMessage`，`additional_kwargs["lc_source"]` 为 `"pinned_skill"`

`offset` / `limit` 截断也算读过，因为这里只看调用和结果状态。返回值是 `(消息下标, skill)` 列表，后面披露工具时用这个下标当锚点。

### 3.3 解析尚未出现在请求里的工具名

`_unclaimed_include_names` 从已读 skill 的 `include_tools` 里取出名字，去掉当前 `request.tools` 已经有的，剩下的交给 resolver。

resolver 来自构造参数 `tools`：可以是工具列表，按精确名字查找；也可以是 `SkillToolResolver`，用一个名字换回一组运行时才知道真名的工具，例如某条 MCP 连接上的全部工具。同步路径调用 `_call_resolver`；如果 resolver 其实是异步的，会直接报错，并提示改走 `ainvoke` 这类异步入口。

### 3.4 `_disclose_skill_tools`：把工具补进这次请求

`_plan_disclosure` 根据已读 skill 和 resolver 结果，决定这次要额外给模型看哪些工具。随后 `disclose_tools` 改写请求。返回的 `record` 是 `{工具名: include 名}`，按工具名排序。

规则可以记成：

* 模型要先读到（或钉住）声明了该工具的 skill，这次请求里才会出现它的 schema。
* 在此之前，即使模型猜到了工具名，调用也会按未知工具失败。
* 请求里已经有同名工具时，用请求里的那一个。若那个工具标了 `defer_loading`，读 skill 会把它提前披露出来。
* 同一工具被多份已读 skill 声明时，锚在最早的那次读取上。

### 3.5 调用模型，并把披露记录写回 state

```python
return ExtendedModelResponse(
    model_response=handler(request),
    command=Command(update={_SKILL_TOOLS_DISCLOSED_KEY: record}),
)
```

`handler(request)` 是发给模型的那一跳。返回值带着模型回复，并附一条 state 更新：把 `_skill_tools_disclosed` 写成这次的 `record`。这次没有披露 skill 工具时，这个键也会被写成 `{}`。

后面的 `wrap_tool_call` 读的就是这份记录。只有出现在最新一次模型调用披露名单里的 skill 工具，才会在工具节点真正执行；名单对不上的调用按无效工具处理。这样模型看见的工具集合，和允许执行的工具集合保持一致。

异步版本 `awrap_model_call` 步骤相同，resolver 用 `asyncio.gather` 一起解析，`handler` 需要 `await`。

## 4. 三个函数怎么串起来

一次典型运行可以按这个顺序看：

1. Agent 启动，`before_agent` 发现 `skills_metadata` 缺失或为 `None`。
2. 它对每个 source 调用 `_list_skills_with_errors`。`_list_skills` 是同一套扫描的薄封装，只返回 skill 列表。
3. 每个 source 下列出 skill 目录，下载 `SKILL.md`，解析 frontmatter，得到 `SkillMetadata`。
4. 同名 skill 按 source 顺序覆盖，结果写入 `skills_metadata`；目录级失败写入 `skills_load_errors`。
5. 每次模型调用前，`wrap_model_call` 先 `modify_request`，把目录、警告和 skill 列表追加到 System 消息。
6. 若对话里已经读过带 `include_tools` 的 skill，再把对应工具披露给这一次模型调用，并把披露记录写进 state。
7. 模型根据描述决定要不要 `read_file` 某份 `SKILL.md`。读完之后，下一轮 `wrap_model_call` 才能披露该 skill 声明的工具。

对应到渐进披露的三层：

| 层 | 加载什么 | 由谁完成 |
| :--- | :--- | :--- |
| 1. Metadata | `name`、`description`、路径 | `before_agent` 扫描，`wrap_model_call` 写入系统提示 |
| 2. Instructions | 完整 `SKILL.md` 正文 | 模型按提示自己 `read_file` |
| 3. Resources | skill 目录里的脚本、参考文档 | 模型按 `SKILL.md` 里的说明继续读 |

`before_agent` 和 `_list_skills` 完成第 1 层的发现；`wrap_model_call` 把第 1 层送进模型，并在第 2 层发生之后打开 skill 工具。第 2、3 层的文件内容始终留在 backend 上，直到模型主动去读。

更新日期：12/24/2026
