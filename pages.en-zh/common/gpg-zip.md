# gpg-zip

## English introduction

> Encrypt files and directories in an archive using GPG.
> More information: <https://www.gnupg.org/documentation/manuals/gnupg/gpg_002dzip.html>.

## 中文介绍

> 使用`GPG`加密存档中的文件和目录。
> 更多信息：<https://www.gnupg.org/documentation/manuals/gnupg/gpg_002dzip.html>.

## Command examples

- EN: Encrypt a directory into `archive.gpg` using a passphrase:

`gpg-zip --symmetric --output {{archive.gpg}} {{path/to/directory}}`

- 中文：使用密码将一个目录加密为`archive.gpg`：

`gpg-zip --symmetric --output {{archive.gpg}} {{path/to/directory}}`

- EN: Decrypt `archive.gpg` into a directory of the same name:

`gpg-zip --decrypt {{path/to/archive.gpg}}`

- 中文：将`archive.gpg`解密到同名目录中：

`gpg-zip --decrypt {{path/to/archive.gpg}}`

- EN: List the contents of the encrypted `archive.gpg`:

`gpg-zip --list-archive {{path/to/archive.gpg}}`

- 中文：列出加密的`archive.gpg`的内容：

`gpg-zip --list-archive {{path/to/archive.gpg}}`
