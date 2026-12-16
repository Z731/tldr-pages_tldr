# runsvdir

## English introduction

> Run an entire directory of services.
> More information: <https://manpages.ubuntu.com/manpages/latest/man8/runsvdir.8.html>.

## 中文介绍

> 运行整个目录下的服务。
> 更多信息：<https://manpages.ubuntu.com/manpages/latest/man8/runsvdir.8.html>.

## Command examples

- EN: Start and manage all services in a directory as the current user:

`runsvdir {{path/to/services}}`

- 中文：以当前用户身份启动和管理目录中的所有服务：

`runsvdir {{目录 / 服务文件}}`

- EN: Start and manage all services in a directory as root:

`sudo runsvdir {{path/to/services}}`

- 中文：以 root 用户身份启动和管理目录中的所有服务：

`sudo runsvdir {{目录 / 服务文件}}`

- EN: Start services in separate sessions:

`runsvdir -P {{path/to/services}}`

- 中文：在单独会话中启动服务：

`runsvdir -P {{目录 / 服务文件}}`
