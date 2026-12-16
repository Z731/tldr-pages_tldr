# code

## English introduction

> Cross platform and extensible code editor.
> More information: <https://github.com/microsoft/vscode>.

## 中文介绍

> Visual Studio Code.
> 更多信息：<https://github.com/microsoft/vscode>.

## Command examples

- EN: Start Visual Studio Code:

`code`

- 中文：打开 VS Code：

`code`

- 中文（无匹配英文示例）：在 VS Code 中打开当前目录：

`code .`

- EN: Open specific files/directories:

`code {{path/to/file_or_directory1 path/to/file_or_directory2 ...}}`

- 中文：在 VS Code 打开一个文件或目录：

`code {{路径/文件或目录}}`

- 中文（无匹配英文示例）：在当前打开的 VS Code 窗口中打开一个文件或目录：

`code --reuse-window {{路径/文件或目录}}`

- EN: Compare two specific files:

`code --diff {{path/to/file1}} {{path/to/file2}}`

- 中文：在 VS Code 中对比两个文件：

`code -d {{文件1}} {{文件2}}`

- EN (no matching Chinese example): Open specific files/directories in a new window:

`code --new-window {{path/to/file_or_directory1 path/to/file_or_directory2 ...}}`

- EN (no matching Chinese example): Install/uninstall a specific extension:

`code --{{install|uninstall}}-extension {{publisher.extension}}`

- EN (no matching Chinese example): Print installed extensions:

`code --list-extensions`

- EN (no matching Chinese example): Print installed extensions with their versions:

`code --list-extensions --show-versions`

- EN: Start the editor as a superuser (root) while storing user data in a specific directory:

`sudo code --user-data-dir {{path/to/directory}}`

- 中文：用超级用户（sudo）权限打开 VS Code：

`sudo code {{路径/文件或目录}} --user-data-dir`
