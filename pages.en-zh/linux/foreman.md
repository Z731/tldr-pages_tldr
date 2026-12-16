# foreman

## English introduction

> Manage Procfile-based applications.
> More information: <https://manned.org/foreman>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start an application with the Procfile in the current directory:

`foreman start`

- EN (no matching Chinese example): Start an application with a specified Procfile:

`foreman start -f {{Procfile}}`

- EN (no matching Chinese example): Start a specific application:

`foreman start {{process}}`

- EN (no matching Chinese example): Validate Procfile format:

`foreman check`

- EN (no matching Chinese example): Run one-off commands with the process's environment:

`foreman run {{command}}`

- EN (no matching Chinese example): Start all processes except the one named "worker":

`foreman start -m all=1,{{worker}}=0`
