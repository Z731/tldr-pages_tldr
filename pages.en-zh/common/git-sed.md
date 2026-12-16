# git sed

## English introduction

> Replace patterns in git-controlled files using sed.
> Part of `git-extras`.
> More information: <https://github.com/tj/git-extras/blob/master/Commands.md#git-sed>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Replace the specified text in the current repository:

`git sed '{{find_text}}' '{{replace_text}}'`

- EN (no matching Chinese example): Replace the specified text and then commit the resulting changes with a standard commit message:

`git sed -c '{{find_text}}' '{{replace_text}}'`

- EN (no matching Chinese example): Replace the specified text, using regular expressions:

`git sed -f g '{{find_text}}' '{{replace_text}}'`

- EN (no matching Chinese example): Replace a specific text in all files under a given directory:

`git sed '{{find_text}}' '{{replace_text}}' -- {{path/to/directory}}`
