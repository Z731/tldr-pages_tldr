# gpg

## English introduction

> GNU Privacy Guard.
> See `gpg2` for GNU Privacy Guard 2. Most operating systems symlink `gpg` to `gpg2`.
> More information: <https://gnupg.org>.

## 中文介绍

> GNU Privacy Guard.
> 请参阅`gpg2`了解 GNU Privacy Guard 2.
> 更多信息：<https://gnupg.org>.

## Command examples

- EN (no matching Chinese example): Create a GPG public and private key interactively:

`gpg --full-generate-key`

- EN: Sign `doc.txt` without encryption (writes output to `doc.txt.asc`):

`gpg --clearsign {{doc.txt}}`

- 中文：不加密，仅对`doc.txt`进行签名（生成`doc.txt.asc`，格式为 ASCII 码形式）：

`gpg --clearsign {{doc.txt}}`

- 中文（无匹配英文示例）：对`doc.txt`进行签名并加密（生成`doc.txt.asc`，格式为 ASCII 码形式）：

`gpg --local-user {{sender_id}} --recipient {{recipient_id}} --armor --sign --encrypt {{doc.txt}}`

- EN: Encrypt and sign `doc.txt` for alice@example.com and bob@example.com (output to `doc.txt.gpg`):

`gpg --encrypt --sign --recipient {{alice@example.com}} --recipient {{bob@example.com}} {{doc.txt}}`

- 中文：为接收者 alice@example.com 加密`doc.txt`（生成`doc.txt.gpg`）：

`gpg --encrypt --recipient {{alice@example.com}} {{doc.txt}}`

- EN: Encrypt `doc.txt` with only a passphrase (output to `doc.txt.gpg`):

`gpg --symmetric {{doc.txt}}`

- 中文：只用密码加密`doc.txt`（生成`doc.txt.gpg`）：

`gpg --symmetric {{doc.txt}}`

- EN: Decrypt `doc.txt.gpg` (output to `stdout`):

`gpg --decrypt {{doc.txt.gpg}}`

- 中文：解密`doc.txt.gpg`（输出到标准输出）：

`gpg --decrypt {{doc.txt.gpg}}`

- EN: Import a public key:

`gpg --import {{public.gpg}}`

- 中文：导入一个公钥：

`gpg --import {{public.gpg}}`

- EN: Export public key for alice@example.com (output to `stdout`):

`gpg --export --armor {{alice@example.com}}`

- 中文：导出 alice@example.com 的公钥（输出到标准输出）：

`gpg --export --armor {{alice@example.com}}`

- EN: Export private key for alice@example.com (output to `stdout`):

`gpg --export-secret-keys --armor {{alice@example.com}}`

- 中文：导出 alice@example.com 的私钥（输出到标准输出）：

`gpg --export-secret-keys --armor {{alice@example.com}}`
