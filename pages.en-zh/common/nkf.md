# nkf

## English introduction

> Network kanji filter.
> Converts kanji code from one encoding to another.
> More information: <https://manned.org/nkf>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Convert to UTF-8 encoding:

`nkf -w {{path/to/file.txt}}`

- EN (no matching Chinese example): Convert to SHIFT_JIS encoding:

`nkf -s {{path/to/file.txt}}`

- EN (no matching Chinese example): Convert to UTF-8 encoding and overwrite the file:

`nkf -w --overwrite {{path/to/file.txt}}`

- EN (no matching Chinese example): Set new line code to LF and overwrite (UNIX type):

`nkf -d --overwrite {{path/to/file.txt}}`

- EN (no matching Chinese example): Set new line code to CRLF and overwrite (windows type):

`nkf -c --overwrite {{path/to/file.txt}}`

- EN (no matching Chinese example): Decrypt mime file and overwrite:

`nkf -m --overwrite {{path/to/file.txt}}`
