# csc

## English introduction

> The Microsoft C# Compiler.
> More information: <https://learn.microsoft.com/dotnet/csharp/language-reference/compiler-options/command-line-building-with-csc-exe>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Compile one or more C# files to a CIL executable:

`csc {{path/to/input_file_a.cs}} {{path/to/input_file_b.cs}}`

- EN (no matching Chinese example): Specify the output filename:

`csc /out:{{path/to/filename}} {{path/to/input_file.cs}}`

- EN (no matching Chinese example): Compile into a `.dll` library instead of an executable:

`csc /target:library {{path/to/input_file.cs}}`

- EN (no matching Chinese example): Reference another assembly:

`csc /reference:{{path/to/library.dll}} {{path/to/input_file.cs}}`

- EN (no matching Chinese example): Embed a resource:

`csc /resource:{{path/to/resource_file}} {{path/to/input_file.cs}}`

- EN (no matching Chinese example): Automatically generate XML documentation:

`csc /doc:{{path/to/output.xml}} {{path/to/input_file.cs}}`

- EN (no matching Chinese example): Specify an icon:

`csc /win32icon:{{path/to/icon.ico}} {{path/to/input_file.cs}}`

- EN (no matching Chinese example): Strongly-name the resulting assembly with a keyfile:

`csc /keyfile:{{path/to/keyfile}} {{path/to/input_file.cs}}`
