# mailx

## English introduction

> Send and receive mail.
> More information: <https://manned.org/mailx>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Send mail (the content should be typed after the command, and ended with `Ctrl+D`):

`mailx -s "{{subject}}" {{to_addr}}`

- EN (no matching Chinese example): Send mail with content passed from another command:

`echo "{{content}}" | mailx -s "{{subject}}" {{to_addr}}`

- EN (no matching Chinese example): Send mail with content read from a file:

`mailx -s "{{subject}}" {{to_addr}} < {{content.txt}}`

- EN (no matching Chinese example): Send mail to a recipient and CC to another address:

`mailx -s "{{subject}}" -c {{cc_addr}} {{to_addr}}`

- EN (no matching Chinese example): Send mail specifying the sender address:

`mailx -s "{{subject}}" -r {{from_addr}} {{to_addr}}`

- EN (no matching Chinese example): Send mail with an attachment:

`mailx -a {{path/to/file}} -s "{{subject}}" {{to_addr}}`
