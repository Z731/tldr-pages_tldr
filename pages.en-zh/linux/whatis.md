# whatis

## English introduction

> Display one-line descriptions from manual pages.
> More information: <https://manned.org/whatis>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display a description from a man page:

`whatis {{command}}`

- EN (no matching Chinese example): Don't cut the description off at the end of the line:

`whatis --long {{command}}`

- EN (no matching Chinese example): Display descriptions for all commands matching a glob:

`whatis --wildcard {{net*}}`

- EN (no matching Chinese example): Search man page descriptions with a regular expression:

`whatis --regex '{{wish[0-9]\.[0-9]}}'`
