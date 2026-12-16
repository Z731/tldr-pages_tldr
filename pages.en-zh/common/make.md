# make

## English

> Task runner for targets described in Makefile.
> Mostly used to control the compilation of an executable from source code.
> More information: <https://www.gnu.org/software/make/manual/make.html>.

- Call the first target specified in the Makefile (usually named "all"):

`make`

- Call a specific target:

`make {{target}}`

- Call a specific target, executing 4 jobs at a time in parallel:

`make -j{{4}} {{target}}`

- Use a specific Makefile:

`make --file {{path/to/file}}`

- Execute make from another directory:

`make --directory {{path/to/directory}}`

- Force making of a target, even if source files are unchanged:

`make --always-make {{target}}`

- Override a variable defined in the Makefile:

`make {{target}} {{variable}}={{new_value}}`

- Override variables defined in the Makefile by the environment:

`make --environment-overrides {{target}}`

## 中文

> Makefile 文件描述目标的任务运行器。
> 通常用于控制源代码中可执行文件的编译。
> 更多信息：<https://www.gnu.org/software/make/manual/make.html>.

- 调用 Makefile 中指定的第一个目标（通常命名为 "all"）：

`make`

- 调用指定目标：

`make {{目标}}`

- 调用一个指定的目标，一次并行执行 4 个作业：

`make -j{{4}} {{目标}}`

- 使用指定的 Makefile 文件：

`make --file {{文件}}`

- 从另一个目录执行 make ：

`make --directory {{文件夹}}`

- 即使源文件未更改，也强制执行目标：

`make --always-make {{目标}}`

- 覆盖在 Makefile 中定义的环境变量：

`make --environment-overrides {{目标}}`
