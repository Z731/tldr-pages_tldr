# dolt commit

## English introduction

> Commit staged changes to tables.
> More information: <https://docs.dolthub.com/interfaces/cli#dolt-commit>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Commit all staged changes, opening the editor specified by `$EDITOR` to enter the commit message:

`dolt commit`

- EN (no matching Chinese example): Commit all staged changes with the specified message:

`dolt commit --message "{{commit_message}}"`

- EN (no matching Chinese example): Stage all unstaged changes to tables before committing:

`dolt commit --all`

- EN (no matching Chinese example): Use the specified ISO 8601 commit date (defaults to current date and time):

`dolt commit --date "{{2021-12-31T00:00:00}}"`

- EN (no matching Chinese example): Use the specified author for the commit:

`dolt commit --author "{{author_name}} <{{author_email}}>"`

- EN (no matching Chinese example): Allow creating an empty commit, with no changes:

`dolt commit --allow-empty`

- EN (no matching Chinese example): Ignore foreign key warnings:

`dolt commit --force`
