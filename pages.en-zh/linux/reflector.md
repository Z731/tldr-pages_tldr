# reflector

## English introduction

> Arch script to fetch and sort mirrorlists.
> More information: <https://manned.org/reflector>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Get all mirrors, sort for download speed and save them:

`sudo reflector --sort {{rate}} --save {{/etc/pacman.d/mirrorlist}}`

- EN (no matching Chinese example): Only get German HTTPS mirrors:

`reflector --country {{Germany}} --protocol {{https}}`

- EN (no matching Chinese example): Only get the 10 recently sync'd mirrors:

`reflector --latest {{10}}`
