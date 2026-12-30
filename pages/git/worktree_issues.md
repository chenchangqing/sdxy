# Git Worktree 问题记录

* 26.12.30 created

记录在 IDE 的 Source Control → Repositories 面板中遇到多余 worktree 和外部仓库时的问题排查与处理方式。

## 一、出现多余的 `copilot-xxxx` worktree，且 `git worktree prune` 无效

### 现象

在 IDE 的 Source Control → Repositories 面板中，主仓库（如 `aifactory`）下面多出了非预期的 worktree 记录，例如：

- `chenchangqing-glowing-eureka`（分支 `chenchangqing-audit-repo-improvements`）
- `copilot-prewarm-legendary-meme`（detached HEAD）

### 排查

在主仓库目录下查看当前关联的所有 worktree：

```bash
git worktree list
```

输出示例：

```text
/Users/admin/Codes/aifactory                                                  6697d3f [main]
/Users/admin/Codes/copilot-worktrees/aifactory/chenchangqing-glowing-eureka   a302962 [chenchangqing-audit-repo-improvements]
/Users/admin/Codes/copilot-worktrees/aifactory/copilot-prewarm-legendary-meme a302962 (detached HEAD)
```

### 为什么 `git worktree prune` 没用

- `git worktree prune` **只会清理目录已经不存在的失效记录**。
- 当 `/Users/admin/Codes/copilot-worktrees/aifactory/...` 目录本身还真实存在时，执行 `git worktree prune --dry-run` 或 `git worktree prune` 不会移除它们。
- 注意：如果在权限受限的沙箱或终端中执行 `git worktree list`，因为无法访问工作区外的目录，Git 可能会把真实存在的 worktree **误标为 `prunable`**，需要以实际目录是否存在为准（例如 `ls -la /Users/admin/Codes/copilot-worktrees/aifactory`）。

### 解决方法

使用 `git worktree remove` 移除 worktree 目录及对应的 Git 记录：

```bash
git worktree remove /Users/admin/Codes/copilot-worktrees/aifactory/chenchangqing-glowing-eureka
git worktree remove /Users/admin/Codes/copilot-worktrees/aifactory/copilot-prewarm-legendary-meme
```

如果提示目录内有未提交改动或未跟踪文件，先检查状态确认无需保留内容，再加 `--force` 强制移除：

```bash
git -C /Users/admin/Codes/copilot-worktrees/aifactory/chenchangqing-glowing-eureka status
git worktree remove --force /Users/admin/Codes/copilot-worktrees/aifactory/chenchangqing-glowing-eureka
git worktree remove --force /Users/admin/Codes/copilot-worktrees/aifactory/copilot-prewarm-legendary-meme
```

> 说明：`git worktree remove` 只会删除 worktree 目录和管理元数据，**不会删除对应的分支本身**（如 `chenchangqing-audit-repo-improvements`）。

---

## 二、Source Control 面板中出现工作区外的其他仓库（如 `sdxy`）

### 原因

编辑器中打开了另一个 Git 仓库里的文件（例如打开了 `/Users/admin/Codes/sdxy/...`）。VS Code / Antigravity IDE 的 Git 插件默认配置 `git.autoRepositoryDetection: true`，会自动扫描当前工作区子目录**以及已打开文件所属的仓库**。

### 解决方法

- **临时隐藏**：关闭该仓库下已打开的编辑器标签页；或在 Source Control 面板中右键对应仓库 → **Close Repository**。
- **永久忽略工作区外的仓库**：在 IDE 的 `settings.json` 中添加：

```json
"git.autoRepositoryDetection": "subFolders"
```

这样仍会正常识别当前工作区及其子仓库（如 `sample-web`、`sample-ios`、`ai-customer-service`），但不会再因为打开了外部文件而显示其他仓库。

---

## 三、常用命令速查

| 命令 | 作用 |
| --- | --- |
| `git worktree list` | 查看主仓库关联的所有 worktree |
| `git worktree prune --dry-run` | 预览哪些目录已缺失的失效 worktree 记录会被清理 |
| `git worktree prune` | 清理目录已缺失的失效 worktree 元数据 |
| `git worktree remove <path>` | 移除仍存在的 worktree 目录及其记录（干净状态） |
| `git worktree remove --force <path>` | 强制移除包含未提交改动/未跟踪文件的 worktree |
