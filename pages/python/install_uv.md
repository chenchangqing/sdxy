# Mac 下安装 uv

* 26.12.15 created

这台 Mac 是 Apple Silicon。下面用官方安装脚本把 `uv` 装到 `~/.local/bin`，再让当前 zsh 找得到它。

## Resources 

* [Installing uv](https://docs.astral.sh/uv/getting-started/installation/)

## 安装

在终端执行：

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

这次的输出：

```text
downloading uv 0.13.15 aarch64-apple-darwin
installing to /Users/admin/.local/bin
  uv
  uvx
everything's installed!

To add $HOME/.local/bin to your PATH, either restart your shell or run:

    source $HOME/.local/bin/env (sh, bash, zsh)
    source $HOME/.local/bin/env.fish (fish)
```

脚本装了两个可执行文件：

| 文件 | 作用 |
| :--- | :--- |
| `/Users/admin/.local/bin/uv` | 包和项目管理。这次的版本是 `uv 0.13.15 (4beab0863 2026-12-12 aarch64-apple-darwin)`。 |
| `/Users/admin/.local/bin/uvx` | 临时运行一个 Python 工具，不必先装进项目。 |

如果输出停在 `downloading uv ...`，先走本机代理再跑一次安装脚本：

```bash
export https_proxy=http://127.0.0.1:7890 http_proxy=http://127.0.0.1:7890 all_proxy=socks5://127.0.0.1:7890
curl -LsSf https://astral.sh/uv/install.sh | sh
```

## 当前终端找不到 `uv`

安装结束的那个终端是安装之前开的，`PATH` 里还没有 `~/.local/bin`。直接查版本会报：

```text
admin@Admins-MacBook-Pro Codes % uv --version
zsh: command not found: uv
```

在这个终端里执行安装脚本提示的那一行，然后确认版本：

```bash
source $HOME/.local/bin/env
uv --version
```

`~/.local/bin/env` 做的事是：`PATH` 里还没有 `$HOME/.local/bin` 时，把它加到最前面。

```sh
case ":${PATH}:" in
    *:"$HOME/.local/bin":*)
        ;;
    *)
        export PATH="$HOME/.local/bin:$PATH"
        ;;
esac
```

应看到：

```text
uv 0.13.15 (4beab0863 2026-12-12 aarch64-apple-darwin)
```

## 新开的终端

`~/.zshrc` 第 13 行已经有：

```sh
. "$HOME/.local/bin/env"
```

新开一个终端就会执行它，不用再把 `~/.local/bin` 写进 `PATH`，也不用再 `source`。确认：

```bash
which uv
uv --version
```

`which uv` 应指向 `/Users/admin/.local/bin/uv`。
