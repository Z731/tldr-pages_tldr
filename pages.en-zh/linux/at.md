# at

## English introduction

> Executes commands at a specified time.
> More information: <https://man.archlinux.org/man/at.1>.

## 中文介绍

> 在指定时间执行命令。
> 更多信息：<https://man.archlinux.org/man/at.1>.

## Command examples

- EN: Open an `at` prompt to create a new set of scheduled commands, press `Ctrl + D` to save and exit:

`at {{hh:mm}}`

- 中文：打开 `at` 提示符创建一组新的定时命令，按 `Ctrl + D` 保存并退出：

`at {{hh:mm}}`

- EN: Execute the commands and email the result using a local mailing program such as Sendmail:

`at {{hh:mm}} -m`

- 中文：运行命令并通过本地电子邮件程序（例如 sendmail）发送运行结果：

`at {{hh:mm}} -m`

- EN: Execute a script at the given time:

`at {{hh:mm}} -f {{path/to/file}}`

- 中文：在指定时间执行一个脚本：

`at {{hh:mm}} -f {{文件路径}}`

- EN: Display a system notification at 11pm on February 18th:

`echo "notify-send '{{Wake up!}}'" | at {{11pm}} {{Feb 18}}`

- 中文：在二月十八号下午十一点发送系统通知：

`echo "notify-send '{{Wake up!}}'" | at {{11pm}} {{Feb 18}}`
