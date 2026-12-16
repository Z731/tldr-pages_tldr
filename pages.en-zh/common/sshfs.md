# sshfs

## English introduction

> Filesystem client based on SSH.
> More information: <https://github.com/libfuse/sshfs>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Mount remote directory:

`sshfs {{username}}@{{remote_host}}:{{remote_directory}} {{mountpoint}}`

- EN (no matching Chinese example): Unmount remote directory:

`umount {{mountpoint}}`

- EN (no matching Chinese example): Mount remote directory from server with specific port:

`sshfs {{username}}@{{remote_host}}:{{remote_directory}} -p {{2222}}`

- EN (no matching Chinese example): Use compression:

`sshfs {{username}}@{{remote_host}}:{{remote_directory}} -C`

- EN (no matching Chinese example): Follow symbolic links:

`sshfs -o follow_symlinks {{username}}@{{remote_host}}:{{remote_directory}} {{mountpoint}}`
