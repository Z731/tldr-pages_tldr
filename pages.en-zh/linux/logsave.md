# logsave

## English introduction

> Save the output of a command in a logfile.
> More information: <https://manned.org/logsave>.

## 中文介绍

> 将一个命令的输出保存在日志文件中。
> 更多信息：<https://manned.org/logsave>.

## Command examples

- EN: Execute command with specified argument(s) and save its output to log file:

`logsave {{path/to/logfile}} {{command}}`

- 中文：使用指定的参数执行命令并将其输出保存到日志文件中：

`logsave {{path/to/logfile}} {{command}}`

- EN: Take input from standard input and save it in a log file:

`logsave {{logfile}} -`

- 中文：从标准输入中获取输入并将其保存在日志文件中：

`logsave {{logfile}} -`

- EN: Append the output to a log file, instead of replacing its current contents:

`logsave -a {{logfile}} {{command}}`

- 中文：将输出追加到日志文件，而不是替换其当前内容：

`logsave -a {{logfile}} {{command}}`

- EN: Show verbose output:

`logsave -v {{logfile}} {{command}}`

- 中文：显示详细输出：

`logsave -v {{logfile}} {{command}}`
