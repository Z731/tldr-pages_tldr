# git stamp

## English introduction

> Stamp the last commit message, with the possibility to reference the issues numbers from your bug tracker or link to its review page.
> Part of `git-extras`.
> More information: <https://github.com/tj/git-extras/blob/master/Commands.md#git-stamp>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Stamp the last commit message referencing it with the issue number from your bug tracker:

`git stamp {{issue_number}}`

- EN (no matching Chinese example): Stamp the last commit message linking it to its review page:

`git stamp {{Review https://example.org/path/to/review}}`

- EN (no matching Chinese example): Stamp the last commit message replacing previous issues with a new one:

`git stamp --replace {{issue_number}}`
