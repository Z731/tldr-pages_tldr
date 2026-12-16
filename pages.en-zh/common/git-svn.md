# git svn

## English introduction

> Bidirectional operation between a Subversion repository and Git.
> More information: <https://git-scm.com/docs/git-svn>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Clone an SVN repository:

`git svn clone {{https://example.com/subversion_repo}} {{local_dir}}`

- EN (no matching Chinese example): Clone an SVN repository starting at a given revision number:

`git svn clone -r{{1234}}:HEAD {{https://svn.example.net/subversion/repo}} {{local_dir}}`

- EN (no matching Chinese example): Update local clone from the remote SVN repository:

`git svn rebase`

- EN (no matching Chinese example): Fetch updates from the remote SVN repository without changing the Git HEAD:

`git svn fetch`

- EN (no matching Chinese example): Commit back to the SVN repository:

`git svn dcommit`
