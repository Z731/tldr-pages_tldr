# enca

## English introduction

> Detect and convert the encoding of text files.
> More information: <https://github.com/nijel/enca>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Detect file(s) encoding according to the system's locale:

`enca {{path/to/file1 path/to/file2 ...}}`

- EN (no matching Chinese example): Detect file(s) encoding specifying a language in the POSIX/C locale format (e.g. zh_CN, en_US):

`enca -L {{language}} {{path/to/file1 path/to/file2 ...}}`

- EN (no matching Chinese example): Convert file(s) to a specific encoding:

`enca -L {{language}} -x {{to_encoding}} {{path/to/file1 path/to/file2 ...}}`

- EN (no matching Chinese example): Create a copy of an existing file using a different encoding:

`enca -L {{language}} -x {{to_encoding}} < {{original_file}} > {{new_file}}`
