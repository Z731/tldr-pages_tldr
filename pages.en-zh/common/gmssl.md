# gmssl

## English introduction

> GmSSL is a crypto toolkit supporting SM1, SM2, SM3, SM4, SM9, and ZUC/ZUC256.
> More information: <https://gmssl.org/english.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Generate an SM3 hash for a file:

`gmssl sm3 {{path/to/file}}`

- EN (no matching Chinese example): Encrypt a file using the SM4 cipher:

`gmssl sms4 -e -in {{path/to/file}} -out {{path/to/file.sms4}}`

- EN (no matching Chinese example): Decrypt a file using the SM4 cipher:

`gmssl sms4 -d -in {{path/to/file.sms4}}`

- EN (no matching Chinese example): Generate an SM2 private key:

`gmssl sm2 -genkey -out {{path/to/file.pem}}`

- EN (no matching Chinese example): Generate an SM2 public key from an existing private key:

`gmssl sm2 -pubout -in {{path/to/file.pem}} -out {{path/to/file.pem.pub}}`

- EN (no matching Chinese example): Encrypt a file using the ZUC cipher:

`gmssl zuc -e -in {{path/to/file}} -out {{path/to/file.zuc}}`

- EN (no matching Chinese example): Decrypt a file using the ZUC cipher:

`gmssl zuc -d -in {{path/to/file.zuc}}`

- EN (no matching Chinese example): Print version:

`gmssl version`
