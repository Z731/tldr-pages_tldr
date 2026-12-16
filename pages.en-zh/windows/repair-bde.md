# repair-bde

## English introduction

> Attempt to repair or decrypt a damaged BitLocker-encrypted volume.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/repair-bde>.

## 中文介绍

> 尝试修复或解密损坏的 BitLocker 加密卷。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/repair-bde>.

## Command examples

- EN: Attempt to repair a specified volume:

`repair-bde {{C:}}`

- 中文：尝试修复一个指定的卷：

`repair-bde {{C:}}`

- EN: Attempt to repair a specified volume and output to another volume:

`repair-bde {{C:}} {{D:}}`

- 中文：尝试修复指定的卷并输出到另一个卷：

`repair-bde {{C:}} {{D:}}`

- EN: Attempt to repair a specified volume using the provided recovery key file:

`repair-bde {{C:}} -RecoveryKey {{path/to/file.bek}}`

- 中文：尝试使用提供的恢复密钥文件修复指定的卷：

`repair-bde {{C:}} -RecoveryKey {{bek 文件的路径}}`

- EN: Attempt to repair a specified volume using the provided numerical recovery password:

`repair-bde {{C:}} -RecoveryPassword {{password}}`

- 中文：尝试使用提供的数字恢复密码修复指定的卷：

`repair-bde {{C:}} -RecoveryPassword {{密码}}`

- EN: Attempt to repair a specified volume using the provided password:

`repair-bde {{C:}} -Password {{password}}`

- 中文：尝试使用提供的密码修复指定的卷：

`repair-bde {{C:}} -Password {{密码}}`

- EN: Attempt to repair a specified volume using the provided key package:

`repair-bde {{C:}} -KeyPackage {{path/to/directory}}`

- 中文：尝试使用提供的密钥包修复指定的卷：

`repair-bde {{C:}} -KeyPackage {{目录的路径}}`

- EN: Log all output to a specific file:

`repair-bde {{C:}} -LogFile {{path/to/file}}`

- 中文：将日志输出到指定的文件：

`repair-bde {{C:}} -LogFile {{文件的路径}}`

- EN: Display all available options:

`repair-bde /?`

- 中文：显示所有可用的选项：

`repair-bde /?`
