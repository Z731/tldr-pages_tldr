# addr2line

## English introduction

> Convert addresses of a binary into file names and line numbers.
> More information: <https://manned.org/addr2line>.

## 中文介绍

> 将二进制文件地址转换成文件名和行数。
> 更多信息：<https://manned.org/addr2line>.

## Command examples

- EN: Display the filename and line number of the source code from an instruction address of an executable:

`addr2line --exe={{path/to/executable}} {{address}}`

- 中文：显示可执行文件的指令地址对应源代码的文件名和行数：

`addr2line --exe={{可执行文件路径}} {{地址}}`

- EN: Display the function name, filename and line number:

`addr2line --exe={{path/to/executable}} --functions {{address}}`

- 中文：显示函数名、文件名和行数：

`addr2line --exe={{可执行文件路径}} --functions {{地址}}`

- EN: Demangle the function name for C++ code:

`addr2line --exe={{path/to/executable}} --functions --demangle {{address}}`

- 中文：将 C++ 代码函数名符号重组：

`addr2line --exe={{可执行文件地址}} --functions --demangle {{地址}}`
