# 文件头注释模板

字段顺序固定为 `File`、`Description`、`Author`、`Last Modified`。字段名和占位提示使用英文，内容按实际情况填写。

- `File`：当前文件名。
- `Description`：一句话说明文件或脚本负责的功能。
- `Author`：实际作者署名；修改已有文件时保留原作者，不自动替换为修改者。
- `Last Modified`：文件本次实际修改时间，使用 `YYYY-MM-DD HH:mm:ss ±HH:mm` 格式，包含时区偏移；未修改的文件不更新时间。

## C 语言

放在文件开头、预处理指令之前。已有版权和许可证声明原样保留。

```c
/*
 * File: <filename.c or filename.h>
 * Description: <file purpose>
 * Author: <author>
 * Last Modified: <YYYY-MM-DD HH:mm:ss ±HH:mm>
 */
```

## Linux Shell 脚本（sh）

已有解释器声明（shebang）保留在第一行，文件头放在其后；不因添加注释而更换解释器。

```sh
# File: <filename.sh>
# Description: <script purpose>
# Author: <author>
# Last Modified: <YYYY-MM-DD HH:mm:ss ±HH:mm>
```
