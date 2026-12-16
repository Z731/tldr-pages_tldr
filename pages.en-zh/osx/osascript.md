# osascript

## English

> Run AppleScript or JavaScript for Automation (JXA) from the command-line.
> More information: <https://ss64.com/osx/osascript.html>.

- Run an AppleScript command:

`osascript -e "{{say 'Hello world'}}"`

- Run multiple AppleScript commands:

`osascript -e "{{say 'Hello'}}" -e "{{say 'world'}}"`

- Run a compiled (`*.scpt`), bundled (`*.scptd`), or plaintext (`*.applescript`) AppleScript file:

`osascript {{path/to/apple.scpt}}`

- Get the bundle identifier of an application (useful for `open -b`):

`osascript -e 'id of app "{{Application}}"'`

- Run a JavaScript command:

`osascript -l JavaScript -e "{{console.log('Hello world');}}"`

- Run a JavaScript file:

`osascript -l JavaScript {{path/to/script.js}}`

## 中文

> 在命令行中运行指定的 AppleScript 或 JavaScript 脚本程序。
> 更多信息：<https://ss64.com/osx/osascript.html>.

- 运行一个 AppleScript 命令：

`osascript -e '{{say "你好世界"}}'`

- 运行多条 AppleScript 命令：

`osascript -e '{{say "你好"}}' -e '{{say "世界"}}'`

- 运行一个已编译的脚本（`*.scpt`），包脚本（`*.scptd`），或明文的（`*.applescript`）AppleScript 文件：

`osascript {{目录 / 脚本文件.scpt}}`

- 获取应用程序的包名（这个包名，可以用在命令 `open -b` 中）：

`osascript -e 'id of app "{{应用程序名}}"'`

- 运行一个 JavaScript 命令：

`osascript -l JavaScript -e '{{console.log("你好世界！");}}'`

- 运行 JavaScript 文件：

`osascript -l JavaScript {{路径 / 文件名.js}}`
