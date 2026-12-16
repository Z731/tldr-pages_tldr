# lftp

## English introduction

> Sophisticated file transfer program.
> More information: <https://lftp.yar.ru/lftp-man.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Connect to an FTP server:

`lftp {{ftp.example.com}}`

- EN (no matching Chinese example): Download multiple files (glob expression):

`mget {{path/to/*.png}}`

- EN (no matching Chinese example): Upload multiple files (glob expression):

`mput {{path/to/*.zip}}`

- EN (no matching Chinese example): Delete multiple files on the remote server:

`mrm {{path/to/*.txt}}`

- EN (no matching Chinese example): Rename a file on the remote server:

`mv {{original_filename}} {{new_filename}}`

- EN (no matching Chinese example): Download or update an entire directory:

`mirror {{path/to/remote_dir}} {{path/to/local_output_dir}}`

- EN (no matching Chinese example): Upload or update an entire directory:

`mirror -R {{path/to/local_dir}} {{path/to/remote_output_dir}}`
