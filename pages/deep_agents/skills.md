# Deep Agents Skills

## Resources

* [Skills](https://docs.langchain.com/oss/python/deepagents/skills)
* [Deep Agents Code：Memory and Skills](https://docs.langchain.com/oss/deepagents/code/memory-and-skills)
* [Remotion Agent Skills](https://remotion.dev/docs/ai/skills)
* [remotion-dev/skills](https://github.com/remotion-dev/skills)
* [Skills CLI](https://github.com/vercel-labs/skills)
* [Introduction to Deep Agents](introduction.md)
* [SkillsMiddleware 源码：before_agent、_list_skills、wrap_model_call](skills_middleware.md)
* [安装 LangSmith](langsmith.md)
* [在 LangSmith 里看 Skills 加载](langsmith_skills.md)

## Skills 是什么

Skills 把领域知识、工作流、脚本和参考文档收成可复用目录。每个 skill 是一个文件夹，里面至少有一份 `SKILL.md`：YAML frontmatter 写 `name` 和 `description`，正文写 Agent 真正要遵守的步骤。

Deep Agents 启动时只读各 skill 的名称和描述。任务对上某个 skill 之后，才去读完整说明和附属文件。这样启动上下文保持短，需要时再展开。

Deep Agents Code 启动时会从这些目录发现 skills：

```text
~/.deepagents/<agent_name>/skills/
~/.agents/skills/
.deepagents/skills/
.agents/skills/
~/.claude/skills/          (experimental)
.claude/skills/            (experimental)
```

社区 skill 可以用 Vercel 的 Skills CLI 安装。本次记录的是把 Remotion 官方 skills 装到本机全局目录。

## SkillsMiddleware 怎么跑

<img src="images/skills_middleware_flow.jpg" width=55%/>

这张图画的是挂上 `SkillsMiddleware` 之后，一次会话里 skills 怎么进入 Agent 循环。橙色两步是中间件自己做的事，蓝色是原来的模型调用和工具循环。

图的读法是：从上往下先看启动，再看每一轮模型调用。`before_agent` 只跑一次；后面每次发给模型之前，都会再走一遍 `wrap_model_call`。

### 图中节点

1. **`Session Start`**
   会话开始。此时模型还没看到任何 skill。

2. **`before_agent: Load skills from backend, store in state (runs once)`**
   Agent 真正执行前，中间件从 backend 扫描 skill 目录，读每份 `SKILL.md` 的 frontmatter，把索引写进 state。图上写明 `runs once`：同一条线程里默认只扫一次，后面几轮直接用已经存好的 `skills_metadata`。

3. **`wrap_model_call: Format skills metadata, inject into system prompt`**
   每次调用模型之前，中间件把 skill 名称、描述和路径整理成 Skills System，拼进系统提示。这一步送进去的是索引。完整 `SKILL.md` 仍留在文件里。

4. **`LLM Call`**
   模型带着更新后的系统提示做这一轮推理。任务对上某个 skill 的描述时，它会决定去读对应路径。

5. **`Tool call?`**
   看模型这一轮要不要调工具。读 skill 文件用的就是普通的 `read_file`，也走这条分支。

6. **`Yes` → `Execute Tool`**
   执行工具。如果这次读的是某份 `SKILL.md`，完整说明就进入对话。执行完后，箭头回到 `wrap_model_call`，下一轮再带着新的对话去调模型。

7. **`No` → `Final Response`**
   模型不再调工具，这一轮结束，把最终回答交回用户。

左边那条回环是关键：工具跑完后回到的是 `wrap_model_call`，不会重新跑 `before_agent`。所以 skill 目录只在启动时扫一次，而系统提示会在每一轮模型调用前重新注入。

对应到渐进披露：

| 阶段 | 图上的位置 | 模型拿到什么 |
| :--- | :--- | :--- |
| 发现 | `before_agent` | 还没进模型，索引先写进 state |
| 注入 | `wrap_model_call` | 名称、描述、路径 |
| 展开 | `Execute Tool` 里的 `read_file` | 完整 `SKILL.md` 和附属文件 |

源码里 `before_agent`、`_list_skills`、`wrap_model_call` 各自做什么，见 [SkillsMiddleware 源码](skills_middleware.md)。追踪里这两步长什么样，见 [在 LangSmith 里看 Skills 加载](langsmith_skills.md)。

### Mermaid 还原

```mermaid
graph TB
    Start[Session Start] --> Before["before_agent: Load skills from backend, store in state"]
    Before --> Wrap["wrap_model_call: Format skills metadata, inject into system prompt"]
    Wrap --> LLM[LLM Call]
    LLM --> Tool{Tool call?}
    Tool -->|Yes| Exec[Execute Tool]
    Exec --> Wrap
    Tool -->|No| Final[Final Response]
```

## 安装 Remotion Skills

Remotion 官方文档给出的命令是：

```bash
npx skills add remotion-dev/skills
```

本次在项目目录 `/Users/admin/Codes/sdxy` 里执行。Skills CLI 版本是 `skills@1.12.2`，来源仓库是 `https://github.com/remotion-dev/skills.git`。

### 1. 第一次 clone 超时

第一次直接运行：

```bash
npx skills add remotion-dev/skills
```

CLI 提示需要安装 `skills@1.12.2`，确认 `y` 之后开始 clone。300 秒后失败：

```text
[SKILLS_GIT_CLONE_TIMEOUT] Clone timed out after 300s.
```

原因是访问 GitHub 超时。随后给当前终端加上本机代理，再重试同一条命令：

```bash
export https_proxy=http://127.0.0.1:7890 http_proxy=http://127.0.0.1:7890 all_proxy=socks5://127.0.0.1:7890
npx skills add remotion-dev/skills
```

这次仓库 clone 成功，并找到 14 个 skills。

### 2. 交互选择

clone 成功后，CLI 依次确认安装内容、范围、目标和方式。本次选择如下。

| 步骤 | 本次选择 |
| :--- | :--- |
| 要安装的 skills | 全部 14 个 |
| 安装范围 | Global |
| 安装到哪些 Agent | Universal (49) + Antigravity、CodeBuddy、Trae、Trae CN |
| 安装方式 | Symlink (Recommended) |

14 个 skills 是：

```text
remotion-best-practices
remotion-captions
remotion-create
remotion-docs
remotion-elements
remotion-interactivity
remotion-license
remotion-maps
remotion-markup
remotion-multimedia
remotion-render
remotion-saas
remotion-studio
remotion-upgrade
```

`remotion-best-practices` 是总入口，会按任务再转到 create、markup、maps 等具体 skill。

Agent 列表里，实心绿点表示选中，空心圆表示未选。本次额外勾选了四个 Agent：

<img src="images/skills_remotion_agents_01.png" width=70%/>

上图选中了 **Antigravity**（`/Users/admin/.gemini/config/skills`）和 **CodeBuddy**（`/Users/admin/.codebuddy/skills`）。同一屏里的 AiderDesk、AstrBot、IBM Bob、Claude Code、OpenClaw、CodeArts Agent 保持未选。

<img src="images/skills_remotion_agents_02.png" width=70%/>

上图选中了 **Trae**（`/Users/admin/.trae/skills`）和 **Trae CN**（`/Users/admin/.trae-cn/skills`）。Ona、Terramind、Tinycloud、Neovate、AdaL 保持未选。

<img src="images/skills_remotion_agents_03.png" width=70%/>

上图是同一列表里未勾选的一段：Codemaker、Continue、Cortex Code、Hermes Agent、inference.sh、Kode、Lingma、Moxby。`>` 只是当前光标位置，空心圆表示没有选中。

Universal 这一组走共享目录 `~/.agents/skills`。安装器摘要写成 `universal (16)`，对应本机实际会用到这套共享目录的 16 个 Agent，包括 Amp、Cline、Codex、Cursor、Gemini CLI 等。另外 4 个是上面勾选的 Antigravity、CodeBuddy、Trae、Trae CN，安装方式是 symlink。

Deep Agents Code 启动时也会读 `~/.agents/skills/`，所以全局装进这个目录后，`dcode` 也能发现这些 skills。

### 3. 安全扫描

安装前，CLI 用 Gen、Socket、Snyk 扫了一遍。本次结果是：Gen 全部 Safe，Socket 全部 0 alerts；Snyk 对部分 skill 标了 High 或 Medium。

| Skill | Gen | Socket | Snyk |
| :--- | :--- | :--- | :--- |
| remotion-best-practices | Safe | 0 alerts | High |
| remotion-captions | Safe | 0 alerts | Medium |
| remotion-create | Safe | 0 alerts | Low |
| remotion-docs | Safe | 0 alerts | High |
| remotion-elements | Safe | 0 alerts | Medium |
| remotion-interactivity | Safe | 0 alerts | Low |
| remotion-license | Safe | 0 alerts | High |
| remotion-maps | Safe | 0 alerts | High |
| remotion-markup | Safe | 0 alerts | High |
| remotion-multimedia | Safe | 0 alerts | Low |
| remotion-render | Safe | 0 alerts | High |
| remotion-saas | Safe | 0 alerts | Medium |
| remotion-studio | Safe | 0 alerts | Low |
| remotion-upgrade | Safe | 0 alerts | Low |

High / Medium 会触发确认：

```text
Security findings flagged above. Proceed with installation anyway?
```

* **Yes**：继续安装。
* **No**：取消本次安装，skills 不会写入磁盘。

这些提示来自官方 Remotion 仓库的 skill 说明本身，例如文档搜索用的公开 Algolia key、地图 skill 会把用户自己的地图 API key 写入项目文件、Elements 会读取第三方组件库页面。本次来源是 Remotion 官方仓库，确认后选了 **Yes**。

### 4. 安装结果

14 个 skills 都装进了 `~/.agents/skills`：

```text
◆  Installed 14 skills
│    ~/.agents/skills
│      ✓ remotion-best-practices
│      ✓ remotion-captions
│      ✓ remotion-create
│      ✓ remotion-docs
│      ✓ remotion-elements
│      ✓ remotion-interactivity
│      ✓ remotion-license
│      ✓ remotion-maps
│      ✓ remotion-markup
│      ✓ remotion-multimedia
│      ✓ remotion-render
│      ✓ remotion-saas
│      ✓ remotion-studio
│      ✓ remotion-upgrade
│
│    universal (16): Amp, Cline, Codex +13 more
│    symlinked (4): Antigravity, CodeBuddy, Trae CN +1 more
```

symlink 的四个目录都指向同一份文件，例如：

```text
~/.gemini/config/skills/remotion-best-practices -> ../../../.agents/skills/remotion-best-practices
~/.codebuddy/skills/remotion-best-practices     -> ../../.agents/skills/remotion-best-practices
~/.trae/skills/remotion-best-practices          -> ../../.agents/skills/remotion-best-practices
~/.trae-cn/skills/remotion-best-practices       -> ../../.agents/skills/remotion-best-practices
```

安装结束时 CLI 提示：skills 会以完整 Agent 权限运行，使用前先看内容。

## 随后安装 find-skills

Remotion 装完后，CLI 又问了一次是否安装 `find-skills`。这个 skill 用来帮 Agent 搜索、推荐其他 skills，和 Remotion 本身分开。

第一次选了 Yes。扫描结果是 Gen Safe、Socket 0 alerts、Snyk Critical，CLI 直接拦截：

```text
[SKILLS_AUDIT_BLOCKED] Blocked due to critical security audit findings on skills.sh: find-skills
```

Critical 级别不会再给 Yes / No，需要显式绕过审计才能继续。查看 [find-skills 扫描页](https://skills.sh/vercel-labs/skills/find-skills) 后，用下面这条命令装上：

```bash
npx skills add vercel-labs/skills --skill find-skills --bypass-audit
```

范围、目标和安装方式与 Remotion 那次相同：Global、Universal + Antigravity / CodeBuddy / Trae / Trae CN、Symlink。`find-skills` 也写进了 `~/.agents/skills`，并 symlink 到那四个 Agent 目录。

更新日期：12/24/2026
