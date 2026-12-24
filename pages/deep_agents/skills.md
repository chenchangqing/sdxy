# Deep Agents Skills

## Resources

* [Skills](https://docs.langchain.com/oss/python/deepagents/skills)
* [Deep Agents Code：Memory and Skills](https://docs.langchain.com/oss/deepagents/code/memory-and-skills)
* [Remotion Agent Skills](https://remotion.dev/docs/ai/skills)
* [remotion-dev/skills](https://github.com/remotion-dev/skills)
* [Skills CLI](https://github.com/vercel-labs/skills)
* [Introduction to Deep Agents](introduction.md)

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
