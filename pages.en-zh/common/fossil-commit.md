# fossil commit

## English introduction

> Commit files to a Fossil repository.
> More information: <https://fossil-scm.org/home/help/commit>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a new version containing all the changes in the current checkout; user will be prompted for a comment:

`fossil commit`

- EN (no matching Chinese example): Create a new version containing all the changes in the current checkout, using the specified comment:

`fossil commit --comment "{{comment}}"`

- EN (no matching Chinese example): Create a new version containing all the changes in the current checkout with a comment read from a specific file:

`fossil commit --message-file {{path/to/commit_message_file}}`

- EN (no matching Chinese example): Create a new version containing changes from the specified files; user will be prompted for a comment:

`fossil commit {{path/to/file1}} {{path/to/file2}}`
