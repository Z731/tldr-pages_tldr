# dotnet build

## English introduction

> Builds a .NET application and its dependencies.
> More information: <https://learn.microsoft.com/dotnet/core/tools/dotnet-build>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Compile the project or solution in the current directory:

`dotnet build`

- EN (no matching Chinese example): Compile a .NET project or solution in debug mode:

`dotnet build {{path/to/project_or_solution}}`

- EN (no matching Chinese example): Compile in release mode:

`dotnet build --configuration {{Release}}`

- EN (no matching Chinese example): Compile without restoring dependencies:

`dotnet build --no-restore`

- EN (no matching Chinese example): Compile with a specific verbosity level:

`dotnet build --verbosity {{quiet|minimal|normal|detailed|diagnostic}}`

- EN (no matching Chinese example): Compile for a specific runtime:

`dotnet build --runtime {{runtime_identifier}}`

- EN (no matching Chinese example): Specify the output directory:

`dotnet build --output {{path/to/directory}}`
