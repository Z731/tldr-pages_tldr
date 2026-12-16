# monop

## English introduction

> Finds and displays signatures of Types and methods inside .NET assemblies.
> More information: <https://manned.org/monop>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show the structure of a Type built-in of the .NET Framework:

`monop {{System.String}}`

- EN (no matching Chinese example): List the types in an assembly:

`monop -r:{{path/to/assembly.exe}}`

- EN (no matching Chinese example): Show the structure of a Type in a specific assembly:

`monop -r:{{path/to/assembly.dll}} {{Namespace.Path.To.Type}}`

- EN (no matching Chinese example): Only show members defined in the specified Type:

`monop -r:{{path/to/assembly.dll}} --only-declared {{Namespace.Path.To.Type}}`

- EN (no matching Chinese example): Show private members:

`monop -r:{{path/to/assembly.dll}} --private {{Namespace.Path.To.Type}}`

- EN (no matching Chinese example): Hide obsolete members:

`monop -r:{{path/to/assembly.dll}} --filter-obsolete {{Namespace.Path.To.Type}}`

- EN (no matching Chinese example): List the other assemblies that a specified assembly references:

`monop -r:{{path/to/assembly.dll}} --refs`
