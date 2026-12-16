# vdir

## English introduction

> List directory contents.
> Drop-in replacement for `ls -l`.
> More information: <https://www.gnu.org/software/coreutils/vdir>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List files and directories in the current directory, one per line, with details:

`vdir`

- EN (no matching Chinese example): List with sizes displayed in human-readable units (KB, MB, GB):

`vdir -h`

- EN (no matching Chinese example): List including hidden files (starting with a dot):

`vdir -a`

- EN (no matching Chinese example): List files and directories sorting entries by size (largest first):

`vdir -S`

- EN (no matching Chinese example): List files and directories sorting entries by modification time (newest first):

`vdir -t`

- EN (no matching Chinese example): List grouping directories first:

`vdir --group-directories-first`

- EN (no matching Chinese example): Recursively list all files and directories in a specific directory:

`vdir --recursive {{path/to/directory}}`
