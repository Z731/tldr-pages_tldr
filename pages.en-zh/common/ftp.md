# ftp

## English introduction

> Tools to interact with a server via File Transfer Protocol.
> More information: <https://manned.org/ftp>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Connect to an FTP server:

`ftp {{ftp.example.com}}`

- EN (no matching Chinese example): Connect to an FTP server specifying its IP address and port:

`ftp {{ip_address}} {{port}}`

- EN (no matching Chinese example): Switch to binary transfer mode (graphics, compressed files, etc):

`binary`

- EN (no matching Chinese example): Transfer multiple files without prompting for confirmation on every file:

`prompt off`

- EN (no matching Chinese example): Download multiple files (glob expression):

`mget {{*.png}}`

- EN (no matching Chinese example): Upload multiple files (glob expression):

`mput {{*.zip}}`

- EN (no matching Chinese example): Delete multiple files on the remote server:

`mdelete {{*.txt}}`

- EN (no matching Chinese example): Rename a file on the remote server:

`rename {{original_filename}} {{new_filename}}`
