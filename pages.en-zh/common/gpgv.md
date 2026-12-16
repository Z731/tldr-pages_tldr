# gpgv

## English introduction

> Verify OpenPGP signatures.
> More information: <https://www.gnupg.org/documentation/manuals/gnupg/gpgv.html>.

## 中文介绍

> 验证 OpenPGP 签名。
> 更多信息：<https://www.gnupg.org/documentation/manuals/gnupg/gpgv.html>.

## Command examples

- EN: Verify a signed file:

`gpgv {{path/to/file}}`

- 中文：验证签名文件：

`gpgv {{path/to/file}}`

- EN: Verify a signed file using a detached signature:

`gpgv {{path/to/signature}} {{path/to/file}}`

- 中文：使用分离式签名验证已签名的文件：

`gpgv {{path/to/signature}} {{path/to/file}}`

- EN: Add a file to the list of keyrings (a single exported key also counts as a keyring):

`gpgv --keyring {{./alice.keyring}} {{path/to/signature}} {{path/to/file}}`

- 中文：在 keyrings 列表中添加一个文件（一个导出的钥匙也算作一个 keyring）：

`gpgv --keyring {{path/to/keyring_file}} {{path/to/signature}} {{path/to/file}}`
