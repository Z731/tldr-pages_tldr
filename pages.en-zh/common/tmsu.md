# tmsu

## English introduction

> Simple command-line tool for tagging files.
> More information: <https://tmsu.org>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Tag a specific file with multiple tags:

`tmsu tag {{path/to/file.mp3}} {{music}} {{big-jazz}} {{mp3}}`

- EN (no matching Chinese example): Tag multiple files:

`tmsu tag --tags "{{music mp3}}" {{*.mp3}}`

- EN (no matching Chinese example): List tags of specified file(s):

`tmsu tags {{*.mp3}}`

- EN (no matching Chinese example): List files with specified tag(s):

`tmsu files {{big-jazz}} {{music}}`

- EN (no matching Chinese example): List files with tags matching boolean expression:

`tmsu files "{{(year >= 1990 and year <= 2000)}} and {{grunge}}"`

- EN (no matching Chinese example): Mount tmsu virtual filesystem to an existing directory:

`tmsu mount {{path/to/directory}}`
