# go env

## English introduction

> Manage environment variables used by the Go toolchain.
> More information: <https://golang.org/cmd/go/#hdr-Print_Go_environment_information>.

## 中文介绍

> 管理 Go 工具链使用的环境变量。
> 更多信息：<https://golang.org/cmd/go/#hdr-Print_Go_environment_information>.

## Command examples

- EN: Show all environment variables:

`go env`

- 中文：显示所有环境变量：

`go env`

- EN: Show a specific environment variable:

`go env {{GOPATH}}`

- 中文：显示指定的环境变量：

`go env {{GOPATH}}`

- EN: Set an environment variable to a value:

`go env -w {{GOBIN}}={{path/to/directory}}`

- 中文：设置某个环境变量为指定值：

`go env -w {{GOBIN}}={{路径/到/目录}}`

- EN: Reset an environment variable's value:

`go env -u {{GOBIN}}`

- 中文：重置某个环境变量的值：

`go env -u {{GOBIN}}`
