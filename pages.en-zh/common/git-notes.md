# git notes

## English introduction

> Add or inspect object notes.
> More information: <https://git-scm.com/docs/git-notes>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all notes and the objects they are attached to:

`git notes list`

- EN (no matching Chinese example): List all notes attached to a given object (defaults to HEAD):

`git notes list [{{object}}]`

- EN (no matching Chinese example): Show the notes attached to a given object (defaults to HEAD):

`git notes show [{{object}}]`

- EN (no matching Chinese example): Append a note to a specified object (opens the default text editor):

`git notes append {{object}}`

- EN (no matching Chinese example): Append a note to a specified object, specifying the message:

`git notes append --message="{{message_text}}"`

- EN (no matching Chinese example): Edit an existing note (defaults to HEAD):

`git notes edit [{{object}}]`

- EN (no matching Chinese example): Copy a note from one object to another:

`git notes copy {{source_object}} {{target_object}}`

- EN (no matching Chinese example): Remove all the notes added to a specified object:

`git notes remove {{object}}`
