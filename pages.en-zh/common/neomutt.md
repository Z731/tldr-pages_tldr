# neomutt

## English introduction

> NeoMutt command line email client.
> More information: <https://neomutt.org>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Open the specified mailbox:

`neomutt -f {{path/to/mailbox}}`

- EN (no matching Chinese example): Start writing an email and specify a subject and a `cc` recipient:

`neomutt -s "{{subject}}" -c {{cc@example.com}} {{recipient@example.com}}`

- EN (no matching Chinese example): Send an email with files attached:

`neomutt -a {{path/to/file1 path/to/file2 ...}} -- {{recipient@example.com}}`

- EN (no matching Chinese example): Specify a file to include as the message body:

`neomutt -i {{path/to/file}} {{recipient@example.com}}`

- EN (no matching Chinese example): Specify a draft file containing the header and the body of the message, in RFC 5322 format:

`neomutt -H {{path/to/file}} {{recipient@example.com}}`
