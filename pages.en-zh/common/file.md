# file

## English introduction

> Determine file type.
> More information: <https://manned.org/file>.

## 中文介绍

> 确定文件类型。
> 更多信息：<https://manned.org/file>.

## Command examples

- EN: Give a description of the type of the specified file. Works fine for files with no file extension:

`file {{path/to/file}}`

- 中文：提供指定文件类型的描述，对于没有文件扩展名的文件可以正常工作：

`file {{文件名}}`

- EN: Look inside a zipped file and determine the file type(s) inside:

`file -z {{foo.zip}}`

- 中文：查看压缩文件并确定其中的文件类型：

`file -z {{xxx.zip}}`

- EN: Allow file to work with special or device files:

`file -s {{path/to/file}}`

- 中文：允许文件与特殊文件或设备文件一起使用：

`file -s {{文件名}}`

- EN: Don't stop at first file type match; keep going until the end of the file:

`file -k {{path/to/file}}`

- 中文：不要在第一个文件类型匹配时停止；继续执行直到文件结束：

`file -k {{文件名}}`

- EN: Determine the MIME encoding type of a file:

`file -i {{path/to/file}}`

- 中文：确定文件的 MIME 编码类型：

`file -I {{文件名}}`
