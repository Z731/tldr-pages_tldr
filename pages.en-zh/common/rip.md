# rip

## English introduction

> Remove files or directories by sending them to the graveyard, allowing for them to be recovered.
> More information: <https://github.com/nivekuil/rip>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Remove files or directories from specified locations and place them in the graveyard:

`rip {{path/to/file_or_directory}} {{path/to/another/file_or_directory}}`

- EN (no matching Chinese example): Interactively remove files or directories, with a prompt before every removal:

`rip --inspect {{path/to/file_or_directory}} {{path/to/another/file_or_directory}}`

- EN (no matching Chinese example): List all files and directories in the graveyard that were originally within the current directory:

`rip --seance`

- EN (no matching Chinese example): Permanently delete every file and directory in the graveyard:

`rip --decompose`

- EN (no matching Chinese example): Put back the files and directories which were affected by the most recent removal:

`rip --unbury`

- EN (no matching Chinese example): Put back every file and directory that is listed by `rip --seance`:

`rip --seance --unbury`
