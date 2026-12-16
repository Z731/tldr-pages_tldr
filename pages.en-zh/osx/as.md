# as

## English introduction

> Portable GNU assembler.
> Primarily intended to assemble output from `gcc` to be used by `ld`.
> More information: <https://www.unix.com/man-page/osx/1/as/>.

## 中文介绍

> 便携式 GNU 汇编程序。
> 主要用于汇编 `gcc` 的输出以供 `ld` 使用。
> 更多信息：<https://www.unix.com/man-page/osx/1/as/>.

## Command examples

- EN: Assemble a file, writing the output to `a.out`:

`as {{file.s}}`

- 中文：汇编文件，将输出写入 a.out：

`as {{文件.s}}`

- EN: Assemble the output to a given file:

`as {{file.s}} -o {{out.o}}`

- 中文：将输出汇编到给定文件：

`as {{文件.s}} -o {{输出.o}}`

- EN: Generate output faster by skipping whitespace and comment preprocessing. (Should only be used for trusted compilers):

`as -f {{file.s}}`

- 中文：通过跳过空白和注释预处理来更快地生成输出.（应该只用于受信任的编译器）：

`as -f {{文件.s}}`

- EN: Include a given path to the list of directories to search for files specified in `.include` directives:

`as -I {{path/to/directory}} {{file.s}}`

- 中文：在目录列表中包含一个给定路径，以搜索 .include 指令中指定的文件：

`as -I {{目标文件夹}} {{文件.s}}`
