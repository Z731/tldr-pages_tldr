# afconvert

## English introduction

> Convert between AFF and raw file formats.
> More information: <https://manned.org/afconvert.1>.

## 中文介绍

> 在 AFF 和 raw 文件格式之间进行转换。
> 更多信息：<https://manned.org/afconvert.1>.

## Command examples

- EN: Use a specific extension (default: `aff`):

`afconvert -a {{extension}} {{path/to/input_file}} {{path/to/output_file1 path/to/output_file2 ...}}`

- 中文：使用一个特定的扩展名（默认：`aff`）：

`afconvert -a {{扩展名}} {{路径/到/输入文件}} {{路径/到/输出文件1 路径/到/输出文件2 ...}}`

- EN: Use a specific compression level (default: `7`):

`afconvert -X{{0..7}} {{path/to/input_file}} {{path/to/output_file1 path/to/output_file2 ...}}`

- 中文：使用一个特定的压缩级别（默认：`7`）：

`afconvert -X{{0..7}} {{路径/到/输入文件}} {{路径/到/输出文件1 路径/到/输出文件2 ...}}`
