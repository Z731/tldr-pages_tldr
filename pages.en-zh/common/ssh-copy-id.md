# ssh-copy-id

## English introduction

> Install your public key in a remote machine's authorized_keys.
> More information: <https://manned.org/ssh-copy-id>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Copy your keys to the remote machine:

`ssh-copy-id {{username@remote_host}}`

- EN (no matching Chinese example): Copy the given public key to the remote:

`ssh-copy-id -i {{path/to/certificate}} {{username}}@{{remote_host}}`

- EN (no matching Chinese example): Copy the given public key to the remote with specific port:

`ssh-copy-id -i {{path/to/certificate}} -p {{port}} {{username}}@{{remote_host}}`
