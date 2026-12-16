# replace

## English introduction

> Replace files.
> See also: `robocopy`, `move`, `copy`, and `del`.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/replace>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Replace the destination file with the one from the source directory:

`replace {{path/to/file_or_directory}} {{path/to/destination}}`

- EN (no matching Chinese example): Add files to the destination directory instead of replacing existing files:

`replace {{path/to/file_or_directory}} {{path/to/destination}} /a`

- EN (no matching Chinese example): Interactively copy multiple files, with a prompt before replacing or adding a destination file:

`replace {{path/to/file_or_directory}} {{path/to/destination}} /p`

- EN (no matching Chinese example): Replace even read only files:

`replace {{path/to/file_or_directory}} {{path/to/destination}} /r`

- EN (no matching Chinese example): Wait for you to insert a disk before it replaces files (originally to allow inserting a floppy disk):

`replace {{path/to/file_or_directory}} {{path/to/destination}} /w`

- EN (no matching Chinese example): Replace all files in subdirectories of the destination:

`replace {{path/to/file_or_directory}} {{path/to/destination}} /s`

- EN (no matching Chinese example): Replace only files in the destination directory which are older than the files in the source directory:

`replace {{path/to/file_or_directory}} {{path/to/destination}} /u`

- EN (no matching Chinese example): Display detailed usage information:

`replace /?`
