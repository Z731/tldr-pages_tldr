# vswhere

## English introduction

> Locate Visual Studio 2017 and newer installations.
> More information: <https://github.com/microsoft/vswhere>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Find the path of vcvarsall.bat to set environment variables:

`vswhere -products * -latest -prerelease -find **/VC/Auxiliary/Build/vcvarsall.bat`

- EN (no matching Chinese example): Find the directory of the x64 MSVC compiler (cl.exe, etc):

`vswhere -products * -latest -prerelease -find **/Hostx64/x64/*`

- EN (no matching Chinese example): Find the directory of Clang bundled with Visual Studio bundled (clang-cl, clang-tidy, etc):

`vswhere -products * -latest -prerelease -find **/Llvm/bin/*`

- EN (no matching Chinese example): Find the path of `MSBuild.exe`:

`vswhere -products * -latest -prerelease -find MSBuild/**/Bin/MSBuild.exe`
