# aurvote

## English introduction

> Vote for packages in the Arch User Repository.
> To be able to vote, the file `~/.config/aurvote` must exist and contain your AUR credentials.
> More information: <https://github.com/archlinuxfr/aurvote>.

## 中文介绍

> 为 AUR 中的包投票。
> 为了投票成功，文件 `~/.config/aurvote` 必须存在并包含你的 AUR 身份凭证。
> 更多信息：<https://github.com/archlinuxfr/aurvote>.

## Command examples

- EN: Interactively create the file `~/.config/aurvote` containing your AUR username and password:

`aurvote --configure`

- 中文：交互式创建包含你的 AUR 用户名和密码的 `~/.config/aurvote` 文件：

`aurvote --configure`

- EN: Vote for one or more AUR packages:

`aurvote {{package1 package2 ...}}`

- 中文：为一个或多个 AUR 包投票：

`aurvote {{package1 package2 ...}}`

- EN: Unvote one or more AUR packages:

`aurvote --unvote {{package1 package2 ...}}`

- 中文：为一个或多个 AUR 包取消投票：

`aurvote --unvote {{package1 package2 ...}}`

- EN: Check if one or more AUR packages have already been voted:

`aurvote --check {{package1 package2 ...}}`

- 中文：检查一个或多个 AUR 包是否已投票：

`aurvote --check {{package1 package2 ...}}`

- EN: Show help for `aurvote`:

`aurvote --help`

- 中文：查看 `aurvote` 的帮助信息：

`aurvote --help`
