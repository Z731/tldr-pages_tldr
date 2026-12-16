# git format-patch

## English introduction

> Prepare .patch files. Useful when emailing commits elsewhere.
> See also `git am`, which can apply generated .patch files.
> More information: <https://git-scm.com/docs/git-format-patch>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create an auto-named `.patch` file for all the unpushed commits:

`git format-patch {{origin}}`

- EN (no matching Chinese example): Write a `.patch` file for all the commits between 2 revisions to `stdout`:

`git format-patch {{revision_1}}..{{revision_2}}`

- EN (no matching Chinese example): Write a `.patch` file for the 3 latest commits:

`git format-patch -{{3}}`
