# rdpsign

## English

> A tool for signing Remote Desktop Protocol (RDP) files.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/rdpsign>.

- Sign an RDP file:

`rdpsign {{path/to/file.rdp}}`

- Sign an RDP file using a specific sha256 hash:

`rdpsign {{path/to/file.rdp}} /sha265 {{hash}}`

- Enable quiet output:

`rdpsign {{path/to/file.rdp}} /q`

- Display verbose warnings, messages and statuses:

`rdpsign {{path/to/file.rdp}} /v`

- Test the signing by displaying the output to `stdout` without updating the file:

`rdpsign {{path/to/file.rdp}} /l`

## 中文

> 用于签名远程桌面协议（RDP）文件的工具。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/rdpsign>.

- 为一个 RDP 文件签名：

`rdpsign {{文件路径.rdp}}`

- 使用一个指定的 sha256 哈希值为 RDP 文件签名：

`rdpsign {{文件路径.rdp}} /sha265 {{哈希值}}`

- 启用静默输出：

`rdpsign {{文件路径.rdp}} /q`

- 显示详细的信息、警告和状态：

`rdpsign {{文件路径.rdp}} /v`

- 在不更新文件的情况下将输出显示到标准输出来测试签名：

`rdpsign {{文件路径.rdp}} /l`
