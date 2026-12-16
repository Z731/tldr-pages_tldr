# openssl x509

## English introduction

> OpenSSL command to manage X.509 certificates.
> More information: <https://www.openssl.org/docs/manmaster/man1/openssl-x509.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display certificate information:

`openssl x509 -in {{filename.crt}} -noout -text`

- EN (no matching Chinese example): Display a certificate's expiration date:

`openssl x509 -enddate -noout -in {{filename.pem}}`

- EN (no matching Chinese example): Convert a certificate between binary DER encoding and textual PEM encoding:

`openssl x509 -inform {{der}} -outform {{pem}} -in {{original_certificate_file}} -out {{converted_certificate_file}}`

- EN (no matching Chinese example): Store a certificate's public key in a file:

`openssl x509 -in {{certificate_file}} -noout -pubkey -out {{output_file}}`
