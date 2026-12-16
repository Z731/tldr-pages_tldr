# konsole

## English introduction

> KDE's terminal emulator.
> More information: <https://docs.kde.org/trunk5/en/konsole/konsole/command-line-options.html>.

## 中文介绍

> Konsole: KDE 终端模拟器。
> 更多信息：<https://docs.kde.org/trunk5/en/konsole/konsole/command-line-options.html>.

## Command examples

- EN: Open the terminal in a specific directory:

`konsole --workdir {{path/to/directory}}`

- 中文：在特定目录中打开一个新的 Konsole：

`konsole --workdir {{path/to/directory}}`

- EN: [e]xecute a specific command and don't close the window after it exits:

`konsole --noclose -e "{{command}}"`

- 中文：运行特定命令，退出窗口后不要关闭窗口：

`konsole --noclose -e {{命令}}`

- EN: Open a new tab:

`konsole --new-tab`

- 中文：打开新标签页：

`konsole --new-tab`

- EN: Open the terminal in the background and bring to the front when `Ctrl+Shift+F12` is pressed:

`konsole --background-mode`

- 中文：在后台打开 Konsole 并在按下 Ctrl+Shift+F12（默认）时显示在最前面：

`konsole --background-mode`

- 中文（无匹配英文示例）：使用紧急备冗配置文件打开 Konsole：

`konsole --fallback-profile`
