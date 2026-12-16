# dkms

## English introduction

> A framework that allows for dynamic building of kernel modules.
> More information: <https://github.com/dell/dkms>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List currently installed modules:

`dkms status`

- EN (no matching Chinese example): Rebuild all modules for the currently running kernel:

`dkms autoinstall`

- EN (no matching Chinese example): Install version 1.2.1 of the acpi_call module for the currently running kernel:

`dkms install -m {{acpi_call}} -v {{1.2.1}}`

- EN (no matching Chinese example): Remove version 1.2.1 of the acpi_call module from all kernels:

`dkms remove -m {{acpi_call}} -v {{1.2.1}} --all`
