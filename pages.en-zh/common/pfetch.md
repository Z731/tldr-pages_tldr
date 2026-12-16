# pfetch

## English introduction

> Display system information.
> More information: <https://github.com/dylanaraps/pfetch>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display the ASCII art and default fields:

`pfetch`

- EN (no matching Chinese example): Display only the ASCII art and color palette fields:

`PF_INFO="{{ascii palette}}" pfetch`

- EN (no matching Chinese example): Display all possible fields:

`PF_INFO="{{ascii title os host kernel uptime pkgs memory shell editor wm de palette}}" pfetch`

- EN (no matching Chinese example): Display a different username and hostname:

`USER="{{user}}" HOSTNAME="{{hostname}}" pfetch`

- EN (no matching Chinese example): Display without colors:

`PF_COLOR={{0}} pfetch`
