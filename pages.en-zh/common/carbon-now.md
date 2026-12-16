# carbon-now

## English

> Create beautiful images of code.
> More information: <https://github.com/mixn/carbon-now-cli>.

- Create an image from a file using default settings:

`carbon-now {{path/to/file}}`

- Create an image from a text in clipboard using default settings:

`carbon-now --from-clipboard`

- Create an image from standard input using default settings:

`{{input}} | carbon-now`

- Create images interactively for custom settings and optionally save a preset:

`carbon-now -i {{path/to/file}}`

- Create images from previously saved preset:

`carbon-now -p {{preset}} {{path/to/file}}`

- Start at a specified line of text:

`carbon-now -s {{line}} {{path/to/file}}`

- End at a specific line of text:

`carbon-now -e {{line}} {{path/to/file}}`

- Open image in a browser instead of saving:

`carbon-now --open {{path/to/file}}`

## 中文

> 创建漂亮的代码图片。
> 更多信息：<https://github.com/mixn/carbon-now-cli>.

- 使用默认设置从文件创建图片：

`carbon-now {{文件}}`

- 使用默认设置从剪贴板创建图片：

`carbon-now --from-clipboard`

- 使用默认设置从标准输入创建图片：

`{{输入}} | carbon-now`

- 以交互方式创建图片以进行自定义设置，还可以选择保存预设：

`carbon-now -i {{文件}}`

- 从先前保存的预设创建图片：

`carbon-now -p {{预设}} {{文件}}`

- 从指定的文本行开始：

`carbon-now -s {{行号}} {{文件}}`

- 结束于指定的文本行：

`carbon-now -e {{行号}} {{文件}}`

- 在浏览器中打开图片而不是保存：

`carbon-now --open {{文件}}`
