# lipo

## English introduction

> Tool for handling Mach-O Universal Binaries.
> More information: <https://ss64.com/osx/lipo.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a universal file from two single-architecture files:

`lipo {{path/to/binary.x86_64}} {{path/to/binary.arm64e}} -create -output {{path/to/binary}}`

- EN (no matching Chinese example): List all architectures contained in a universal file:

`lipo {{path/to/binary}} -archs`

- EN (no matching Chinese example): Display detailed information about a universal file:

`lipo {{path/to/binary}} -detailed_info`

- EN (no matching Chinese example): Extract a single-architecture file from a universal file:

`lipo {{path/to/binary}} -thin {{arm64e}} -output {{path/to/binary.arm64e}}`
