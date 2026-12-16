# rustfmt

## English introduction

> Tool for formatting Rust source code.
> More information: <https://github.com/rust-lang/rustfmt>.

## 中文介绍

> 格式化 Rust 源代码的工具。
> 更多信息：<https://github.com/rust-lang/rustfmt>.

## Command examples

- EN: Format a file, overwriting the original file in-place:

`rustfmt {{path/to/source.rs}}`

- 中文：格式化文件，就地覆盖原始文件：

`rustfmt {{路径/到/源文件.rs}}`

- EN: Check a file for formatting and display any changes on the console:

`rustfmt --check {{path/to/source.rs}}`

- 中文：检查文件的格式并在控制台上显示所有更改：

`rustfmt --check {{路径/到/源文件.rs}}`

- EN: Backup any modified files before formatting (the original file is renamed with a `.bk` extension):

`rustfmt --backup {{path/to/source.rs}}`

- 中文：格式化之前，备份所有修改过的文件（原始文件的扩展名为 `.bk`）：

`rustfmt --backup {{路径/到/源文件.rs}}`
