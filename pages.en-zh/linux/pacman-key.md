# pacman-key

## English introduction

> Wrapper script for GnuPG used to manage pacman's keyring.
> More information: <https://man.archlinux.org/man/pacman-key>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Initialize the pacman keyring:

`sudo pacman-key --init`

- EN (no matching Chinese example): Add the default Arch Linux keys:

`sudo pacman-key --populate {{archlinux}}`

- EN (no matching Chinese example): List keys from the public keyring:

`pacman-key --list-keys`

- EN (no matching Chinese example): Add the specified keys:

`sudo pacman-key --add {{path/to/keyfile.gpg}}`

- EN (no matching Chinese example): Receive a key from a key server:

`sudo pacman-key --recv-keys "{{uid|name|email}}"`

- EN (no matching Chinese example): Print the fingerprint of a specific key:

`pacman-key --finger "{{uid|name|email}}"`

- EN (no matching Chinese example): Sign an imported key locally:

`sudo pacman-key --lsign-key "{{uid|name|email}}"`

- EN (no matching Chinese example): Remove a specific key:

`sudo pacman-key --delete "{{uid|name|email}}"`
