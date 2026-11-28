# WezTerm 配置

Windows 与 Linux 配置分别维护，各自包含 `wezterm.lua`、`ssh.lua`、`serial.lua`、`keys.lua`、四款字体、字体授权和背景图片，可单独下载使用。

| 平台 | 配置目录 | 部署位置 |
| --- | --- | --- |
| Windows | [windows/](windows/) | `%USERPROFILE%\.config\wezterm\` |
| Linux | [linux/](linux/) | `~/.config/wezterm/` |

安装 ScnTerm 或 WezTerm 后，把对应目录中的四个 Lua 文件、`fonts/` 和 `imgs/` 复制到部署位置，再打开终端。覆盖前先备份已有配置，详细步骤见 [Windows 配置说明](windows/README.md)和 [Linux 配置说明](linux/README.md)。

使用 `Ctrl + Alt + Shift + 方向键` 调整窗格大小，左右每次移动四列，上下每次移动两行。

SSH 菜单默认关闭，仓库仅保留示例地址和用户名。个人连接信息在本机 `ssh.lua` 中填写。串口连接、日志和高亮规则在 `serial.lua` 中设置，键盘快捷键和命令面板中的按键标注在 `keys.lua` 中设置，主 `wezterm.lua` 保留目录及加载说明。
