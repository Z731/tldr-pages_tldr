# cipher

## English introduction

> Display or alter the encryption of directories and files on NTFS volumes.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/cipher>.

## 中文介绍

> 加密或解密 NTFS 驱动器上的文件。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/cipher>.

## Command examples

- EN (no matching Chinese example): Display information about a specific encrypted file or directory:

`cipher /c:{{path/to/file_or_directory}}`

- EN: [e]ncrypt a file or directory (files added later to the directory are also encrypted as the directory is marked):

`cipher /e:{{path/to/file_or_directory}}`

- 中文：加密文件或目录：

`cipher /e:{{路径/文件或目录}}`

- EN: [d]ecrypt a file or directory:

`cipher /d:{{path/to/file_or_directory}}`

- 中文：解密文件或目录：

`cipher /d:{{路径/文件或目录}}`

- EN: Securely remove a file or directory:

`cipher /w:{{path/to/file_or_directory}}`

- 中文：安全地删除文件或目录：

`cipher /w:{{路径/文件或目录}}`
