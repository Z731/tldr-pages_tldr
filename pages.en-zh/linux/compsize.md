# compsize

## English introduction

> Calculate the compression ratio of a set of files on a btrfs filesystem.
> See also `btrfs filesystem` for recompressing a file by defragmenting it.
> More information: <https://github.com/kilobyte/compsize>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Calculate the current compression ratio for a file or directory:

`sudo compsize {{path/to/file_or_directory}}`

- EN (no matching Chinese example): Don't traverse filesystem boundaries:

`sudo compsize --one-file-system {{path/to/file_or_directory}}`

- EN (no matching Chinese example): Show raw byte counts instead of human-readable sizes:

`sudo compsize --bytes {{path/to/file_or_directory}}`
