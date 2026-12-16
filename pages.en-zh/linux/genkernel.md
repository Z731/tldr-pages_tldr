# genkernel

## English introduction

> Gentoo Linux utility to compile and install kernels.
> More information: <https://wiki.gentoo.org/wiki/Genkernel>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Automatically compile and install a generic kernel:

`sudo genkernel all`

- EN (no matching Chinese example): Build and install the bzImage|initramfs|kernel|ramdisk only:

`sudo genkernel {{bzImage|initramfs|kernel|ramdisk}}`

- EN (no matching Chinese example): Apply changes to the kernel configuration before compiling and installing:

`sudo genkernel --menuconfig all`

- EN (no matching Chinese example): Generate a kernel with a custom name:

`sudo genkernel --kernname={{custom_name}} all`

- EN (no matching Chinese example): Use a kernel source outside the default directory `/usr/src/linux`:

`sudo genkernel --kerneldir={{path/to/directory}} all`
