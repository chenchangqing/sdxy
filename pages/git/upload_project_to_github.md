# 将本地项目上传至 GitHub

* 26.12.25 created

这次把 `/Users/admin/Codes/aifactory` 上传到 GitHub。项目原先不是 Git 仓库，本机也没有 `gh`。国内直连 GitHub 下载会超时，需要先开本机代理。最终仓库是私有仓库：

* [https://github.com/chenchangqing/aifactory](https://github.com/chenchangqing/aifactory)

## 环境

| 项目 | 这次的情况 |
| :--- | :--- |
| 系统 | macOS 27，Apple Silicon |
| Git | `/usr/bin/git`，`git version 2.54.0 (Apple Git-157)` |
| Git 用户 | 已配置 `user.name`、`user.email` |
| SSH | `ssh -T git@github.com` 已能登录 `chenchangqing` |
| GitHub CLI | 原先没有 `gh` |
| 代理 | Clash Verge，本机 `127.0.0.1:7890` |
| 项目文件 | `Mac24小时待命编程.md`、`Mac24小时待命编程.PDF` |

先确认当前目录状态：

```bash
git rev-parse --is-inside-work-tree
git status
git remote -v
which gh
gh auth status
ssh -o BatchMode=yes -T git@github.com
```

这次分别看到：

```text
fatal: not a git repository (or any of the parent directories): .git
gh: command not found
Hi chenchangqing! You've successfully authenticated, but GitHub does not provide shell access.
```

SSH 能登录，只说明这台机器已经有 GitHub 的 SSH 密钥。新建仓库还要用 GitHub CLI 或网页。

## 先开代理

直连 GitHub 时，`brew install gh`、下载 `gh` 安装包、`git ls-remote https://github.com/...` 都会超时或极慢。当前终端先执行：

```bash
export https_proxy=http://127.0.0.1:7890 http_proxy=http://127.0.0.1:7890 all_proxy=socks5://127.0.0.1:7890
```

确认代理可用：

```bash
curl -I --connect-timeout 10 --max-time 20 https://github.com
```

应看到 `HTTP/2 200`。这组环境变量只对当前终端有效，新开终端要再执行一次。

## 安装 GitHub CLI

Homebrew 下载 `gh` 的 bottle 会卡在 `ghcr.io`。这次改从官方 Release 安装，并核对 SHA256：

```bash
mkdir -p /tmp/gh-install "$HOME/.local/bin"
curl -L --fail --retry 3 --retry-delay 2 --connect-timeout 20 \
  -o /tmp/gh-install/gh.zip \
  "https://github.com/cli/cli/releases/download/v2.108.0/gh_2.108.0_macOS_arm64.zip"
shasum -a 256 /tmp/gh-install/gh.zip
unzip -o /tmp/gh-install/gh.zip -d /tmp/gh-install
cp /tmp/gh-install/gh_2.108.0_macOS_arm64/bin/gh "$HOME/.local/bin/gh"
chmod +x "$HOME/.local/bin/gh"
gh --version
```

这次的校验值：

```text
1d64e18a3b08c9c22109179b4c7e71efee59851afdcf36a67f0dbedbb77dc509  /tmp/gh-install/gh.zip
```

版本输出：

```text
gh version 2.108.0 (2026-12-16)
https://github.com/cli/cli/releases/tag/v2.108.0
```

`~/.local/bin` 需要在 `PATH` 里。当前终端如果找不到 `gh`：

```bash
export PATH="$HOME/.local/bin:$PATH"
which gh
```

也可以用 Homebrew，同样要先开代理：

```bash
brew install gh
```

## 初始化仓库并提交

进入项目目录后初始化 `main`，补上忽略规则，确认没有密钥文件再提交：

```bash
cd /Users/admin/Codes/aifactory
git init -b main
```

这次新增的 `.gitignore`：

```text
.DS_Store
.env
.env.*
*.pem
*.key
__pycache__/
node_modules/
.venv/
venv/
```

提交前检查将要纳入版本库的文件：

```bash
git status --porcelain
git add -A
git status
git commit -m "$(cat <<'EOF'
Add the Mac 24-hour AI programming handbook.

EOF
)"
git log -1 --oneline
```

这次提交结果：

```text
[main (root-commit) 45fc54a] Add the Mac 24-hour AI programming handbook.
 3 files changed, 50070 insertions(+)
 create mode 100644 .gitignore
 create mode 100644 Mac24小时待命编程.PDF
 create mode 100644 Mac24小时待命编程.md
```

PDF 大约 8.2MB，低于 GitHub 单文件 100MB 限制，可以直接提交。

## 登录 GitHub CLI

安装完成后 `gh` 还没有登录：

```text
You are not logged into any GitHub hosts. To log in, run: gh auth login
```

本机 SSH 已经可用，登录时指定 SSH 协议，并跳过重新上传 SSH key：

```bash
gh auth login --hostname github.com --git-protocol ssh --web --skip-ssh-key
```

命令会给出一次性验证码，并提示打开：

```text
https://github.com/login/device
```

在已经登录 GitHub 的浏览器里输入验证码并授权。成功后会看到：

```text
✓ Authentication complete.
✓ Configured git protocol
✓ Logged in as chenchangqing
```

再确认：

```bash
gh auth status
```

这次的结果包含：

```text
github.com
  ✓ Logged in to github.com account chenchangqing (keyring)
  - Active account: true
  - Git operations protocol: ssh
  - Token scopes: 'gist', 'read:org', 'repo'
```

Cursor 内置浏览器这次没有登录 GitHub，打开 `https://github.com/new` 会跳到登录页。网页授权要在自己平时登录 GitHub 的浏览器里完成。

## 创建远程仓库并推送

确认远程仓库还不存在：

```bash
gh repo view chenchangqing/aifactory
git ls-remote git@github.com:chenchangqing/aifactory.git
```

这次分别返回仓库不存在。然后创建私有仓库并推送：

```bash
gh repo create aifactory --private --source=. --remote=origin --push \
  --description "Mac 24小时待命编程手册"
```

成功输出：

```text
https://github.com/chenchangqing/aifactory
To github.com:chenchangqing/aifactory.git
 * [new branch]      HEAD -> main
branch 'main' set up to track 'origin/main'.
```

核对：

```bash
gh repo view chenchangqing/aifactory --json url,visibility,defaultBranchRef
git remote -v
git status -sb
```

这次看到：

```text
{"defaultBranchRef":{"name":"main"},"url":"https://github.com/chenchangqing/aifactory","visibility":"PRIVATE"}
origin	git@github.com:chenchangqing/aifactory.git (fetch)
origin	git@github.com:chenchangqing/aifactory.git (push)
## main...origin/main
```

如果已经在网页上手动建好空仓库，也可以不用 `gh repo create`，直接加远程再推：

```bash
git remote add origin git@github.com:chenchangqing/aifactory.git
git push -u origin main
```

空仓库不要勾选 README、`.gitignore`、License，否则首次推送会因为远程已有提交被拒绝。

## 这次遇到的问题

### 1. 项目还不是 Git 仓库

```text
fatal: not a git repository (or any of the parent directories): .git
```

处理：在项目根目录执行 `git init -b main`，再提交。

### 2. 本机没有 `gh`

```text
zsh: command not found: gh
```

处理：安装 GitHub CLI。没有 `gh` 时，SSH 只能推送到已经存在的仓库，不能新建仓库。

### 3. 直连 GitHub 下载超时

未开代理时：

* `brew install gh` 停在 `Fetching downloads for: gh`，几分钟只下到几 MB
* 官方 `gh_2.108.0_macOS_arm64.zip` 大约 13.6MB，速度只有十几 KB/s
* `git ls-remote https://github.com/cli/cli.git HEAD` 会一直挂起
* 清华镜像返回 403，南大镜像返回 404，`ghproxy.net` 也超时

同一时间 SSH 访问 `git@github.com` 是通的。HTTPS 下载和 API 仍需要代理。

处理：先执行上面的 `export https_proxy=...`，再重新下载。开代理后，13.6MB 的安装包大约 2 秒下完。

### 4. Cursor 内置浏览器没有登录 GitHub

打开 `https://github.com/new` 或 `https://github.com/login/device`，都会跳到 `Sign in to GitHub`。页面上还有：

```text
Uh oh! There was an error while loading. Please reload this page.
```

处理：用已经登录 GitHub 的系统浏览器完成设备授权。不要在未登录的内置浏览器里反复重试。

### 5. 只完成 SSH 登录，还不能创建仓库

```text
ERROR: Repository not found.
fatal: Could not read from remote repository.
```

以及：

```text
GraphQL: Could not resolve to a Repository with the name 'chenchangqing/aifactory'. (repository)
```

SSH 成功只代表能访问已有仓库。`chenchangqing/aifactory` 当时还不存在，所以要先 `gh auth login`，再 `gh repo create`。

### 6. 设备验证码要在有效期内完成

`gh auth login --web` 启动后会一直等待网页授权。验证码过期后需要重新执行登录命令，拿新的验证码。

这次授权完成后，命令自行结束，不需要再手动停掉。

## 以后再上传更新

项目已经关联 `origin` 后，日常更新只需：

```bash
cd /Users/admin/Codes/aifactory
git status
git add -A
git commit -m "说明这次改了什么"
git push
```

推送前如果当前终端访问 GitHub 超时，先重新导出代理环境变量。

2026/12/25
