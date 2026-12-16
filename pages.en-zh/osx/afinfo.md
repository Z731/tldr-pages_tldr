# afinfo

## English

> Audio file metadata parser for OS X.
> Built-in command of OS X.
> More information: <https://ss64.com/osx/afinfo.html>.

- Display info of a given audio file:

`afinfo {{path/to/file}}`

- Print a one line description of the audio file:

`afinfo --brief {{path/to/file}}`

- Print metadata info and contents of the audio file's InfoDictionary:

`afinfo --info {{path/to/file}}`

- Print output in XML format:

`afinfo --xml {{path/to/file}}`

- Print warnings for the audio file if any:

`afinfo --warnings {{path/to/file}}`

- Display help for full usage:

`afinfo --help`

## 中文

> 显示音频文件元数据（Metadata）详细信息（OS X）。
> OS X 自带命令。
> 更多信息：<https://ss64.com/osx/afinfo.html>.

- 显示给定音频文件的详细信息：

`afinfo {{目标 / 路径 / 文件}}`

- 显示简化的音频文件信息（单行）：

`afinfo -b {{目标 / 路径 / 文件}}`

- 显示音频文件的元数据信息以及其 InfoDictionary 词典：

`afinfo -i {{目标 / 路径 / 文件}}`

- 以 xml 格式显示音频文件信息：

`afinfo -x {{目标 / 路径 / 文件}}`

- 显示警告信息（如存在）：

`afinfo --warnings {{目标 / 路径 / 文件}}`

- 显示完整用法帮助：

`afinfo -h`
