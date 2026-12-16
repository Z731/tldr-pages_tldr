# mv

## English

> Move or rename files and directories.
> More information: <https://www.gnu.org/software/coreutils/mv>.

- Move a file to an arbitrary location:

`mv {{source}} {{target}}`

- Move files into another directory, keeping the filenames:

`mv {{source1}} {{source2}} {{source3}} {{target_directory}}`

- Do not prompt for confirmation before overwriting existing files:

`mv -f {{source}} {{target}}`

- Prompt for confirmation before overwriting existing files, regardless of file permissions:

`mv -i {{source}} {{target}}`

- Do not overwrite existing files at the target:

`mv -n {{source}} {{target}}`

- Move files in verbose mode, showing files after they are moved:

`mv -v {{source}} {{target}}`

## 中文

> 移动或重命名文件或目录。
> 更多信息：<https://www.gnu.org/software/coreutils/mv>.

- 移动文件到任意位置：

`mv {{来源}} {{目标}}`

- 移动文件到其他目录，并保持文件名不变：

`mv {{来源1}} {{来源2}} {{来源3}} {{目标目录}}`

- 覆盖现有文件前无需确认：

`mv -f {{来源}} {{目标}}`

- 无论是否有文件权限，覆盖现有文件前均需要确认：

`mv -i {{来源}} {{目标}}`

- 不要覆盖现有的目标文件：

`mv -n {{来源}} {{目标}}`

- 详细模式，移动后打印文件名：

`mv -v {{来源}} {{目标}}`
