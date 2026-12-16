# gpg2

## English introduction

> GNU Privacy Guard 2.
> See `gpg` for GNU Privacy Guard 1.
> More information: <https://docs.releng.linuxfoundation.org/en/latest/gpg.html>.

## 中文介绍

> GNU Privacy Guard 2.
> GNU Privacy Guard 1 请参见`gpg`.
> 更多信息：<https://docs.releng.linuxfoundation.org/en/latest/gpg.html>.

## Command examples

- EN: List imported keys:

`gpg2 --list-keys`

- 中文：列出导入的密钥（公钥）：

`gpg2 --list-keys`

- EN: Encrypt a specified file for a specified recipient, writing the output to a new file with `.gpg` appended:

`gpg2 --encrypt --recipient {{alice@example.com}} {{path/to/doc.txt}}`

- 中文：为指定的接收者加密指定的文件，将输出结果写到一个新的文件中，并附加 `.gpg`：

`gpg2 --encrypt --recipient {{alice@example.com}} {{path/to/doc.txt}}`

- EN: Encrypt a specified file with only a passphrase, writing the output to a new file with `.gpg` appended:

`gpg2 --symmetric {{path/to/doc.txt}}`

- 中文：只用密码（对称加密）对指定文件进行加密，将输出结果写入一个附加`.gpg`的新文件：

`gpg2 --symmetric {{path/to/doc.txt}}`

- EN: Decrypt a specified file, writing the result to the standard output:

`gpg2 --decrypt {{path/to/doc.txt.gpg}}`

- 中文：解密指定的文件，并将结果写入标准输出：

`gpg2 --decrypt {{path/to/doc.txt.gpg}}`

- EN: Import a public key:

`gpg2 --import {{path/to/public_key.gpg}}`

- 中文：导入一个公钥：

`gpg2 --import {{path/to/public_key.gpg}}`

- EN: Export the public key of a specified email address to the standard output:

`gpg2 --export --armor {{alice@example.com}}`

- 中文：将指定电子邮件地址的公钥导出到标准输出：

`gpg2 --export --armor {{alice@example.com}}`

- EN: Export the private key with a specified email address to the standard output:

`gpg2 --export-secret-keys --armor {{alice@example.com}}`

- 中文：将指定电子邮件地址的私钥导出到标准输出：

`gpg2 --export-secret-keys --armor {{alice@example.com}}`
