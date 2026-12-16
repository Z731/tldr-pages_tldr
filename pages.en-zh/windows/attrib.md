# attrib

## English

> Display or change attributes of files or directories.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/attrib>.

- Display all set attributes of files in the current directory:

`attrib`

- Display all set attributes of files in a specific directory:

`attrib {{path\to\directory}}`

- Display all set attributes of files and [d]irectories in the current directory:

`attrib /d`

- Display all set attributes of files in the current directory and [s]ub-directories:

`attrib /s`

- Add the `[r]ead-only` or `[a]rchive` or `[s]ystem` or `[h]idden` or `not content [i]ndexed` attribute to files or directories:

`attrib +{{r|a|s|h|i}} {{path\to\file_or_directory1 path\to\file_or_directory2 ...}}`

- Remove a specific attribute of files or directories:

`attrib -{{r|a|s|h|i}} {{path\to\file_or_directory1 path\to\file_or_directory2 ...}}`

## 中文

> 显示或修改文件和目录的属性。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/attrib>.

- 显示当前目录下所有文件的属性：

`attrib`

- 显示当前目录和其子目录下所有文件的属性：

`attrib /S`

- 显示当前目录和其子目录下所有文件和目录的属性：

`attrib /S /D`

- 为一个文件增加只读属性：

`attrib +R {{document.txt}}`

- 删除一个文件的系统和隐藏属性：

`attrib -S -H {{document.txt}}`

- 为一个目录增加隐藏属性：

`attrib +H {{目录的路径}}`
