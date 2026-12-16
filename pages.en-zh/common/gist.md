# gist

## English introduction

> Upload code to https://gist.github.com.
> More information: <https://github.com/defunkt/gist>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Log in in gist on this computer:

`gist --login`

- EN (no matching Chinese example): Create a gist from any number of text files:

`gist {{file.txt}} {{file2.txt}}`

- EN (no matching Chinese example): Create a private gist with a description:

`gist --private --description "{{A meaningful description}}" {{file.txt}} `

- EN (no matching Chinese example): Read contents from `stdin` and create a gist from it:

`{{echo "hello world"}} | gist`

- EN (no matching Chinese example): List your public and private gists:

`gist --list`

- EN (no matching Chinese example): List all public gists for any user:

`gist --list {{username}}`

- EN (no matching Chinese example): Update a gist using the ID from URL:

`gist --update {{GIST_ID}} {{file.txt}}`
