# export

## English

> Command to mark shell variables in the current environment to be exported with any newly forked child processes.
> More information: <https://www.gnu.org/software/bash/manual/bash.html#index-export>.

- Set a new environment variable:

`export {{VARIABLE}}={{value}}`

- Remove an environment variable:

`export -n {{VARIABLE}}`

- Mark a shell function for export:

`export -f {{FUNCTION_NAME}}`

- Append something to the PATH variable:

`export PATH=$PATH:{{path/to/append}}`

## 中文

> 命令为当前 shell 中的子进程进行环境变量设置。
> 更多信息：<https://www.gnu.org/software/bash/manual/bash.html#index-export>.

- 设置为新的环境变量：

`export {{某变量名}}={{值}}`

- 删除环境变量：

`export -n {{某变量名}}`

- 给 PATH 追加新的路径进去：

`export PATH=$PATH:{{追加的 path 路径}}`
