# git stripspace

## English introduction

> Read text (e.g. commit messages, notes, tags, and branch descriptions) from the standard input and clean it into the manner used by Git.
> More information: <https://git-scm.com/docs/git-stripspace>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Trim whitespace from a file:

`cat {{path/to/file}} | git stripspace`

- EN (no matching Chinese example): Trim whitespace and Git comments from a file:

`cat {{path/to/file}} | git stripspace --strip-comments`

- EN (no matching Chinese example): Convert all lines in a file into Git comments:

`git stripspace --comment-lines < {{path/to/file}}`
