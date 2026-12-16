# age

## English introduction

> A simple, modern and secure file encryption tool.
> More information: <https://age-encryption.org>.

## 中文介绍

> 一个简单、现代、安全的文件加密工具。
> 更多信息：<https://age-encryption.org>.

## Command examples

- EN: Generate an encrypted file that can be decrypted with a passphrase:

`age --passphrase --output {{path/to/encrypted_file}} {{path/to/unencrypted_file}}`

- 中文：生成一个可以用密码短语（passphrase）解密的加密文件：

`age --passphrase --output {{路径/到/已加密文件}} {{路径/到/未加密文件}}`

- EN: Generate a key pair, saving the private key to an unencrypted file and printing the public key to `stdout`:

`age-keygen --output {{path/to/file}}`

- 中文：生成一个密钥对，将私钥保存到一个未加密的文件，并将公钥打印到标准输出：

`age-keygen --output {{路径/到/文件}}`

- EN: Encrypt a file with one or more public keys that are entered as literals:

`age --recipient {{public_key_1}} --recipient {{public_key_2}} {{path/to/unencrypted_file}} --output {{path/to/encrypted_file}}`

- 中文：用一个或多个公钥加密一个文件，这些公钥以字面形式输入：

`age --recipient {{公钥_1}} --recipient {{公钥_2}} {{路径/到/未加密文件}} --output {{路径/到/已加密文件}}`

- EN: Encrypt a file with one or more public keys that are specified in a recipients file:

`age --recipients-file {{path/to/recipients_file}} {{path/to/unencrypted_file}} --output {{path/to/encrypted_file}}`

- 中文：用收件人文件中指定的一个或多个公钥来加密一个文件：

`age --recipients-file {{路径/到/收件人文件}} {{路径/到/未加密文件}} --output {{路径/到/已加密文件}}`

- EN: Decrypt a file with a passphrase:

`age --decrypt --output {{path/to/decrypted_file}} {{path/to/encrypted_file}}`

- 中文：用密码短语解密一个文件：

`age --decrypt --output {{路径/到/已解密文件}} {{路径/到/已加密文件}}`

- EN: Decrypt a file with a private key file:

`age --decrypt --identity {{path/to/private_key_file}} --output {{path/to/decrypted_file}} {{path/to/encrypted_file}}`

- 中文：用私钥文件解密一个文件：

`age --decrypt --identity {{路径/到/私钥文件}} --output {{路径/到/已解密文件}} {{路径/到/已加密文件}}`
