# 安装 GitBook

这本书用 GitBook **3.2.3** 构建，命令行入口是 **gitbook-cli 2.3.2**。GitBook 3.2.3 自带的 `graceful-fs` 在 Node 17 及以上会报 `TypeError: cb.apply is not a function`，所以 Node 必须是 **10.21.0**。`./gitbook.sh` 构建前会把 `~/.nvm/versions/node/v10.21.0/bin` 放到 `PATH` 最前面，`gitbook` 要装在这个目录里，脚本才能找到。

本机是 Apple 芯片。Node 10 没有 arm64 安装包，nvm 装的是 `darwin-x64`，靠 Rosetta 2 运行。

## 已有环境

这一步安装 GitBook 之前已经就绪，只做了确认：

| 项目 | 结果 |
| --- | --- |
| 架构 | `arm64`，Rosetta 2 已安装（`arch -x86_64 true` 通过） |
| nvm | `0.42.0`，`~/.zshrc` 已加载 `nvm.sh` |
| Node | `v10.21.0`，且 `nvm alias default` 指向它 |
| Node 二进制 | `Mach-O 64-bit executable x86_64` |
| npm | `6.14.4`，registry 为 `https://registry.npmjs.org/` |

`node` 与 `npm` 的路径：

```text
/Users/admin/.nvm/versions/node/v10.21.0/bin/node
/Users/admin/.nvm/versions/node/v10.21.0/bin/npm
```

新机器按 [装机必备](../other/Essential_for_installation.md) 第五节安装。Apple 芯片先装 Rosetta 2，再装 nvm，然后切到 Node 10.21.0：

```bash
softwareupdate --install-rosetta --agree-to-license
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.42.0/install.sh | bash
# 官方脚本连不上 raw.githubusercontent.com 时，改为：
# git clone --depth 1 --branch v0.42.0 https://github.com/nvm-sh/nvm.git ~/.nvm
# 并把 nvm 的三行配置追加到 ~/.zshrc
source ~/.zshrc
nvm install 10.21.0
nvm use 10.21.0
nvm alias default 10.21.0
node -v
```

`node -v` 应输出 `v10.21.0`。`nodejs.org` 下载慢时：

```bash
export NVM_NODEJS_ORG_MIRROR=https://npmmirror.com/mirrors/node
nvm install 10.21.0
```

`node -v` 报 `bad CPU type in executable` 时，是 x86_64 的 Node 10 还不能在 Apple 芯片上跑，先装好 Rosetta 2 再执行 `nvm use 10.21.0`。

## 安装 gitbook-cli 2.3.2

用 Node 10 自带的 npm 做全局安装。全局包前缀是 `~/.nvm/versions/node/v10.21.0`，`gitbook` 落在这个目录的 `bin` 里。

```bash
export NVM_DIR="$HOME/.nvm"
. "$NVM_DIR/nvm.sh"
nvm use 10.21.0
npm install -g gitbook-cli@2.3.2
```

安装结束时 npm 打印：

```text
/Users/admin/.nvm/versions/node/v10.21.0/bin/gitbook -> /Users/admin/.nvm/versions/node/v10.21.0/lib/node_modules/gitbook-cli/bin/gitbook.js
+ gitbook-cli@2.3.2
```

`gitbook` 文件开头是 `#!/usr/bin/env node`。当前 `PATH` 里第一个 `node` 必须是 10.21.0，否则会用到系统里别的 Node。

## 安装 GitBook 3.2.3

CLI 只是入口，生成器要另外拉到 `~/.gitbook/versions/`。指定 3.2.3：

```bash
gitbook fetch 3.2.3
gitbook ls
gitbook --version
```

本次执行结果：

```text
GitBook 3.2.3 has been installed

GitBook Versions Installed:

    * 3.2.3

CLI version: 2.3.2
GitBook version: 3.2.3
```

生成器目录：`~/.gitbook/versions/3.2.3`。

第一次执行任意 `gitbook` 子命令时，若这个目录还不存在，CLI 也会自动安装 3.2.3。上面的 `gitbook fetch 3.2.3` 把版本钉死，避免装成别的版本。

## 本地使用

默认 Node 已经是 10.21.0，新开终端（会读 `~/.zshrc`）可以直接敲 `gitbook`。当前终端若还停在别的 Node 上，先切回去：

```bash
nvm use 10.21.0
gitbook serve
```

预览地址是 `http://localhost:4000`。其他常用命令：

```bash
gitbook serve --port 8080
gitbook build
gitbook install
```

- `gitbook build`：静态网页输出到 `_book/`
- `gitbook install`：按仓库根目录 `book.json` 安装插件到 `node_modules/`

本仓库的插件已经在 `node_modules/` 里（该目录被 `.gitignore` 忽略），这次没有重装。插件缺了或报 `Cannot find module './lib/cheerio'` 时，在 Node 10.21.0 下执行：

```bash
rm -rf node_modules
gitbook install
```

`./gitbook.sh` 发布前会自己把 Node 10.21.0 的 `bin` 放到 `PATH` 最前，再调用 `gitbook build`。本机的 `gitbook` 就在这个 `bin` 里，脚本不用再配路径。

## 修改 origin

Gitee 远程名是 `origin`，地址改为 SSH：

```bash
git remote set-url origin git@gitee.com:chenchangqing/sdxy.git
git remote -v
```

`git remote set-url` 改的是已有远程的地址。确认时 `origin` 的 fetch 和 push 都是 `git@gitee.com:chenchangqing/sdxy.git`。

## 导出 PDF

导出 PDF（`gitbook pdf`）时，先安装 [Calibre](https://calibre-ebook.com/)，再把 `ebook-convert` 链到 `gitbook` 能找到的位置：

```bash
sudo ln -s ~/Applications/calibre.app/Contents/MacOS/ebook-convert /usr/bin
```

2026-12-15
