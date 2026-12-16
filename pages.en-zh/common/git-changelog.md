# git changelog

## English introduction

> Generate a changelog report from repository commits and tags.
> Part of `git-extras`.
> More information: <https://github.com/tj/git-extras/blob/master/Commands.md#git-changelog>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Update existing file or create a new `History.md` file with the commit messages since the latest Git tag:

`git changelog`

- EN (no matching Chinese example): List commits from the current version:

`git changelog --list`

- EN (no matching Chinese example): List a range of commits from the tag named `2.1.0` to now:

`git changelog --list --start-tag {{2.1.0}}`

- EN (no matching Chinese example): List pretty formatted range of commits between the tag `0.5.0` and the tag `1.0.0`:

`git changelog --start-tag {{0.5.0}} --final-tag {{1.0.0}}`

- EN (no matching Chinese example): List pretty formatted range of commits between the commit `0b97430` and the tag `1.0.0`:

`git changelog --start-commit {{0b97430}} --final-tag {{1.0.0}}`

- EN (no matching Chinese example): Specify `CHANGELOG.md` as the output file:

`git changelog {{CHANGELOG.md}}`

- EN (no matching Chinese example): Replace contents of current changelog file entirely:

`git changelog --prune-old`
