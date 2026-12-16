# cryfs

## English introduction

> A cryptographic filesystem for the cloud.
> More information: <https://www.cryfs.org/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Mount an encrypted filesystem. The initialization wizard will be started on the first execution:

`cryfs {{path/to/cipher_dir}} {{path/to/mount_point}}`

- EN (no matching Chinese example): Unmount an encrypted filesystem:

`cryfs-unmount {{path/to/mount_point}}`

- EN (no matching Chinese example): Automatically unmount after ten minutes of inactivity:

`cryfs --unmount-idle {{10}} {{path/to/cipher_dir}} {{path/to/mount_point}}`

- EN (no matching Chinese example): Show a list of supported ciphers:

`cryfs --show-ciphers`
