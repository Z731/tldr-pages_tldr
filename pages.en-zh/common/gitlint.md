# gitlint

## English introduction

> Git commit message linter checks your commit messages for style.
> More information: <https://jorisroovers.com/gitlint/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Check the last commit message:

`gitlint`

- EN (no matching Chinese example): The range of commits to lint:

`gitlint --commits {{single_refspec_argument}}`

- EN (no matching Chinese example): Path to a directory or python module with extra user-defined rules:

`gitlint --extra-path {{path/to/directory}}`

- EN (no matching Chinese example): Start a specific CI job:

`gitlint --target {{path/to/target_directory}}`

- EN (no matching Chinese example): Path to a file containing a commit-msg:

`gitlint --msg-filename {{path/to/filename}}`

- EN (no matching Chinese example): Read staged commit meta-info from the local repository:

`gitlint --staged`
