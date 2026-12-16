# openssl genrsa

## English introduction

> OpenSSL command to generate RSA private keys.
> More information: <https://www.openssl.org/docs/manmaster/man1/openssl-genrsa.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Generate an RSA private key of 2048 bits to `stdout`:

`openssl genrsa`

- EN (no matching Chinese example): Save an RSA private key of an arbitrary number of bits to the output file:

`openssl genrsa -out {{output_file.key}} {{1234}}`

- EN (no matching Chinese example): Generate a 2048-bit RSA private key encrypted with AES-256 using a passphrase file:

`openssl genrsa -aes256 -passout file:passphrase.txt -out private.key 2048`
