# git bugreport

## English introduction

> Captures debug information from the system and user, generating a text file to aid in the reporting of a bug in Git.
> More information: <https://git-scm.com/docs/git-bugreport>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a new bug report file in the current directory:

`git bugreport`

- EN (no matching Chinese example): Create a new bug report file in the specified directory, creating it if it does not exist:

`git bugreport --output-directory {{path/to/directory}}`

- EN (no matching Chinese example): Create a new bug report file with the specified filename suffix in `strftime` format:

`git bugreport --suffix {{%m%d%y}}`
