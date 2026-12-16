# abroot

## English introduction

> ABRoot utility provides full immutability and atomicity by transacting between 2 root partition states (A⟺B).
> It also allows on-demand transactions via a transactional shell.
> More information: <https://github.com/Vanilla-OS/ABRoot>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Output the current or future root partition state:

`sudo abroot get {{present|future}}`

- EN (no matching Chinese example): Enter the transactional shell in the future root partition and switch root on the next boot:

`sudo abroot shell`

- EN (no matching Chinese example): Execute a specific command in the transactional shell in the future root partition and switch to it on the next boot:

`sudo abroot exec "{{command}}"`

- EN (no matching Chinese example): Install specific packages in the host inside the transactional shell in the future root partition and switch to it on the next boot:

`sudo abroot exec apt install {{package1 package2 ...}}`

- EN (no matching Chinese example): Update the boot partition (for advanced users only):

`sudo abroot _update-boot`

- EN (no matching Chinese example): Display help:

`abroot --help`

- EN (no matching Chinese example): Display version:

`abroot --version`
