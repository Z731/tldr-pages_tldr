# binwalk

## English introduction

> Firmware Analysis Tool.
> More information: <https://github.com/ReFirmLabs/binwalk>.

## 中文介绍

> 固件分析工具。
> 更多信息：<https://github.com/ReFirmLabs/binwalk>.

## Command examples

- EN: Scan a binary file:

`binwalk {{path/to/binary}}`

- 中文：扫描一个二进制文件：

`binwalk {{二进制文件}}`

- EN: Extract files from a binary, specifying the output directory:

`binwalk --extract --directory {{output_directory}} {{path/to/binary}}`

- 中文：解压一个二进制文件并指定输出目录：

`binwalk --extract --directory {{输出目录}} {{二进制文件}}`

- EN: Recursively extract files from a binary limiting the recursion depth to 2:

`binwalk --extract --matryoshka --depth {{2}} {{path/to/binary}}`

- 中文：递归解压一个二进制文件并限制递归深度为 2：

`binwalk --extract --matryoshka --depth {{2}} {{二进制文件}}`

- EN: Extract files from a binary with the specified file signature:

`binwalk --dd '{{png image:png}}' {{path/to/binary}}`

- 中文：解压一个二进制文件并指定文件签名：

`binwalk --dd '{{png image:png}}' {{二进制文件}}`

- EN: Analyze the entropy of a binary, saving the plot with the same name as the binary and `.png` extension appended:

`binwalk --entropy --save {{path/to/binary}}`

- 中文：分析一个二进制文件的熵，用与文件相同的名字和 `.png` 后缀保存绘图：

`binwalk --entropy --save {{二进制文件}}`

- EN: Combine entropy, signature and opcodes analysis in a single command:

`binwalk --entropy --signature --opcodes {{path/to/binary}}`

- 中文：在单条命令中组合熵、签名和操作码分析：

`binwalk --entropy --signature --opcodes {{二进制文件}}`
