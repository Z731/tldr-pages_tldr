# node

## English introduction

> Server-side JavaScript platform (Node.js).
> More information: <https://nodejs.org>.

## 中文介绍

> 服务器后端 JavaScript 平台（Node.js）。
> 更多信息：<https://nodejs.org>.

## Command examples

- EN: Run a JavaScript file:

`node {{path/to/file}}`

- 中文：运行一个 JavaScript 文件：

`node {{文件名}}`

- EN: Start a REPL (interactive shell):

`node`

- 中文：开始一个 REPL 交互式解释器：

`node`

- EN (no matching Chinese example): Execute the specified file restarting the process when an imported file is changed (requires Node.js version 18.11+):

`node --watch {{path/to/file}}`

- EN: Evaluate JavaScript code by passing it as an argument:

`node -e "{{code}}"`

- 中文：执行输入的 JavaScript 代码：

`node -e "{{代码}}"`

- EN: Evaluate and print result, useful to see node's dependencies versions:

`node -p "{{process.versions}}"`

- 中文：执行输入的 JavaScript 代码并显示结果：

`node -p "{{代码}}"`

- EN: Activate inspector, pausing execution until a debugger is connected once source code is fully parsed:

`node --no-lazy --inspect-brk {{path/to/file}}`

- 中文：启动检查器并在程序源码解析完成后等待调试器连接：

`node --no-lazy --inspect-brk {{文件名}}`
