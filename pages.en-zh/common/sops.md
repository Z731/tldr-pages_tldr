# sops

## English introduction

> SOPS: Secrets OPerationS.
> Tool for managing secrets.
> More information: <https://github.com/mozilla/sops>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Encrypt a file:

`sops -e {{path/to/myfile.json}} > {{path/to/myfile.enc.json}}`

- EN (no matching Chinese example): Decrypt a file to the standard output:

`sops -d {{path/to/myfile.enc.json}}`

- EN (no matching Chinese example): Rotate data keys for a sops file:

`sops -r {{path/to/myfile.enc.yaml}}`

- EN (no matching Chinese example): Change the extension of the file once encrypted:

`sops -d --input-type json {{path/to/myfile.enc.json}}`

- EN (no matching Chinese example): Extract keys by naming them, and array elements by numbering them:

`sops -d --extract '["an_array"][1]' {{path/to/myfile.enc.json}}`

- EN (no matching Chinese example): Show the difference between two sops files:

`diff <(sops -d {{path/to/secret1.enc.yaml}}) <(sops -d {{path/to/secret2.enc.yaml}})`
