# kexec

## English introduction

> Directly reboot into a new kernel.
> More information: <https://manned.org/kexec>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Load a new kernel:

`kexec -l {{path/to/kernel}} --initrd={{path/to/initrd}} --command-line={{arguments}}`

- EN (no matching Chinese example): Load a new kernel with current boot parameters:

`kexec -l {{path/to/kernel}} --initrd={{path/to/initrd}} --reuse-cmdline`

- EN (no matching Chinese example): Execute a currently loaded kernel:

`kexec -e`

- EN (no matching Chinese example): Unload current kexec target kernel:

`kexec -u`
