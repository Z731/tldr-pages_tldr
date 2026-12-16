# zmv

## English introduction

> Move or rename files matching a specified extended glob pattern.
> See also `zcp` and `zln`.
> More information: <https://zsh.sourceforge.net/Doc/Release/User-Contributions.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Move files using a regular expression-like pattern:

`zmv '{{(*).log}}' '{{$1.txt}}'`

- EN (no matching Chinese example): Preview the result of a move, without making any actual changes:

`zmv -n '{{(*).log}}' '{{$1.txt}}'`

- EN (no matching Chinese example): Interactively move files, with a prompt before every change:

`zmv -i '{{(*).log}}' '{{$1.txt}}'`

- EN (no matching Chinese example): Verbosely print each action as it's being executed:

`zmv -v '{{(*).log}}' '{{$1.txt}}'`
