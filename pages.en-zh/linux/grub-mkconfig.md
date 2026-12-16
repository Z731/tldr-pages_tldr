# grub-mkconfig

## English introduction

> Generate a GRUB configuration file.
> More information: <https://www.gnu.org/software/grub/manual/grub/html_node/Invoking-grub_002dmkconfig.html>.

## 中文介绍

> 生成GRUB配置文件。
> 更多信息：<https://www.gnu.org/software/grub/manual/grub/html_node/Invoking-grub_002dmkconfig.html>.

## Command examples

- EN: Do a dry run and print the configuration to `stdout`:

`sudo grub-mkconfig`

- 中文：模拟运行并打印配置到标准输出：

`sudo grub-mkconfig`

- EN: Generate the configuration file:

`sudo grub-mkconfig --output={{/boot/grub/grub.cfg}}`

- 中文：生成配置文件：

`sudo grub-mkconfig --output={{/boot/grub/grub.cfg}}`

- EN: Print the help page:

`grub-mkconfig --help`

- 中文：打印帮助页面：

`grub-mkconfig --help`
