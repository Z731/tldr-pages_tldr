# cryptsetup

## English introduction

> Manage plain dm-crypt and LUKS (Linux Unified Key Setup) encrypted volumes.
> More information: <https://gitlab.com/cryptsetup/cryptsetup/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Initialize a LUKS volume (overwrites all data on the partition):

`cryptsetup luksFormat {{/dev/sda1}}`

- EN (no matching Chinese example): Open a LUKS volume and create a decrypted mapping at `/dev/mapper/{{target}}`:

`cryptsetup luksOpen {{/dev/sda1}} {{target}}`

- EN (no matching Chinese example): Remove an existing mapping:

`cryptsetup luksClose {{target}}`

- EN (no matching Chinese example): Change the LUKS volume's passphrase:

`cryptsetup luksChangeKey {{/dev/sda1}}`
