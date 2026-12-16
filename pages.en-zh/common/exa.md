# exa

## English introduction

> A modern replacement for `ls` (List directory contents).
> More information: <https://the.exa.website>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List files one per line:

`exa --oneline`

- EN (no matching Chinese example): List all files, including hidden files:

`exa --all`

- EN (no matching Chinese example): Long format list (permissions, ownership, size and modification date) of all files:

`exa --long --all`

- EN (no matching Chinese example): List files with the largest at the top:

`exa --reverse --sort={{size}}`

- EN (no matching Chinese example): Display a tree of files, three levels deep:

`exa --long --tree --level={{3}}`

- EN (no matching Chinese example): List files sorted by modification date (oldest first):

`exa --long --sort={{modified}}`

- EN (no matching Chinese example): List files with their headers, icons, and Git statuses:

`exa --long --header --icons --git`

- EN (no matching Chinese example): Don't list files mentioned in `.gitignore`:

`exa --git-ignore`
