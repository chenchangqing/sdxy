# 解决 Python: Select Interpreter

* 26.12.26 created
* 26.12.30 updated：补充 Antigravity IDE 终端不自动激活 `.venv` 的解决步骤（切换 `ms-python.python` 至 `2025.4.0`）

编辑器里 `import yaml` 下面出现红线，提示：

```text
Import "yaml" could not be resolved from source
```

源码和依赖都在。语言服务按当前选中的 Python 去找包，选中的是 Homebrew 的解释器，项目依赖装在 `.venv` 里。用 **Python: Select Interpreter** 把工作区解释器指到 `.venv/bin/python`，红线就会消失。

这次对照的项目是 `~/Codes/aifactory`，文件是 `factory/context.py`。

## 现象

`factory/context.py` 第 6 行：

```python
import yaml
```

PyPI 包名是 `PyYAML`，代码里的导入名就是 `yaml`。`requirements.txt` 第 4 行已经声明：

```text
pyyaml>=6.0.1
```

项目虚拟环境里也能导入：

```bash
/Users/admin/Codes/aifactory/.venv/bin/python -c "import yaml, factory.context; print(yaml.__version__)"
```

当时的结果：

```text
6.0.5
```

`factory.context` 也能正常导入。Homebrew 的 Python 执行同一句导入会失败：

```bash
/opt/homebrew/bin/python3 -c "import yaml"
```

```text
Traceback (most recent call last):
  File "<string>", line 1, in <module>
    import yaml
ModuleNotFoundError: No module named 'yaml'
```

两边的版本号都是 `Python 3.15.3`。差别在包装在哪一个解释器里：

| 解释器 | 路径 | `import yaml` |
| :--- | :--- | :--- |
| 项目虚拟环境 | `/Users/admin/Codes/aifactory/.venv/bin/python` | 成功，PyYAML 6.0.5 |
| Homebrew Python | `/opt/homebrew/bin/python3` | 失败，`No module named 'yaml'` |

编辑器如果还在用 Homebrew 的 Python，就会报 `could not be resolved from source`。

## 选择项目解释器

1. 打开命令面板：`Cmd+Shift+P`
2. 运行 **Python: Select Interpreter**
3. 选 `./.venv/bin/python`

完整路径是：

```text
/Users/admin/Codes/aifactory/.venv/bin/python
```

列表里没有这一项时，选 **Enter interpreter path...**，把上面这行贴进去。

选完后看窗口底部状态栏，应显示 `.venv` 里的 Python。`factory/context.py` 和同样写了 `import yaml` 的 `factory/settings.py` 上的红线会一起消失。红线还在时，命令面板运行 **Developer: Reload Window**，让语言服务重新读取工作区解释器。

## 列表里没有 `.venv`

项目还没有虚拟环境，或依赖还没装进 `.venv`。在项目根目录执行：

