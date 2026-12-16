# zfgrep

## English introduction

> Matches fixed strings in possibly compressed files.
> Equivalent to `grep -F` with input decompressed first if necessary.
> More information: <https://manned.org/zfgrep>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Search for an exact string in a file:

`zfgrep {{search_string}} {{path/to/file}}`

- EN (no matching Chinese example): Count the number of lines that match the given string in a file:

`zfgrep --count {{search_string}} {{path/to/file}}`

- EN (no matching Chinese example): Show the line number in the file along with the matching lines:

`zfgrep --line-number {{search_string}} {{path/to/file}}`

- EN (no matching Chinese example): Display all lines except those that contain the search string:

`zfgrep --invert-match {{search_string}} {{path/to/file}}`

- EN (no matching Chinese example): List only filenames whose content matches the search string at least once:

`zfgrep --files-with-matches {{search_string}} {{path/to/file1 path/to/file2 ...}}`
