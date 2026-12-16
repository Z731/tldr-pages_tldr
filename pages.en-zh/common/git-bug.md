# git bug

## English introduction

> A distributed bug tracker that uses git's internal storage, so no files are added in your project.
> You may submit your problems to the same git remote you use to interact with others, much like commits and branches.
> More information: <https://github.com/MichaelMure/git-bug/blob/master/doc/md/git-bug.md>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a new identity:

`git bug user create`

- EN (no matching Chinese example): Create a new bug:

`git bug add`

- EN (no matching Chinese example): You can push your new entry to a remote:

`git bug push`

- EN (no matching Chinese example): You can pull for updates:

`git bug pull`

- EN (no matching Chinese example): List existing bugs:

`git bug ls`

- EN (no matching Chinese example): Filter and sort bugs using a query:

`git bug ls "{{status}}:{{open}} {{sort}}:{{edit}}"`

- EN (no matching Chinese example): Search for bugs by text content:

`git bug ls "{{search_query}}" baz`
