# gh label

## English introduction

> Work with GitHub labels on the command-line.
> More information: <https://cli.github.com/manual/gh_label>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List labels for the repository in the current directory:

`gh label list`

- EN (no matching Chinese example): View labels for the repository in the current directory in the default web browser:

`gh label list --web`

- EN (no matching Chinese example): Create a label with a specific name, description and color in hexadecimal format for the repository in the current directory:

`gh label create {{name}} --description "{{description}}" --color {{color_hex}}`

- EN (no matching Chinese example): Delete a label for the repository in the current directory, prompting for confirmation:

`gh label delete {{name}}`

- EN (no matching Chinese example): Update the name and description for a specific label for the repository in the current directory:

`gh label edit {{name}} --name {{new_name}} --description "{{description}}"`

- EN (no matching Chinese example): Clone labels from a specific repository into the repository in the current directory:

`gh label clone {{owner}}/{{repository}}`

- EN (no matching Chinese example): Display help for a subcommand:

`gh label {{subcommand}} --help`
