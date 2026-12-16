# Mac下配置Python

* 24.8.24 created
* 26.12.15 补充：当前 Mac 用 Homebrew 安装 Python

## 当前 Mac 的情况

这台 Mac（macOS 27，Apple Silicon）没有自带能用来开发的 Python：

- `/usr/bin/python3` 是 Command Line Tools 附带的 Python 3.9.6
- 命令 `python` 不存在
- 课程项目要求 Python ≥ 3.12（见 `pyproject.toml` 的 `requires-python`）
- Homebrew 已安装在 `/opt/homebrew/bin/brew`

开发环境用 Homebrew 安装的 Python 3。

## 用 Homebrew 安装 Python

1、安装当前的 Python 3：

```bash
brew install python
```

2、确认用的是 Homebrew 的版本：

```bash
/opt/homebrew/bin/python3 --version
which python3
```

`which python3` 应指向 `/opt/homebrew/bin/python3`。

3、如果 `which python3` 仍是 `/usr/bin/python3`，把 Homebrew 放到 PATH 前面，然后重开终端：

```bash
echo 'export PATH="/opt/homebrew/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

4、Homebrew 提供的命令是 `python3`。需要 `python` 命令时：

```bash
ln -sf /opt/homebrew/bin/python3 /opt/homebrew/bin/python
```

## 安装anaconda

1. 打开 https://www.anaconda.com/download ，输入邮箱。
2. 打开邮箱，点击链接，进入下载页面。
3. 选择“Download for Mac“，根据自己电脑CPU，选择合适的版本下载。
4. 双击下载后的文件，傻瓜式的安装即可。
5. 安装完成后，在applications里将会多出一个名字为`Anaconda Navigator`的应用。
6. 重新打开命令行，输入`python --version`，如果版本为3.12.4及以上，说明安装成功了。

## 下载VSCode

1、打开 https://code.visualstudio.com/download 。  
2、根据自己电脑CPU，选择合适的版本下载。  
3、下载完成，然后解压缩后是`Visual Studio Code.app`。  
4、将`Visual Studio Code.app`移动至`applications`中，安装完成。  
5、使用`anaconda`的`python`版本  
<img src="images/python_config_11.png"/>

## 使用VSCode

1、新建`python`文件夹，这里是的路径为`~/Document/code/python/python_practice`。

2、 打开`VSCode`，设置文件夹目录为步骤一新建的路径。
<img src="images/python_config_01.png"/>

3、鼠标移动至箭头位置，出现新增图标，新建源代码文件。
<img src="images/python_config_02.png"/>

## 安装VSCode插件

<img src="images/python_config_03.png"/>

>安装完插件后，建议重启`VSCode`。

### Python

搜索python，安装python插件。
<img src="images/python_config_04.png"/>

### Code Runner

<img src="images/python_config_05.png"/>

`Code Runner`效果:
<img src="images/python_config_12.png"/>

### Material Icon Theme

为不同类型的档案标记不同的Icon。

<img src="images/python_config_06.png"/>

配置主题，可以搜索`Community Material`，选择`Community Material Theme Palenight High Contrast`。
<img src="images/python_config_07.png"/>

### autopep8

<img src="images/python_config_08.png"/>

1、打开`format on save`
<img src="images/python_config_09.png"/>

2、选中`autopep8`
<img src="images/python_config_10.png"/>

