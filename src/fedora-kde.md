# Fedora KDE

> [!Note]
>
> 这篇内容仅针对 Fedora 45 KDE 版本

## 包管理

首次安装完成后，会有个开机引导界面，其中我们选择启用三方软件库（包含 rpm fusion 包的一部分）。这个发行版的主要包管理工具是 dnf 和 flatpak，后者内置了 fedora 和 flathub 两个软件仓库。在国内环境下，fedora 不是必要的，flathub 需要换成国内源。为了发挥机器的性能，也建议启用全部的 rpm fusion 包。

主要的流程如下：

1. 打开终端，执行 `sudo dnf upgrade`。这一步会更新所有的 rpm 包；
2. 禁用 fedora 源，并将 flathub 源替换为国内源：
  ```sh
  sudo flatpak modify-remote --disable fedora
  sudo flatpak remote-modify flathub --url=https://mirror.sjtu.edu.cn/flathub
  ```
3. 启用全部 rpm fusion 源并替换系统包：
  ```sh
  sudo dnf install https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm https://mirrors.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm
  sudo dnf install rpmfusion-\*-appstream-data
  sudo dnf swap ffmpeg-free ffmpeg --allowerasing
  sudo dnf install @multimedia --setopt="install_weak_deps=False" --exclude=PackageKit-gstreamer-plugin
  sudo dnf install intel-media-driver
  ```

此后也可以在 Discover 软件中心进行更新安装。

## 中文

我们要安装 fcitx5 来使用中文输入法：

```sh
sudo dnf install fcitx5 fcitx5-chinese-addons
```

然后在”设置->键盘->虚拟键盘”中选择 Fcitx5。默认输入法框架是未激活的，意味着新开一个应用时，初始输入法是英文，需要先使用 ctrl+space 切换为中文，后续才能用 shift 切换中英文。为了始终使用 shift 切换中英文，可以打开输入法设置，全局选项里开启“默认激活输入法”。

系统自带的 LibreOffice 没有中文语言包，需要使用如下命令安装：

```sh
sudo dnf install libreoffice-langpack-zh-Hans
```

## 显示器

内置显示器的默认配置是 165% 缩放，色彩特性文件为“无”。我设置为了 200% 缩放，色彩特性文件为“内置”，并且开启了自动适应亮度。实验室显示器也配置了同样的参数，除了缩放为 125%。

## 字体

firefox 的部分网页和 vscode 默认使用的字体是 Droid Sans Mono，而系统不自带这个字体，可以使用 `sudo dnf install google-droid-sans-mono` 来安装。

## 邮箱

桌面自带一个 KMail 邮件客户端，可以登录 QQ 邮箱和 GMail 邮箱。这个客户端还不够完善，登录时需要使用密码登录（这里指的是 16 位邮箱授权码），然后手动配置 IMAP 和 SMTP 服务器。设置时加密方式都选择 SSL/TLS，用户名是完整的邮箱地址，密码是邮箱授权码，认证方式选择 PLAIN。

它还提供了一个聚合邮箱，不过需要配置后才能同时收取 QQ 邮箱和 GMail 邮箱的消息。

## 按键映射

我习惯将 capslock 映射为 esc，然后 shift+capslock 映射为 capslock。使用的是 KDE 桌面环境提供的方案，在 `~/.config/kxkbrc` Layout 段中加了两行：

```
Options=caps:escape_shifted_capslock
ResetOldOptions=true
```

并使用下面的命令通知 KDE 桌面重新读取键盘配置：

```sh
busctl --user emit /Layouts org.kde.Keyboard reloadConfig
```

此外，我还习惯将内置键盘的 Copilot 按键映射为右 ctrl，KDE 的按键映射已经不够用了，需要引入 keyd。使用下面的命令安装：

```sh
sudo dnf copr enable alternateved/keyd
sudo dnf install keyd
```

然后在 `/etc/keyd/builtin.conf` 中写入下面的内容：

```conf
[ids]
0001:0001:09b4e68d

[main]
leftmeta+leftshift+f23 = rightcontrol
```

执行 `sudo systemctl enable --now keyd` 设置为开机自启。

## 系统代理

dnf 默认不会走代理，如果某些软件包（比如 gh）需要走代理，可以使用下面的命令：

```
sudo dnf --setopt=proxy=http://127.0.0.1:7890 install gh
```
