# git tag

## English introduction

> Create, list, delete or verify tags.
> A tag is a static reference to a specific commit.
> More information: <https://git-scm.com/docs/git-tag>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all tags:

`git tag`

- EN (no matching Chinese example): Create a tag with the given name pointing to the current commit:

`git tag {{tag_name}}`

- EN (no matching Chinese example): Create a tag with the given name pointing to a given commit:

`git tag {{tag_name}} {{commit}}`

- EN (no matching Chinese example): Create an annotated tag with the given message:

`git tag {{tag_name}} -m {{tag_message}}`

- EN (no matching Chinese example): Delete the tag with the given name:

`git tag -d {{tag_name}}`

- EN (no matching Chinese example): Get updated tags from upstream:

`git fetch --tags`

- EN (no matching Chinese example): List all tags whose ancestors include a given commit:

`git tag --contains {{commit}}`
