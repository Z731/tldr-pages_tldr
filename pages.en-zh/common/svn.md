# svn

## English introduction

> Subversion command-line client tool.
> More information: <https://subversion.apache.org>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Check out a working copy from a repository:

`svn co {{url/to/repository}}`

- EN (no matching Chinese example): Bring changes from the repository into the working copy:

`svn up`

- EN (no matching Chinese example): Put files and directories under version control, scheduling them for addition to repository. They will be added in next commit:

`svn add {{PATH}}`

- EN (no matching Chinese example): Send changes from your working copy to the repository:

`svn ci -m {{commit_log_message}} [{{PATH}}]`

- EN (no matching Chinese example): Display changes from the last 10 revisions, showing modified files for each revision:

`svn log -vl {{10}}`

- EN (no matching Chinese example): Show detailed help:

`svn help`
