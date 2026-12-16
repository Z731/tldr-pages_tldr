# mutt

## English introduction

> Command-line email client.
> More information: <https://mutt.org>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Open the specified mailbox:

`mutt -f {{mailbox}}`

- EN (no matching Chinese example): Send an email and specify a subject and a cc recipient:

`mutt -s {{subject}} -c {{cc@example.com}} {{recipient@example.com}}`

- EN (no matching Chinese example): Send an email with files attached:

`mutt -a {{file1}} {{file2}} -- {{recipient@example.com}}`

- EN (no matching Chinese example): Specify a file to include as the message body:

`mutt -i {{path/to/file}} {{recipient@example.com}}`

- EN (no matching Chinese example): Specify a draft file containing the header and the body of the message, in RFC 5322 format:

`mutt -H {{path/to/file}} {{recipient@example.com}}`
