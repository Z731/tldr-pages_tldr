# open

## English introduction

> Opens files, directories and applications.
> More information: <https://ss64.com/osx/open.html>.

## 中文介绍

> 打开文件、目录和应用程序。
> 更多信息：<https://ss64.com/osx/open.html>.

## Command examples

- EN: Open a file with the associated application:

`open {{file.ext}}`

- 中文：使用系统关联的应用程序打开文件：

`open {{filename.extension}}`

- EN: Run a graphical macOS [a]pplication:

`open -a "{{Application}}"`

- 中文：运行图形化的 macOS 应用程序：

`open -a {{应用程序名}}`

- EN: Run a graphical macOS app based on the [b]undle identifier (refer to `osascript` for an easy way to get this):

`open -b {{com.domain.application}}`

- 中文：运行指定 包名 的图形化 macOS 应用程序（请参阅`OSascript`命令，查询如何获取应用程序的 包名）：

`open -b {{com.domain.application 应用程序包名}}`

- EN: Open the current directory in Finder:

`open .`

- 中文：在"访达（finder）"中打开当前文件夹：

`open .`

- EN: [R]eveal a file in Finder:

`open -R {{path/to/file}}`

- 中文：打开"访达（finder）", 并且给出指定文件：

`open -R {{文件路径}}`

- EN: Open all the files of a given extension in the current directory with the associated application:

`open {{*.ext}}`

- 中文：使用系统默认应用程序，打开当前目录中所有给定扩展名的文件：

`open {{*.extension}}`

- EN (no matching Chinese example): Open a [n]ew instance of an application specified via [b]undle identifier:

`open -n -b {{com.domain.application}}`
