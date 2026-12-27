# 装机必备

#### 一、升级系统

[Mac系统如何显示隐藏文件](https://jingyan.baidu.com/article/e8cdb32beec90337052bad89.html)

[mac软件网址](https://www.macbl.com/)

[xcode下载](https://developer.apple.com/download/all/?q=xcode)

[如何生成 SSH 密钥](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh)

[如何生成 SSH 密钥 - Gitee](https://help.gitee.com/base/account/SSH公钥设置)

#### 二、触摸板设置

轻点来点按：不用按压触摸板即可点击

三指拖拽：辅助功能->指针控制->触摸板选项->鼠标与触摸板->启用拖动->三指拖移

#### 三、软件安装

[ClashX for Mac](https://clash4mac.com)

Amphetamine：阻止mac睡眠

Sourcetree：代码管理

The Unarchiver：解压缩

Google Chrome：浏览器

ClashX：翻墙

DevCleaner：清理Xcode

Xcode：开发

Sumblime Text：文本编辑

OmniDiskSweeper

TeamViewer

[royaltsx：服务器上传](https://www.bilibili.com/video/av70623689?from=search)

-------

AE/AI/DW/InDesign/PR/Sketch/Principle/字魂：设计类

Word/Excel/PPT：微软

MenuMeters：监控CPU

aifred3：红帽子

oh-my-zsh/iTerm：命令行

SwitchHosts：切Host

	My Hosts

	185.199.108.133 raw.githubusercontent.com

	199.232.68.133 user-images.githubusercontent.com

	199.232.68.133 avatars2.githubusercontent.com

	199.232.68.133 avatars1.githubusercontent.com

Postman：请求测试

SwiftFormat for Xcode

OBS：录屏幕

MachOView/iOS App Signer：越狱

DeepL：翻译

Wacom：数位板

Woodpecker：iOS屏幕测试

[libreoffice](https://www.libreoffice.org/)：打开word

Paintbrush：画板

Vysor：Android手机投屏电脑

[Android File Transfer](https://www.android.com/filetransfer/)：Android数据传输

[VLC media player](https://www.videolan.org/)

[Charles](https://www.charlesproxy.com/)

[WiresShark](https://www.wireshark.org/#download)

#### 四、安装brew

[一行代码安转brew](https://www.cnblogs.com/liyihua/p/12753163.html)

[macos如何科学的安装homebrew跟npm?](https://www.liuyude.com/How_macos_scientifically_install_homebrew_and_npm.html)

[brew update 报错 "fatal: Could not resolve HEAD to a revision"](https://www.jianshu.com/p/b2de788c3c6d)

[安装brew的正确姿势](https://www.cnblogs.com/huanhao/p/installbrew.html)

[Mac安装git，brew出现的问题](https://www.jianshu.com/p/215b25a66700)

#### 五、安装node

本书用 GitBook 3.2.3 构建，Node 必须是 **10.21.0**。用 nvm 安装并切换；`./gitbook.sh` 会到 `~/.nvm/versions/node/v10.21.0` 里找这个版本。本地直接执行 `gitbook serve` / `gitbook build` 前，也要先 `nvm use 10.21.0`。

[MAC 安装BREW跟NODE](https://www.cnblogs.com/shulan-hu/p/10596411.html)

[下载nodev10.21.0](https://mirrors4.sau.edu.cn/nodejs-release/v10.21.0)

[mac管理及更新node版本](https://www.jianshu.com/p/c50d900fb68c)

[nvm](https://github.com/nvm-sh/nvm)

##### 1. 安装 nvm（v0.42.0）

Apple 芯片需要先有 Rosetta 2。Node 10 没有 arm64 安装包，nvm 会自动下载 `darwin-x64`，靠 Rosetta 运行：

```bash
softwareupdate --install-rosetta --agree-to-license
```

这条命令在 Apple 芯片的 Mac 上安装 Rosetta 2，并自动同意软件许可。`softwareupdate` 是 macOS 自带的系统更新工具；`--install-rosetta` 安装 Rosetta 2，用来把 Intel 程序翻译成 Apple 芯片能执行的指令；`--agree-to-license` 直接接受许可协议，终端不会再停下来等确认。没有 Rosetta 时，`node -v` 会报 `bad CPU type in executable`。

安装 nvm。官方脚本从 `raw.githubusercontent.com` 拉取；这条地址连不上时，用 git 克隆同一版本：

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.42.0/install.sh | bash
```

```bash
git clone --depth 1 --branch v0.42.0 https://github.com/nvm-sh/nvm.git ~/.nvm
```

git 克隆不会改 shell 配置。把下面三行追加到 `~/.zshrc`（官方安装脚本会自动写入，已有则不用再加）：

```bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"  # This loads nvm bash_completion
```

重新打开终端，或执行 `source ~/.zshrc`，确认：

```bash
nvm --version
```

应输出 `0.42.0`。

##### 2. 安装并切换到 10.21.0

```bash
nvm install 10.21.0
nvm use 10.21.0
node -v
```

`node -v` 应输出 `v10.21.0`。当前终端即切换到该版本。本机第一次用 nvm 安装时，它也会成为默认版本；之后新开终端若要明确切过去，再执行一次 `nvm use 10.21.0`。

若这里报 `bad CPU type in executable`，是 x86_64 的 Node 10 还不能在 Apple 芯片上运行。先装好上面的 Rosetta 2，再执行 `nvm use 10.21.0`。

`nodejs.org` 下载很慢时，改用镜像再装：

```bash
export NVM_NODEJS_ORG_MIRROR=https://npmmirror.com/mirrors/node
nvm install 10.21.0
nvm use 10.21.0
```

#### 六、安装gitbook

[GitBook 安装以及使用](https://www.jianshu.com/p/e86c702578df)

[安装Gitbook](https://www.bilibili.com/read/cv6932054)

[安装Gitbook - npm ERR!Unexpected end of JSON input](https://stackoverflow.com/questions/47675478/npm-install-errorunexpected-end-of-json-input-while-parsing-near-nt-webpack)

[安装Gitbook - 使用老版本的calire可以解决生成pdf异常，显示图片](https://blog.csdn.net/ZiJinShi/article/details/138370306)

[GitBook快速生成PDF](https://www.jianshu.com/p/5e5d76a54328)

[配置ebook问题](http://www.360doc.com/content/20/0914/09/70238804_935530842.shtml)

[GitBook使用教程](https://blog.csdn.net/axi295309066/article/details/61420694)

$ sudo ln -s ~/Applications/calibre.app/Contents/MacOS/ebook-convert /usr/bin

#### 七、安装CocoaPods

[ruby管理](https://www.jianshu.com/p/5116492683a6)

[iOS 安装CocoaPods](https://www.jianshu.com/p/68568f365d18)

[临时解决GitHub的raw.githubusercontent.com无法连接问题](https://www.cnblogs.com/qiu-hua/p/12815425.html)

[Cocoapods的版本升级和降级](https://kukumalucn.github.io/blog/2018/09/20/Cocoapods%E7%9A%84%E7%89%88%E6%9C%AC%E5%8D%87%E7%BA%A7%E5%92%8C%E9%99%8D%E7%BA%A7/)

#### 八、安装PS

[Adobe Photoshop 2021 For Mac v22.3 PS中文破解版](https://macoshome.com/app/graphicesdesign/5692.html#Down)

#### 九、Flutter

flutter2.2.1

#### 十、生成 SSH 密钥

如果仓库是私有的，或者之后还要用 SSH 推送，需要先在本机生成密钥，再把公钥加到 GitHub 账号里。生成密钥时执行：

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

一路回车即可。然后把 `~/.ssh/id_ed25519.pub` 的内容添加到 [GitHub SSH keys](https://github.com/settings/keys)，再重新执行原来的 `git clone`。

```bash
cat ~/.ssh/id_ed25519.pub
```

#### 十一、打开 GitHub Desktop

从网上下载的 App 会带上隔离属性，macOS 可能提示无法打开。先去掉隔离，再启动：

```bash
xattr -dr com.apple.quarantine "/Applications/GitHub Desktop.app"
open -a "GitHub Desktop"
```