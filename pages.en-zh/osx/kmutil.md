# kmutil

## English introduction

> Utility for managing kernel extensions (kexts) and kext collections on disk.
> More information: <https://keith.github.io/xcode-man-pages/kmutil.8.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Find kexts available on the operating system:

`kmutil find`

- EN (no matching Chinese example): Display logging information about the Kernel Management sub-system:

`kmutil log`

- EN (no matching Chinese example): Inspect and display a kext collection's contents according to the options provided:

`kmutil inspect {{options}}`

- EN (no matching Chinese example): Check the consistency of kext collections against each other:

`kmutil check`

- EN (no matching Chinese example): Dump kernelmanagerd state for debugging:

`sudo kmutil dumpstate`

- EN (no matching Chinese example): Load one or more extensions based on the bundle specified at this path in the results:

`kmutil load --bundle-path {{path/to/extension.kext}}`
