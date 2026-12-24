# Ghostty · Claude Ivory

macOS 上的浅色终端配置。象牙白底色、深色文字和陶土色光标，搭配 15 pt 的 0xProto Nerd Font Mono。[背景图](background.jpeg)居中铺满窗口，图片不透明度为 20%，窗口不透明度为 95%。

## 1. 下载配置

在新 Mac 的「终端」中运行。已安装 [Ghostty](https://formulae.brew.sh/cask/ghostty) 或 [字体](https://formulae.brew.sh/cask/font-0xproto-nerd-font) 时，可从第一条命令中去掉对应项。

```sh
brew install --cask ghostty font-0xproto-nerd-font
git clone https://github.com/AlbedoWang/ghostty-theme.git
cd ghostty-theme
```

## 2. 安装 Ghostty 配置

先用 ⌘Q 退出 Ghostty。在仓库目录运行下面的命令。已有的同名文件会在原目录备份，文件名末尾带有 `.bak-日期-时间`。

```sh
(
  set -e
  app="$HOME/Library/Application Support/com.mitchellh.ghostty"
  themes="${XDG_CONFIG_HOME:-$HOME/.config}/ghostty/themes"
  mkdir -p "$app" "$themes"
  stamp=$(date +%Y%m%d-%H%M%S)
  for target in "$app/config.ghostty" "$app/background.jpeg" "$themes/Claude Ivory"; do
    if [ -e "$target" ] || [ -L "$target" ]; then
      mv "$target" "$target.bak-$stamp"
    fi
  done
  cp "themes/Claude Ivory" "$themes/"
  cp config.ghostty background.jpeg "$app/"
)
```

[主配置](config.ghostty)通过相对路径读取同目录的 `background.jpeg`，无需填写用户名。要换图，直接替换这个 JPEG 文件。只想用 Ghostty 的话，现在就可以重新打开应用。

## 3. 配置 Oh My Zsh（可选）

[.zshrc](.zshrc) 使用 `robbyrussell` 提示符。目录跳转 `z` 和 Git 快捷命令随 [Oh My Zsh](https://github.com/ohmyzsh/ohmyzsh) 提供。下面的命令会补齐框架、语法高亮和历史命令建议，跳过已有的安装目录。

```sh
(
  set -e
  omz="$HOME/.oh-my-zsh"
  if [ ! -d "$omz" ]; then
    git clone https://github.com/ohmyzsh/ohmyzsh.git "$omz"
  fi
  for plugin in zsh-syntax-highlighting zsh-autosuggestions; do
    dest="$omz/custom/plugins/$plugin"
    if [ ! -d "$dest" ]; then
      git clone "https://github.com/zsh-users/$plugin.git" "$dest"
    fi
  done
)
```

新装 Zsh 时，在仓库目录运行以下命令。它会保留已存在的 `~/.zshrc`。

```sh
cp -n .zshrc "$HOME/.zshrc"
```

如果已有 `~/.zshrc`，请把仓库中的 [Oh My Zsh 设置](.zshrc) 合并进去。保留原有的环境变量和别名，把主题和插件设置放在加载 `oh-my-zsh.sh` 之前，且只加载一次。打开新窗口生效。

## 检查安装

在新打开的 Ghostty 窗口中运行以下命令。第一条应无报错，第二条应显示 `Claude Ivory`、背景图路径和字体名称。

```sh
ghostty +validate-config
ghostty +show-config | grep -E '^(theme|background-image|font-family) ='
```

如果颜色或背景与预期不同，按 [Ghostty 的加载顺序](https://ghostty.org/docs/config#file-location) 检查是否还有旧的 `config` 文件或其他配置。若提示找不到主题，请检查[主题目录](https://ghostty.org/docs/features/theme#file-location)中的文件名是否为 `Claude Ivory`，中间有空格，末尾没有扩展名。
