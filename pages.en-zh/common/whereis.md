# whereis

## English

> Locate the binary, source, and manual page files for a command.
> More information: <https://manned.org/whereis>.

- Locate binary, source and man pages for ssh:

`whereis {{ssh}}`

- Locate binary and man pages for ls:

`whereis -bm {{ls}}`

- Locate source of gcc and man pages for Git:

`whereis -s {{gcc}} -m {{git}}`

- Locate binaries for gcc in `/usr/bin/` only:

`whereis -b -B {{/usr/bin/}} -f {{gcc}}`

- Locate unusual binaries (those that have more or less than one binary on the system):

`whereis -u *`

- Locate binaries that have unusual manual entries (binaries that have more or less than one manual installed):

`whereis -u -m *`

## 中文

> 找到命令的二进制，源文件和手册文件。
> 更多信息：<https://manned.org/whereis>.

- 找到 `ssh` 命令的二进制、源文件和手册页：

`whereis {{ssh}}`

- 查找 `ls` 命令的二进制和手册页：

`whereis -bm {{ls}}`

- 找到 `gc` 的源文件和 `git` 的手册页：

`whereis -s {{gcc}} -m {{git}}`

- 仅在 /usr/bin/ 目录中查找 `gcc` 的二进制文件：

`whereis -b -B {{/usr/bin/}} -f {{gcc}}`
