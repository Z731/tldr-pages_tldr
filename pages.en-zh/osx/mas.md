# mas

## English introduction

> Command-line interface for the Mac App Store.
> More information: <https://github.com/mas-cli/mas>.

## 中文介绍

> Mac 应用商店的命令行界面。
> 更多信息：<https://github.com/mas-cli/mas>.

## Command examples

- EN: Sign into the Mac App Store for the first time:

`mas signin "{{user@example.com}}"`

- 中文：首次登录 Mac 应用商店：

`mas signin {{user@example.com}}`

- EN: Show all installed applications and their product identifiers:

`mas list`

- 中文：显示所有已安装的应用程序和它们的产品标识符：

`mas list`

- EN: Search for an application, displaying the price alongside the results:

`mas search "{{application}}" --price`

- 中文：搜索一个应用程序，在结果旁边显示价格：

`mas search {{应用程序}} --price`

- EN: Install or update an application:

`mas install {{product_identifier}}`

- 中文：安装或更新一个应用程序：

`mas install {{产品标识符}}`

- EN: Install all pending updates:

`mas upgrade`

- 中文：安装所有待定的更新：

`mas upgrade`
