# go

## English introduction

> Tool for managing go source code.
> Some subcommands such as `go build` have their own usage documentation.
> More information: <https://golang.org>.

## 中文介绍

> 管理 Go 源代码的工具。
> 此命令也有关于其子命令的文件，例如：`go build`.
> 更多信息：<https://golang.org>.

## Command examples

- EN: Download and install a package, specified by its import path:

`go get {{package_path}}`

- 中文：下载并安装由其路径指定的包：

`go get {{路径/到/包}}`

- EN: Compile and run a source file (it has to contain a `main` package):

`go run {{file}}.go`

- 中文：编译并运行一个源文件（它必须包含一个 `main` 包）：

`go run {{文件.go}}`

- EN: Compile a source file into a named executable:

`go build -o {{executable}} {{file}}.go`

- 中文：将源文件编译为当前命名的可执行文件：

`go build -o {{可执行文件}} {{文件.go}}`

- EN: Compile the package present in the current directory:

`go build`

- 中文：编译当前目录中的包：

`go build`

- EN: Execute all test cases of the current package (files have to end with `_test.go`):

`go test`

- 中文：执行当前包中的所有测试用例（文件必须以 `_test.go` 结尾）：

`go test`

- EN: Compile and install the current package:

`go install`

- 中文：编译并安装当前包：

`go install`

- EN: Initialize a new module in the current directory:

`go mod init {{module_name}}`

- 中文：在当前目录下初始化一个新模块：

`go mod init {{模块}}`
