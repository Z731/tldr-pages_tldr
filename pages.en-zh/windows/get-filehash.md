# Get-FileHash

## English introduction

> Calculate a hash for a file.
> This command can only be used through PowerShell.
> More information: <https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/get-filehash>.

## 中文介绍

> 计算一个文件的 HASH 值。
> 更多信息：<https://learn.microsoft.com/powershell/module/microsoft.powershell.utility/get-filehash>.

## Command examples

- EN: Calculate a hash for a specified file using the SHA256 algorithm:

`Get-FileHash {{path/to/file}}`

- 中文：使用 SHA256 算法计算给定文件的哈希值：

`Get-FileHash {{文件路径}}`

- EN: Calculate a hash for a specified file using a specified algorithm:

`Get-FileHash {{path/to/file}} -Algorithm {{SHA1|SHA384|SHA256|SHA512|MD5}}`

- 中文：使用指定的哈希算法计算给定文件的哈希值：

`Get-FileHash {{文件路径}} -Algorithm {{SHA1|SHA384|SHA256|SHA512|MD5}}`
