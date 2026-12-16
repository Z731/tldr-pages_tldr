# at

## English introduction

> Execute commands once at a later time.
> Service atd (or atrun) should be running for the actual executions.
> More information: <https://manned.org/at>.

## 中文介绍

> 在一段时间后，执行单次命令。
> atd 服务（或 atrun）需要处于运行状态，以保证命令成功执行。
> 更多信息：<https://manned.org/at>.

## Command examples

- EN: Execute commands from standard input in 5 minutes (press `Ctrl + D` when done):

`at now + 5 minutes`

- 中文：5 分钟后，执行标准输入中的命令（命令输入完成后按 `Ctrl + D`）：

`at now + {{5 minutes}}`

- EN: Execute a command from standard input at 10:00 AM today:

`echo "{{./make_db_backup.sh}}" | at 1000`

- 中文：在今天上午 10:00 执行标准输入中的命令：

`echo "{{./make_db_backup.sh}}" | at {{1000}}`

- EN: Execute commands from a given file next Tuesday:

`at -f {{path/to/file}} 9:30 PM Tue`

- 中文：下周二晚上 9:30 执行指定文件中包含的命令：

`at -f {{path/to/file}} {{9:30 PM Tue}}`
