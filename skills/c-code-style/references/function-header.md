# 函数头注释模板

函数头紧邻函数声明或定义之前。字段名和占位提示使用英文，字段顺序按对应语言的模板保留。

每个参数单独一行，后续参数与首个参数名对齐；无参数时填写 `None`。必要的调用条件结合 `Description`、`Parameters` 或 `Returns` 说明，不单设约束字段。

`Author` 填写实际作者署名，修改已有函数时保留原作者，不自动替换为修改者。`Last Modified` 填写函数本次实际修改时间，使用 `YYYY-MM-DD HH:mm:ss ±HH:mm` 格式，包含时区偏移；文件中其他函数的修改不触发本函数时间更新。

## C 语言

参数使用实际名称，并标记方向：`[in]` 表示输入，`[out]` 表示输出，`[in,out]` 表示读写。仅补充类型和名称无法表达的信息，如单位、有效范围、缓冲区容量及是否允许空指针。返回值写明实际含义，返回类型为 `void` 时填写 `None`。

```c
/*
 * Description: <function purpose>
 * Parameters: <name> [in] - <parameter description>
 *             <name> [out] - <parameter description>
 * Returns: <return value and error conditions>
 * Author: <author>
 * Last Modified: <YYYY-MM-DD HH:mm:ss ±HH:mm>
 */
```

## Linux Shell 脚本（sh）

参数按 `$1`、`$2` 等实际位置列出。`Returns` 说明退出状态，`Output` 说明标准输出内容；两者分别填写。没有标准输出时填写 `None`，标准错误中的诊断信息仅在调用者需要处理时说明。

```sh
# Description: <function purpose>
# Parameters: $1 - <parameter description>
#             $2 - <parameter description>
# Returns: <exit status and error conditions>
# Output: <standard output, or None>
# Author: <author>
# Last Modified: <YYYY-MM-DD HH:mm:ss ±HH:mm>
```
