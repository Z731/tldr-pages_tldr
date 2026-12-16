# sftp

## English introduction

> Secure File Transfer Program.
> Interactive program to copy files between hosts over SSH.
> For non-interactive file transfers, see `scp` or `rsync`.
> More information: <https://manned.org/sftp>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Connect to a remote server and enter an interactive command mode:

`sftp {{remote_user}}@{{remote_host}}`

- EN (no matching Chinese example): Connect using an alternate port:

`sftp -P {{remote_port}} {{remote_user}}@{{remote_host}}`

- EN (no matching Chinese example): Connect using a predefined host (in `~/.ssh/config`):

`sftp {{host}}`

- EN (no matching Chinese example): Transfer remote file to the local system:

`get {{/path/remote_file}}`

- EN (no matching Chinese example): Transfer local file to the remote system:

`put {{/path/local_file}}`

- EN (no matching Chinese example): Transfer remote directory to the local system recursively (works with `put` too):

`get -R {{/path/remote_directory}}`

- EN (no matching Chinese example): Get list of files on local machine:

`lls`

- EN (no matching Chinese example): Get list of files on remote machine:

`ls`
