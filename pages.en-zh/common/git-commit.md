# git commit

## English introduction

> Commit files to the repository.
> More information: <https://git-scm.com/docs/git-commit>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Commit staged files to the repository with a message:

`git commit -m "{{message}}"`

- EN (no matching Chinese example): Commit staged files with a message read from a file:

`git commit --file {{path/to/commit_message_file}}`

- EN (no matching Chinese example): Auto stage all modified files and commit with a message:

`git commit -a -m "{{message}}"`

- EN (no matching Chinese example): Commit staged files and [S]ign them with the GPG key defined in `~/.gitconfig`:

`git commit -S -m "{{message}}"`

- EN (no matching Chinese example): Update the last commit by adding the currently staged changes, changing the commit's hash:

`git commit --amend`

- EN (no matching Chinese example): Commit only specific (already staged) files:

`git commit {{path/to/file1}} {{path/to/file2}}`

- EN (no matching Chinese example): Create a commit, even if there are no staged files:

`git commit -m "{{message}}" --allow-empty`
