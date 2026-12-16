# vgrep

## English introduction

> A user friendly pager for grep.
> See also: `ugrep`, `rg`.
> More information: <https://github.com/vrothberg/vgrep>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Recursively search the current directory for a pattern and cache it:

`vgrep {{search_pattern}}`

- EN (no matching Chinese example): Display the contents of the cache:

`vgrep`

- EN (no matching Chinese example): Open the "4th" match from the cache in the default editor:

`vgrep --show {{4}}`

- EN (no matching Chinese example): Display a context of "3" lines for each match in the cache:

`vgrep --show=context{{3}}`

- EN (no matching Chinese example): Display the number of matches for each directory in the tree:

`vgrep --show=tree`

- EN (no matching Chinese example): Display the number of matches for each file in the tree:

`vgrep --show=files`

- EN (no matching Chinese example): Start an interactive shell with cached matches:

`vgrep --interactive`
