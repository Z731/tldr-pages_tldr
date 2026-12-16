# whereis

## English introduction

> Locate the binary, source, and manual page files for a command.
> More information: <https://manned.org/whereis>.

## 中文介绍

> 找到命令的二进制，源文件和手册文件。
> 更多信息：<https://manned.org/whereis>.

## Command examples

- EN: Locate binary, source and man pages for ssh:

`whereis {{ssh}}`

- 中文：找到 `ssh` 命令的二进制、源文件和手册页：

`whereis {{ssh}}`

- EN: Locate binary and man pages for ls:

`whereis -bm {{ls}}`

- 中文：查找 `ls` 命令的二进制和手册页：

`whereis -bm {{ls}}`

- EN: Locate source of gcc and man pages for Git:

`whereis -s {{gcc}} -m {{git}}`

- 中文：找到 `gc` 的源文件和 `git` 的手册页：

`whereis -s {{gcc}} -m {{git}}`

- EN: Locate binaries for gcc in `/usr/bin/` only:

`whereis -b -B {{/usr/bin/}} -f {{gcc}}`

- 中文：仅在 /usr/bin/ 目录中查找 `gcc` 的二进制文件：

`whereis -b -B {{/usr/bin/}} -f {{gcc}}`

- EN (no matching Chinese example): Locate unusual binaries (those that have more or less than one binary on the system):

`whereis -u *`

- EN (no matching Chinese example): Locate binaries that have unusual manual entries (binaries that have more or less than one manual installed):

`whereis -u -m *`
