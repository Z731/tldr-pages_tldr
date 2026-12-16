# cvs

## English introduction

> Concurrent Versions System, a revision control system.
> More information: <https://cvs.nongnu.org>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a new repository (requires the `CVSROOT` environment variable to be set externally):

`cvs -d {{path/to/repository}} init`

- EN (no matching Chinese example): Add a project to the repository:

`cvs import -m "{{message}}" {{project_name}} {{version}} {{vendor}}`

- EN (no matching Chinese example): Checkout a project:

`cvs checkout {{project_name}}`

- EN (no matching Chinese example): Show changes made to files:

`cvs diff {{path/to/file}}`

- EN (no matching Chinese example): Add a file:

`cvs add {{path/to/file}}`

- EN (no matching Chinese example): Commit a file:

`cvs commit -m "{{message}}" {{path/to/file}}`

- EN (no matching Chinese example): Update the working directory from the remote repository:

`cvs update`
