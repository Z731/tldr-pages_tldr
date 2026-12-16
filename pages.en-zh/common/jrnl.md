# jrnl

## English introduction

> A simple journal application for your command-line.
> More information: <https://jrnl.sh>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Insert a new entry with your editor:

`jrnl`

- EN (no matching Chinese example): Quickly insert a new entry:

`jrnl {{today at 3am}}: {{title}}. {{content}}`

- EN (no matching Chinese example): View the last ten entries:

`jrnl -n {{10}}`

- EN (no matching Chinese example): View everything that happened from the start of last year to the start of last march:

`jrnl -from "{{last year}}" -until {{march}}`

- EN (no matching Chinese example): Edit all entries tagged with "texas" and "history":

`jrnl {{@texas}} -and {{@history}} --edit`
