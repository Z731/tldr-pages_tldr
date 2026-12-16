# gocryptfs

## English introduction

> Encrypted overlay filesystem written in Go.
> More information: <https://github.com/rfjakob/gocryptfs>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Initialize an encrypted filesystem:

`gocryptfs -init {{path/to/cipher_dir}}`

- EN (no matching Chinese example): Mount an encrypted filesystem:

`gocryptfs {{path/to/cipher_dir}} {{path/to/mount_point}}`

- EN (no matching Chinese example): Mount with the explicit master key instead of password:

`gocryptfs --masterkey {{path/to/cipher_dir}} {{path/to/mount_point}}`

- EN (no matching Chinese example): Change the password:

`gocryptfs --passwd {{path/to/cipher_dir}}`

- EN (no matching Chinese example): Make an encrypted snapshot of a plain directory:

`gocryptfs --reverse {{path/to/plain_dir}} {{path/to/cipher_dir}}`
