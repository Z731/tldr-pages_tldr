# apg

## English

> Creates arbitrarily complex random passwords.
> More information: <https://manned.org/apg>.

- Create random passwords (default password length is 8):

`apg`

- Create a password with at least 1 symbol (S), 1 number (N), 1 uppercase (C), 1 lowercase (L):

`apg -M SNCL`

- Create a password with 16 characters:

`apg -m {{16}}`

- Create a password with maximum length of 16:

`apg -x {{16}}`

- Create a password that doesn't appear in a dictionary (the dictionary file has to be provided):

`apg -r {{dictionary_file}}`

## 中文

> 生成任意复杂度的随机密码。
> 更多信息：<https://manned.org/apg>.

- 生成随机密码（默认密码长度为 8 位）：

`apg`

- 生成密码，包含至少 1 个符号 (S), 1 个数字 (N), 1 个大写字母 (C), 1 个小写字母 (L)：

`apg -M SNCL`

- 生成 16 个字符的密码：

`apg -m {{16}}`

- 生成最大长度为 16 位的密码：

`apg -x {{16}}`

- 生成未出现在字典中的密码（必须提供字典文件）：

`apg -r {{字典文件}}`
