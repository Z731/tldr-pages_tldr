# apache2ctl

## English

> The CLI tool to administrate HTTP web server Apache.
> This command comes with Debian based OSes, for RHEL based ones see `httpd`.
> More information: <https://manpages.debian.org/latest/apache2/apache2ctl.8.en.html>.

- Start the Apache daemon. Throw a message if it is already running:

`sudo apache2ctl start`

- Stop the Apache daemon:

`sudo apache2ctl stop`

- Restart the Apache daemon:

`sudo apache2ctl restart`

- Test syntax of the configuration file:

`sudo apache2ctl -t`

- List loaded modules:

`sudo apache2ctl -M`

## 中文

> Apache HTTP web 服务器命令行管理工具。
> 基于 Debian 的操作系统自带该命令，基于 RHEL 的查看 `httpd`。
> 更多信息：<https://manpages.debian.org/latest/apache2/apache2ctl.8.en.html>.

- 启动 Apache 守护进程。如果已运行则发送一个消息：

`sudo apache2ctl start`

- 关闭 Apache 守护进程：

`sudo apache2ctl stop`

- 重启 Apache 守护进程：

`sudo apache2ctl restart`

- 检查配置文件语法：

`sudo apache2ctl -t`

- 列出已加载模块：

`sudo apache2ctl -M`
