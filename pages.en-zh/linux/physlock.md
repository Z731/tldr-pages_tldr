# physlock

## English introduction

> Lock all consoles and virtual terminals.
> More information: <https://github.com/muennich/physlock>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Lock every console (require current user or root to unlock):

`physlock`

- EN (no matching Chinese example): Mute kernel messages on console while locked:

`physlock -m`

- EN (no matching Chinese example): Disable SysRq mechanism while locked:

`physlock -s`

- EN (no matching Chinese example): Display a message before the password prompt:

`physlock -p "{{Locked!}}"`

- EN (no matching Chinese example): Fork and detach physlock (useful for suspend or hibernate scripts):

`physlock -d`
