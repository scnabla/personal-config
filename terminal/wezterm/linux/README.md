# Linux ScnTerm / WezTerm 个人配置

配置使用系统账户的默认 Shell，从用户目录启动。包含独立的 Lua 配置、四款字体、字体授权和背景图片。

## 放置位置

将本目录中的以下文件与目录复制到 `~/.config/wezterm/`，保留目录结构：

```text
~/.config/wezterm/
├── wezterm.lua
├── keys.lua
├── ssh.lua
├── serial.lua
├── fonts/
│   ├── JetBrainsMonoNerdFontMono-Regular.ttf
│   ├── JetBrainsMonoNerdFontMono-Bold.ttf
│   ├── JetBrainsMonoNerdFontMono-Italic.ttf
│   ├── JetBrainsMonoNerdFontMono-BoldItalic.ttf
│   └── OFL.txt
└── imgs/
    └── bg2.jpg
```

已有配置先备份。若设置了 `XDG_CONFIG_HOME`，目标目录为 `$XDG_CONFIG_HOME/wezterm/`。`--config-file`、`WEZTERM_CONFIG_FILE` 或 `~/.wezterm.lua` 可以优先指定其他配置，使用默认目录前检查这些入口。

打开 ScnTerm，或在现有窗口按 `Ctrl + Shift + R` 重新加载。Shell 和启动目录的设置用于新会话。

配置加载检查：

```bash
scnterm show-keys
```

使用原版 WezTerm 时，将命令中的 `scnterm` 替换为 `wezterm`。

## 配置分工

| 文件 | 内容 |
| --- | --- |
| `wezterm.lua` | 启动目录、字体、背景、标签栏、鼠标和中文命令面板 |
| `keys.lua` | 快捷键、窗格数字选择、命令面板中的按键标注 |
| `ssh.lua` | SSH 入口开关、服务器地址、端口和用户名 |
| `serial.lua` | 串口入口开关、设备路径、通信参数、日志和关键词高亮 |

主配置中的 `enabled` 控制背景图片、中文命令面板和焦点提示。正文字体为 `JetBrainsMono Nerd Font Mono`，中文回退字体为 `Noto Sans CJK SC`，字号为 13；标签栏使用 `Noto Sans CJK SC`，缺少时回退到系统无衬线字体。配色为 `Catppuccin Mocha`，背景图亮度为 15%。

路径彩色提示符由 Shell 配置管理。本配置提供字体和配色，Bash 中已启用的 Starship 随 Shell 加载。

## 常用操作

| 操作 | 快捷键 |
| --- | --- |
| 左右分屏 | `Ctrl + Shift + F1` |
| 上下分屏 | `Ctrl + Shift + F2` |
| 关闭当前窗格并确认 | `Ctrl + Shift + F3` |
| 放大或恢复当前窗格 | `Ctrl + Shift + F4` |
| 按数字选择窗格交换到当前焦点位置 | `F5`，再按对应数字；`Esc` 取消 |
| 切换焦点到相邻窗格 | `Ctrl + Shift + 方向键` |
| 调整窗格大小 | `Ctrl + Alt + Shift + 方向键`，左右四列、上下两行 |
| 切换全屏 | `Alt + Enter` |
| 打开启动菜单 | `Alt + L` |
| 打开中文命令面板 | `Ctrl + Shift + P` |
| 重新加载配置 | `Ctrl + Shift + R` |
| 本地与 SSH 常用目录菜单 | `Alt + P`，需要支持该功能的 ScnTerm |

鼠标选中文字后自动复制，右键粘贴，`Ctrl + 左键` 打开链接。关闭窗口、标签页和窗格时保留确认。

## SSH 与串口

支持本地目录菜单的版本可在本地 Bash 或 Zsh 提示符按 `Alt + P`，收藏和切换目录时保留当前输入。Zsh 的启用方式见 [常用目录说明](https://github.com/scnabla/scnterm/blob/personal/docs/directory-menu.md)。

SSH 默认关闭。在 `ssh.lua` 中填写服务器信息并开启 `ssh_enabled`，通过 `Alt + L` 选择连接；配置中不保存密码。在支持保留输入的 ScnTerm 版本中，新连接的远端 Bash 4.4+ 和 Zsh 也可使用 `Alt + P` 添加和切换目录，继续编辑当前命令。

串口默认关闭。在 `serial.lua` 中填写设备路径和通信参数，再开启 `serial_enabled`。示例路径为 `/dev/ttyUSB0`，示例波特率为 1500000；按实际设备修改，优先使用 `/dev/serial/by-id/` 中的稳定路径。当前用户需要具备设备读写权限。

支持串口日志的 ScnTerm 在连接后自动记录，单文件上限为 100 MB，并加入接收时间戳。日志默认保存在主 Lua 所在目录，修改 `serial_logging.directory` 可指定其他位置。日志和高亮配置会检查程序是否支持对应功能。

个人服务器地址、用户名和设备信息只在本机填写，仓库保留示例值。