```bash
cd ~/Codes/aifactory
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

装完后再走一遍 **Python: Select Interpreter**。

确认虚拟环境自己能导入：

```bash
.venv/bin/python -c "import yaml; print(yaml.__file__)"
```

应指向：

```text
/Users/admin/Codes/aifactory/.venv/lib/python3.15/site-packages/yaml/__init__.py
```

## 让工作区默认用 `.venv`

**Python: Select Interpreter** 会记住这个工作区上次选中的解释器。还没选过时，可以在项目里加 `.vscode/settings.json`：

```json
{
  "python.defaultInterpreterPath": "${workspaceFolder}/.venv/bin/python"
}
```

这项只在还没选过解释器时作为默认值。状态栏如果仍指向 `/opt/homebrew/bin/python3`，还是要再选一次 **Python: Select Interpreter**。

## 和终端、运行按钮的差别

**Python: Select Interpreter** 影响编辑器的语言服务和调试。它不会改当前终端的 `PATH`。

终端里要先激活虚拟环境，再运行：

```bash
source .venv/bin/activate
python -m factory list
```

也可以直接用虚拟环境里的解释器：

```bash
.venv/bin/python -m factory list
```

右上角如果用的是 Code Runner，它仍可能执行 `PATH` 上的 `python`。那种情况要在设置里把 Code Runner 的 Python 也指到 `.venv/bin/python`。

## Antigravity IDE 终端不自动激活 `.venv`（切换 `ms-python.python` 版本）

### 现象

在 Antigravity IDE 终端执行：

```bash
python -m factory verify --project sample-ios
```

仍然报错：

```text
ModuleNotFoundError: No module named 'yaml'
```

并且在新建终端时，提示符前没有 `(.venv)`，也不会像 Cursor 那样自动执行：

```text
source /Users/admin/Codes/aifactory/.venv/bin/activate
```

### 排查过程

1. **命令面板找不到 `Python: Select Interpreter`**
   说明还没安装 Python 扩展。按 `Cmd+Shift+X` 搜索 `Python`，安装微软官方的 **`Python`（`ms-python.python`）**。
2. **安装并选好 `.venv/bin/python` 后，新开终端仍不自动激活**
   对比本机两个编辑器的扩展版本：

   | 编辑器 | 已安装的 Python 扩展 | `settings.json` 中的 `python.*` | 新开终端行为 |
   | :--- | :--- | :--- | :--- |
   | Cursor | `ms-python.python-2025.6.2-darwin-arm64`（无 `vscode-python-envs`） | 无 | 自动注入 `source .../.venv/bin/activate` |
   | Antigravity IDE | `ms-python.python-2026.14.0-darwin-arm64` + `ms-python.vscode-python-envs-1.20.1-universal` | 默认值（`activateEnvironment: true`、`autoActivationType: "command"`） | 不触发自动激活 |

3. **尝试改设置无效**
   在 `~/Library/Application Support/Antigravity IDE/User/settings.json` 中显式加上：

   ```json
   "python.useEnvironmentsExtension": true,
   "python-envs.terminal.autoActivationType": "command"
   ```

   重载窗口后新开终端依然不会自动激活（已还原 `settings.json`）。

### 解决步骤（已验证）

把 Antigravity IDE 的 `ms-python.python` 切回不依赖 `vscode-python-envs` 的旧版：

1. 按 `Cmd+Shift+X` 打开扩展面板。
2. 找到 **`Python`（`ms-python.python`）**，点右侧齿轮 → **`Install Specific Version...`**（或 `Install Another Version...`）。
3. Open VSX 市场里没有 `2025.6.2`，选择最接近的 **`2025.4.0`**。
4. 如果同时存在 **`Python Environments`（`ms-python.vscode-python-envs`）**，先 Uninstall 或 Disable。
5. 点 **Reload Required**（或命令面板执行 **Developer: Reload Window**）。
6. 关掉旧终端、新开一个终端，即可自动激活 `.venv` 并显示 `(.venv)`。

> 补充：如果不想依赖编辑器扩展版本，也可以直接用 `uv run python -m factory verify --project sample-ios`，或用下面的 `~/.zshrc` hook 方法。

### 备选方案：通过 `~/.zshrc` Hook 自动激活（所有终端通用）

如果不希望受编辑器或 Python 扩展版本影响，可以在 `~/.zshrc` 末尾添加 `chpwd` hook，进入包含 `.venv` 的目录自动激活、离开自动退出（Antigravity IDE、Cursor、系统 Terminal / iTerm 都生效）：

```bash
cat <<'EOF' >> ~/.zshrc

# Auto-activate Python .venv when entering a project directory
auto_venv() {
  if [[ -f .venv/bin/activate ]]; then
    if [[ "$VIRTUAL_ENV" != "$PWD/.venv" ]]; then
      source .venv/bin/activate
    fi
  elif [[ -n "$VIRTUAL_ENV" && "$PWD" != "${VIRTUAL_ENV%/.venv}"* ]]; then
    deactivate 2>/dev/null
  fi
}
autoload -U add-zsh-hook
add-zsh-hook chpwd auto_venv
auto_venv
EOF
source ~/.zshrc
```

- 执行完当前终端会立刻出现 `(.venv)`。
- 之后新开终端或 `cd` 进入任意带 `.venv` 的目录都会自动激活，离开项目目录会自动执行 `deactivate`。
- 如需取消，删除 `~/.zshrc` 末尾对应的 `auto_venv` 这段即可。

2026/12/30
