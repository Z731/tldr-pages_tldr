# fgrep

## English introduction

> Matches fixed strings in files.
> Equivalent to `grep -F`.
> More information: <https://www.gnu.org/software/grep/manual/grep.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Search for an exact string in a file:

`fgrep {{search_string}} {{path/to/file}}`

- EN (no matching Chinese example): Search only lines that match entirely in files:

`fgrep -x {{path/to/file1}} {{path/to/file2}}`

- EN (no matching Chinese example): Count the number of lines that match the given string in a file:

`fgrep -c {{search_string}} {{path/to/file}}`

- EN (no matching Chinese example): Show the line number in the file along with the line matched:

`fgrep -n {{search_string}} {{path/to/file}}`

- EN (no matching Chinese example): Display all lines except those that contain the search string:

`fgrep -v {{search_string}} {{path/to/file}}`

- EN (no matching Chinese example): Display filenames whose content matches the search string at least once:

`fgrep -l {{search_string}} {{path/to/file1}} {{path/to/file2}}`
