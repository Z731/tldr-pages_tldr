# readelf

## English introduction

> Displays information about ELF files.
> More information: <https://man7.org/linux/man-pages/man1/readelf.1.html>.

## 中文介绍

> 显示 EFI 文件信息。
> 更多信息：<https://man7.org/linux/man-pages/man1/readelf.1.html>.

## Command examples

- EN: Display all information about the ELF file:

`readelf -all {{path/to/binary}}`

- 中文：显示 ELF 所有文件信息：

`readelf -all {{path/to/binary}}`

- EN: Display all the headers present in the ELF file:

`readelf --headers {{path/to/binary}}`

- 中文：显示 ELF 文件的所有头信息：

`readelf --headers {{path/to/binary}}`

- EN: Display the entries in symbol table section of the ELF file, if it has one:

`readelf --symbols {{path/to/binary}}`

- 中文：如果存在符号表项，则显示 ELF 文件内的符号表项：

`readelf --symbols {{path/to/binary}}`

- EN: Display the information contained in the ELF header at the start of the file:

`readelf --file-header {{path/to/binary}}`

- 中文：显示 ELF 文件头信息：

`readelf --file-header {{path/to/binary}}`
