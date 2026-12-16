# fdupes

## English introduction

> Finds duplicate files in a given set of directories.
> More information: <https://github.com/adrianlopezroche/fdupes>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Search a single directory:

`fdupes {{path/to/directory}}`

- EN (no matching Chinese example): Search multiple directories:

`fdupes {{directory1}} {{directory2}}`

- EN (no matching Chinese example): Search a directory recursively:

`fdupes -r {{path/to/directory}}`

- EN (no matching Chinese example): Search multiple directories, one recursively:

`fdupes {{directory1}} -R {{directory2}}`

- EN (no matching Chinese example): Search recursively and replace duplicates with hardlinks:

`fdupes -rH {{path/to/directory}}`

- EN (no matching Chinese example): Search recursively for duplicates and display interactive prompt to pick which ones to keep, deleting the others:

`fdupes -rd {{path/to/directory}}`

- EN (no matching Chinese example): Search recursively and delete duplicates without prompting:

`fdupes -rdN {{path/to/directory}}`
