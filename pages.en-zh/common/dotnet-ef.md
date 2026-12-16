# dotnet ef

## English introduction

> Perform design-time development tasks for Entity Framework Core.
> More information: <https://learn.microsoft.com/ef/core/cli/dotnet>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Update the database to a specified migration:

`dotnet ef database update {{migration}}`

- EN (no matching Chinese example): Drop the database:

`dotnet ef database drop`

- EN (no matching Chinese example): List available `DbContext` types:

`dotnet ef dbcontext list`

- EN (no matching Chinese example): Generate code for a `DbContext` and entity types for a database:

`dotnet ef dbcontext scaffold {{connection_string}} {{provider}}`

- EN (no matching Chinese example): Add a new migration:

`dotnet ef migrations add {{name}}`

- EN (no matching Chinese example): Remove the last migration, rolling back the code changes that were done for the latest migration:

`dotnet ef migrations remove`

- EN (no matching Chinese example): List available migrations:

`dotnet ef migrations list`

- EN (no matching Chinese example): Generate a SQL script from migrations range:

`dotnet ef migrations script {{from_migration}} {{to_migration}}`
