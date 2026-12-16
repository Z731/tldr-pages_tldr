# atom

## English introduction

> A cross-platform pluggable text editor.
> Plugins are managed by `apm`.
> More information: <https://atom.io/>.

## 中文介绍

> 一个跨平台的，可插拔的文本编辑器。
> 由 `apm` 管理插件。
> 更多信息：<https://atom.io/>.

## Command examples

- EN: Open a file or directory:

`atom {{path/to/file_or_directory}}`

- 中文：打开文件或目录：

`atom {{path/to/file_or_directory}}`

- EN: Open a file or directory in a new window:

`atom -n {{path/to/file_or_directory}}`

- 中文：在新窗口中打开文件或目录：

`atom -n {{path/to/file_or_directory}}`

- EN: Open a file or directory in an existing window:

`atom --add {{path/to/file_or_directory}}`

- 中文：在已有窗口中打开文件或目录：

`atom --add {{path/to/file_or_directory}}`

- EN: Open Atom in safe mode (does not load any additional packages):

`atom --safe`

- 中文：以安全模式启动 Atom（不加载额外插件）：

`atom --safe`

- EN: Prevent Atom from forking into the background, keeping Atom attached to the terminal:

`atom --foreground`

- 中文：在终端前台运行 Atom：

`atom --foreground`

- EN (no matching Chinese example): Wait for Atom window to close before returning (useful for Git commit editor):

`atom --wait`
