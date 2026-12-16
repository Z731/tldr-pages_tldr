# as

## English introduction

> Portable GNU assembler.
> Primarily intended to assemble output from `gcc` to be used by `ld`.
> More information: <https://manned.org/as>.

## 中文介绍

> 一个可移植的 GUN 汇编器。
> 主要用于汇编`gcc`的输出，以供链接器`ld`使用。
> 更多信息：<https://manned.org/as>.

## Command examples

- EN: Assemble a file, writing the output to `a.out`:

`as {{file.s}}`

- 中文：汇编一个文件，输出为 a.out：

`as {{文件.s}}`

- EN: Assemble the output to a given file:

`as {{file.s}} -o {{out.o}}`

- 中文：汇编文件，并指定输出文件：

`as {{文件.s}} -o {{输出.o}}`

- EN: Generate output faster by skipping whitespace and comment preprocessing. (Should only be used for trusted compilers):

`as -f {{file.s}}`

- 中文：通过跳过空格和注释的预处理过程来更快的产生输出文件（只应该用于可信任的编译器的输出）：

`as -f {{文件.s}}`

- EN: Include a given path to the list of directories to search for files specified in `.include` directives:

`as -I {{path/to/directory}} {{file.s}}`

- 中文：将给定路径添加到目录列表，来搜索.include 指令指定的文件：

`as -I {{目录路径}} {{文件.s}}`
