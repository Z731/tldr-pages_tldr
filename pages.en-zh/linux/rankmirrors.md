# rankmirrors

## English introduction

> Rank a list of Pacman mirrors by connection and opening speed.
> Writes the new mirrorlist to `stdout`.
> More information: <https://wiki.archlinux.org/index.php/mirrors>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Rank a mirror list:

`rankmirrors {{/etc/pacman.d/mirrorlist}}`

- EN (no matching Chinese example): Output only a given number of the top ranking servers:

`rankmirrors -n {{number}} {{/etc/pacman.d/mirrorlist}}`

- EN (no matching Chinese example): Be verbose when generating the mirrorlist:

`rankmirrors -v {{/etc/pacman.d/mirrorlist}}`

- EN (no matching Chinese example): Test only a specific URL:

`rankmirrors --url {{url}}`

- EN (no matching Chinese example): Output only the response times instead of a full mirrorlist:

`rankmirrors --times {{/etc/pacman.d/mirrorlist}}`
