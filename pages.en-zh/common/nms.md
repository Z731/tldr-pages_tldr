# nms

## English introduction

> Command-line tool that recreates the famous data decryption effect seen in the 1992 movie Sneakers from `stdin`.
> More information: <https://github.com/bartobri/no-more-secrets>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Decrypt text after a keystroke:

`echo "{{Hello, World!}}" | nms`

- EN (no matching Chinese example): Decrypt output immediately, without waiting for a keystroke:

`{{ls -la}} | nms -a`

- EN (no matching Chinese example): Decrypt the content of a file, with a custom output color:

`cat {{path/to/file}} | nms -a -f {{blue|white|yellow|black|magenta|green|red}}`

- EN (no matching Chinese example): Clear the screen before decrypting:

`{{command}} | nms -a -c`
