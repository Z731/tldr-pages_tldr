# modprobe

## English introduction

> Add or remove modules from the Linux kernel.
> More information: <https://manned.org/modprobe>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Pretend to load a module into the kernel, but don't actually do it:

`sudo modprobe --dry-run {{module_name}}`

- EN (no matching Chinese example): Load a module into the kernel:

`sudo modprobe {{module_name}}`

- EN (no matching Chinese example): Remove a module from the kernel:

`sudo modprobe --remove {{module_name}}`

- EN (no matching Chinese example): Remove a module and those that depend on it from the kernel:

`sudo modprobe --remove-dependencies {{module_name}}`

- EN (no matching Chinese example): Show a kernel module's dependencies:

`sudo modprobe --show-depends {{module_name}}`
