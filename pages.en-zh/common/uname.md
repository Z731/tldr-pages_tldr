# uname

## English introduction

> Print details about the current machine and the operating system running on it.
> See also `lsb_release`.
> More information: <https://www.gnu.org/software/coreutils/uname>.

## 中文介绍

> 输出关于当前机器和运行在该机器上的操作系统的详细信息。
> 注意：如需了解操作系统的其他信息，请尝试使用 `lsb_release` 命令。
> 更多信息：<https://www.gnu.org/software/coreutils/uname>.

## Command examples

- EN: Print kernel name:

`uname`

- 中文：打印硬件相关信息：机器和处理器：

`uname -mp`

- EN (no matching Chinese example): Print system architecture and processor information:

`uname --machine --processor`

- EN (no matching Chinese example): Print kernel name, kernel release and kernel version:

`uname --kernel-name --kernel-release --kernel-version`

- EN (no matching Chinese example): Print system hostname:

`uname --nodename`

- EN (no matching Chinese example): Print all available system information:

`uname --all`

- 中文（无匹配英文示例）：打印软件相关信息：操作系统、发行号和版本：

`uname -srv`

- 中文（无匹配英文示例）：打印系统的名称（主机名）：

`uname -n`

- 中文（无匹配英文示例）：打印所有可用的系统信息（硬件、软件、名称）：

`uname -a`
