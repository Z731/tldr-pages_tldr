# go env

## English

> Manage environment variables used by the Go toolchain.
> More information: <https://golang.org/cmd/go/#hdr-Print_Go_environment_information>.

- Show all environment variables:

`go env`

- Show a specific environment variable:

`go env {{GOPATH}}`

- Set an environment variable to a value:

`go env -w {{GOBIN}}={{path/to/directory}}`

- Reset an environment variable's value:

`go env -u {{GOBIN}}`

## 中文

> 管理 Go 工具链使用的环境变量。
> 更多信息：<https://golang.org/cmd/go/#hdr-Print_Go_environment_information>.

- 显示所有环境变量：

`go env`

- 显示指定的环境变量：

`go env {{GOPATH}}`

- 设置某个环境变量为指定值：

`go env -w {{GOBIN}}={{路径/到/目录}}`

- 重置某个环境变量的值：

`go env -u {{GOBIN}}`
