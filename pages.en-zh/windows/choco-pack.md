# choco pack

## English

> Package a NuGet specification into a nupkg file.
> More information: <https://chocolatey.org/docs/commands-pack>.

- Package a NuGet specification to a nupkg file:

`choco pack {{path/to/specification}}`

- Package a NuGet specification specifying the version of the resulting file:

`choco pack {{path/to/specification}} --version {{version}}`

- Package a NuGet specification to a specific directory:

`choco pack {{path/to/specification}} --output-directory {{path/to/output_directory}}`

## 中文

> 将 nuspec 打包到已编译的 nupkg.
> 更多信息：<https://chocolatey.org/docs/commands-pack>.

- 将 nuspec 打包到已编译的 nupkg：

`choco pack {{nuspec 的路径}}`

- 将 nuspec 打包到已编译的 nupkg, 并指定生成的版本：

`choco pack {{nuspec 的路径}} --version {{版本号}}`

- 将 nuspec 打包到已编译的 nupkg, 并输出到指定的目录：

`choco pack {{nuspec 的路径}} --output-directory {{输出目录的路径}}`
